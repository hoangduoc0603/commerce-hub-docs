# 02: `workspace`: khung service và Account (F1.1a, BR-01)

Status: resolved
Blocked by: — (có thể bắt đầu ngay)
Repos: services/workspace, docs
Spec: [G1](../spec.md), mục "Quy ước chung của service G1" và "`workspace` (JPA)"
Yêu cầu: F1.1a, BR-01

## Mô tả

Tạo service `workspace` bằng Spring Initializr theo [spring-service.md](../../../standards/spring-service.md) (Gradle Groovy, Java 25, cùng bản Spring Boot với `hello`, virtual thread, layout hexagonal theo quy ước). Chép từ `hello`: Problem Details, resource server JWT (audience `commerce-hub-api`), UUIDv7, observability, Dockerfile, workflow CI (gồm `migration-guard`).

Persistence là JPA (ADR-0012): `open-in-view=false`, `ddl-auto=validate`, không second-level cache. Migration Flyway profile `migrate`, role `workspace_migrator` / `workspace_owner` / `workspace_app` như `hello`.

Bảng `account` toàn cục, không `workspace_id`, không RLS. `GET /v1/me` (không cần `X-Workspace-Id`) tạo Account ở lần gọi đầu theo `sub` của JWT (JIT), lưu email chuẩn hóa: bỏ khoảng trắng hai đầu, chữ thường (BR-01). Gọi lại trả cùng Account; hai request đồng thời lần đầu không tạo hai dòng.

## Mục tiêu học

- JPA/Hibernate trong service production: entity, repository, `ddl-auto=validate` khớp migration, vì sao tắt `open-in-view`, JIT provisioning an toàn khi đồng thời.

## Tiêu chí nghiệm thu

- [x] `F1_1a_meCreatesAccountOnFirstCall`: `GET /v1/me` với JWT mới trả 200 kèm `id`, `email` đã chuẩn hóa; gọi lại trả cùng `id`.
- [x] `BR01_…`: email ` Seller@Example.COM ` lưu thành `seller@example.com`.
- [x] Hai request đồng thời lần đầu với cùng `sub` cho đúng một dòng `account`.
- [x] Thiếu JWT trả 401 Problem Details có `traceId`.
- [x] Test chạy trên PostgreSQL 18.x qua PgBouncer `transaction` với role `workspace_app` (Testcontainers); migration chạy từ đầu xanh; `ddl-auto=validate` pass.
- [x] Profile `migrate` chạy Flyway rồi thoát; CI xanh, image lên GHCR.
- [x] Checklist `spring-service.md`, `db-migration.md` tick phần đã đạt.

## Quyết định (chủ repo duyệt 2026-11-29)

- Account có `id` UUIDv7 do service sinh, cộng cột `subject text NOT NULL UNIQUE` giữ `sub` của JWT. JIT va vào `UNIQUE(subject)`. Hệ quả cho ticket 07: `MemberChanged` mang thêm `subject` để service khác so với `sub` trong token.
- Không đặt UNIQUE trên `email`: BR-01 do Keycloak giữ; xóa user rồi đăng ký lại cùng email sẽ làm `/v1/me` lỗi mãi nếu có UNIQUE. Ghi lý do trong migration.
- Email chỉ ghi lúc tạo Account, không đồng bộ lại ở G1. Token thiếu claim `email` trả 4xx, không tạo Account.

## Lộ trình

- [x] 1. Tạo repo (`repo-bootstrap.sh`), khung Initializr Boot 4.2.0 / Java 25, checksum wrapper. Kiểm: `./gradlew build` xanh, `major version: 69`, checksum khớp.
- [x] 2. Chép bảo mật và lỗi từ `hello` (SecurityConfig, ApiExceptionHandler, TestJwts, resource server, observability, virtual thread). Kiểm: thiếu JWT trả 401 Problem Details có `traceId`.
- [x] 3. Hạ tầng DB của test giống lab (role `workspace_*`, PgBouncer `transaction`, Flyway bằng `workspace_migrator`), migration bảng `account`. Kiểm: migration từ đầu xanh, `workspace_app` không chạy được DDL.
- [x] 4. Entity `Account`, repository, ba cấu hình JPA bắt buộc (ADR-0012). Kiểm: test cấu hình xanh; lệch cột thì context lỗi.
- [x] 5. `GET /v1/me` tìm-hoặc-tạo, email chuẩn hóa. Kiểm: `F1_1a_meCreatesAccountOnFirstCall`, `BR01_…` xanh.
- [x] 6. Request đồng thời: test đỏ với tìm-hoặc-tạo, sửa bằng `INSERT … ON CONFLICT (subject) DO NOTHING` rồi đọc lại. Kiểm: test đồng thời xanh lặp lại.
- [x] 7. Profile `migrate` của service JPA chạy Flyway rồi thoát, không mở pool vượt `CONNECTION LIMIT`. Kiểm: test kiểu `MigrateProfileTests`.
- [x] 8. Quan sát: log "Account created id=…" không email, span JDBC của Hibernate. Kiểm: test log và span.
- [x] 9. Dockerfile, CI (gồm `migration-guard`), push đầu. Kiểm: `repo-audit.sh` PASS, CI xanh, image trên GHCR, kích thước và kết quả quét.

