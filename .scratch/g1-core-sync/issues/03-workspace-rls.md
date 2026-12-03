# 03: `workspace`: hook RLS, tạo và đọc Workspace (F1.1c, BR-03, BR-04, N11)

Status: resolved
Blocked by: 02
Repos: services/workspace, docs
Spec: [G1](../spec.md), mục "Hook RLS", "`workspace` (JPA)", story 17–21, 30–35
Chuyển từ G0: [G0-25](../../g0-platform/issues/25-service-kit-rls-hook.md), story 60–62

## Mô tả

`workspace` là service đầu tiên có bảng theo Workspace, nên mang hook RLS (ADR-0010, ADR-0012). Workspace hiện tại giữ trong `ScopedValue`, gắn ở filter HTTP từ `X-Workspace-Id`. Một `TransactionExecutionListener` chạy `set_config('app.workspace_id', ?, true)` ở đầu mỗi transaction (đúng với `JpaTransactionManager`); thiếu context thì ném exception; không đổi Workspace khi transaction đang mở; có chế độ tường minh "không thuộc Workspace" cho bảng `account`. Policy `workspace_id = nullif(current_setting('app.workspace_id', true), '')::uuid` cho cả `USING` và `WITH CHECK`, bảng bật `ENABLE` và `FORCE ROW LEVEL SECURITY`.

Bảng `workspace`, `member` (Role, Scope) có `workspace_id`. FK ghép `(workspace_id, x_id)`. Hàm `_lookup` (`SECURITY DEFINER`) trả danh sách Workspace của một Account và số Workspace một Account sở hữu.

API: `POST /v1/workspaces` (tên; người tạo thành Member Role `OWNER`, Scope `{all}`; bị từ chối khi đã sở hữu 5 Workspace, BR-03), `GET /v1/me/workspaces`, `GET /v1/workspaces/{id}` (không phải Member trả 404, BR-04). Kiểm Member ở `workspace` đọc thẳng database của nó. Profile `local` seed idempotent một Account, một Workspace, một Owner.

## Mục tiêu học

- RLS dùng chung pool qua PgBouncer `transaction`: vì sao `set_config(..., true)` theo transaction thay vì theo session, `ScopedValue` mang Workspace, `FORCE` để chủ bảng cũng bị chặn.

## Tiêu chí nghiệm thu

- [x] `F1_1c_createWorkspaceMakesCreatorOwner`: 201 kèm `Location`; `GET /v1/me/workspaces` có Workspace mới với Role `OWNER`.
- [x] `BR03_sixthOwnedWorkspaceRejected`: Workspace thứ 6 trả Problem Details `code` riêng.
- [x] `BR04_otherWorkspaceIdReturns404`: Member của A đọc Workspace B trả 404, header thiếu, sai định dạng hoặc lặp cũng 404.
- [x] `N11_catalog…` (tầng 1): test chạy sau Flyway trên schema thật, đỏ khi một bảng có `workspace_id` thiếu `FORCE`, policy sai mẫu, FK không ghép `workspace_id`, hoặc `workspace_app` sở hữu bảng.
- [x] `N11_…` (tầng 2) qua PgBouncer: Workspace A rồi B trên cùng server connection không lẫn; ngoài transaction thấy 0 dòng; `WITH CHECK` chặn ghi Workspace khác; `nullif` với `''` trên connection từng đặt tham số (đóng điểm chưa xác minh).
- [x] Thiếu Workspace trong transaction cần nó thì ném exception; đổi Workspace giữa transaction bị từ chối.
- [x] Đóng điểm chưa xác minh "Hibernate 7 đã gắn connection lúc `afterBegin`", ghi kết quả vào ADR-0012 hoặc `db-migration.md`.
- [x] Profile `local` chạy hai lần không nhân dữ liệu seed.

## Quyết định (chủ repo duyệt 2026-11-30)

- **Role, Scope:** Role nằm ở bảng con `member_role`, FK ghép `(workspace_id, member_id)`; unique index một phần giữ tối đa một `OWNER` mỗi Workspace. Scope nằm trên `member` (boolean và `uuid[]`), vì ID Shop, Warehouse thuộc service khác nên không có FK.
- **"Không thuộc Workspace"** khai báo ở nơi gọi, bọc ngoài method `@Transactional`. Filter không gắn chế độ này cho cả request: quên khai báo thì có exception, không phải 0 dòng.
- **Lint SQL trong CI:** chưa thêm. Test catalog canh RLS. Xét lại khi có migration trên bảng đã có nhiều dữ liệu.
- **Thêm ngoài tiêu chí nghiệm thu:** chặn request đồng thời vượt BR-03 (bước 9); Workspace vào MDC và span theo arc42 8.2 (bước 11).
- Khóa của bảng `workspace` là cột `workspace_id`, không có thêm `id`, để mọi bảng theo Workspace dùng cùng một mẫu policy.
- `GET /v1/me/workspaces` lấy ID qua `_lookup`, rồi mỗi Workspace một transaction để đọc tên và Role (ADR-0010: `_lookup` chỉ trả ID hoặc số đếm).
- `POST /v1/workspaces` tự tạo Account nếu chưa có. Vượt BR-03 trả 409, `code` là `workspace-limit-reached`.
- Tên Workspace dài 1–100 ký tự sau khi bỏ khoảng trắng hai đầu (SRS chưa quy định).
- Chưa có cột trạng thái (xóa Workspace ở G4). Khi làm F1.1e, hàm đếm của BR-03 phải bỏ qua Workspace đã xóa. Cột `version` thêm ở ticket 05.
- **API bước 7 (chủ repo duyệt 2026-12-01):** danh sách trả `{"items": [...]}`, không trả mảng trần (quy ước chung ở [rest-api.md](../../../standards/rest-api.md)). `GET /v1/me/workspaces` chỉ đọc: chưa có Account thì trả danh sách rỗng, không tạo Account. Độ dài tên tính theo `String.length()` (đơn vị UTF-16) như `@Size`, nên một emoji thường tính là 2.

