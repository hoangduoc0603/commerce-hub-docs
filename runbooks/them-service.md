# Runbook: thêm một service mới lên lab

Đưa một service Spring Boot mới (ví dụ `order` của G1) từ repo trống tới chạy trên lab qua GitOps, theo mẫu `workspace` (trước G1-06 là `hello`). Ticket: [G0-34](../.scratch/g0-platform/issues/34-g0-close-adr-0004-gate.md). Phần database có runbook riêng: [pg-main-them-service.md](pg-main-them-service.md).

- Phiên bản: chart `app` 0.4.0, reusable workflow của `platform` v0.3.1, Argo CD v3.6.1.
- Viết 2026-11-29 từ cách `hello` lên lab (G0-22 tới G0-30). **Diễn tập lần đầu 2026-12-08** với `workspace` ([G1-06](../.scratch/g1-core-sync/issues/06-gitops-workspace.md)), phần gitops (mục 2–7); mục 1 (CI ghi `gitops`) chưa làm cho `workspace`. Ba commit `gitops`: `26eaca4` (hạ tầng, gỡ app `hello`), `0fd80ba` (values, gỡ namespace `hello`), `a5fc10e` (sửa GC, xem mục 6).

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

Thêm `gitops/infra/namespaces/<svc>.yaml`, chép từ `workspace.yaml`, khai trong `kustomization.yaml` cùng thư mục, và thêm `<svc>` vào `destinations` của project `commerce` (`apps/lab/projects.yaml`) trong cùng commit:

- `pod-security.kubernetes.io/enforce: restricted`, `enforce-version` đúng minor của cụm.
- `trust.lab.internal/inject: "true"`: trust-manager ghi truststore (root lab + CA công khai) vào namespace; chart `app` mount nó khi `trust.enabled`.
- `edge.lab.internal/routes: "true"` **chỉ** khi service ra ngoài qua `edge`. Từ G1 chỉ `seller-web`, Keycloak, simulator ra ngoài ([cluster-entry.md](../standards/cluster-entry.md) mục "Hostname và UI vận hành").
- Giữ annotation `argocd.argoproj.io/sync-options: Prune=false,Delete=false`: xóa nhầm file không xóa namespace cùng dữ liệu của nó.

Commit, đợi app `namespaces` `Synced`, kiểm `kubectl get ns <svc> --show-labels`.

## 3. Database và secret

Theo [pg-main-them-service.md](pg-main-them-service.md): kiểm ngân sách kết nối, sinh mật khẩu cho `<svc>_migrator` và `<svc>_app`, khai `Database` và role trong `infra/pg-main/`, mở `pg_hba`, kiểm sau khi sync. Sinh mỗi mật khẩu một lần và seal luôn hai bản (Secret ở `postgres` và bản sao `<svc>-db-*` cho namespace `<svc>`) bằng `tee` như mục "Đổi mật khẩu" của runbook đó: không phải chờ Secret ở `postgres` có trong cụm rồi mới seal bản sao (G1-06). Lấy `encryptedData` của bản sao để dán vào values ở bước 4.

Service có topic thì thêm `gitops/infra/kafka/topics/<svc>.yaml` (CR `KafkaTopic`, nhãn `strimzi.io/cluster: main`, `min.insync.replicas: "2"` trong `config`, annotation `Prune=false,Delete=false`) và khai trong `infra/kafka/kustomization.yaml`. Topic nằm trong app `kafka` (project `platform`), không nằm trong `envs/`: Topic Operator chỉ theo dõi namespace `kafka`, mà project `commerce` không deploy vào đó (lý do đầy đủ ở đầu `topics/workspace.yaml`, quyết định của G1-06). Kiểm: `kubectl get kafkatopic -n kafka <topic>` `READY True`.

Service có bảng theo Workspace thì thêm RLS và test catalog theo [ADR-0010](../adr/0010-workspace-isolation-shared-schema-with-mandatory-rls.md) (ticket 25, G1).

## 4. Values trên lab

**Commit riêng, sau khi** app `namespaces`, `pg-main` (và `kafka` nếu có topic) đã `Synced/Healthy` với commit của bước 2–3. Gộp chung thì `svc-<svc>` có thể sync trước khi namespace, role hay Secret có, Job migrate lỗi và tốn lượt retry. Tạo `gitops/envs/lab/<svc>/values.yaml`, chép từ `envs/lab/workspace/values.yaml` rồi sửa:

| Khóa | Giá trị | Ghi chú |
|---|---|---|
| `image.repository`, `image.digest`, `image.tag` | Image của lần CI đầu (bước 1.4) | Từ lần sau CI tự ghi đúng hai dòng `digest`, `tag` |
| `replicaCount` | `1` | ADR-0004; thí nghiệm cần 2 thì commit rồi revert |
| `resources.requests` | `cpu: 250m`, `memory: 512Mi` | Chart đặt limit = request |
| `jvm.maxRAMPercentage` | `50` | Chốt ở G0-34. Đo NMT ở bước 6; phần ngoài heap vượt 256 MiB thì nâng limit, không hạ heap |
| `jvm.extraOptions` | `-XX:+UseG1GC` | Bắt buộc khi image có AOT cache: trong 512 Mi JVM tự chọn SerialGC, lệch GC lúc train (G1) thì JDK 25.0.5.1 không khởi động (mục 6) |
| `env` | `SPRING_PROFILES_ACTIVE`, URL datasource qua `pg-main-pooler-rw` (`sslmode=require`), issuer và JWKS của realm `commerce-hub`, endpoint OTLP của Collector, `SPRING_KAFKA_BOOTSTRAPSERVERS: main-kafka-bootstrap.kafka.svc:9092` nếu dùng Kafka | Như `workspace` |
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

- Một request không token trả `401` `application/problem+json`; một request có token tạo được dữ liệu. Service ClusterIP thì gọi từ trong cụm: image service không có `curl`, chạy pod tạm cùng image Strimzi đã có trên node (có `curl`), securityContext `restricted`, token đưa qua stdin để không nằm trong spec pod (lệnh ở mục Kết quả của G1-06). Token `smoke-test` là của service account, không có `email`: endpoint cần danh tính người dùng (`/v1/me` của `workspace`) trả `403` "Token has no email claim", vẫn chứng minh được JWKS, `iss`, `aud`.
- Job migrate `Error` ngay với `AOT cache has aot-linked classes but the archived heap objects cannot be loaded ... unrecoverable error`: GC lúc chạy khác GC lúc train AOT cache. Thêm `jvm.extraOptions: "-XX:+UseG1GC"` (gặp ở G1-06; tái hiện bằng `docker run -m 512m`).
- Trên Grafana: trace của request có span HTTP server và span JDBC; log của request mang `trace_id`; dashboard "Service overview" với `service=<svc>` có dữ liệu.
- Series của service dưới 5 000 (alert `ServiceSeriesBudgetExceeded`, runbook [series-budget.md](series-budget.md)).
- **RSS dưới tải**: đo NMT một lần như [bản ghi G0 mục 12](../experiments/2026-11-g0.md#12-đóng-g0-cổng-ra-ram-toàn-cụm-rss-của-hello) (pod bản sao có `-XX:NativeMemoryTracking=summary`, ephemeral container JDK, k6). Đạt khi RSS đỉnh dưới 90% limit và trần heap cộng phần ngoài heap không vượt limit. Ghi số vào bản ghi thí nghiệm của giai đoạn.
- Cập nhật ma trận truy vết và [arc42 mục 7](../architecture/07-deployment-view.md) (bảng namespace).

## 7. Service G1 đầu tiên: gỡ `hello`

**Đã làm 2026-12-08 (G1-06).** Thứ tự đã chạy:

1. Commit cùng hạ tầng của `workspace` (`26eaca4`): xóa `envs/lab/hello/`, CR database và role của `hello` trong `infra/pg-main/`, dòng `pg_hba`. ApplicationSet chỉ quét Git mỗi 3 phút nên `svc-hello` biến mất sau vài phút; finalizer xóa luôn workload. Role và database `hello` còn trong PostgreSQL (`retain`), không ai đăng nhập được vì mất dòng `pg_hba`; `DROP` sau khi có backup.
2. **Chỉ sau khi `svc-hello` đã bị xóa**, commit thứ hai (`0fd80ba`): xóa `infra/namespaces/hello.yaml` và `hello` khỏi `destinations` của project `commerce`. Bỏ đích trước khi app xóa xong thì Argo CD không còn quyền xóa resource trong namespace đó, finalizer kẹt.
3. `kubectl delete ns hello` (namespace mang `Prune=false,Delete=false`).

Repo `hello` vẫn là template; job `deploy` trong CI của nó sẽ đỏ nếu có push vào `main` vì `envs/lab/hello/values.yaml` không còn.