## Kết quả

Bằng chứng theo mục "Bằng chứng cần có" của [spring-service.md](../../../standards/spring-service.md).

### Bước 1 (2026-11-29)

Commit đầu `d36df71` của `commerce-hub-workspace`, đã push. Project sinh bằng generator Spring Boot của IntelliJ (Boot 4.2.0, Java 25, 8 dependency), cấu hình dạng YAML.

| Số đo | Kết quả |
|---|---|
| `./gradlew build` | Xanh; `contextLoads` mở EntityManagerFactory và pool Hikari lúc khởi động (JPA chạm DB ngay khi lên) |
| `distributionSha256Sum` | `971fcd7150ca4ba04852c0b2ca0d2d0ab9468e14b03473eab19528809914c76b`, khớp `gradle-9.9.2-bin.zip.sha256` |
| SHA-256 `gradle-wrapper.jar` | `621008afc4f5d59357fcf06ffa644dd5aade5e091bdc363742710445f73cdaf8`, khớp `gradle-9.9.2-wrapper.jar.sha256` |
| `javap … WorkspaceApplication.class` | `major version: 69` |
| `repo-audit.sh workspace --local . --ecosystems gradle,docker` | Tất cả PASS |

Ghi chú: `postgres:latest` của `TestcontainersConfiguration` do Initializr sinh hiện là PostgreSQL 19 (Flyway cảnh báo "newer than verified"); bước 3 ghim `postgres:18.7` như lab.

### Bước 2 (2026-11-29)

Commit `3d8a9e8`. `SecurityConfig`, `ApiExceptionHandler`, `TestJwts`, `TestJwtConfiguration` chép từ `hello`, chỉ đổi package, comment và đường dẫn trong test (diff với `hello` đã rà). Test đỏ trước khi chép: 401 nhưng `Content-Type` null (chain mặc định của Boot không ghi body); case "sai aud" lọt qua thành 404 vì chưa có `audiences`. Sau khi chép: 14 test xanh (`JwtAuthenticationTests` 10, `JwksUnavailableTests`, `UnexpectedErrorTests`, `VirtualThreadTests`, `contextLoads`).

### Bước 3 (2026-11-29)

Chủ repo làm 3.1–3.3 (role, PgBouncer, `TestcontainersConfiguration` của `hello`, ba lớp test), Claude làm 3.4–3.5 theo yêu cầu (khối `spring.flyway`, `V202611292245__create_account.sql`). 22 test xanh. Flyway nối thẳng `jdbc:postgresql://localhost:<port>/workspace (PostgreSQL 18.7)`, runtime là `workspace_app` qua PgBouncer; `account` và `flyway_schema_history` thuộc `workspace_owner`; `workspace_app` không TRUNCATE, không ghi lịch sử, không tạo bảng hay bảng tạm.

Lệch so với chuẩn: không chạy migration trên 17.11 (spec G1 rà phạm vi: chỉ PostgreSQL 18), `db-migration.md` mục "Test migration" cần sửa theo. Cảnh báo đã biết: Flyway 12.11 (BOM Boot 4.2.0) báo `initSql` deprecated; `hello` gặp cùng cảnh báo, đổi sang callback `afterConnect` phải đo lại thứ tự `SET ROLE`.

### Bước 4 (2026-11-29)