## Lộ trình

- [x] 1. Bảng `workspace`, `member`, `member_role` có RLS; test SQL tự gọi `set_config`, chưa dùng hook. Kiểm: `N11_…` qua PgBouncer trên cùng server connection (A rồi B, ngoài transaction, `WITH CHECK`, `nullif` với `''`, owner cũng bị lọc, FK ghép).
- [x] 2. Test catalog đọc `pg_class`, `pg_policy`, `pg_constraint`. Kiểm: `N11_catalog…` xanh; sửa hỏng tạm từng điều kiện thì đỏ.
- [x] 3. `CurrentWorkspace` bằng `ScopedValue`. Kiểm: test lồng nhau, thiếu context, "không thuộc Workspace", đổi giữa transaction bị từ chối.
- [x] 4. Hook `TransactionExecutionListener`; `GET /v1/me` khai báo "không thuộc Workspace". Kiểm: JPA và `JdbcClient` cùng thấy đúng Workspace qua PgBouncer, thiếu context ném exception, test cũ xanh; ghi kết quả vào ADR-0012.
- [x] 5. `set_config` lỗi trong `afterBegin` không rò connection. Kiểm: test tái hiện trước; sau khi sửa, số connection đang dùng của Hikari về 0.
- [x] 6. Hàm `SECURITY DEFINER` thuộc `workspace_lookup`. Kiểm: `workspace_app` gọi được, `PUBLIC` không; đúng chủ, có `search_path`; catalog kiểm thêm.
- [x] 7. `POST /v1/workspaces`, `GET /v1/me/workspaces`. Kiểm: `F1_1c_createWorkspaceMakesCreatorOwner`; tên sai trả 400.
- [x] 8. BR-03, lỗi nghiệp vụ có `code`. Kiểm: `BR03_sixthOwnedWorkspaceRejected`.
- [x] 9. Request đồng thời không vượt BR-03. Kiểm: đã có 4 Workspace, gửi nhiều request cùng lúc thì đúng một request 201, tổng là 5.
- [x] 10. Filter `X-Workspace-Id`, `GET /v1/workspaces/{id}`. Kiểm: `BR04_otherWorkspaceIdReturns404`, header thiếu, sai định dạng hoặc lặp trả 404; Member đúng Workspace nhận 200.
- [x] 11. Workspace vào MDC và span. Kiểm: log và span có đúng ID; request sau không mang ID cũ.
- [x] 12. Seed cho profile `local`. Kiểm: chạy hai lần vẫn một Account, một Workspace, một Owner.

## Kết quả

### Bước 1 (2026-11-30)

Commit `a027c66`. CI run 46457258448 xanh, image đã lên GHCR.

Claude làm cả bước theo yêu cầu của chủ repo: migration `V202611302000__create_workspace_and_member.sql`, sáu test trong `WorkspaceIsolationTests`, database `workspace_single` (`pool_size=1`) trong PgBouncer của test, và danh sách chủ bảng trong `MigrationPrivilegeTests`.

Chưa có migration: 6/6 test đỏ (`relation "workspace" does not exist`). Có migration: `./gradlew clean build --rerun-tasks` xanh, 65 test (59 cũ, 6 mới). Test so `pg_backend_pid()` để chắc chắn A và B dùng cùng server connection.

Điểm chưa xác minh về `nullif` đã đóng (PostgreSQL 18.7): session mới trả `NULL`; sau transaction có `set_config(..., true)` thì trả `''`.

Mỗi lần làm hỏng một điểm, đo trên bản sao repo với cùng câu SQL:

| Làm hỏng | Test đỏ |
|---|---|
| Bỏ toàn bộ RLS | 5/6; còn xanh là test FK ghép |
| Bỏ `FORCE` | `N11_tableOwnerIsAlsoFiltered` (`expected: 0 but was: 1`) |
| Bỏ `nullif` | `N11_outsideTransactionSeesNoRows`, `N11_settingBecomesEmptyStringAfterTransaction` (`invalid input syntax for type uuid: ""`) |
| `WITH CHECK (true)` | `N11_withCheckRejectsWritingAnotherWorkspace` |
| FK chỉ có `member_id` | `N11_memberRoleCannotReferenceMemberOfAnotherWorkspace` |
| `set_config(..., false)` | `N11_outsideTransactionSeesNoRows` (client sau đọc được dòng của A), `N11_settingBecomesEmptyStringAfterTransaction` |

