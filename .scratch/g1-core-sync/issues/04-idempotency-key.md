# 04: `Idempotency-Key` cho `POST /v1/workspaces`

Status: resolved
Blocked by: 03
Repos: services/workspace, docs
Spec: [G1](../spec.md), mục "REST" (dòng `Idempotency-Key`)
Yêu cầu: F1.1c

## Mô tả

`POST` tạo mới nhận header `Idempotency-Key`. Bảng `idempotency_key` (`workspace_id`, `key`, `request_hash`, `status`, `response`, `created_at`) giữ 24 giờ. Cùng key, cùng body thì trả lại response lần đầu, không tạo thêm. Cùng key khác body trả 422. Request đầu đang xử lý thì request trùng trả 409. Bảng này là mẫu cho mọi `POST` tạo mới của G1 (trừ "Đặt số tồn" và "Điều chỉnh" của `inventory`, lưu key trong `ledger_entry`).

`POST /v1/workspaces` chưa có Workspace trong context, nên `workspace_id` của dòng key xác định theo cách chốt khi làm (ví dụ theo Account), ghi lý do tại chỗ. Có job dọn key quá 24 giờ.

## Mục tiêu học

- Idempotency của request HTTP: vì sao client mạng chập chờn gửi lại, lưu key và hash body cùng transaction với tài nguyên, phân biệt 409 và 422.

## Tiêu chí nghiệm thu

- [x] Gửi hai lần cùng key, cùng body: một Workspace, hai response giống nhau.
- [x] Cùng key khác body: 422 Problem Details.
- [x] Hai request song song cùng key: một 201, một 409 hoặc response lần đầu; không bao giờ hai Workspace.
- [x] Key quá 24 giờ bị dọn.
- [x] `rest-api.md` có mục `Idempotency-Key` (cách lưu, mã trả, thời gian giữ, ngoại lệ của `inventory`).

## Quyết định (chủ repo duyệt 2026-12-03)

- **Phạm vi key của `POST /v1/workspaces` là Account.** Bảng `idempotency_key` của `workspace` dùng `account_id` (FK tới `account`) thay cho `workspace_id`, khóa chính `(account_id, key)`. Bảng toàn cục, không RLS, giống `account` và giống bảng phiên của BFF trong ghi chú của ADR-0010: lúc gửi request chưa có Workspace, key thuộc người gọi. Đánh đổi: response lưu trong bảng (có tên Workspace) nằm ngoài RLS. Chấp nhận được vì đó là response của chính Account, chỉ đọc theo `account_id` lấy từ token, và bị dọn sau khoảng 24 giờ. Đã loại phương án "Workspace ID = UUIDv5(sub, key)": lệch ADR-0009, key đã dọn mà dùng lại thì trùng khóa chính, và job dọn phải chạy theo từng Workspace.
- **`status` là HTTP status của response đã lưu.** Mọi thứ chạy trong một transaction, nên không request nào thấy được trạng thái "đang xử lý". Request trùng đang chạy được phát hiện bằng `pg_try_advisory_xact_lock`: không lấy được khóa thì trả 409 ngay. Chỉ lưu response 2xx; lỗi thì transaction rollback, không còn gì để lưu.
- **Header không bắt buộc.** Thiếu header thì endpoint chạy như trước. Có header thì giá trị phải là Structured Field String (draft §2.1): chuỗi trong ngoặc kép, 1–255 ký tự `%x21 / %x23-5B / %x5D-7E`, không escape. Sai định dạng hoặc lặp header trả 400.
- **Fingerprint** là SHA-256 của method, path và JSON của request đã chuẩn hóa (tên đã bỏ khoảng trắng hai đầu), không tính trên byte thô.
- **Giữ ít nhất 24 giờ.** Job chạy mỗi giờ, nên mỗi key sống 24–25 giờ. Khi tra key không kiểm thời hạn: dòng còn trong bảng thì key còn hiệu lực.

## Lộ trình