Chủ repo viết `Account`, port, `AccountJpaRepository`, `JpaSettingsTests` và khối `spring.jpa`; Claude sửa theo review: chuyển port sang `application.port.out`, `AccountJpaRepository` package-private, thêm comment lý do cho khối `spring.jpa`. Test đỏ trước: `openInViewIsDisabled` (còn bean `openEntityManagerInViewInterceptor`), `schemaIsValidatedNotGenerated` (`hibernate.hbm2ddl.auto` là `null`, mặc định `none`). Sau: 25 test xanh, hết cảnh báo `open-in-view`. `validate` bắt lệch: `Schema validation: missing column [subject_id] in table [account]`. `save()` với `id` gán sẵn chạy `select … where id=?` rồi `insert … returning created_at` (merge, Hibernate 7.4.15).

### Bước 5 (2026-11-30)

Commit `3654ab5`. Chủ repo làm 5.1–5.5 (`MeApiTests`, chép `IdGenerator`/`UuidV7Generator`, chuẩn hóa email trong constructor `Account`, `AccountService`, `MeController`); Claude làm 5.6–5.7 và sửa theo review: `@Transactional` của Spring thay cho `jakarta.transaction.Transactional` (bản jakarta vẫn mở transaction qua `JpaTransactionManager`, đã kiểm bằng log DEBUG, nhưng thiếu `readOnly`, `isolation`), route `"/v1/me"` có `/` đầu, comment lý do 403 và giới hạn của `@Transactional`. Test đỏ trước: 3/3 `MeApiTests` ra 404 `No static resource v1/me.`; sau 5.5 `BR04_validTokenPassesSecurity` đỏ `expected 404 but was 403` (token không có email). Sau: 31 test xanh.

### Bước 6 (2026-11-30)

Commit `10b44ce`. `MeConcurrencyTests`: 20 lượt × 8 request `GET /v1/me` cùng `sub` qua Tomcat thật (`RANDOM_PORT`, JWT ký thật, `CyclicBarrier`). Với tìm-hoặc-`save()` của bước 5: 20/20 lượt đỏ, mỗi lượt 7/8 request 500 (`DataIntegrityViolationException … account_subject_key`, 140/160 request), nhưng `rows=1` nhờ `UNIQUE(subject)` của bước 3. Sửa: `findBySubject` → `INSERT … ON CONFLICT (subject) DO NOTHING` (native query, tham số SpEL từ `Account`) → `findBySubject`; dựa vào READ COMMITTED. 32 test xanh, test đồng thời xanh 3/3 lần chạy lại.

Chủ repo làm 6.1–6.3, Claude làm 6.4–6.5 và sửa theo review hai lỗi gõ: `INSERT INFO` (app vẫn khởi động vì native SQL không được kiểm lúc khởi động; mọi lần gọi đầu 500 `syntax error at or near "INFO"`, 4 test đỏ) và tên method `insertOfAbsent` → `insertIfAbsent`.

### Bước 7 (2026-11-30)

Commit `5efeeb4`, Claude làm cả 7.1 và 7.2 theo yêu cầu (7.1 chưa có khi chủ repo giao 7.2). Chép nguyên profile `migrate` và `MigrateProfileTests` của `hello` thì đỏ: `pool Hikari đã khởi động trong profile migrate`; log `Successfully applied 1 migration` rồi `HikariPool-1 - Added connection` (Hibernate mượn connection của `workspace_migrator` để đọc metadata lúc tạo EntityManagerFactory). Sửa trong `application-migrate.yaml`: `ddl-auto: none`, `hibernate.boot.allow_jdbc_metadata_access: false`, `jakarta.persistence.database-product-name: PostgreSQL`, `database-major-version: 18`. 33 test xanh, pool không mở, không cảnh báo dialect.

Đo process thật (jar, PostgreSQL 18.7 trong Docker, role từ `workspace-roles.sql`): lần đầu exit 0 (~2,5 s, `Successfully applied 1 migration`), chạy lại exit 0 (`up to date`), sai mật khẩu exit 1. Bản chưa sửa trên Mac vẫn exit 0 nhưng pool có mở (thắng cuộc đua với Hikari; `hello` thua trên lab ở G0-30). Phương án đã loại có đo: `spring.main.lazy-initialization: true` vẫn mở pool; `hibernate.dialect` tường minh chạy được nhưng cảnh báo HHH90000025.

### Bước 8 (2026-11-30)

Commit `9a3ee8b`. Chủ repo làm 8.1–8.3: chép sáu lớp test quan sát từ `hello`, thêm registry Prometheus, `datasource-micrometer` 2.3.1 (kèm module semconv), cấu hình ECS, resource attributes, histogram, `pool-name: workspace`, dòng log `Account created id=…`. Claude chỉ sửa theo review: comment lý do ở dòng log (N11), hai comment cũ nhắc "bước 8", dòng trống thừa, newline cuối `application.yaml`. 44 test xanh với `--rerun-tasks` (33 cũ, 11 mới).