Với `set_config(..., false)`, `N11_workspacesDoNotMixOnSameServerConnection` vẫn xanh vì B đặt lại giá trị trước khi đọc. Rò rỉ chỉ lộ khi client sau không đặt Workspace, nên cần cả hai test.

### Bước 2 (2026-11-30)

Commit `1a24c0a`. CI run 46458859222 xanh, image đã lên GHCR.

Claude làm cả bước theo yêu cầu của chủ repo: sáu test trong `RlsCatalogTests`. Test tự tìm bảng trong catalog và chỉ liệt kê ngoại lệ (`account`, `flyway_schema_history`), nên bảng mới bị kiểm mà không phải sửa test. Schema đã đúng nên test xanh ngay lần đầu; `./gradlew clean build --rerun-tasks` xanh, 71 test (65 cũ, 6 mới).

Policy so với chữ do `pg_get_expr` dựng lại trên PostgreSQL 18.7, không phải chữ trong migration. Nâng major PostgreSQL thì có thể phải cập nhật hằng số, sau khi so lại ý nghĩa.

Mỗi lần làm hỏng một điểm, đo trên bản sao repo bằng migration tạm hoặc sửa tạm `workspace-roles.sql` (tên test bỏ tiền tố `N11_catalog`):

| Làm hỏng | Test đỏ |
|---|---|
| `NO FORCE` trên `member` | `WorkspaceTablesEnableAndForceRls` |
| Policy `USING (true)`, hoặc thêm một policy `USING (true)` | `WorkspaceTablesHaveExactlyTheIsolationPolicy` |
| Thêm FK chỉ có `member_id` | `ForeignKeysToWorkspaceTablesPairWorkspaceId` |
| Bảng mới có `workspace_id`, không có RLS | `WorkspaceTablesEnableAndForceRls`, `WorkspaceTablesHaveExactlyTheIsolationPolicy` |
| Bảng mới không có `workspace_id` | `TableWithoutWorkspaceIdMustBeAllowed` |
| `workspace_app` sở hữu `member`, hoặc là thành viên của `workspace_owner` | `RuntimeRoleDoesNotOwnTables` |
| `workspace_app` có `BYPASSRLS`, hoặc là thành viên của `workspace_lookup` | `LoginRolesCannotBypassRls` |

Với role hiện tại, migration không chuyển được bảng sang `workspace_app` (`must be able to SET ROLE "workspace_app"`). Phải cấp thêm quyền trong `workspace-roles.sql` mới tạo được lỗi này. Test chỉ kiểm role trong Testcontainers; role trên lab kiểm ở ticket 06.

### Bước 3 (2026-12-01)

Commit `be07494`. Chủ repo làm 3.1–3.3 (khung class, 11 test, `ScopedValue`); Claude làm 3.4 (chặn đổi giữa transaction) theo yêu cầu, và thêm ký tự xuống dòng ở cuối `CurrentWorkspace.java`. CI run 46470960091 xanh, image đã lên GHCR.

| Giai đoạn | Kết quả của 11 test |
|---|---|
| Khung rỗng (đo trên bản sao repo) | 11 đỏ |
| Có `ScopedValue`, chưa kiểm transaction (code của chủ repo) | 2 đỏ: `N11_switchingWorkspaceInsideTransactionIsRejected`, `N11_leavingWorkspaceInsideTransactionIsRejected` |
| Có kiểm `isActualTransactionActive()` | 11 xanh |

`./gradlew clean build --rerun-tasks` xanh, 82 test (71 cũ, 11 mới). Chưa có code nào của app gọi `CurrentWorkspace`.

Chặn ở `CurrentWorkspace`, không ở hook: method `@Transactional` tham gia transaction có sẵn (`REQUIRED`) thì Spring không gọi `TransactionExecutionListener`. Luồng khác (executor) không kế thừa giá trị, nên đọc ở đó thì ném exception.

### Bước 4 (2026-12-01)

Commit `649199c`. Chủ repo làm cả bước: `WorkspaceTransactionListener`, bốn test trong `WorkspaceTransactionListenerTests`, và `callOutside` cho `GET /v1/me`. Sau review, Claude thêm chú thích và bỏ `public` ở class hook (chủ repo giao), không đổi logic. `./gradlew clean build --rerun-tasks` xanh, 86 test (82 cũ, 4 mới). CI run 46563295691 xanh, image đã lên GHCR.

Đóng điểm chưa xác minh của ADR-0012 (Boot 4.2.0, Spring 7.1.0, Hibernate 7.4.15): trong transaction của `JpaTransactionManager`, Hibernate và `JdbcClient` có cùng `pg_backend_pid()`, và cả hai chỉ thấy Workspace mà hook đặt ở `afterBegin`. Test chạy qua PgBouncer `transaction` với pool Hikari một connection, và cả transaction chỉ đọc cũng đạt. Chưa kiểm `DataSourceTransactionManager`.

Đo trên bản sao repo, cùng logic:

| Trạng thái | Kết quả |
|---|---|
| Chưa có hook | 4/4 test mới đỏ; ba test báo `new row violates row-level security policy` |
| Có hook, `GET /v1/me` chưa khai báo | 7/86 test đỏ, đều do `GET /v1/me` trả 500 |
| Bỏ kiểm ở `beforeBegin` (exception ném từ `afterBegin`) | Rò một connection (`expected: 0 but was: 1`) |
| `set_config(..., false)` | Transaction `callOutside` sau đó vẫn thấy dòng của A |
| Hook dùng `dataSource.getConnection()` | 4/4 test đỏ: chờ connection thứ hai rồi hết giờ; luồng giữ transaction dở nên các test sau báo `Cannot switch Workspace while a transaction is active` |

