# Runbook: thêm một service mới lên lab

Đưa một service Spring Boot mới (ví dụ `order` của G1) từ repo trống tới chạy trên lab qua GitOps, theo mẫu `hello`. Ticket: [G0-34](../.scratch/g0-platform/issues/34-g0-close-adr-0004-gate.md). Phần database có runbook riêng: [pg-main-them-service.md](pg-main-them-service.md).

- Phiên bản: chart `app` 0.4.0, reusable workflow của `platform` v0.3.1, Argo CD v3.6.1.
- **Chưa diễn tập** (viết 2026-11-29): các bước rút từ cách `hello` được đưa lên lab ở G0-22 tới G0-30. Service G1 đầu tiên là lần chạy thật; sửa runbook theo những gì gặp.

## Điều cần nhớ trước

- **Ngân sách RAM.** Mỗi service 1 replica × 512 Mi ([ADR-0004](../adr/0004-single-instance-by-default-on-homelab.md)). Bản đo G0 cho thấy cụm thiếu RAM cho đủ G1 ([bản ghi G0 mục 12](../experiments/2026-11-g0.md#12-đóng-g0-cổng-ra-ram-toàn-cụm-rss-của-hello)): trước service G1 đầu tiên phải có quyết định giữ hay sửa ADR-0004, và service G1 đầu tiên thì gỡ `hello` (bước 7).
- **Thứ tự quan trọng:** namespace và database có trước, rồi mới tới `envs/lab/<svc>/values.yaml`. Thư mục đó vừa xuất hiện là ApplicationSet `services-lab` sinh app `svc-<svc>` và sync ngay. Job migrate `PreSync` lỗi nếu DB hoặc secret chưa có.
- **CI không tạo service.** Workflow `update-gitops` báo lỗi "chưa có trong gitops; tạo service bằng commit tay trước" khi chưa có `values.yaml`. Lần deploy đầu là commit tay.
- Tên service là tên repo không có tiền tố (`commerce-hub-order` → `order`), cũng là tên namespace, tên database, tên thư mục trong `gitops/envs/lab/`, và giá trị `service_name` trên Loki, Tempo.

## 1. Repo service

1. Tạo repo `commerce-hub-<svc>` public ([ADR-0006](../adr/0006-public-repos-on-personal-account.md)), project từ Spring Initializr, giữ mặc định ([spring-service.md](../standards/spring-service.md), [ADR-0018](../adr/0018-self-contained-services-no-shared-library-yet.md)). Chép từ `hello` những gì không phải nghiệp vụ: `Dockerfile` (AOT cache, user 10001), `.dockerignore`, `.github/workflows/ci.yml`, `.github/dependabot.yml`, cấu hình `management.*`, `logging.*` và tracing trong `application.yaml`, `SecurityFilterChain`, `ApiExceptionHandler` (Problem Details), test HTTP mẫu.
2. Trong `ci.yml`: đổi `service: hello` của job `deploy` thành tên service. Giữ nguyên SHA của reusable workflow (`java-service.yml`, `update-gitops.yml`).
3. Cấp quyền ghi `gitops` cho CI: cài GitHub App `commerce-hub-gitops-writer` vào repo mới (Settings của App, mục "Repository access"), thêm variable `GITOPS_APP_CLIENT_ID` và secret `GITOPS_APP_PRIVATE_KEY` cho repo ([G0-24](../.scratch/g0-platform/issues/24-hello-gitops-deploy.md) bước 1). Bật ruleset, secret scanning, CodeQL như [ci-cd.md](../standards/ci-cd.md) mục "Repo public".
4. Merge lần đầu vào `main`: job `image / publish` đẩy image lên `ghcr.io/<user>/commerce-hub-<svc>` (package tự public, [ADR-0017](../adr/0017-images-and-charts-on-ghcr.md)). Job `update-gitops` sẽ đỏ vì chưa có `values.yaml`: bình thường ở lần đầu. Ghi lại digest và SHA của image này cho bước 4.

## 2. Namespace

Thêm `gitops/infra/namespaces/<svc>.yaml`, chép từ `hello.yaml`, và khai trong `kustomization.yaml` cùng thư mục:

- `pod-security.kubernetes.io/enforce: restricted`, `enforce-version` đúng minor của cụm.
- `trust.lab.internal/inject: "true"`: trust-manager ghi truststore (root lab + CA công khai) vào namespace; chart `app` mount nó khi `trust.enabled`.
- `edge.lab.internal/routes: "true"` **chỉ** khi service ra ngoài qua `edge`. Từ G1 chỉ `seller-web`, Keycloak, simulator ra ngoài ([cluster-entry.md](../standards/cluster-entry.md) mục "Hostname và UI vận hành").
- Giữ annotation `argocd.argoproj.io/sync-options: Prune=false,Delete=false`: xóa nhầm file không xóa namespace cùng dữ liệu của nó.

Commit, đợi app `namespaces` `Synced`, kiểm `kubectl get ns <svc> --show-labels`.

## 3. Database và secret

Theo [pg-main-them-service.md](pg-main-them-service.md): kiểm ngân sách kết nối, sinh mật khẩu cho `<svc>_migrator` và `<svc>_app`, khai `Database` và role trong `infra/pg-main/`, mở `pg_hba`, kiểm sau khi sync. Rồi mục "Đưa mật khẩu sang namespace của service": seal lại hai Secret cho namespace `<svc>`, lấy `encryptedData` để dán vào values ở bước 4.

Service có bảng theo Workspace thì thêm RLS và test catalog theo [ADR-0010](../adr/0010-workspace-isolation-shared-schema-with-mandatory-rls.md) (ticket 25, G1).

## 4. Values trên lab

Tạo `gitops/envs/lab/<svc>/values.yaml`, chép từ `envs/lab/hello/values.yaml` rồi sửa:

| Khóa | Giá trị | Ghi chú |
|---|---|---|
| `image.repository`, `image.digest`, `image.tag` | Image của lần CI đầu (bước 1.4) | Từ lần sau CI tự ghi đúng hai dòng `digest`, `tag` |
| `replicaCount` | `1` | ADR-0004; thí nghiệm cần 2 thì commit rồi revert |
| `resources.requests` | `cpu: 250m`, `memory: 512Mi` | Chart đặt limit = request |
| `jvm.maxRAMPercentage` | `50` | Chốt ở G0-34. Đo NMT ở bước 6; phần ngoài heap vượt 256 MiB thì nâng limit, không hạ heap |
| `env` | `SPRING_PROFILES_ACTIVE`, URL datasource qua `pg-main-pooler-rw` (`sslmode=require`), issuer và JWKS của realm `commerce-hub`, endpoint OTLP của Collector | Như `hello` |
| `httpRoute` | Chỉ bật cho service ra ngoài | Hostname thuộc danh sách của cluster-entry.md |
| `serviceMonitor.enabled` | `true` | Prometheus scrape cổng management; dashboard "Service overview" tự có service trong biến `service` |
| `sealedSecrets`, `secretEnv`, `migration.*` | Hai secret của bước 3; Flyway nối thẳng `pg-main-rw` bằng `<svc>_migrator` | Job migrate chạy `PreSync` ([ADR-0020](../adr/0020-migrations-run-as-argocd-presync-job.md), [migration-presync.md](migration-presync.md)) |

Chạy `scripts/check-no-plain-secrets.sh` của `gitops`, rồi commit một lần. ApplicationSet sinh `svc-<svc>` trong khoảng một chu kỳ poll (dưới 3 phút); muốn nhanh thì `argocd app get svc-<svc> --hard-refresh` sau khi app xuất hiện.

## 5. Keycloak (nếu cần)

- Service chỉ nhận JWT: không phải sửa realm. `aud` của token là `commerce-hub-api` cho mọi service ([keycloak.md](../standards/keycloak.md) mục "Resource server").
- Service gọi service khác bằng client credentials: thêm client vào realm dạng code trong `gitops/infra/keycloak/`, secret là SealedSecret ([keycloak-admin.md](keycloak-admin.md) mục "Realm dạng code").

## 6. Kiểm sau khi lên lab

```bash
kubectl -n argocd get application svc-<svc>       # Synced/Healthy
kubectl -n <svc> get pods,jobs                     # pod Running 1/1, Job <svc>-migrate Completed
kubectl -n <svc> logs deploy/<svc> | head -3       # "Picked up JAVA_TOOL_OPTIONS: -XX:MaxRAMPercentage=50 ..."
```

- Một request không token trả `401` `application/problem+json`; một request có token tạo được dữ liệu.
- Trên Grafana: trace của request có span HTTP server và span JDBC; log của request mang `trace_id`; dashboard "Service overview" với `service=<svc>` có dữ liệu.
- Series của service dưới 5 000 (alert `ServiceSeriesBudgetExceeded`, runbook [series-budget.md](series-budget.md)).
- **RSS dưới tải**: đo NMT một lần như [bản ghi G0 mục 12](../experiments/2026-11-g0.md#12-đóng-g0-cổng-ra-ram-toàn-cụm-rss-của-hello) (pod bản sao có `-XX:NativeMemoryTracking=summary`, ephemeral container JDK, k6). Đạt khi RSS đỉnh dưới 90% limit và trần heap cộng phần ngoài heap không vượt limit. Ghi số vào bản ghi thí nghiệm của giai đoạn.
- Cập nhật ma trận truy vết và [arc42 mục 7](../architecture/07-deployment-view.md) (bảng namespace).

## 7. Service G1 đầu tiên: gỡ `hello`

Khi service G1 đầu tiên đã `Healthy` trên lab, xóa thư mục `envs/lab/hello/` khỏi `gitops` trong một commit riêng. App `svc-hello` có finalizer nên Argo CD xóa luôn workload; namespace `hello` còn lại (Prune=false), xóa file `infra/namespaces/hello.yaml` và xóa namespace bằng tay nếu không cần. Database `hello` gỡ theo [pg-main-them-service.md](pg-main-them-service.md) mục "Gỡ service". Bỏ `hello.` khỏi danh sách hostname của cluster-entry.md. Repo `hello` vẫn là template.