Đo trên bản mẫu (cùng cấu hình, trước khi chủ repo làm): chỉ có test, chưa có cấu hình thì đỏ 6/44. Lần gọi đầu `GET /v1/me` có bốn span CLIENT: `SELECT account`, `INSERT account SELECT`, `SELECT account`, `connection` (proxy nằm dưới Hibernate nên thấy cả native query); `db.query.text` của INSERT chỉ có `?`. Thêm email vào dòng log thì `N12_N11_accountCreatedLogLineCarriesTraceIdButNotEmail` đỏ. Bỏ `pool-name` thì `MigrateProfileTests` đỏ cả hai lần chạy; đọc log lần hai thấy `FATAL: too many connections for role "workspace_migrator"` (53300), đúng lỗi `hello` gặp trên lab ở G0-30.

Giới hạn: dòng log ghi trước khi commit, nên commit lỗi thì log sai. Chấp nhận cho log vận hành; event ở ticket 07 phát ở `AFTER_COMMIT`.

### Bước 9 (2026-11-30)

Commit `32f1cf5` (Dockerfile, `.dockerignore`, `ci.yml`, tắt plain jar) và `5987667` (bỏ khối tắt `jar` bị trùng). Claude làm cả bước theo yêu cầu. Chủ repo đã tự thêm khối tắt `jar` trước đó (chưa commit); Claude thêm trùng một khối và chỉ phát hiện khi review, nên có commit thứ hai. Chưa có job `deploy`: thêm ở ticket 06 cùng `gitops/envs/lab/workspace`.

Đỏ trước: Dockerfile của `hello` (chỉ đổi tên, digest) lỗi ở training run, `UnknownHostException: aot-training.invalid` rồi `Unable to determine Dialect without JDBC metadata`. Sửa bằng bốn `-D` JPA chỉ cho lệnh train (cùng cách với profile `migrate` ở bước 7); runtime vẫn `validate`. Hai jar khớp `COPY build/libs/*.jar application.jar` thì BuildKit không báo lỗi mà ghi đè, file sau theo tên thắng.

| Số đo | Kết quả |
|---|---|
| Image thật, arm64 trên Mac, `AOTMode=on`, PostgreSQL 18.7 (một lần) | `migrate`: áp 1 migration, thoát mã 0, không mở pool. Runtime: khởi động 1,53 s, `readyz` 200, `/v1/me` thiếu token 401 có `traceId`, `prometheus` 200. `docker stop`: mã 143, `Graceful shutdown complete`. UID 10001 |
| AOT, image mẫu arm64 cùng cấu hình, 3 lần mỗi kiểu | Có cache 1,15–1,20 s, không cache 3,19–3,45 s (số trong comment Dockerfile) |
| CI `32f1cf5` (run 46394549016, khoảng 4 phút 50 giây) | `check`, `migration-guard`, `dependency-graph`, `publish` xanh; 203,4 MB nén, 12 layer, `app.aot` 120,5 MB; `linux/amd64`, UID 10001, đủ nhãn OCI; tải được không cần đăng nhập |
| CI `5987667` (run 46395467108) | Xanh; `ghcr.io/hoangduoc0603/commerce-hub-workspace@sha256:dc12c6fc8c0c9543fd74665e6c115e8e971334be8eb2a2cabae214b58f29bb1a`, 203,4 MB nén |
| Trivy, cổng chặn HIGH/CRITICAL đã có bản vá | Không chặn ở cả hai lần CI. Code scanning còn mở 29 alert medium, 5 low (xem sau CI `32f1cf5`) |
| Test, audit trước khi push | 44 test xanh với `--rerun-tasks` (trước `32f1cf5`), `./gradlew clean build` xanh (trước `5987667`); `repo-audit.sh` tất cả PASS trước cả hai lần push |

## Review trước khi đóng (2026-11-30)

Hai lượt review độc lập (chuẩn, spec) trên toàn bộ repo tại `32f1cf5`. Claude sửa cả bảy mục theo yêu cầu của chủ repo. Viết test trước: đỏ 2/59 (R1 `expected: 403 but was: 500`, R6 `expected: 20S but was: 30S`); test mới của R4, R7 xanh ngay vì code đã đúng, chỉ thiếu test. Sau khi sửa: `./gradlew clean build --rerun-tasks` xanh, 59 test (44 cũ, 15 mới). Commit `f8aca83`, `repo-audit.sh` tất cả PASS trước khi push; CI run 46397008863 xanh. Image mới nhất: `ghcr.io/hoangduoc0603/commerce-hub-workspace@sha256:e8c8aaece360fcec6197bc6bee07d874b3877e3b3635478ad2691f26ab7ca845`, 203,4 MB nén.