`set_config` lỗi trong `afterBegin` vẫn gây rò connection: xử lý ở bước 5.

### Bước 5 (2026-12-01)

Commit `b958980`. Claude làm cả bước (chủ repo giao): `WorkspaceTransactionListenerFailureTests` (4 test) và phần dọn trong hook. `./gradlew clean build --rerun-tasks` xanh, 90 test (86 cũ, 4 mới). CI run 46568929882 xanh, image đã lên GHCR. Trước khi sửa hook, 4/4 test mới đỏ.

Khi `set_config` lỗi ở `afterBegin`, hook ghi log ERROR, gọi `rollback(status)` của transaction manager, rồi ném lại lỗi gốc. Lỗi rollback chỉ được đính kèm (`addSuppressed`). Hook lấy transaction manager qua `ObjectProvider`; tiêm thẳng thì context không khởi động vì vòng phụ thuộc.

So bốn cách trên bản sao repo, với ba kiểu lỗi (lỗi Java, lỗi SQL, mất kết nối) và ba cách mở transaction (`REQUIRED`; `REQUIRES_NEW` trong transaction khác; `REQUIRED` trong method `SUPPORTS`). Body gọi `persist()` rồi trả `ok`:

| Cách | Body chạy | Kết quả |
|---|---|---|
| Ném lỗi, không dọn (bước 4) | Không | Lỗi Java và lỗi SQL: rò một connection mỗi lần; mọi luồng kết thúc rồi vẫn còn 6 connection đang mượn. Mất kết nối: không rò, vì Hikari loại connection hỏng. Với `REQUIRED`, luồng giữ transaction dở ở cả ba kiểu lỗi. Với `REQUIRES_NEW` (đo bằng lỗi SQL), code của transaction ngoài chạy nhầm trên connection của transaction trong (`25P02`) |
| Nuốt lỗi, `setRollbackOnly()` | Có | Sạch, nhưng lỗi Java và lỗi SQL vẫn trả `ok` trong khi **không lưu gì** |
| Nuốt lỗi, synchronization ném lại ở `beforeCommit` | Có | Sạch, nơi gọi thấy lỗi, nhưng code nghiệp vụ đã chạy khi chưa có Workspace |
| **Rollback trong hook rồi ném lại (đã chọn)** | Không | Sạch ở cả chín trường hợp; transaction ngoài commit được |

Đánh đổi: hook rollback thì Spring khôi phục phần bên ngoài một lần; hook ném lỗi thì Spring khôi phục lần nữa. Vì vậy, với `REQUIRES_NEW` và `SUPPORTS` bên ngoài, nơi gọi nhận `IllegalStateException` của lần hai thay cho lỗi gốc. Lỗi gốc nằm trong log của hook. Code hiện tại chưa dùng hai kiểu này.

Test bắt được cả năm cách cố ý làm hỏng: bỏ `rollback`, thay bằng `setRollbackOnly()`, chỉ ném lỗi lúc commit, để lỗi rollback che lỗi gốc, và tiêm thẳng transaction manager.

Driver PostgreSQL gửi `BEGIN` cùng câu lệnh đầu tiên. Đo qua PgBouncer với `pool_size=1`: client A chỉ gọi `setAutoCommit(false)` thì client B vẫn chạy được; A chạy một câu rồi thì B phải chờ. Câu đầu tiên thường là `set_config`, nên sự cố DB hoặc PgBouncer hết server connection dễ lộ ra ở đó.

### Bước 6 (2026-12-01)

Commit `673c160`. Claude làm cả bước (chủ repo giao): migration `V202612011030__create_workspace_lookup_functions.sql`, ba test trong `WorkspaceLookupTests`, hai test thêm vào `RlsCatalogTests`. Chưa có migration: 5/5 test mới đỏ. Có migration: `./gradlew clean build --rerun-tasks` xanh, 95 test (90 cũ, 5 mới). CI run 46596027721 xanh, image đã lên GHCR.

- Hai hàm: `lookup_workspace_ids(uuid)` trả `SETOF uuid`, `lookup_owned_workspace_count(uuid)` trả `bigint`. Cả hai thuộc `workspace_lookup`, có `search_path = public, pg_temp`; `PUBLIC` không gọi được, `workspace_app` gọi được. Chưa có code Java nào gọi hai hàm này.
- Hàm không biết ai đang đăng nhập: bước 7 phải lấy Account từ token, không nhận `accountId` từ request.
- `BYPASSRLS` không thay cho `GRANT`: `workspace_lookup` được cấp `SELECT` đúng ba cột của `member` và ba cột của `member_role`. Quyền `CREATE` trên schema `public` chỉ được cấp trong lúc migration.
- Test catalog so đúng danh sách hàm `SECURITY DEFINER`, nên thêm hàm mà chưa sửa danh sách thì test đỏ. Test kiểm kiểu trả về; nội dung trả về phải xem khi review.
- Hàm "Workspace có dữ liệu" (spec G1) thêm khi có job cần dùng.

