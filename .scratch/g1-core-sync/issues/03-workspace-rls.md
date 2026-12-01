# 03: `workspace`: hook RLS, tạo và đọc Workspace (F1.1c, BR-03, BR-04, N11)

Status: ready-for-human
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

- [ ] `F1_1c_createWorkspaceMakesCreatorOwner`: 201 kèm `Location`; `GET /v1/me/workspaces` có Workspace mới với Role `OWNER`.
- [ ] `BR03_sixthOwnedWorkspaceRejected`: Workspace thứ 6 trả Problem Details `code` riêng.
- [ ] `BR04_otherWorkspaceIdReturns404`: Member của A đọc Workspace B trả 404, header thiếu, sai định dạng hoặc lặp cũng 404.
- [ ] `N11_catalog…` (tầng 1): test chạy sau Flyway trên schema thật, đỏ khi một bảng có `workspace_id` thiếu `FORCE`, policy sai mẫu, FK không ghép `workspace_id`, hoặc `workspace_app` sở hữu bảng.
- [ ] `N11_…` (tầng 2) qua PgBouncer: Workspace A rồi B trên cùng server connection không lẫn; ngoài transaction thấy 0 dòng; `WITH CHECK` chặn ghi Workspace khác; `nullif` với `''` trên connection từng đặt tham số (đóng điểm chưa xác minh).
- [ ] Thiếu Workspace trong transaction cần nó thì ném exception; đổi Workspace giữa transaction bị từ chối.
- [ ] Đóng điểm chưa xác minh "Hibernate 7 đã gắn connection lúc `afterBegin`", ghi kết quả vào ADR-0012 hoặc `db-migration.md`.
- [ ] Profile `local` chạy hai lần không nhân dữ liệu seed.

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

## Lộ trình

- [x] 1. Bảng `workspace`, `member`, `member_role` có RLS; test SQL tự gọi `set_config`, chưa dùng hook. Kiểm: `N11_…` qua PgBouncer trên cùng server connection (A rồi B, ngoài transaction, `WITH CHECK`, `nullif` với `''`, owner cũng bị lọc, FK ghép).
- [x] 2. Test catalog đọc `pg_class`, `pg_policy`, `pg_constraint`. Kiểm: `N11_catalog…` xanh; sửa hỏng tạm từng điều kiện thì đỏ.
- [x] 3. `CurrentWorkspace` bằng `ScopedValue`. Kiểm: test lồng nhau, thiếu context, "không thuộc Workspace", đổi giữa transaction bị từ chối.
- [x] 4. Hook `TransactionExecutionListener`; `GET /v1/me` khai báo "không thuộc Workspace". Kiểm: JPA và `JdbcClient` cùng thấy đúng Workspace qua PgBouncer, thiếu context ném exception, test cũ xanh; ghi kết quả vào ADR-0012.
- [ ] 5. `set_config` lỗi trong `afterBegin` không rò connection. Kiểm: test tái hiện trước; sau khi sửa, số connection đang dùng của Hikari về 0.
- [ ] 6. Hàm `SECURITY DEFINER` thuộc `workspace_lookup`. Kiểm: `workspace_app` gọi được, `PUBLIC` không; đúng chủ, có `search_path`; catalog kiểm thêm.
- [ ] 7. `POST /v1/workspaces`, `GET /v1/me/workspaces`. Kiểm: `F1_1c_createWorkspaceMakesCreatorOwner`; tên sai trả 400.
- [ ] 8. BR-03, lỗi nghiệp vụ có `code`. Kiểm: `BR03_sixthOwnedWorkspaceRejected`.
- [ ] 9. Request đồng thời không vượt BR-03. Kiểm: đã có 4 Workspace, gửi nhiều request cùng lúc thì đúng một request 201, tổng là 5.
- [ ] 10. Filter `X-Workspace-Id`, `GET /v1/workspaces/{id}`. Kiểm: `BR04_otherWorkspaceIdReturns404`, header thiếu, sai định dạng hoặc lặp trả 404; Member đúng Workspace nhận 200.
- [ ] 11. Workspace vào MDC và span. Kiểm: log và span có đúng ID; request sau không mang ID cũ.
- [ ] 12. Seed cho profile `local`. Kiểm: chạy hai lần vẫn một Account, một Workspace, một Owner.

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

Commit `649199c`. Chủ repo làm cả bước: `WorkspaceTransactionListener`, bốn test trong `WorkspaceTransactionListenerTests`, và `callOutside` cho `GET /v1/me`. Sau review, Claude thêm chú thích và bỏ `public` ở class hook (chủ repo giao), không đổi logic. `./gradlew clean build --rerun-tasks` xanh, 86 test (82 cũ, 4 mới).

Đóng điểm chưa xác minh của ADR-0012 (Boot 4.2.0, Spring 7.1.0, Hibernate 7.4.15): trong transaction của `JpaTransactionManager`, Hibernate và `JdbcClient` có cùng `pg_backend_pid()`, và cả hai chỉ thấy Workspace mà hook đặt ở `afterBegin`. Test chạy qua PgBouncer `transaction` với pool Hikari một connection, và cả transaction chỉ đọc cũng đạt. Chưa kiểm `DataSourceTransactionManager`.

Đo trên bản sao repo, cùng logic:

| Trạng thái | Kết quả |
|---|---|
| Chưa có hook | 4/4 test mới đỏ; ba test báo `new row violates row-level security policy` |
| Có hook, `GET /v1/me` chưa khai báo | 7/86 test đỏ, đều do `GET /v1/me` trả 500 |
| Bỏ kiểm ở `beforeBegin` (exception ném từ `afterBegin`) | Rò một connection (`expected: 0 but was: 1`) |
| `set_config(..., false)` | Transaction `callOutside` sau đó vẫn thấy dòng của A |
| Hook dùng `dataSource.getConnection()` | 4/4 test đỏ: chờ connection thứ hai rồi hết giờ; luồng giữ transaction dở nên các test sau báo `Cannot switch Workspace while a transaction is active` |

Còn lại: `set_config` lỗi trong `afterBegin` vẫn gây rò connection, xử lý ở bước 5.