- [x] R1. Token có `email` nhưng không có `sub` trả 500: tái hiện cả bằng token ký thật (validator của Boot không bắt buộc `sub`). `MeController` trả 403 `Token has no sub claim`. Test `F1_1a_signedTokenWithoutSubjectIsForbidden`.
- [x] R2. Comment ở `Account.normalizeEmail` sai: `strip()` **không** bỏ U+00A0 (câu này lấy từ bài bước 5 của Claude). Sửa comment, giữ `strip()` (chủ repo giao sửa theo đề xuất này). Đã đo: bỏ U+3000, giữ U+00A0, U+2007, U+202F. Hệ quả: email dính U+00A0 ở hai đầu vẫn được lưu nguyên. Chưa kiểm Keycloak có nhận email như vậy không.
- [x] R3. `MigrateProfileTests` xanh dù profile `migrate` không bật Flyway, vì `config/application.yaml` của test đã bật. Thêm `--spring.config.location=classpath:/` và địa chỉ JWT giả. Đã kiểm: bỏ `enabled: true` khỏi profile thì test đỏ.
- [x] R4. Thêm `ProblemDetailsTests` (404, 405 có `Allow`, JSON hỏng, sai kiểu tham số, validate có `errors[]`, `traceId` lấy từ `traceparent`; lỗi 400 đi qua controller chỉ có trong test vì `workspace` chưa có API nhận body hay tham số) và `JsonPointerTests`, chép từ `hello`. Test 403 và 500 kiểm thêm `type` vắng mặt và `status`; test 403 kiểm thêm `title` (test 500 đã có).
- [x] R5. Bỏ `@Generated` của Hibernate khỏi `Account` (không còn tác dụng từ bước 6): `domain` chỉ còn import `jakarta.persistence` và JDK. Sửa các comment cũ ở `Account`, `MeApiTests`.
- [x] R6. Thêm `spring.lifecycle.timeout-per-shutdown-phase: 20s`, có `ShutdownSettingsTests`. Test kiểm giá trị Boot đã bind, không đo thời gian dừng thật. `hello` vẫn thiếu dòng này.
- [x] R7. Test: thiếu `email` thì không có dòng `account` nào; `email` trong token đổi thì `email` đã lưu giữ nguyên.

Không chặn việc đóng ticket: lint SQL trong CI (`db-migration.md` chưa tick, `hello` cũng chưa có; đề xuất làm khi có bảng `workspace_id` đầu tiên); dependency validation chưa có ràng buộc nào dùng (đã duyệt ở bước 1); các gợi ý code smell. Sự kiện `MemberChanged` đã thêm `subject` ở spec và ticket 07.

## Bài học

- **Request đồng thời lần đầu.** Tìm rồi `save()` là check-then-act: 20/20 lượt đo đều lỗi, 140/160 request trả 500, dù `UNIQUE(subject)` vẫn giữ đúng một dòng. Constraint bảo vệ dữ liệu, không bảo vệ trải nghiệm. `INSERT … ON CONFLICT DO NOTHING` rồi đọc lại hết lỗi, và dựa vào READ COMMITTED.
- **JPA chạm DB lúc khởi động.** Cùng một hành vi của Hibernate gây hai sự cố: profile `migrate` mở pool bằng role có `CONNECTION LIMIT 2` (bước 7), và training run AOT đỏ vì host giả (bước 9). Chỉ tắt đọc metadata và `validate` ở hai chỗ đó; runtime vẫn `validate`. Đo trên image mẫu arm64: có AOT cache khởi động 1,15–1,20 s, không cache 3,19–3,45 s.
- **Test xanh chưa chắc canh đúng thứ cần canh.** `MigrateProfileTests` xanh nhờ cấu hình của test, và token ký hợp lệ nhưng thiếu `sub` vẫn gây 500. Review độc lập tìm ra cả hai; cách kiểm là cố tình làm hỏng thứ test phải canh rồi xem nó có đỏ không.
- **Comment cũng phải kiểm.** Câu sai về `strip()` và U+00A0 đi từ bài hướng dẫn vào code, chỉ lộ ra khi có người chạy thử.
