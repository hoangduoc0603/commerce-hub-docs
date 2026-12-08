# Runbook: dựng cụm lab từ trắng

Thứ tự dựng lại toàn bộ lab tới trạng thái đóng G0: máy, cụm, Argo CD, các app hạ tầng, Keycloak, `hello`. Runbook này chỉ là **thứ tự và điểm kiểm**; lệnh chi tiết nằm ở runbook gốc của từng bước. Ticket: [G0-34](../.scratch/g0-platform/issues/34-g0-close-adr-0004-gate.md). Kiến trúc triển khai: [arc42 mục 7](../architecture/07-deployment-view.md).

- Phiên bản: Kubernetes v1.37.2 (kubeadm), Argo CD v3.6.1, các thành phần theo [arc42 mục 7.2](../architecture/07-deployment-view.md#72-hạ-tầng-mức-2-namespace-và-workload).
- **Sửa 2026-12-08 ([G1-06](../.scratch/g1-core-sync/issues/06-gitops-workspace.md)):** `hello` đã gỡ khỏi lab; service đầu tiên trên lab là `workspace` (ClusterIP, không có hostname). Chỗ nào dưới đây nói `svc-hello` thì đọc là các app `svc-*` hiện có; mục 5 kiểm theo [them-service.md](them-service.md) mục 6 thay cho `hello.lab.internal`.
- **Chưa diễn tập trọn vẹn** (viết 2026-11-29). Từng runbook gốc đã chạy thật (bootstrap Argo CD 2026-11-14, khôi phục khóa sealing ở G0-04, Keycloak lần đầu 2026-11-26/27); thứ tự sync wave đọc từ cụm ngày 2026-11-28.

## Điều cần nhớ trước

- **Khóa sealing.** Mọi Secret trong `gitops` là SealedSecret (intermediate CA của lab, mật khẩu DB, Grafana, client Keycloak). Dựng lại cụm đã có SealedSecret mà quên nạp bản sao lưu khóa **trước lệnh bootstrap 2** thì controller sinh khóa mới và không giải được secret nào. Bản sao lưu ở `~/.commerce-hub/sealing-keys/` trên Mac ([sealing-key.md](sealing-key.md) mục "Sao lưu khóa").
- **Root CA của lab** nằm offline trên Mac. Cụm chỉ giữ intermediate (SealedSecret `lab-intermediate-ca`), nên dựng lại cụm không phải tin lại root trên Mac ([ADR-0014](../adr/0014-lab-pki-and-dns.md)).
- **Dữ liệu không được dựng lại.** `pg-main` chưa có backup (ticket 09, Hoãn tới G7): dựng cụm mới là DB trống. Realm `commerce-hub` dựng lại từ Git; admin realm `master` và admin trong realm phải tạo lại tay.
- Ngân sách RAM khi dựng: theo [ADR-0004](../adr/0004-single-instance-by-default-on-homelab.md), số đo mới nhất ở [bản ghi G0 mục 12](../experiments/2026-11-g0.md#12-đóng-g0-cổng-ra-ram-toàn-cụm-rss-của-hello).

## 1. Máy và cụm (ngoài GitOps)

Theo [homelab-hyperv.md](../../platform/docs/homelab-hyperv.md) trong repo `platform`, đúng thứ tự mục:

| Bước | Mục homelab | Kiểm |
|---|---|---|
| Windows, Hyper-V, vSwitch `LabNAT` + WinNAT | 1, 2 | `Get-NetNat` có đúng một mạng 10.20.0.0/24 |
| Golden image Debian 12, các VM | 3, 4 | 4 VM bật theo thứ tự `gw` → `k8s-cp` → worker, RAM cố định (tắt Dynamic Memory) |
| `gw`: Tailscale subnet router | 5 | Từ Mac `ping 10.20.0.10` qua tailnet |
| kubeadm, Calico (bỏ Goldmane, Whisker), 2 worker, gỡ taint `k8s-cp`, duyệt CSR kubelet, `systemReserved` | 7.1–7.6 | `kubectl get nodes`: 3 node `Ready`; `rollout restart deploy/coredns` để 2 pod CoreDNS nằm ở 2 node khác nhau |
| kubeconfig, local-path, metrics-server, MetalLB | 8.1–8.5 | `kubectl top nodes` có số; Service LoadBalancer thử nhận IP trong 10.20.0.200–250 |
| DNS `lab.internal` (dnsmasq trên `gw`), Mac dùng `gw` cho `lab.internal` | 8.7 | `dig +short hello.lab.internal @10.20.0.5` → `10.20.0.200` |
| Root CA của lab tin trên Mac | 8.8 | Chỉ làm lần đầu; dựng lại cụm thì bỏ qua |

Mốc RAM của cụm trống để so: [bản ghi G0 mục 1](../experiments/2026-11-g0.md#1-mốc-ram-của-cụm-trống).

## 2. Argo CD và khóa sealing

Theo [`bootstrap/README.md`](https://github.com/hoangduoc0603/commerce-hub-gitops/blob/main/bootstrap/README.md) của repo `gitops`, chạy ở thư mục gốc repo `gitops`, trên commit đang có ở `origin/main`:

1. Lệnh bootstrap 1 (`kubectl apply --server-side -k bootstrap/argocd`), rồi các lệnh chờ CRD `Established` và 5 workload Argo CD `Ready`.
2. **Dựng lại cụm cũ:** nạp bản sao lưu khóa sealing ([sealing-key.md](sealing-key.md) mục "Khôi phục" A). Cụm mới hoàn toàn thì bỏ qua, và nhớ seal lại mọi secret trong `gitops` bằng khóa mới.
3. Lệnh bootstrap 2 (`kubectl apply -f apps/lab/projects.yaml -f apps/root-lab.yaml`). Từ đây không chạy lệnh thay đổi cụm nào nữa, trừ các bước tay ở mục 4.

Kiểm: `kubectl -n argocd get applications` có `argocd`, `root-lab` `Synced/Healthy` trong khoảng 1 phút.

## 3. Chờ các app hạ tầng theo sync wave

Root app `root-lab` dựng mọi app trong `apps/lab/` theo sync wave (đọc lại 2026-11-28): Sealed Secrets (1), CRD Gateway API (2), cert-manager (3), Envoy Gateway và trust-manager (4), `edge` và `lab-ca` (5), CloudNativePG và kube-prometheus-stack (6), `pg-main`, Keycloak operator, Loki, Tempo, Collector (7), Keycloak và `namespaces` (8), rồi ApplicationSet `services-lab` (100) sinh một app `svc-<service>` cho mỗi thư mục `envs/lab/<service>/` (G0: `svc-hello`; từ G1-06: `svc-workspace`).

```bash
kubectl -n argocd get applications -w     # chờ mọi app Synced/Healthy, trừ keycloak (cần mục 4)
kubectl get secret -n cert-manager lab-intermediate-ca   # có: Sealed Secrets giải được bằng khóa cũ
kubectl get gateway -n edge edge          # ADDRESS 10.20.0.200, PROGRAMMED True
curl -sI https://argocd.lab.internal | head -1             # HTTP/2 200, chứng chỉ do lab-ca ký
```

Nếu một app kẹt `Degraded`, xem `kubectl -n argocd get application <app> -o jsonpath='{.status.conditions}'`. Các lỗi đã gặp và cách sửa nằm ở mục "Sự cố" của runbook từng thành phần.

## 4. Bước tay sau khi hạ tầng lên

| Bước | Runbook | Vì sao phải tay |
|---|---|---|
| Đăng nhập Argo CD lần đầu (mật khẩu `admin` ban đầu) | [`bootstrap/README.md`](https://github.com/hoangduoc0603/commerce-hub-gitops/blob/main/bootstrap/README.md) mục "Đăng nhập lần đầu" | Mật khẩu đổi mỗi lần cài; SSO Argo CD Hoãn tới G7 |
| Keycloak lần đầu: `frontendUrl` của realm `master`, admin cố định thay `temp-admin` | [keycloak-admin.md](keycloak-admin.md) mục "Lần đầu dựng, hoặc sau khi mất DB `keycloak`" | Admin `master` không nằm trong Git |
| Client `keycloak-config-cli` trong realm `master`, rồi sync app `keycloak` để áp realm `commerce-hub` | [keycloak-admin.md](keycloak-admin.md) mục "Client keycloak-config-cli" (`scripts/bootstrap-keycloak-config-cli.sh` của `gitops`) | Script cần admin `master` vừa tạo |
| Tài khoản admin trong realm `commerce-hub` | [keycloak-admin.md](keycloak-admin.md) mục "Tạo tài khoản admin trong realm `commerce-hub`" | Người thật, có mật khẩu: không đưa vào Git |
| Sao lưu khóa sealing mới (cụm mới hoàn toàn) | [sealing-key.md](sealing-key.md) mục "Sao lưu khóa" | Khóa chỉ có trong cụm cho tới khi sao lưu |

Sau khi realm có, `svc-hello` tự hết lỗi JWKS (pod `hello` gọi `https://auth.lab.internal/.../certs`). Nếu Job migrate của `hello` đã chạy trước khi `pg-main` sẵn sàng, sync lại app theo [migration-presync.md](migration-presync.md) mục "Sync tay".

## 5. Kiểm cuối: cổng ra khỏi G0

Chạy lại đúng các phép kiểm của cổng ([bản ghi G0 mục 12](../experiments/2026-11-g0.md#12-đóng-g0-cổng-ra-ram-toàn-cụm-rss-của-hello)). Secret của client `smoke-test` chỉ đi qua biến shell:

```bash
kubectl -n argocd get applications                                  # 19 app Synced/Healthy
curl -s -o /dev/null -w '%{http_code}\n' -X POST https://hello.lab.internal/v1/greetings   # 401
SEC=$(kubectl -n keycloak get secret realm-commerce-hub -o jsonpath='{.data.SMOKE_TEST_CLIENT_SECRET}' | base64 -d)
TOK=$(curl -s -u "smoke-test:$SEC" -d grant_type=client_credentials \
  https://auth.lab.internal/realms/commerce-hub/protocol/openid-connect/token | jq -r .access_token); unset SEC
curl -s -X POST https://hello.lab.internal/v1/greetings -H "Authorization: Bearer $TOK" \
  -H 'Content-Type: application/json' -d '{"name":"bootstrap"}'    # 201, có id
```

Rồi trên Grafana (`https://grafana.lab.internal`): Explore Loki `{service_name="hello"} |= "Greeting created"` lấy `trace_id`, mở trace trên Tempo (phải có span `http post /v1/greetings` và `INSERT greeting SELECT`), dashboard "Service overview" với `service=hello` có dữ liệu.

Cuối cùng đo RAM một lần (`kubectl top nodes`, `kubectl top pods -A --containers`) và so với bản ghi G0 mục 12: cụm vừa dựng thường thấp hơn vì page cache chưa đầy, nên chỉ so lệch lớn (hàng trăm MiB trở lên).