Mỗi lần làm hỏng một điểm của migration, đo trên bản sao repo (chạy `WorkspaceLookupTests`, `RlsCatalogTests`, `MigrationPrivilegeTests`):

| Làm hỏng | Kết quả |
|---|---|
| Bỏ `GRANT SELECT` | 4 đỏ; gọi hàm báo `permission denied for table member` |
| Bỏ `GRANT CREATE` | Migration lỗi `permission denied for schema public` |
| Bỏ `SET ROLE workspace_lookup` (hàm thuộc `workspace_owner`) | 4 đỏ; không có lỗi SQL, hàm trả 0 dòng và đếm ra 0 (BR-03 sẽ không chặn ai) |
| Bỏ `SECURITY DEFINER` | 4 đỏ; hàm trả 0 dòng và đếm ra 0 |
| Bỏ điều kiện `role = 'OWNER'` | `BR03_lookupCountsOnlyOwnedWorkspaces` (`expected: 1L but was: 3L`) |
| `GRANT SELECT` cả bảng `member` | Chỉ test catalog đỏ |
| Bỏ `SET search_path` | Chỉ test catalog đỏ |
| Bỏ `REVOKE EXECUTE ... FROM PUBLIC` | Chỉ test catalog đỏ |
| Bỏ `REVOKE CREATE` | Chỉ test catalog đỏ |
| Bỏ `SET ROLE workspace_owner` ở cuối | Chỉ test catalog đỏ: `REVOKE CREATE` chỉ cảnh báo `no privileges could be revoked`, quyền còn nguyên |
| Dùng `RESET ROLE` thay `SET ROLE workspace_owner`, hoặc kết thúc file khi vẫn là `workspace_lookup` (đã `REVOKE CREATE`) | Không test nào đỏ. Migration tạm chạy ngay sau đó vẫn tạo bảng thuộc `workspace_owner`: Flyway 12.11 khôi phục role giữa các migration |

### Bước 7 (2026-12-01)

Commit `4f1e1be` (chung cho bước 7 và 8). Chủ repo làm phần A (tạo Workspace) và khai báo ba truy vấn trong `WorkspaceRepository`, đổi tên `findWorkspace` thành `findById`. Claude viết `WorkspaceApiTests` (13 ca) và, theo yêu cầu, phần cài đặt ba truy vấn trong `JpaWorkspaceRepository`, B2 (`findMine`) và B3 (API `GET`). Chưa có code: 13/13 ca đỏ (hai API trả 404). Có code: `./gradlew clean build --rerun-tasks` xanh, 108 test (95 cũ, 13 mới).

- **Tạo:** sinh ID Workspace, gọi `CurrentWorkspace.callIn`, rồi mở một transaction cho Account (nếu chưa có), Workspace, Member và Role `OWNER`. Dùng `TransactionTemplate`, vì `@Transactional` mở transaction trước khi vào method, tức là trước `callIn`.
- **Liệt kê:** một transaction `callOutside` lấy ID qua `lookup_workspace_ids`, rồi mỗi Workspace một transaction `callIn` để đọc tên và Role dưới RLS (N + 1 transaction). Workspace hoặc Member bị xóa giữa hai giai đoạn thì bị bỏ qua; chưa có test cho trường hợp này.
- Account lấy từ `sub` của token. `TokenIdentity` giữ luật 403 khi thiếu `sub` hoặc `email`, dùng chung cho ba API.
- `persist()` thay cho `save()`: entity có ID gán sẵn và chưa có `@Version`, nên `save()` sẽ gọi `merge()`. Chưa đo cách dùng `merge()`.
- `Location` trỏ tới `GET /v1/workspaces/{id}`, có ở bước 10; tới lúc đó địa chỉ này trả 404.

Mỗi lần làm hỏng một điểm, chạy 13 ca của `WorkspaceApiTests` trên bản sao repo. Ba dòng đầu đo với code cuối cùng. Các dòng sau đo với bản mẫu trước đó: cùng cách ánh xạ và luồng xử lý, khác ở chú thích, tên method, vài getter, cột `created_at` (bản cuối không ánh xạ) và cách viết `TokenIdentity`.

| Làm hỏng | Kết quả |
|---|---|
| Thêm `@Transactional` lên `create()` | 5 đỏ; tạo Workspace trả 500, `No Workspace declared` |
| Đọc tên và Role trong `callOutside` (`findOne`) | 2 đỏ; không có lỗi SQL, danh sách rỗng |
| `getRoles()` trả thẳng collection của Hibernate | 2 đỏ; `GET` trả 500, `Failed to write request` |
| Tạo Workspace trong `callOutside` | 5 đỏ; 500, `new row violates row-level security policy` |
| Tạo Account trong transaction riêng | Chỉ `F1_1c_failedCreationLeavesNothingBehind` đỏ (`expected: 0 but was: 1`): Account còn lại dù tạo Workspace lỗi |
| Bỏ `strip()` trong request | 2 đỏ; tên 100 ký tự kèm khoảng trắng bị 400, tên chỉ có khoảng trắng thành 500 |
| Bỏ `@Pattern` | 2 đỏ (NUL, surrogate lẻ); log có lỗi PostgreSQL `invalid byte sequence for encoding` |
| Bỏ `@Enumerated(EnumType.STRING)` | 13 đỏ; context không khởi động, cột là `text` nhưng Hibernate cần `smallint` |
| Bỏ `name = "workspace_id"` ở `Member.workspaceId` | Context không khởi động: `@JoinColumn` không tìm thấy cột `workspace_id` |
| Bỏ `@JoinColumn` của `workspace_id` | 5 đỏ; 500, `new row violates row-level security policy` |

