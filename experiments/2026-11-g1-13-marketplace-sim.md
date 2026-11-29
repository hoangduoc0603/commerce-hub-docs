# Bản ghi: `marketplace-sim` ủy quyền, token, ký (G1 ticket 13)

- Ngày đo: 2026-11-29, MacBook (arm64), Docker 29.8.0, JDK 25.0.3 (build), Temurin 25.0.5 (image).
- Ticket: [13](../.scratch/g1-core-sync/issues/13-sim-auth-token.md). Tra cứu tài liệu Shopee: [2026-11-shopee-auth.md](../research/2026-11-shopee-auth.md).
- Số image ở đây là **arm64 native** như bản ghi image của `hello` ([2026-11-container-image-hello.md](2026-11-container-image-hello.md)); image chính thức `linux/amd64` do CI build khi repo có trên GitHub.

## 1. Bộ test tuân thủ (seam 2 của spec G1)

`./gradlew clean build`: 66 test, 0 lỗi, khoảng 15 giây (Testcontainers PostgreSQL 18.7 và PgBouncer 1.25.2 transaction, như lab).

| Lớp test | Số test | Phủ |
|---|---|---|
| `ShopeeSignerTests` | 4 | SIM-06: base string đúng ví dụ tài liệu, HMAC đúng vector tự tính bằng Python |
| `ShopeeRequestSigningTests` | 13 | SIM-06 qua HTTP: ký sai, ký thiếu `access_token`/`shop_id`, timestamp ở biên 5 phút cả hai chiều, tham số chung thiếu hoặc sai kiểu, link ủy quyền cũ |
| `ShopeeAuthorizationPageTests` | 10 | SIM-04: redirect kèm `code`, `shop_id`, `state`; code một lần, hạn 10 phút ở biên; code của Shop hay App khác; domain của `redirect_uri` |
| `ShopeeTokenTests` | 12 | SIM-05: access 4 giờ, refresh 30 ngày ở biên, xoay vòng, token cũ còn 5 phút, refresh song song, hạn ủy quyền, ủy quyền lại, admin "hết hạn ngay" |
| `ShopeeApiFormatTests` | 7 | SIM-01: tên khóa response so với ví dụ tài liệu, mã lỗi chung nguyên văn, đường dẫn lạ |
| `SimSettingsTests` | 8 | SIM-02: ghi đè qua admin API thắng cấu hình, xóa thì quay về; ba giá trị của AS-13 |
| `ShopSeedTests` | 5 | SIM-03: seed 5 000 Shop, token tách theo App × Shop |
| `AdminPortTests`, `MigrateProfileTests` | 7 | Admin chỉ ở cổng riêng, kể cả path viết khác (`/%61dmin/…`, `/admin;x/…`); profile migrate không mở cổng, không mở pool |

**Test có bắt được lỗi không** (đột biến bằng tay, rồi khôi phục): bỏ điều kiện `used_at IS NULL` trong câu `UPDATE` tiêu refresh token thì 3 test đỏ, trong đó test bốn refresh song song nhận 4/4 thành công thay vì 1/4.

**Lỗi test tìm ra trong lúc làm:**

1. **Vượt cổng admin** (review tìm ra, test tái hiện rồi mới sửa): filter đầu tiên so `getRequestURI()` với `"/admin/"`, nên `POST :8080/%61dmin/apps` và `/admin;x/apps` tạo được App qua cổng sẽ ra ngoài `edge`, vì Spring MVC giải mã và bỏ path parameter trước khi chọn handler. Sửa: interceptor quyết định theo handler Spring đã chọn (`@AdminApi`), không theo chuỗi URI. Kiểm lại trên container: cả ba cách viết trả 404 ở cổng 8080.
2. Biên 5 phút của timestamp: sim so `Instant` (có phần lẻ giây) với timestamp nguyên giây, nên request ký đúng 300 giây trước bị từ chối. Sửa: so theo giây nguyên.
4. **Độ chính xác thời gian** (CI lần đầu tìm ra): 7 test SIM05 đỏ trên runner Linux, xanh trên Mac. `Instant.now()` của Linux có nano giây, PostgreSQL làm tròn `timestamptz` về micro giây khi lưu, nên ở đúng biên hạn token Java coi là còn hạn còn `UPDATE … expires_at > :now` thì không (và ngược lại). Sửa: `AuthorizationService` cắt `now` về micro giây; đồng hồ test cố ý có phần lẻ 999 ns, tái hiện được 7/7 trên Mac trước khi sửa.
3. Profile migrate mở pool runtime: Hibernate nối DB lúc khởi động để dò metadata và kiểm schema, bằng chính role migrator (`CONNECTION LIMIT 2` trên lab), tranh kết nối với Flyway. Sửa: profile migrate và training run AOT đặt `ddl-auto: none`, `hibernate.boot.allow_jdbc_metadata_access: false` và dialect tường minh.