- [x] 1. (Claude) Mục `Idempotency-Key` trong `rest-api.md`. Kiểm: chủ repo duyệt checklist.
- [x] 2. (Claude làm hộ) Migration bảng `idempotency_key` (toàn cục, PK `(account_id, key)`, FK `account`, index `created_at`). Kiểm: catalog RLS nhận bảng toàn cục, `workspace_app` có DML, migration test xanh.
- [x] 3. (Claude làm hộ) Đọc header (sai định dạng trả 400), tính fingerprint, trong transaction tạo: tra key, có thì trả lại, chưa có thì tạo rồi lưu. Kiểm: `IdempotencyKeyApiTests` (`F1_1c_sameKeySameBodyReturnsFirstResponse`: một Workspace, hai response giống nhau kể cả `Location`; `F1_1c_malformedKeyReturns400WithoutCreating`). Đọc header ở bước này nên 400 chuyển từ bước 4 sang (2026-12-03).
- [x] 4. (Claude làm hộ) Khác fingerprint trả 422 `idempotency-key-reused`. Kiểm: `F1_1c_sameKeyDifferentBodyReturns422`.
- [x] 5. (Claude làm hộ) `pg_try_advisory_xact_lock` trả 409 `idempotency-key-in-use`. Kiểm: giữ sẵn khóa thì nhận 409; nhiều request song song cùng key luôn ra đúng một Workspace.
- [x] 6. (Claude làm hộ) Job `@Scheduled` dọn key quá 24 giờ. Kiểm: dòng 25 giờ bị xóa, dòng 23 giờ còn.

## Kết quả

### Bước 2 (2026-12-03)

- `V202612031000__create_idempotency_key.sql`: bảng toàn cục, PK `(account_id, key)`, FK `ON DELETE CASCADE`, `CHECK` status 2xx và hash 32 byte, index `created_at`.
- Trước migration: 10 test đỏ (8 `IdempotencyKeyTableTests`, `RlsCatalogTests` danh sách bảng toàn cục, `MigrationPrivilegeTests` chủ bảng). Sau: `./gradlew check` 140 test xanh.

### Bước 3 (2026-12-03)

- Mới: `IdempotentRequest`, port `IdempotencyKeyRepository`, `JdbcIdempotencyKeyRepository` (JdbcClient, `?::jsonb`), `IdempotencyKeyHeader` (regex Structured Field String, 400 `about:blank`), `RequestFingerprint` (SHA-256 của `POST /v1/workspaces` + JSON đã chuẩn hóa). Sửa: `WorkspaceService.create` tra key sau khóa Account và trước BR-03, lưu key cùng transaction; controller; `LocalSeed` truyền `null`.
- Trước code: `IdempotencyKeyApiTests` 10/12 đỏ (2 test hồi quy xanh). Sau: `./gradlew check` 152 test xanh.
- Thử làm hỏng: đặt tra key sau BR-03 thì `BR03_replayOfFifthWorkspaceIsNotRejectedByLimit` ra 409.

### Bước 4 (2026-12-03)

- Mới: `IdempotencyKeyReusedException`. Sửa: `WorkspaceService.create` so `request_hash` bằng `Arrays.equals` khi key đã có, khác thì ném; `ProblemCode.IDEMPOTENCY_KEY_REUSED` (422 `UNPROCESSABLE_CONTENT`); handler trong `ApiExceptionHandler`, không log.
- Trước code: 2 test đỏ (`F1_1c_sameKeyDifferentBodyReturns422`, `BR03_reusedKeyIsReportedBeforeWorkspaceLimit`: nhận 201). Sau: `./gradlew check` 154 test xanh.

### Bước 5 (2026-12-03)

- Mới: `IdempotencyKeyInUseException`; port `tryLock(accountId, key)`, cài bằng `pg_try_advisory_xact_lock` với số khóa là 8 byte đầu của SHA-256(`<account_id>:<key>`). Sửa: `WorkspaceService.create` thử khóa ngay sau `me()`, trước khóa dòng Account; `ProblemCode.IDEMPOTENCY_KEY_IN_USE` (409); handler không log.
- Test: `F1_1c_keyInUseReturns409` (test giữ khóa bằng connection khác, số khóa tính bằng SQL theo công thức của `rest-api.md`), `F1_1c_lockIsPerAccountAndKey`, `F1_1c_lockIsReleasedWhenRequestEnds` (đọc `pg_locks`), `IdempotencyKeyConcurrencyTests` (10 lượt × 8 request qua Tomcat thật). Trước code: 1 đỏ (409 test nhận 201). Sau: `./gradlew check` 158 test xanh.
- Thử làm hỏng: đổi sang `pg_try_advisory_lock` (cấp session) thì chỉ test `pg_locks` đỏ (còn 2 khóa). Thử lấy lại khóa không bắt được lỗi này, vì PgBouncer hay giao lại đúng server connection đang giữ khóa.

### Bước 6 (2026-12-03)