### Bước 8 (2026-12-01)

Commit `4f1e1be` (chung cho bước 7 và 8). Claude làm cả bước (chủ repo giao), theo phương án khuyến nghị trong bài: `application` ném `WorkspaceLimitReachedException` (Java thuần), `ApiExceptionHandler` đổi thành 409 bằng `ProblemCode`; đã sửa `rest-api.md` theo cách này. Test: `WorkspaceLimitTests` (2 ca). Chưa có code: 2/2 đỏ (`expected: 409 but was: 201`). Có code: `./gradlew clean build --rerun-tasks` xanh, 110 test (108 cũ, 2 mới).

Số Workspace sở hữu lấy từ `lookup_owned_workspace_count`, trong cùng transaction với lệnh tạo. Request đồng thời vẫn có thể vượt giới hạn: bước 9.

Mỗi lần làm hỏng một điểm, chạy `WorkspaceLimitTests` trên bản sao repo có cùng code:

| Làm hỏng | Kết quả |
|---|---|
| Đếm bằng JPQL trên `Member` thay cho hàm `_lookup` | 2 đỏ; Workspace thứ 6 trả 201, không có lỗi SQL: RLS chỉ cho thấy Workspace mới, chưa có Member nào, nên luôn đếm ra 0 |
| Đếm mọi Workspace mà Account là Member | `BR03_onlyOwnedWorkspacesOfCallerCount` đỏ (`expected: 201 but was: 409`) |
| Bỏ `@ExceptionHandler` | 2 đỏ; 500, log ERROR `Unhandled exception` |
| Bỏ `@ExceptionHandler`, đặt `@ResponseStatus(CONFLICT)` lên exception | 2 đỏ; vẫn 500, vì handler của `Exception` xử lý trước |

### Bước 9 (2026-12-02)

Commit `955a66f`, CI xanh (`check`, `dependency-graph`, `image / publish`, `migration-guard`). Chủ repo viết code; Claude viết `WorkspaceLimitConcurrencyTests` (2 ca, mỗi ca 10 lượt, mỗi lượt 8 request `POST /v1/workspaces` qua cổng thật, cùng xuất phát bằng `CyclicBarrier`). Chưa có code: 2/2 đỏ; có lượt 8 request đều 201 và Account sở hữu 12 Workspace (đã có 4), có lượt chưa có Account mà sở hữu 8. Có code: `./gradlew clean build --rerun-tasks` xanh, 112 test (110 cũ, 2 mới); mọi lượt đều `201=1 409=7` (đã có 4) và `201=5 409=3` (chưa có Account), tổng sở hữu 5.

- `AccountRepository.lockById` với `@Lock(PESSIMISTIC_WRITE)`; Hibernate 7.4 sinh `for no key update of a1_0`. Gọi ngay sau `me()`, trước `countOwnedByAccountId`, trong cùng transaction.
- Khóa và đếm là hai câu SQL: ở READ COMMITTED, câu đếm bắt đầu sau khi có khóa nên thấy Workspace request trước vừa commit.
- Chưa có Account: các request chờ nhau ở `INSERT … ON CONFLICT DO NOTHING` trong `me()`, rồi lần lượt lấy khóa.
- Chưa đặt `lock_timeout` cho câu khóa; ảnh hưởng lên Hikari pool khi một Account gửi dồn nhiều request **chưa đo**.

Mỗi lần làm hỏng một điểm, chạy `WorkspaceLimitConcurrencyTests` trên bản sao repo có cùng code:

| Làm hỏng | Kết quả |
|---|---|
| Bỏ `lockById` | 2 đỏ |
| Đếm trước, khóa sau | 2 đỏ; có lượt 7, có lượt 12 Workspace |
| Bỏ `lockById`, gộp khóa và đếm: `select lookup_owned_workspace_count(id) from account where id = ? for no key update` | 2 đỏ: snapshot của câu lấy trước khi chờ khóa, hàm `STABLE` dùng snapshot đó |
| Bỏ `lockById`, `synchronized` trên `create()` | 2 xanh, nhưng chỉ đúng trong một JVM |

So hai mức khóa (test tạm, transaction 1 giữ khóa dòng Account, transaction 2 thêm Member của Account đó vào Workspace khác, `lock_timeout` 1 giây): `FOR UPDATE` thì transaction 2 lỗi `55P03 canceling statement due to lock timeout` (FK cần `FOR KEY SHARE`); `FOR NO KEY UPDATE` thì `INSERT` chạy ngay.

### Bước 10 (2026-12-03)

