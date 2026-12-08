# 7. Deployment view

Trạng thái cụm lab khi đóng G0 (2026-11-28, ticket [G0-34](../.scratch/g0-platform/issues/34-g0-close-adr-0004-gate.md)). Quyết định nằm ở [ADR-0004](../adr/0004-single-instance-by-default-on-homelab.md) (1 instance, giảm cỡ), [ADR-0013](../adr/0013-gateway-api-envoy-gateway-shared-edge.md) (Gateway `edge`), [ADR-0014](../adr/0014-lab-pki-and-dns.md) (PKI, DNS), [ADR-0017](../adr/0017-images-and-charts-on-ghcr.md) (GHCR). Cách dựng từng VM và node ở [homelab-hyperv.md](../../platform/docs/homelab-hyperv.md) trong repo `platform`; dựng cụm từ trắng theo runbook [bootstrap-cum.md](../runbooks/bootstrap-cum.md). Số RAM đo được ở [bản ghi G0 mục 12](../experiments/2026-11-g0.md#12-đóng-g0-cổng-ra-ram-toàn-cụm-rss-của-hello).

## 7.1 Hạ tầng mức 1: máy, mạng, cửa vào

```mermaid
flowchart TB
    mac["<b>MacBook</b><br/>[Máy của chủ repo]<br/>kubectl, Argo CD CLI, k6, compose;<br/>tin root CA của lab trong Keychain"]
    gh["<b>GitHub</b><br/>[SaaS]<br/>Repo public, Actions (runner GitHub-hosted),<br/>GHCR: image và chart OCI"]

    subgraph host["Máy bàn Windows + Hyper-V, vSwitch LabNAT 10.20.0.0/24"]
        gw["<b>gw</b> 10.20.0.5<br/>[VM Debian 12, 2 GB]<br/>Tailscale subnet router,<br/>dnsmasq cho *.lab.internal"]
        subgraph k8s["Cụm Kubernetes v1.37.2 (kubeadm), 3 × 8 GB, capacity 23 820 MiB"]
            cp["<b>k8s-cp</b> 10.20.0.10<br/>[control plane + nhận pod]<br/>etcd, apiserver, scheduler, controller-manager"]
            w1["<b>k8s-w1</b> 10.20.0.11<br/>[worker]"]
            w2["<b>k8s-w2</b> 10.20.0.12<br/>[worker]"]
            lb["<b>edge</b> 10.20.0.200<br/>[Service LoadBalancer, MetalLB L2]<br/>Envoy Gateway v1.10.0, TLS *.lab.internal"]
        end
    end

    mac -- "WireGuard qua Tailscale<br/>(không mở port ở nhà)" --> gw
    mac -- "DNS *.lab.internal" --> gw
    gw -- "định tuyến 10.20.0.0/24" --> lb & cp
    k8s -- "kéo image, chart (HTTPS, không credential)" --> gh
    k8s -- "Argo CD đọc repo gitops (poll)" --> gh

    classDef ext fill:#999,stroke:#666,color:#fff
    classDef node fill:#438dd5,stroke:#2e6295,color:#fff
    class mac,gh ext
    class gw,cp,w1,w2,lb node
```

| Thành phần | Vai trò | Ghi chú |
|---|---|---|
| `gw` | Tailscale subnet router, dnsmasq trả lời `*.lab.internal` → 10.20.0.200 | Không có Mailpit: Keycloak không gửi email (SRS 1.5, 2026-11-29). Registry HTTP cũ đã tắt (ADR-0017) |
| 3 node | Pod chạy trên cả 3 node, kể cả `k8s-cp` (gỡ taint) | `systemReserved` 640 Mi mỗi node (2026-11-29, [homelab](../../platform/docs/homelab-hyperv.md) mục 7.6). apiserver không khai request nên scheduler đánh giá thấp RAM đã dùng trên `k8s-cp`; không sửa bằng `kubeReserved` (ép cgroup `kubepods`, gây `MemoryPressure`); thay vào đó là memory request (không limit) cho static pod trên `k8s-cp`: apiserver 2 560, etcd 256, controller-manager 192, scheduler 64 Mi, giữ qua nâng cấp bằng patch kubeadm (đặt 2026-11-29, [homelab](../../platform/docs/homelab-hyperv.md) mục 7.7) (bản ghi G0 mục 12, 13) |
| Mạng trong cụm | Calico v3.33.0 (pod 10.244.0.0/16), service 10.96.0.0/12, MetalLB 0.16.2 dải 10.20.0.200–250 | Calico tắt Goldmane, Whisker |
| Storage | `local-path-provisioner` v0.0.37: PVC gắn với node | `pg-main` 10Gi, Prometheus 10Gi, Loki 5Gi, Tempo 5Gi. Mất node là mất dữ liệu trên node đó |
| PKI | Root CA offline trên Mac, intermediate trong cụm (`lab-ca`, cert-manager), trust-manager phát bundle cho namespace có nhãn `trust.lab.internal/inject` | Wildcard `*.lab.internal` ECDSA P-256 trên listener HTTPS của `edge` |

## 7.2 Hạ tầng mức 2: namespace và workload

Mọi namespace do app `namespaces` của Argo CD tạo, kèm nhãn Pod Security và nhãn `edge.lab.internal/routes: "true"` nếu được gắn route vào `edge`. Mỗi service G1 một namespace trùng tên service.

| Namespace | Workload (1 instance mỗi thứ, theo ADR-0004) | Ra ngoài qua `edge` | PSA |
|---|---|---|---|
| `argocd` | Argo CD v3.6.1: application-controller, repo-server, server, applicationset-controller, redis (không Dex, không notifications) | `argocd.lab.internal` | restricted |
| `edge` | Gateway `edge`, `ClientTrafficPolicy` xóa `X-Forwarded-*` từ client, route chuyển HTTP → HTTPS | | restricted |
| `envoy-gateway-system` | Envoy Gateway v1.10.0 (controller), Envoy proxy 1 replica + shutdown-manager | | restricted |
| `cert-manager` | cert-manager, cainjector, webhook, trust-manager | | restricted |
| `kube-system` | Control plane (static pod), CoreDNS × 2, kube-proxy, metrics-server, Sealed Secrets 0.41.2 | | (mặc định) |
| `postgres`, `cnpg-system` | `pg-main` PostgreSQL 18.7 1 instance, Pooler PgBouncer 1.25.2 `transaction` 1 pod; operator CloudNativePG 1.30.1 | | restricted |
| `keycloak` | Keycloak 26.8.2 1 instance (DB `keycloak` trên `pg-main`), operator | `auth.lab.internal` (chỉ realm `commerce-hub`) | restricted |
| `observability` | kube-prometheus-stack (Prometheus v3.16.0, Alertmanager, operator, kube-state-metrics, node-exporter), Grafana 13.3.2, Loki 3.7.10 monolithic, Tempo 3.1.1 monolithic, OTel Collector DaemonSet | `grafana.lab.internal` | privileged (node-exporter, Collector đọc log của node) |
| ~~`hello`~~ | ~~`hello` 1 replica (chart `app` 0.4.0), Job migrate `PreSync`~~ (gỡ 2026-12-08, [G1-06](../.scratch/g1-core-sync/issues/06-gitops-workspace.md)) | ~~`hello.lab.internal`~~ | restricted |
| `workspace` | `workspace` 1 replica (chart `app` 0.4.0, 512 Mi, `-XX:+UseG1GC`), Job migrate `PreSync`; DB `workspace` trên `pg-main`, topic `workspace.members` trong namespace `kafka` (từ 2026-12-08, G1-06) | (ClusterIP, chỉ `gateway` gọi) | restricted |
| `calico-system`, `tigera-operator`, `metallb-system`, `local-path-storage` | Mạng và storage của cụm, dựng tay theo runbook homelab, ngoài GitOps | | privileged / mặc định |

**Thay đổi khi sang G1:**

- Kafka (Strimzi, 3 broker × 1 Gi, ticket 15) và Strimzi Drain Cleaner thêm vào đầu G1. Trước khi dựng phải chốt giữ hay sửa ADR-0004 theo số đo G0 và xử lý việc scheduler không thấy RAM của apiserver trên `k8s-cp`.
- **(Đã làm 2026-12-08, G1-06, cùng lúc `workspace` lên lab.)** Khi service G1 đầu tiên lên lab, xóa `envs/lab/hello/` khỏi `gitops`: app `svc-hello` và namespace workload bị gỡ, trả 512 Mi cho ngân sách ứng dụng. Repo `hello` vẫn là template. Hostname `hello.` bỏ khỏi danh sách ở [cluster-entry.md](../standards/cluster-entry.md).
- Từ G1 chỉ `seller-web` (`app.`), Keycloak (`auth.`) và simulator (`shopee-sim.`) ra ngoài; `gateway` là ClusterIP ([ADR-0011](../adr/0011-nextjs-bff-with-server-side-session.md)).

## 7.3 Luồng triển khai: CI → GHCR → `gitops` → Argo CD

```mermaid
flowchart LR
    dev["<b>Chủ repo</b><br/>[Người]<br/>Merge PR vào main của repo service"] --> ci["<b>CI của service</b><br/>[GitHub Actions, reusable workflow của platform]<br/>check, build image một lần, Trivy"]
    ci -- "push image (GITHUB_TOKEN)" --> ghcr[("<b>GHCR</b><br/>ghcr.io/&lt;user&gt;/commerce-hub-&lt;svc&gt;<br/>chart OCI ghcr.io/&lt;user&gt;/charts/app")]
    ci -- "update-gitops: commit digest + tag<br/>(GitHub App, đúng 2 dòng)" --> gitops[("<b>repo gitops</b><br/>envs/lab/&lt;svc&gt;/values.yaml")]
    argo["<b>Argo CD</b><br/>ApplicationSet services-lab<br/>(một app svc-&lt;svc&gt; mỗi thư mục)"] -- "poll" --> gitops
    argo -- "kéo chart" --> ghcr
    argo -- "PreSync: Job migrate (Flyway)<br/>rồi Deployment" --> ns["<b>namespace &lt;svc&gt;</b><br/>[Container: Spring Boot, chart app]<br/>Pod service 1 replica, Job migrate"]
    ns -- "kéo image theo digest" --> ghcr

    classDef person fill:#08427b,stroke:#052e56,color:#fff
    classDef container fill:#438dd5,stroke:#2e6295,color:#fff
    classDef ext fill:#999,stroke:#666,color:#fff
    class dev person
    class ci,argo,ns container
    class ghcr,gitops ext
```

- Thời gian đo ở cổng G0 (2026-11-28, PR #14 của `hello`): merge tới `Synced/Healthy` 7,5 phút. CI 4,6 phút (check 1,5, publish 2,6, update-gitops 0,3), Argo CD chờ poll 2 phút 40 giây, PreSync và rollout khoảng 20 giây.
- CI không giữ token Argo CD, không gọi `kubectl` ([gitops-argocd.md](../standards/gitops-argocd.md)). Mọi thay đổi khác (replica, limit, values) là commit tay vào `gitops`.
- Hạ tầng: root app `root-lab` quản lý mọi app trong `apps/lab/` theo sync wave (Sealed Secrets wave 1 … dịch vụ wave 100). Argo CD tự quản lý chính nó qua app `argocd`.
- Thêm một service mới: runbook [them-service.md](../runbooks/them-service.md).
