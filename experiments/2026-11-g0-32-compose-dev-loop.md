# Vòng dev trên Mac với `platform/compose` (G0-32)

- Ngày đo: 2026-11-29. Ticket: [G0-32](../.scratch/g0-platform/issues/32-compose-dev-loop.md). Thiết kế: [ticket 13 của map](../.scratch/architecture-g0-g1/issues/13-dev-loop.md).
- Máy: MacBook M1 Pro 16 GB, Docker Desktop 29.8.0 (Compose v5.5.1), VM 8 GB (7,75 GiB khả dụng), 6 CPU. Image đã có sẵn trong máy.
- Phiên bản: `postgres:18.7-trixie`, `cloudnative-pg/pgbouncer:1.25.2`, `keycloak:26.8.2`, `keycloak-config-cli:6.6.0-26.8.1`, `apache/kafka:4.3.2`, `grafana/otel-lgtm:0.41.2`; `hello` commit `135bd0b` cộng `application-local.yaml`, chạy bằng `./gradlew bootRun` trên JDK 25.0.3.

## Tiêu chí nghiệm thu

| Tiêu chí | Kết quả |
|---|---|
| `docker compose up` rồi `bootRun` profile `local`: tạo và đọc lời chào bằng token Keycloak local | Đạt, thêm một bước migrate trước runtime theo ADR-0020 (xem Phát hiện). `bootRun` profile `local,migrate`: Flyway bằng `hello_migrator` nối thẳng 15432, áp 2 migration, JVM thoát mã 0 sau 2,8 s, không mở cổng nào; bảng `greeting` thuộc `hello_owner`. `bootRun` profile `local`: không có dòng log Flyway nào, runtime bằng `hello_app` qua PgBouncer 16432. Token client credentials của `smoke-test` có `iss http://localhost:18080/realms/commerce-hub`, `aud commerce-hub-api`. `POST /v1/greetings` → 201 + `Location`, `GET` theo `Location` → 200, không token → 401 Problem Details có `traceId` |
| Profile `obs`: trace hiện trên Grafana local; tắt thì `hello` vẫn chạy (exporter `none`) | Đạt. Trace `b2cf2db6ad308b239b4a2258f3e1e91b` (traceparent tự sinh) trên Tempo có span `http post /v1/greetings` (SERVER), `connection` và `INSERT greeting SELECT` (CLIENT), resource `service.name=hello`, `service.namespace=commerce-hub`, `deployment.environment.name=local`. Không bật Spring profile `obs` (hai lượt, cả hai lúc container `lgtm` không chạy, nên không có gì nghe 4318): app lên, tạo và đọc lời chào được, log không có dòng nào chứa `ConnectException`, `4318` hay `Failed to export` sau nhiều lô span (lịch 5 s) |
| Realm local giống realm lab vì đọc cùng YAML | Đạt. Container `keycloak-config` mount thẳng `gitops/infra/keycloak/realm/` (cùng file mà Job lab đọc qua ConfigMap), cùng image và cùng biến `IMPORT_*`. Đối chiếu qua admin API local: `accessTokenLifespan 300`, `failureFactor 5`, `waitIncrementSeconds 900`, `revokeRefreshToken true`, `sslRequired external`, client `smoke-test` chỉ bật service account, scope `basic` + `service_account`, mapper `audience-commerce-hub-api`, group `ops-admin`: khớp file |
| Job so tag đỏ khi đổi minor PostgreSQL trong compose | Đạt (chạy script của job trên máy). Sau review thêm ca thứ tư: một file YAML hỏng trong gitops → `LỖI: yq không đọc được YAML`, exit 1 (trước đó Kafka bị báo nhầm là "bỏ qua"). Bản compose đổi `postgres:18.7` thành `18.6`: dòng `PostgreSQL 18.6 18.7 LỆCH major.minor`, exit 1. Thêm hai ca: gitops có CR `Kafka` version 4.2.0 → `LỆCH`, exit 1; xóa `pooler.yaml` khỏi bản sao gitops → `LỖI: gitops không có version`, exit 1. Bản thật: mọi dòng `ok`, Kafka `bỏ qua: gitops chưa có`, exit 0. Workflow trên GitHub: [run 46174316959](https://github.com/hoangduoc0603/commerce-hub-platform/actions/runs/46174316959) xanh |
| Đo RAM compose (và compose cộng `hello`) | Bảng dưới |
| `docker compose down -v` reset sạch | Đạt, với `--profile obs` (xem Phát hiện). Sau reset: 0 container, 0 volume, 0 network của project `commerce-hub`; `up` lại thì bảng `greeting` chưa có (`to_regclass` null), role tạo lại đúng (`hello_app` LOGIN limit 10, `hello_migrator` LOGIN limit 2, `hello_lookup` BYPASSRLS, `hello_owner` NOLOGIN), realm áp lại |

Thêm: nhánh init topic thử trên một bản sao gitops có hai CR `KafkaTopic` (một có `topicName`, `cleanup.policy: compact`, `retention.ms`, `min.insync.replicas: 2`; một chỉ có `partitions: 6`). Kết quả: `workspace.members` 3 partition, RF 1, `cleanup.policy=compact`, `retention.ms=604800000`, `min.insync.replicas=1` (bỏ giá trị của lab); `orders.events` 6 partition. Chạy lại `kafka-topics` lần hai: exit 0 nhờ `--if-not-exists`. `hello ./gradlew check`: 66 test, 0 lỗi.

## RAM

`docker stats` (memory của cgroup trừ page cache), hai mẫu: mẫu 1 khi vừa lên và `hello` đã nhận vài request; mẫu 2 sau 50 request tạo lời chào rồi chờ 60 s.

| Container | Mẫu 1 (MiB) | Mẫu 2 (MiB) |
|---|---|---|
| keycloak | 667 | 663 |
| kafka | 309–338 | 311 |
| postgres | 74 | 106 |
| pgbouncer | 17 | 4 |
| **Compose không `obs`** | **≈ 1 070** | **≈ 1 085** |
| lgtm (profile `obs`) | 459 lúc vừa lên, 583 sau khi nhận trace | 608 |
| **Compose có `obs`** | **≈ 1 680** | **≈ 1 690** |

`hello` trên host (macOS `footprint`, `top` cột MEM): 204–212 MB, heap G1 commit 88 MiB, dùng 39 MiB. Gradle daemon giữ `bootRun` thêm khoảng 560 MB (chạy từ IDE thì không có daemon này).

Tổng vòng dev một service: khoảng 1,1 GiB (không `obs`) hoặc 1,7 GiB (có `obs`) trong VM, cộng khoảng 0,2 GiB cho JVM của service trên host. Ước lượng ở ticket 13 là "khoảng 3 GB [SL, chưa đo]" (còn có Apicurio, đã bỏ ở ADR-0019): số đo thấp hơn gần một nửa. Keycloak chiếm hơn 60% phần không `obs`.

## Thời gian

Từ trắng (`down -v`) tới khi hai init xong (`docker compose up -d && docker compose wait keycloak-config kafka-topics`): 30–35 s khi đã có image. Keycloak healthy sau khoảng 11 s; `keycloak-config-cli` áp realm trong 11 s. `bootRun` (đã build) tới `Started HelloApplication`: 2,5 s.

## Phát hiện

- **Cổng chuẩn bị port-forward tới lab chiếm**: lần `up` đầu lỗi `bind: address already in use` ở 5432 vì đang có `kubectl port-forward` tới `pg-main`. Đổi cổng host của compose sang dải 1xxxx (15432, 16432, 18080, 19092). Ngoài tránh trùng, nó còn chặn trường hợp service trên Mac nối nhầm vào DB lab qua port-forward (trái nguyên tắc "Mac không ghi vào lab" của ticket 13).
- **Migrate trên Mac theo ADR-0020, không lúc khởi động**: bản đầu cho profile `local` bật Flyway lúc runtime khởi động (một lệnh `bootRun` là đủ, như test). Đổi sang chạy riêng `local,migrate` vì ADR-0020 ghi compose phải tự chạy profile `migrate` trước runtime, và vì chạy profile đó ở mỗi vòng dev thì lỗi chỉ có ở nó (G1: listener Kafka giữ JVM, Job treo) lộ ra trên Mac. Giá: thêm một lệnh sau mỗi reset hoặc migration mới.
- **`docker compose up --wait` trả 1** khi có container init thoát mã 0 (`container commerce-hub-kafka-topics-1 exited (0)`). Dùng `up -d` rồi `docker compose wait <init>`.
- **`down -v` không có `--profile obs` để lại container `lgtm`** chạy (Compose v5.5.1 chỉ gỡ service của profile đang bật). README ghi lệnh reset là `docker compose --profile obs down -v`.
- **`yq eval-all` gom mọi document vào một mảng**: biểu thức `[...] | join(" ")` cho một dòng duy nhất trộn hai topic. Dùng `yq eval` (từng document) với `--no-doc`.
- macOS nén phần lớn bộ nhớ của JVM (`top`: MEM 204M, CMPRS 193M) và VM Docker luôn giữ gần đủ 8 GB đã cấp (`com.apple.Virtualization` 8,2 GB): RAM của compose phải đọc trong VM (`docker stats`), không đọc từ Activity Monitor.

## Giới hạn

- Hai mẫu, không tải: con số là mức nền của vòng dev, không phải RAM dưới tải.
- Chưa đo vòng 3–4 service (ticket 13 chuyển cho spec G0): G0 chỉ có `hello`. Đo lại khi G1 có service lân cận đầu tiên.
- Ca đỏ của job so tag chỉ thử trên máy; trên GitHub Actions mới chạy với bản thật ([run 46174316959](https://github.com/hoangduoc0603/commerce-hub-platform/actions/runs/46174316959), xanh).
