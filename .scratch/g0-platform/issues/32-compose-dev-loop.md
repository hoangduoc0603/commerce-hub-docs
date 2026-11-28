# 32: Vòng dev trên Mac với `platform/compose`

Status: resolved
Blocked by: 11, 26
Repos: platform, services/hello, docs
Spec: [G0](../spec.md)

## Mô tả

`platform/compose` dựng trên Mac: Kafka KRaft 1 broker, ~~Apicurio 3~~ (bỏ 2026-11-24, [ADR-0019](../../../adr/0019-no-contracts-repo.md)), PostgreSQL 18 (database và bốn role cho `hello`), PgBouncer `transaction`, Keycloak. Hai init đọc bản checkout `../gitops`: keycloak-config-cli áp realm, `yq` đọc CR `KafkaTopic` (G0 chưa có topic). Có `.env.example` và profile `obs` chạy `grafana/otel-lgtm`. `hello` chạy trên host với profile `local`. README ghi lệch ADR-0001 chỉ ở dev. Thêm một job theo lịch trong `platform` so major.minor của PostgreSQL, Kafka, Keycloak, ~~Apicurio~~ giữa `gitops`, compose ~~và bảng tag của `service-kit`~~ (sửa 2026-11-15: không còn bảng tag dùng chung, [ADR-0018](../../../adr/0018-self-contained-services-no-shared-library-yet.md); tag Testcontainers ghim trong test của từng service, quét chúng xét lại ở G1). Theo ticket 13 của map.

## Mục tiêu học

- Giữ dev giống production mà không chạy chung hạ tầng: nguồn cấu hình duy nhất là `gitops`.

## Tiêu chí nghiệm thu