Commit `3cd6983`, CI xanh (`check`, `dependency-graph`, `image / publish`, `migration-guard`, CodeQL). Chủ repo làm phần 1 (service: `isMember`, `findById`, tách `read`) và khung filter; Claude, theo yêu cầu, làm nốt filter, phần `SecurityConfig` và controller. Claude viết `WorkspaceAccessTests` (11 ca, trong đó một probe dưới `/v1/test/current-workspace` chỉ trả Workspace mà filter đã khai báo). Chưa có code: 9/11 đỏ (chưa có API; 404 mặc định của Spring có đường dẫn trong `detail` nên các body 404 khác nhau). Có code: `./gradlew clean build --rerun-tasks` xanh, 123 test (112 cũ, 11 mới).

- Filter đứng sau `AuthorizationFilter`, áp cho mọi `/v1/**` trừ `/v1/me`, `/v1/me/workspaces`, `/v1/workspaces` (so theo đường dẫn, không theo method). Header phải có đúng một giá trị là UUID; người gọi phải là Member (kiểm thẳng DB trong `callIn(header)`). Hợp lệ thì `CurrentWorkspace.callIn` bọc phần còn lại của request.
- Mọi 404 (không phải Member, Workspace không tồn tại, header thiếu, rỗng, không phải UUID, `a,b`, lặp) dùng chung `workspaceNotFound()`: body giống hệt nhau trừ `traceId`. Lỗi trong filter đi qua `HandlerExceptionResolver` để có Problem Details và `traceId`.
- `GET /v1/workspaces/{id}` đọc trong Workspace của filter, không tự `callIn`: header A, đường dẫn B thì RLS trả 0 dòng, ra cùng 404.
- Mỗi request trong Workspace tốn thêm một transaction để kiểm Member. Các service khác sẽ dựng `MemberContext` từ bản sao topic trong bộ nhớ (ADR-0008), không truy vấn DB.

Mỗi lần làm hỏng một điểm, chạy `WorkspaceAccessTests`, `ProblemDetailsTests`, `WorkspaceApiTests`, `MeApiTests` (35 test) trên bản sao repo có cùng code:

| Làm hỏng | Kết quả |
|---|---|
| Đặt filter trước `BearerTokenAuthenticationFilter` | `missingTokenReturns401BeforeWorkspaceCheck` đỏ (`expected: 401 but was: 404`) |
| Bỏ kiểm Member trong filter | Chỉ probe đỏ (`expected: 404 but was: 200`): `GET /v1/workspaces/{id}` vẫn 404 vì service tự kiểm Member, che mất lỗi |
| Đọc header bằng `getHeader` (giá trị đầu) | Ca "lặp header, cùng giá trị" đỏ (`expected: 404 but was: 200`) |
| Ghi method vào ngoại lệ (`GET /v1/me`…) | `wrongMethodReturns405ProblemWithAllow` đỏ (`expected: 405 but was: 404`) |
| Ném `workspaceNotFound()` thẳng từ filter | 11 đỏ: exception thoát khỏi filter, không được đổi thành Problem Details |

### Bước 11 (2026-12-03)

Commit `b36779a`, CI xanh (`check`, `dependency-graph`, `image / publish`, `migration-guard`, CodeQL). Claude làm cả bước (chủ repo giao) và viết `WorkspaceObservabilityTests` (5 ca, MockMvc nên mọi request chạy trên cùng luồng test). Chưa có code: 2/5 đỏ (log không có `workspace_id`, span HTTP không có attribute). Có code: `./gradlew clean build --rerun-tasks` xanh, 128 test (123 cũ, 5 mới).

- `WorkspaceHeaderFilter`, sau khi kiểm Member: `addHighCardinalityKeyValue("workspace_id", …)` lên context observation HTTP (lấy bằng `ServerHttpObservationFilter.findObservationContext`), và `MDC.putCloseable("workspace_id", …)` bọc phần còn lại của request.
- Lệch `observability.md` (baggage), đã ghi lý do vào chuẩn: baggage mở trong chain của Spring Security làm Workspace rò sang request sau. Span JDBC chưa mang `workspace_id`.

Mỗi lần làm hỏng một điểm, chạy `WorkspaceObservabilityTests` (và `PrometheusMetricsTests` cho hai dòng cuối) trên bản sao repo:

| Làm hỏng | Kết quả |
|---|---|
| Dùng baggage: `tracer.createBaggageInScope("workspace_id", id)` cùng `correlation.fields` và `tag-fields` | 3 đỏ: log của request sau, log sau request bị từ chối, span HTTP của request sau đều mang ID cũ |
| Như trên, thêm `management.observations.enable.spring.security: false` | 5 xanh: lỗi rò do scope lệch thứ tự với observation của Security |
| Như dòng 1, chuyển filter ra sau chain bằng `FilterRegistrationBean` (order -99) | Context test RANDOM_PORT không khởi động: bean filter tạo lúc Tomcat khởi động, kéo `DataSource` lên trước khi Testcontainers cấp URL |
| `MDC.put` không gỡ | `N12_nextRequestOnSameThreadDoesNotCarryPreviousWorkspaceId` đỏ |
| `addLowCardinalityKeyValue` | `N12_workspaceIdIsNotAMetricLabel` đỏ: `workspace_id` thành nhãn của `http.server.requests` |

### Bước 12 (2026-12-03)