- Mới: `IdempotencyKeyCleanup` (application, `callOutside` + transaction, giữ 24 giờ), `adapter/in/scheduling/ScheduledJobs` (`@EnableScheduling`, `@Scheduled(cron = "@hourly")`, `@ConditionalOnWebApplication`). Port `deleteOlderThan(Duration)`: `delete ... where created_at < now() - make_interval(secs => ?)`.
- Cron thay `fixedDelay`: pod deploy lại dưới một giờ thì `fixedDelay` đếm lại từ đầu và job không bao giờ chạy.
- Test: `IdempotencyKeyCleanupTests` (tìm job qua `ScheduledTaskHolder`: chu kỳ 1 giờ; dòng 25 giờ bị xóa, 23 giờ còn; sau khi dọn, cùng key là request mới), thêm assert "không job nào" vào `MigrateProfileTests`. Trước code: 3 đỏ (không tìm thấy job). Sau: `./gradlew check` 161 test xanh.
- Thử làm hỏng: bỏ `@ConditionalOnWebApplication` thì cả hai test của `MigrateProfileTests` đỏ (1 job trong profile `migrate`, Job PreSync sẽ không thoát).

### Review kết ticket (2026-12-03)

Commit `be68064` (`services/workspace`), CI xanh (`check`, `dependency-graph`, `image / publish`, `migration-guard`, "Push on main"). Review toàn bộ thay đổi chưa commit so với `154169c` (skill `code-review`, mức high) ra 5 điểm, đều nhỏ. `./gradlew clean build --rerun-tasks` xanh, 161 test.

| Điểm | Xử lý |
|---|---|
| `response` lưu là JSON của record `MyWorkspace`: đổi tên hay bỏ field của record thì key do bản trước ghi trả lại body khác lần đầu | Ghi chú tại `JdbcIdempotencyKeyRepository.find`. Không sửa: chỉ ảnh hưởng key còn sống tới 25 giờ quanh lúc deploy, và chưa có lý do đổi record |
| Fingerprint dùng `JsonMapper` chung: đổi cấu hình Jackson hay thêm field vào request thì lần gửi lại qua deploy nhận 422 | Ghi chú tại `RequestFingerprint`. Chấp nhận: client sinh key mới, không sai dữ liệu |
| `holdLock` của test giữ transaction 30 giây và để lại luồng khi chính test hỏng | Đã sửa: nhả khóa và tắt executor khi lỗi |
| Job ghi INFO `count=0` mỗi giờ | Để nguyên: dòng log là bằng chứng job còn chạy |
| 409 `idempotency-key-in-use` không có `Retry-After` | Để nguyên: draft không yêu cầu; client tự chọn cách chờ |

## Bài học

- Idempotency không phải là "kiểm key đã có chưa". Ba trạng thái cần ba câu trả lời khác nhau: đã xong (trả lại đúng response), dùng sai key (422, không bao giờ trả response cũ), đang chạy (409, chờ rồi gửi lại). Ghi key cùng transaction với tài nguyên thì không cần trạng thái "đang xử lý", và rollback tự dọn.
- Chỗ đã vấp: khóa cấp session vẫn qua mọi test gọi API, vì PgBouncer hay giao lại đúng server connection đang giữ khóa, và session đó lấy lại được khóa của chính nó. Phải đọc thẳng `pg_locks` mới thấy. Job `@Scheduled` phải tắt ở profile `migrate`, không thì Job PreSync không thoát. Phải chọn cron thay vì `fixedDelay`, để job vẫn chạy khi pod deploy lại thường xuyên.
- Câu chuyện kể khi phỏng vấn: **vấn đề** là client mạng chập chờn gửi lại lệnh tạo, không phân biệt được "chưa tới" với "đã commit nhưng mất response". **Cách làm** là `Idempotency-Key` theo draft IETF: key theo Account, fingerprint SHA-256 của request đã chuẩn hóa, lưu cùng transaction, `pg_try_advisory_xact_lock` để trả 409 ngay, job dọn 24 giờ. **Số đo**: 10 lượt × 8 request song song cùng key luôn ra đúng một Workspace, chỉ có 201 hoặc 409; gửi lại lệnh tạo Workspace thứ 5 không bị BR-03 chặn; 161 test xanh, và mỗi điểm cố ý làm hỏng (so hash bằng `==`, khóa cấp session, bỏ điều kiện web của scheduler) đều có test đỏ đúng chỗ.