- [x] `docker compose up` rồi `./gradlew bootRun --args='--spring.profiles.active=local'`: tạo và đọc lời chào bằng token lấy từ Keycloak local. Thêm bước `local,migrate` trước runtime theo ADR-0020 (Ghi chú thực hiện).
- [x] Bật profile `obs`: trace của `hello` hiện trên Grafana local; tắt thì `hello` vẫn chạy (exporter `none`).
- [x] Realm local giống realm lab vì đọc cùng YAML.
- [x] Job so tag đỏ khi cố ý đổi minor của PostgreSQL trong compose. Đỏ đã thử bằng script trên máy; job trên GitHub Actions chạy xanh với bản thật ([run 46174316959](https://github.com/hoangduoc0603/commerce-hub-platform/actions/runs/46174316959)).
- [x] Đo RAM của compose (và compose cộng `hello`) trên Mac, ghi vào bản ghi thí nghiệm.
- [x] `docker compose down -v` reset sạch (lệnh đầy đủ có `--profile obs`).

Bằng chứng: [bản ghi G0-32](../../../experiments/2026-11-g0-32-compose-dev-loop.md).

## Chuyển từ G0-11

- Realm: `gitops/infra/keycloak/realm/commerce-hub.yaml`. Init keycloak-config-cli trong compose dùng cùng image `adorsys/keycloak-config-cli:6.6.0-26.8.1` (ghim digest như `gitops/infra/keycloak/keycloak-config-cli.yaml`) và các biến của Job lab: `IMPORT_CACHE_ENABLED=false`, `IMPORT_VARSUBSTITUTION_ENABLED=true`, `SMOKE_TEST_CLIENT_SECRET` (giá trị dev trong `.env.example`). Thiếu biến này thì công cụ dừng (`undefined-is-error`).
- Ở compose, đăng nhập công cụ bằng admin bootstrap qua password grant của `admin-cli` là đủ: `admin-cli` có sẵn scope `kc-admin-api` mà Keycloak 26.8.2 bắt buộc cho admin API, và có `manage-realm` trên `master` nên không cần `KEYCLOAK_SKIPSERVERINFO`. Lab dùng client service account riêng (runbook `keycloak-admin.md`), vì ở lab không để mật khẩu admin trong cụm.
- SMTP trong file trỏ `10.20.0.5:1025` (Mailpit trên `gw`). Ở compose, nếu muốn kiểm email thì thêm một service Mailpit và ghi đè `smtpServer.host` bằng biến; nếu không thì chỉ là cấu hình không dùng tới.

## Ghi chú thực hiện (2026-11-29)

Làm bằng `/implement`. Mức chuẩn: tối thiểu (compose, CI) cho `platform`; `application-local.yaml` của `hello` là cấu hình service nhưng chỉ chạy trên Mac.

- `platform/compose/`: `compose.yaml`, `.env.example`, `README.md` (gồm mục lệch ADR-0001 chỉ ở dev), `postgres/initdb/` (role và database của Keycloak, `hello`, chép theo CR trong `gitops/infra/pg-main/`), `postgres/pg_hba.conf` (reject như pg-main), `pgbouncer/` (giống `pgbouncer.ini` của Testcontainers), `kafka/plan-topics.sh` + `kafka/create-topics.sh` (init 2 bước: `yq` đọc CR `KafkaTopic`, `kafka-topics.sh --if-not-exists`).
- PgBouncer, Keycloak, keycloak-config-cli ghim đúng tag và digest của lab; Postgres cùng bản 18.7 nhưng dùng image chính thức `postgres` (lab: image CNPG, không có entrypoint initdb); Kafka 4.3.2 theo kafka.md (lab chưa có Kafka, ticket 15 hoãn tới G1); `grafana/otel-lgtm:0.41.2`. Digest tra ngày 2026-11-29, đều có arm64.
- `platform/scripts/compose-image-drift.sh` + `.github/workflows/compose-image-drift.yml` (hằng ngày 01:23 UTC, PR đổi compose, chạy tay): so major.minor PostgreSQL, PgBouncer, Keycloak, keycloak-config-cli, Kafka; Kafka bỏ qua khi gitops chưa có CR `Kafka`. File gitops cố định bị dời thì đỏ.
- `hello`: `application-local.yaml`. Runtime qua PgBouncer bằng `hello_app`; kết nối Flyway chỉ dùng với `local,migrate`; issuer `http://localhost:18080/realms/commerce-hub`; exporter OTLP tắt, document `on-profile: obs` bật lại (`local,obs`); `deployment.environment.name=local`.

Quyết định trong lúc làm:

- **Cổng host dải 1xxxx** (15432, 16432, 18080, 19092) thay cho cổng chuẩn. Lần `up` đầu đụng `kubectl port-forward` tới `pg-main` ở 5432; lab còn dùng `localhost:8180` cho Keycloak admin. Trùng cổng thì service trên Mac có thể nối nhầm vào lab.
- **Migrate bằng profile `migrate` riêng, không lúc runtime khởi động.** Bản đầu bật Flyway trong `local` cho gọn một lệnh. Đổi vì [ADR-0020](../../../adr/0020-migrations-run-as-argocd-presync-job.md) (phần Hệ quả) và chuyển giao của G0-27 yêu cầu compose tự chạy `migrate` trước runtime, và vì chạy profile đó ở mỗi vòng dev thì lỗi chỉ có ở nó lộ ra sớm. Tiêu chí 1 vì thế có thêm một lệnh.
- **Keycloak `start` với DB PostgreSQL**, không `start-dev` (H2): giống lab ở chỗ Keycloak lưu realm. Hostname động, nên issuer là địa chỉ client gọi.
- **Không thêm Mailpit**: G0 không gửi email; `smtpServer` của realm chỉ là cấu hình không dùng tới trên Mac.
- **Role và database trong `postgres/initdb/` viết tay** (chép theo CR, như `hello-roles.sql` của test), không sinh từ CR bằng `yq`: ticket chỉ giao hai init đọc gitops (realm, topic). Ba bản (CR, test, compose) đồng bộ bằng comment trỏ nhau.
- **Job so tag kiểm thêm PgBouncer và keycloak-config-cli** ngoài ba thành phần của ticket: compose ghim cả hai theo lab, kiểm thêm không tốn gì.

## Kết quả review (2026-11-29)

Hai trục chạy song song bằng sub-agent (`/code-review`), trên working tree của `platform`, `services/hello`, `docs`.

- **Standards**: không vi phạm chuẩn đã viết (`ci-cd.md`, `observability.md`, ADR-0020, mức tối thiểu của CLAUDE.md).
- **Spec**: tiêu chí 1, 3, 5, 6 có bằng chứng cụ thể; tiêu chí 4 mới chạy trên máy; tiêu chí 6 cần `--profile obs`.

Đã sửa:

- `compose-image-drift.sh`: `gitops_find` có `|| true` nuốt lỗi parse của yq, nên một file YAML hỏng làm dòng Kafka hiện "bỏ qua" thay vì đỏ (hai trục cùng chỉ ra). Giờ lỗi yq dừng script với exit 1 (đã thử với file hỏng). Đổi tên biến `c`/`g` thành `compose_ver`/`gitops_ver`.
- Header `compose.yaml` và ghi chú thực hiện nói Postgres "ghim đúng tag và digest của lab": sai, lab dùng image CNPG. Đã sửa câu chữ.
- `pgbouncer.ini`: `ignore_startup_parameters` không có trong `pooler.yaml`, mà là mặc định của operator. Đã sửa comment.
- Workflow: ghi chú GitHub tắt workflow theo lịch của repo public sau 60 ngày không có hoạt động.
- README: lệnh `curl` ghi cứng secret, thêm câu trỏ về `SMOKE_TEST_CLIENT_SECRET` trong `.env`. Bỏ `restart: "no"` (đã là mặc định của Compose).
- Bản ghi: ghi rõ hai lượt không `obs` chạy lúc container `lgtm` tắt.

Giữ nguyên, có lý do:

- Spring profile `obs` (`local,obs`) thay cho đổi biến môi trường. Spec chỉ nói "exporter `none` khi không"; một profile cùng tên với profile compose là cách bật dễ nhớ nhất, và mặc định vẫn tắt.
- Role `hello` có ba bản (CR, `hello-roles.sql` của test, `20-hello.sql` của compose), mật khẩu dev ở ba file. Ticket chỉ giao hai init đọc gitops; các bản trỏ nhau bằng comment. Xét sinh từ CR khi G1 có service thứ hai.
- `application-local.yaml` nằm trong `src/main/resources` nên vào jar: chỉ chứa mật khẩu dev của compose, không phải secret thật; profile không bật trên lab.
- Cổng 1xxxx, dòng `host all postgres` trong `pg_hba`, kiểm thêm PgBouncer và keycloak-config-cli: lý do ghi tại chỗ.

Lần chạy đầu của `compose-image-drift` trên GitHub Actions (chạy tay sau khi push `platform` `5bd7895`): [run 46174316959](https://github.com/hoangduoc0603/commerce-hub-platform/actions/runs/46174316959), xanh, yq 4.54.3 của runner, bốn dòng `ok`, Kafka bỏ qua.

## Bài học

- Compose ở Mac dễ đụng port-forward tới lab ở cổng chuẩn. Cổng riêng cho compose vừa tránh lỗi bind vừa chặn nối nhầm vào lab.
- `docker compose up --wait` coi container init thoát mã 0 là lỗi; `down` chỉ gỡ service của profile đang bật. Có init hoặc profile thì dùng `up -d` + `wait <init>` và `--profile <p> down -v`.
- `yq eval-all` chạy biểu thức trên cả luồng document, nên `[...]` gom mọi document. Xử lý từng CR thì dùng `yq eval --no-doc`.
- Đọc ADR liên quan trước khi chọn cách tiện: bản đầu migrate lúc runtime khởi động, trái ADR-0020.
