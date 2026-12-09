# 06: `gitops` của `workspace`, gỡ `hello` khỏi lab

Status: resolved
Blocked by: 01, 03
Repos: gitops, docs
Spec: [G1](../spec.md), mục "`gitops` và lab", "Triển khai"

## Mô tả

Đưa `workspace` lên lab qua GitOps. Database `workspace` và bốn role (`_owner`, `_migrator`, `_app`, `_lookup`) khai trong app `platform`, `Pooler` PgBouncer `transaction`. Secret qua Sealed Secret. Values trong `envs/lab` cho chart `app` 0.4.x: `jvm.enabled`, `jvm.maxRAMPercentage: 50`, request = limit 512 Mi, `replicaCount: 1`, ClusterIP, Job Flyway `PreSync`. Cấu hình bootstrap Kafka sẵn, và `KafkaTopic` `workspace.members` (compact, 6 partition, RF 3, `min.insync.replicas: "2"`) đặt cùng chỗ với service, để ticket 07 chỉ cần push image.

Gỡ Deployment `hello` khỏi lab, trả 512 Mi cho ngân sách. Repo `hello` giữ làm template.

## Tiêu chí nghiệm thu

- [x] Argo CD `Synced/Healthy`; Job migrate chạy xong trước Deployment. (Job 16:52:43 → 16:52:48 UTC, pod runtime tạo 16:52:56.)
- [x] Từ trong cụm, `GET /v1/me` với token thật của realm trả 200. **Đạt 2026-12-09 (G1-08):** token người dùng của client `seller-web` (đăng ký trên `https://auth.lab.internal`) qua `port-forward` Service `workspace` → 200 `{id, email}`, gọi lần hai cùng `id` ([bản ghi G1 mục 3](../../../experiments/2026-11-g1.md#3-realm-g1-trên-keycloak-g1-08-2026-12-09)). Trước đó mới đạt một nửa: token `smoke-test` (client credentials) được nhận (chữ ký qua JWKS HTTPS, `iss`, `aud`) và trả 403 "Token has no email claim" đúng thiết kế của G1-02 (service account không có email); không token trả 401. Realm chưa có client nào cho người dùng đăng nhập (ticket 08), nên chưa lấy được token có `email`.
- [x] Pod chạy với `workspace_app`; bảng thuộc `workspace_owner`. (`pg_stat_activity` chỉ có `workspace_app` từ IP Pooler; 6 bảng thuộc `workspace_owner`, 3 bảng theo Workspace bật `ENABLE` và `FORCE` RLS; 2 hàm tra cứu thuộc `workspace_lookup`, `SECURITY DEFINER`.)
- [x] `KafkaTopic` `workspace.members` `Ready`. (6 partition, RF 3, ISR đủ, `min.insync.replicas=2`, `cleanup.policy=compact`.)
- [x] `hello` không còn trên lab; Argo CD không còn app của nó. (21 app, không có `svc-hello`; namespace `hello` đã xóa; CR database, role của `hello` gỡ khỏi `pg-main`.)
- [x] Dashboard "Service overview" hiện `workspace`. (Biến `service` lấy từ `up{container="app",endpoint="management"}`, nay chỉ có `workspace`; 457 series.)

## Quyết định (2026-12-08)

**Q1. `KafkaTopic` của service đặt ở đâu?** (để lại từ [G1-01](01-kafka-lab.md))
Bối cảnh: Topic Operator chỉ theo dõi namespace `kafka`; app `svc-*` thuộc project `commerce`, chỉ deploy vào namespace của service.
Phương án: (A) file `gitops/infra/kafka/topics/<svc>.yaml` trong app `kafka` (project `platform`); (B) mở đích `kafka` cho project `commerce`, `KafkaTopic` nằm trong `envs/lab/<svc>/`.
Chọn A. B làm mọi app service tạo được mọi Kind trong namespace `kafka` (`KafkaNodePool`, `KafkaUser`…), vì allow-list Kind của AppProject áp cho cả project chứ không theo đích; và `envs/` là nơi CI của service ghi. A giống cách database, role nằm ở `infra/pg-main/<svc>.yaml`. "Cùng chỗ với service" của spec hiểu là cùng ticket, cùng tên service. Đổi lại rẻ (chuyển một file). Ghi ở `kafka.md` mục "Quản lý topic và user bằng GitOps".

**Q2. Job migrate lỗi AOT cache: sửa ở đâu?**
JVM tự chọn SerialGC trong 512 Mi, AOT cache train bằng G1, Temurin 25.0.5.1 dừng hẳn. Chọn: `jvm.extraOptions: "-XX:+UseG1GC"` trong values (trong phạm vi ticket, không build lại image). Sửa gốc ở Dockerfile (việc của chủ repo, xem "Việc còn lại").

## Kết quả

Commit `gitops`: `26eaca4` (DB `workspace`, bốn role, hai SealedSecret, `pg_hba`, `KafkaTopic`, namespace, đích project; gỡ app và DB `hello`), `0fd80ba` (values chart `app` 0.4.0; gỡ namespace `hello` khỏi gitops và project), `a5fc10e` (G1 tường minh), và `94dc562` (sửa theo review). Số đo ở [bản ghi G1 mục 2](../../../experiments/2026-11-g1.md#2-workspace-lên-lab-gỡ-hello-g1-06-2026-12-08).

- Mật khẩu hai role sinh một lần, seal hai bản qua `tee` (bản `postgres` cho CNPG, bản sao `workspace-db-*` trong values); pod và Job đăng nhập được, tức hai bản cùng mật khẩu.
- Thứ tự an toàn khi thêm service và gỡ `hello`: hạ tầng trước, values sau khi hạ tầng `Healthy`; bỏ đích `hello` khỏi project chỉ sau khi `svc-hello` đã bị xóa (runbook [them-service.md](../../../runbooks/them-service.md) mục 4, 7).
- RAM lúc rảnh: RSS 361 MiB (anon 310), heap commit 91 MiB, phần ngoài heap khoảng 220 MiB: heap đầy sẽ sát limit 512 Mi. **Chưa đo NMT dưới tải.**
- Kiểm trong cụm: image service không có `curl`, dùng pod tạm cùng image Strimzi (có sẵn trên node), token qua stdin:

```bash
OV='{"spec":{"securityContext":{"runAsNonRoot":true,"runAsUser":1001,"seccompProfile":{"type":"RuntimeDefault"}},"containers":[{"name":"c","image":"quay.io/strimzi/kafka:1.3.1-kafka-4.3.2@sha256:bc23e15a057a5e26e19b10eaa5be4d727b2483a1fe63f9645dcbeca4116d1013","stdin":true,"stdinOnce":true,"command":["sh","-c","read -r T; curl -s -w \"\\nHTTP %{http_code}\\n\" -H \"Authorization: Bearer $T\" http://workspace.workspace.svc:8080/v1/me"],"securityContext":{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]}},"resources":{"requests":{"cpu":"50m","memory":"64Mi"},"limits":{"memory":"64Mi"}}}]}}'
echo "$TOK" | kubectl run g1-06-curl -n workspace -i --rm --restart=Never --image=quay.io/strimzi/kafka:1.3.1-kafka-4.3.2@sha256:bc23e15a057a5e26e19b10eaa5be4d727b2483a1fe63f9645dcbeca4116d1013 --overrides="$OV"
```

Review (mức high, 7 điểm):

| Điểm | Xử lý |
|---|---|
| Heap 256 MiB + phần ngoài heap đo được sát limit 512 Mi | Bỏ qua lúc này: cần NMT dưới tải, chưa tạo được tải thật vì thiếu token người dùng. Ghi rủi ro ở bản ghi G1 mục 2; đo khi có token (ticket 08) hoặc ở kiểm toán RAM đóng G1 |
| Runbook còn trỏ `hello` | Sửa: `them-service.md` (diễn tập lần đầu, topic, GC, gỡ `hello`), `pg-main-them-service.md`, `bootstrap-cum.md`, `cluster-entry.md`, arc42 mục 7 |
| Sửa AOT/GC ở values, gốc vẫn ở image | Bỏ qua ở ticket này: Dockerfile là việc của chủ repo; ghi ở `container-image.md` |
| Chưa có job `deploy` (update-gitops) trong CI của `workspace`; CI `hello` sẽ đỏ nếu push | Bỏ qua ở ticket này: CI service là việc của chủ repo; ghi ở "Việc còn lại" |
| Mẫu `workspace.yaml` mất ghi chú bắt buộc `connectionLimit` và lý do `BYPASSRLS` không di truyền | Sửa |
| Comment edge còn `hello.` | Sửa |
| Commit `a5fc10e` thiếu mã yêu cầu (CLAUDE.md) | Đã push, không sửa message; commit sau ghi mã |

## Việc còn lại

- ~~Tiêu chí 2 (200 với token người dùng)~~ đạt 2026-12-09 ([ticket 08](08-realm-g1.md)); ~~smoke của [ticket 07](07-member-changed-event.md) bước 7~~ đạt 2026-12-09. Còn đo NMT dưới tải: chuyển sang kiểm toán RAM đóng G1 ([ticket 40](40-g1-smoke-close.md)), lúc có đủ service để tạo tải thật.
- **Chủ repo** (`services/workspace`): thêm job `deploy` (`update-gitops.yml`, `needs: [ci, migration-guard]`, `service: workspace`) vào `ci.yml`, cài GitHub App ghi `gitops` cho repo ([them-service.md](../../../runbooks/them-service.md) mục 1); ghim `-XX:+UseG1GC` cho training run và `ENTRYPOINT` trong Dockerfile, rồi Claude bỏ `jvm.extraOptions` ở values. Repo `hello`: tắt job `deploy`.
- `DROP` role và database `hello` trên `pg-main` sau khi có backup (G7).

## Bài học

- Lỗi đầu tiên khi lên lab không nằm ở gitops mà ở image: AOT cache gắn với GC lúc train, còn GC lúc chạy do JVM tự chọn theo RAM của container. Test và chạy thử trên Mac đều có nhiều RAM nên không lộ; chạy `docker run -m 512m` là thấy ngay. Câu chuyện kể được: "Job migrate chết trước cả Flyway; tái hiện bằng giới hạn RAM, ra lệch SerialGC/G1, sửa bằng một cờ, đẩy sửa gốc về Dockerfile".
- GitOps có thứ tự ngầm: ApplicationSet sinh app ngay khi thấy file values, và bỏ quyền đích trước khi app xóa xong thì finalizer kẹt. Tách commit theo phụ thuộc rẻ hơn dựa vào retry.
- Chỗ đặt một CR (topic) là quyết định về quyền: allow-list Kind của AppProject áp cho cả project, nên mở một namespace hạ tầng cho project service là mở mọi Kind trong đó.