Commit `e9f5f67`, CI xanh (`check`, `dependency-graph`, `image / publish`, `migration-guard`, "Push on main"). Claude làm cả bước (chủ repo giao): `application-local.yaml` (`sub`, email, tên Workspace của dev) và `adapter/in/seed/LocalSeed.java` (`ApplicationRunner`, `@Profile("local & !migrate")`). Claude viết `LocalSeedTests` (2 ca) và thêm ca `local,migrate` vào `MigrateProfileTests`. Chưa có code: 2/2 ca của `LocalSeedTests` đỏ (`[Account dev] Expected size: 1 but was: 0`). Có code: `./gradlew clean build --rerun-tasks` xanh, 131 test (128 cũ, 3 mới).

- Seed gọi `WorkspaceService.create` như API (tạo Account nếu chưa có, RLS, khóa BR-03), không `INSERT` tay. Idempotent bằng `findMine(subject)`: Account dev đã là Member của Workspace nào thì bỏ qua.
- Chỉ an toàn khi chạy một instance: hai instance khởi động cùng lúc có thể cùng thấy rỗng và cùng tạo. Profile `local` chỉ dùng trên Mac.
- Chưa chạy được bằng `bootRun`: compose chưa có database `workspace`, realm chưa có user dev có `sub` trùng `commerce-hub.local-seed.subject`. Việc này tách riêng (đề xuất session "Compose: database workspace và user dev cho seed local").

Mỗi lần làm hỏng một điểm, chạy `LocalSeedTests` và `MigrateProfileTests` trên bản sao repo:

| Làm hỏng | Kết quả |
|---|---|
| `@Profile("local")` (bỏ `!migrate`) | `localMigrateProfileDoesNotSeed` đỏ: seed chạy trong lần migrate, pool Hikari đã mở |
| Bỏ kiểm `findMine` | `localSeedRunsAgainWithoutDuplicating` đỏ: Account dev là Member của 3 Workspace |

### Review kết ticket (2026-12-03)

Commit `154169c`, CI xanh (`check`, `dependency-graph`, `image / publish`, `migration-guard`, "Push on main"). Review `f8aca83..e9f5f67` (skill `code-review`, mức high) ra 4 điểm. Claude sửa cả bốn theo yêu cầu của chủ repo, trừ điểm 2. `./gradlew clean build --rerun-tasks` xanh, 132 test (131 cũ, 1 mới).

| Điểm | Xử lý |
|---|---|
| DB lỗi lúc filter kiểm Member: exception thoát khỏi filter, rơi xuống `/error` của Boot (không Problem Details, không `traceId`, không log ERROR của `ApiExceptionHandler`) | Đã sửa: bắt `RuntimeException` của `isMember`, chuyển cho `HandlerExceptionResolver` như 404. Test `BR04_databaseErrorDuringMemberCheckReturns500Problem` (`WorkspaceHeaderFilterFailureTests`) đỏ trước khi sửa (`Request failed unexpectedly: CannotCreateTransactionException`) |
| `UUID.fromString` chấp nhận dạng không chuẩn như `1-1-1-1-1` | Để nguyên: vẫn phải qua kiểm Member, và dạng ngắn chỉ ứng với UUID có nhiều số 0 ở đầu mỗi nhóm, khác UUIDv7 do service sinh |
| `LocalSeedTests` gọi lại mọi `ApplicationRunner` | Đã sửa: chỉ gọi runner seed |
| Tên test thiếu mã yêu cầu | Đổi thành `BR04_missingTokenReturns401BeforeWorkspaceCheck`. Test seed giữ tên: story 118 của spec không có mã SRS |

Nếu resolver không xử lý được exception, filter ném lại thay vì `sendError(404)` như trước, để không giấu lỗi.

## Bài học

- RLS không tự an toàn: mỗi lớp có một cách làm hỏng **không báo lỗi**. Thiếu `FORCE` thì chủ bảng thấy hết; `set_config(..., false)` thì Workspace rò sang client sau trên cùng server connection của PgBouncer; hàm `SECURITY DEFINER` sai chủ thì đếm ra 0 và BR-03 không chặn ai. Vì vậy cần test catalog (tầng 1) cùng test qua PgBouncer (tầng 2), và mỗi điểm đều được làm hỏng thử để thấy test đỏ.
- Chỗ đã vấp: `@Transactional` mở transaction trước khi vào thân method, nên phải khai báo Workspace bọc ngoài (`TransactionTemplate` trong `callIn`). `afterBegin` ném exception thì Spring không trả connection. Baggage mở trong chain Spring Security rò sang request sau, nên đổi sang MDC cộng attribute high cardinality. Lỗi trong filter không tới `@RestControllerAdvice`: đã sót đường DB lỗi tới lúc review.
- Câu chuyện kể khi phỏng vấn: **vấn đề** là cô lập dữ liệu nhiều tenant trên schema chung, chạy qua PgBouncer `transaction`, và giới hạn 5 Workspace khi có request đồng thời. **Cách làm** là `ScopedValue` cộng `TransactionExecutionListener` đặt `set_config(..., true)` ở đầu transaction; policy `nullif` ở cả `USING` và `WITH CHECK`; khóa dòng Account bằng `FOR NO KEY UPDATE` trước khi đếm. **Số đo**: 8 request đồng thời trước khi sửa tạo tới 12 Workspace, sau khi sửa mọi lượt đúng `201=1 409=7`; 132 test xanh, và mỗi điểm RLS cố ý làm hỏng đều có test đỏ đúng chỗ (bảng ở bước 1, 2, 6).