## 2. Seed 5 000 Shop (SIM-03)

`POST /admin/shops/batch {"count": 5000}`: 0,39 giây trong test (cả phần ủy quyền một Shop vừa seed), 201, 5 000 ID khác nhau. Lấy trước lô ID bằng `nextval` trên `generate_series`, INSERT gom lô 100 (`hibernate.jdbc.batch_size`). Trên container cùng máy cũng 201 với 5 000 ID.

## 3. Image

| Đo | Giá trị |
|---|---|
| `docker build` (cache base có sẵn, jar build trước) | 20 giây |
| Kích thước giải nén | 733 MB (`hello`: 563 MB) |
| `docker save \| gzip` | 189,5 MB |
| Layer `dependencies` | 66,9 MB (`hello`: 21,9 MB; thêm Hibernate, Spring Data JPA) |
| Layer `app.aot` | 126 MB (`hello`: 56,8 MB; class Hibernate nạp lúc training) |
| Trivy 0.76.2 (đúng digest của CI), `HIGH,CRITICAL --ignore-unfixed` | exit 0, 0 lỗ hổng |

Chạy image với PostgreSQL 18.7 trên mạng Docker riêng:

- Profile migrate: Flyway áp `202611292200` bằng `marketplace_sim_migrator`, `success = t`.
- Runtime (`JAVA_TOOL_OPTIONS=-XX:AOTMode=on -Xlog:aot=info`): "Opened AOT cache app.aot", "Started MarketplaceSimApplication in 1.353 seconds". `/readyz` (8080) và `/actuator/health/readiness`, `/actuator/prometheus` (8081) trả 200.
- Smoke bằng script Python ký HMAC độc lập: tạo App (admin 8082) → seed 5 000 Shop → `/auth/confirm` 302 về `https://seller.test/w/abc/shops/callback?code=…` → `token/get` 200 → `get_shop_info` 200. `POST /admin/apps` trên cổng 8080 trả 404.
- Log: 0 dòng `ERROR`; không dòng nào chứa token, code hay partner key (chỉ `request_id`).
- RSS lúc nghỉ, không giới hạn bộ nhớ: 347 MiB. Số có ý nghĩa là RSS dưới limit 512 Mi trên lab, đo ở ticket 15.

## 4. CI và GHCR

- Repo [`commerce-hub-marketplace-sim`](https://github.com/hoangduoc0603/commerce-hub-marketplace-sim), tạo bằng `repo-bootstrap.sh`, `repo-audit.sh` tất cả PASS sau push.
- Lần chạy đầu đỏ: 7 test SIM05 (mục 1, lỗi 4) và `migration-guard` lỗi 128 vì `event.before` là SHA toàn số 0 ở lần push đầu (đoạn chép từ `hello`).
- [Lần chạy thứ hai](https://github.com/hoangduoc0603/commerce-hub-marketplace-sim/actions/runs/46276290199) xanh: `check` (66 test), Trivy trước push, `publish`, `dependency-graph`, `migration-guard`.
- Image `linux/amd64`: `ghcr.io/hoangduoc0603/commerce-hub-marketplace-sim:5caa61851a56c107dfeecca2be582ff5f6b8dcfd`, digest `sha256:bee7ea49eb50c509cfe48fae3129e0d36f29390110c97176db65482e8269fa3e`.

