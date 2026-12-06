# 05: Đổi Role và Scope của Member (F1.2a, F1.2b)

Status: resolved
Blocked by: 03
Repos: services/workspace, docs
Spec: [G1](../spec.md), story 22–25, mục "`workspace` (JPA)"
Yêu cầu: F1.2a, F1.2b

## Mô tả

`GET /v1/workspaces/{id}/members` trả danh sách Member kèm `ETag` mạnh `"<version>"` cho từng Member. `PUT /v1/workspaces/{id}/members/{accountId}` đổi Role (`OWNER`, `MANAGER`, `OPERATOR`, `WAREHOUSE_KEEPER`, `ACCOUNTANT`, nhiều Role thì hợp quyền) và Scope (`shopScope`, `warehouseScope` dạng `{all, ids}`); chỉ Owner gọi được, bắt buộc `If-Match`: thiếu trả 428, lệch trả 412. Không phải Owner thì 404 như không phải Member.

Thêm Member ở G1 chỉ qua fixture của test, dùng cùng đường ghi với API (lời mời ở G2). Gỡ Member, luật Quản lý không đụng Owner, luật còn ít nhất một Owner: G2.

## Mục tiêu học

- Optimistic concurrency qua HTTP: `ETag` từ cột `version`, `If-Match`, 428 và 412, khác gì với `@Version` của JPA.

## Tiêu chí nghiệm thu

- [x] `F1_2a_ownerChangesMemberRoles`: `PUT` với `If-Match` đúng trả 200 kèm `ETag` mới.
- [x] Thiếu `If-Match` trả 428; `If-Match` cũ trả 412.
- [x] Member không phải Owner gọi `PUT` trả 404.
- [x] Scope `{all:false, ids:[…]}` lưu và đọc lại đúng.
- [x] `rest-api.md` có mục `ETag`/`If-Match`.

## Quyết định (chủ repo duyệt 2026-12-03)

- **Thêm Member cho test:** method `addMember(workspaceId, accountId, roles, scopes)` ở tầng `application`, không có HTTP. Fixture của test gọi method này, để ticket 07 phát `MemberChanged` ở cùng một chỗ; lời mời ở G2 dùng lại. Đã loại phương án `PUT` tự tạo Member khi chưa có: cần `If-None-Match: *`, và thành "mời" mà không cần người được mời đồng ý.
- **`GET /v1/workspaces/{id}/members`:** mọi Member đọc được (F1.2a chỉ giới hạn việc đổi). Trả `{"items": [{accountId, roles, shopScope: {all, ids}, warehouseScope: {all, ids}, version}]}`; `version` là số, ETag tương ứng là `"<version>"`. Header `ETag` chỉ có một cho cả response, nên version của từng Member nằm trong body. Chưa trả email (G2, cùng giao diện Member). Đã loại field `etag` chứa sẵn chuỗi có ngoặc kép: khó đọc, lệch `memberVersion` dạng số của ticket 07.
- **Role `OWNER`:** ở G1, `PUT` không gán và không gỡ `OWNER`. Body làm đổi trạng thái `OWNER` của Member đích thì trả 409 `owner-role-immutable`. Lý do: DB chỉ cho một `OWNER` mỗi Workspace (gán cho người thứ hai thành 500), và luật "còn ít nhất một Owner" ở G2 (Owner tự gỡ thì Workspace không còn ai quản trị). Owner vẫn thêm, bớt Role khác cho mình.
- **`If-Match`:** `*` xử lý như thiếu header, trả 428 (lệch RFC 9110 có chủ đích: `*` không mang version nên không chặn được lost update). ETag yếu hoặc sai định dạng không bao giờ khớp, trả 412 (`If-Match` so sánh mạnh). Danh sách nhiều ETag khớp nếu có một giá trị trùng.
- **Thứ tự lỗi:** 404 (không phải Owner, Member đích không có) đứng trước 428 và 412 (RFC 9110 §13.2.1). 400 của body sai đứng trước tất cả, vì Spring validate trước khi vào controller; chấp nhận được vì người gửi đã là Member nên không lộ gì thêm.
- **Hai `PUT` chen nhau:** so `If-Match` tường minh trong code (412 cho client giữ bản cũ), và `@Version` của JPA bịt khe giữa lúc so và lúc ghi; `ObjectOptimisticLockingFailureException` thành 412. Đã loại một câu native `UPDATE … WHERE version = :ifMatch` (Role ở bảng con nên phải viết tay hai câu, mất phần học `@Version`) và `SELECT … FOR UPDATE` (giữ khóa trong khi xung đột hiếm).

## Lộ trình

- [x] 1. (Claude) Mục `ETag`/`If-Match` trong `rest-api.md`: RFC 9110, RFC 6585, class `ETag` của Spring. Kiểm: chủ repo duyệt checklist.
- [x] 2. (Claude làm hộ) Migration `version bigint NOT NULL DEFAULT 0` trên `member`; `Member` có `@Version` và ánh xạ `shop_scope_ids`, `warehouse_scope_ids`. Kiểm: `./gradlew check` xanh (`ddl-auto=validate`, catalog RLS); Member có sẵn trước migration ra `version` 0.
- [x] 3. (Claude làm hộ) `addMember` ở tầng `application`, `GET /v1/workspaces/{id}/members`. Kiểm: `F1_2a_listsMembersWithVersion`; Workspace khác trả 404.
- [x] 4. (Claude làm hộ) `PUT /v1/workspaces/{id}/members/{accountId}`: thay Role và Scope, chỉ Owner, trả `ETag`. Kiểm: `F1_2a_ownerChangesMemberRoles` (200, `ETag` mới); Scope `{all:false, ids}` đọc lại đúng; không phải Owner 404; đổi `OWNER` 409; `all:true` kèm `ids` 400.
- [x] 5. (Claude làm hộ) `If-Match` bắt buộc: thiếu trả 428, cũ trả 412. Kiểm: `F1_2a_missingIfMatchReturns428`, `F1_2a_staleIfMatchReturns412`; 404 đứng trước 428.
- [x] 6. (Claude làm hộ) Hai `PUT` chen nhau: `ObjectOptimisticLockingFailureException` thành 412. Kiểm: test đồng thời ra một 200, một 412; bỏ `@Version` thì cả hai 200.

## Kết quả

### Bước 2 (2026-12-03)

- `V202612032200__add_member_version.sql`: `ALTER TABLE member ADD COLUMN version bigint NOT NULL DEFAULT 0`. `Member`: `@Version long version`, `List<UUID> shopScopeIds`, `warehouseScopeIds` (Hibernate 7.4 tự ánh xạ `List<UUID>` sang `uuid[]`, không cần `@JdbcTypeCode`: bỏ annotation thì validate và test vẫn xanh), getter trả bản sao.
- Test mới: `MemberVersionMigrationTests` (test nâng cấp: migrate tới `202612031000`, chèn Member, migrate tiếp, `version = 0` và `NOT NULL`), `MemberMappingTests` (thuộc tính `@Version`, Owner mới version 0, Scope `{all:false, ids}` đọc lại đúng thứ tự, Scope `{all}` ra danh sách rỗng). Trước code: 5/5 đỏ (`column "version" does not exist`, `UnknownPathException`). Sau: `./gradlew check` 166 test xanh.
- Bỏ `DEFAULT 0`: test nâng cấp đỏ với `column "version" of relation "member" contains null values`.
- Đo trên `postgres:18.7`, bảng 100.000 dòng: `ADD COLUMN … NOT NULL DEFAULT 0` giữ `AccessExclusiveLock` trong transaction, `pg_relation_filenode` không đổi (không viết lại bảng), `attmissingval = {0}`.

### Bước 3 (2026-12-04)

- Mới: `domain/Scope` (record, compact constructor bỏ ID trùng giữ thứ tự, `all:true` kèm ID thì `IllegalArgumentException`), `MemberService` (`add` tự khai báo Workspace, `list` đọc Workspace trước để trả 404 khi khác Workspace của header), `MemberController` (`GET /v1/workspaces/{id}/members`, `{"items": [...]}`, Scope ghi thẳng record domain). Sửa: `Member.owner` dùng `Scope.ALL`, thêm `Member.join` (ít nhất một Role, không `OWNER`), getter `getShopScope`/`getWarehouseScope` thay hai getter ID của bước 2; port và JPA có `addMember`, `findMembers` (`left join fetch m.roles`, sắp theo `id`).
- Test mới: `MemberApiTests` (4), `ScopeTests` (4). Trước code: không biên dịch (`cannot find symbol: MemberService, Scope`). Sau: `./gradlew check` 174 test xanh. Bình có hai Role vẫn ra đúng một phần tử: Hibernate 7.4 tự bỏ dòng lặp của `join fetch`.

### Bước 4 (2026-12-06)

- Mới: `PUT /v1/workspaces/{id}/members/{accountId}` (`ChangeMemberRequest`, `ScopeRequest` với `@AssertTrue isIdsEmptyWhenAll`, `ResponseEntity.ok().eTag(...)`), `MemberService.change` (người gọi không phải Owner hoặc Member đích không có: cùng 404), `OwnerRoleImmutableException` → 409 `owner-role-immutable`, `Member.change`/`isOwner`, port `flush()`.
- Test mới: `MemberChangeApiTests` (7). Trước code: 6/7 đỏ với 404 (chưa có route; `F1_2a_nonOwnerGets404` xanh sẵn vì cũng 404). Sau: `./gradlew check` 181 test xanh.
- Đo (log `org.hibernate.SQL`): chỉ đổi Role thì Hibernate 7.4 vẫn chạy `update member set version=? where id=? and version=?` kèm `insert into member_role`; body trùng trạng thái thì không có `UPDATE`. Đổi `retainAll` thành `clear()` thì body trùng trạng thái ra `ETag "1"` thay vì `"0"`, dù không dòng `member_role` nào bị xóa hay thêm. Ghi vào `rest-api.md`.

### Bước 5 (2026-12-06)

- Mới: `IfMatchHeader` (đọc từng dòng thô bằng `ETag.parse`; `*` hoặc thiếu thành `null`; chỉ tag mạnh dạng chuẩn tắc tối đa 18 chữ số), `PreconditionRequiredException` → 428, `PreconditionFailedException` → 412 (`about:blank`, không `code`). `MemberService.change` nhận `Set<Long> expectedVersions`, kiểm sau 404, trước 409.
- Test mới trong `MemberChangeApiTests` (6, tổng 13): thiếu và `*` ra 428; tag cũ ra 412 mà không mất thay đổi trước; `W/"0"`, `0`, `"0`, `"00"`, `"+0"`, 20 chữ số, chuỗi rỗng đều ra 412; danh sách tag và nhiều dòng header khớp khi có một tag trùng; 404 trước 428/412; 428/412 trước 409. Trước code: 4 đỏ (200 hoặc 409). Sau: `./gradlew check` 187 test xanh.
- `"99999999999999999999"` ra 412, không 500: regex giới hạn 18 chữ số (`rest-api.md` sửa từ 19).

### Bước 6 (2026-12-06)

- `ApiExceptionHandler`: handler 412 nhận thêm `ObjectOptimisticLockingFailureException`, cùng body với `If-Match` cũ.
- Test mới: `MemberChangeConcurrencyTests` (Tomcat thật, qua PgBouncer). Một connection riêng giữ `SELECT … FOR UPDATE` trên dòng `member`; hai `PUT` cùng `If-Match: "0"` đọc xong, qua phép so, rồi cùng chờ ở `UPDATE`; thấy hai khóa chờ trong `pg_locks` thì nhả. Trước code: `[200, 500]`, log ERROR `Unhandled exception ObjectOptimisticLockingFailureException`. Sau: `[200, 412]`, `./gradlew check` 188 test xanh.
- Bỏ `@Version` (đo 3/3 lần): `[200, 200]`, Bình còn Role `[MANAGER, ACCOUNTANT]` dù một request gửi `MANAGER`, request kia gửi `ACCOUNTANT`. Role ở bảng con nên hai lần ghi trộn vào nhau, Scope theo request ghi sau, version vẫn 0.

### Review kết ticket (2026-12-06)

Commit `f6c0864` (`services/workspace`), CI xanh (`check`, `dependency-graph`, `image / publish`, `migration-guard`, CodeQL, "Push on main"). Review toàn bộ thay đổi chưa commit so với `be68064` (skill `code-review`, mức high) ra 3 điểm, đều nhỏ, đã sửa cả ba. `./gradlew clean build --rerun-tasks` xanh, 188 test.

| Điểm | Xử lý |
|---|---|
| Handler đổi mọi `ObjectOptimisticLockingFailureException` thành 412 mà không log: sau này entity có `@Version` bị ghi từ request không có `If-Match` (job, POST) cũng ra 412, và lần thua race không để lại dấu vết | Đã sửa: tách handler riêng, log INFO `Concurrent write lost entity=…`; comment ghi rõ handler chỉ đúng khi mọi thao tác ghi entity có `@Version` đi kèm `If-Match` |
| Log `Member changed` ghi cả khi body trùng trạng thái, không có `UPDATE` | Đã sửa: log `Member change … version=<trước>-><sau>` |
| Test đồng thời đếm mọi khóa đang chờ trong DB (`pg_locks where not granted`): khóa chờ của connection khác làm test nhả sớm, đi sai nhánh mà vẫn xanh | Đã sửa: đếm `pg_stat_activity` có `wait_event_type = 'Lock'` và query `update member …`. Không dùng `pg_blocking_pids(locker)` như review gợi ý: request thứ hai chờ request thứ nhất (khóa tuple), không chờ thẳng locker |

## Bài học

- `If-Match` và `@Version` làm hai việc khác nhau: `If-Match` chặn client giữ bản cũ (khe tính bằng phút, giữa lúc mở form và lúc lưu); `@Version` chặn hai request chen nhau trong server (khe tính bằng mili giây, giữa lúc so và lúc ghi). Thiếu một trong hai vẫn có lost update. 404 phải đứng trước 428/412 (RFC 9110 §13.2.1), nên controller chỉ đổi cú pháp header, quyết định 428/412 nằm ở service sau khi kiểm quyền.
- Chỗ đã vấp: `clear()` rồi `addAll()` trên collection của Hibernate làm version tăng dù không có gì đổi, phải dùng `retainAll` rồi `addAll`. Không `flush()` thì response mang version cũ. Test đồng thời kiểu "gửi cùng lúc rồi trông may rủi" có thể xanh cả khi thiếu `@Version`; phải giữ khóa dòng bằng `FOR UPDATE` để ép hai request cùng dừng ở `UPDATE`.
- Câu chuyện kể khi phỏng vấn: **vấn đề** là hai người cùng sửa quyền một Member thì thay đổi của người lưu trước mất mà không ai biết. **Cách làm** là ETag mạnh từ cột `version`, `If-Match` bắt buộc (thiếu 428, cũ 412, so sánh mạnh theo chuỗi), và `@Version` của JPA bịt khe giữa lúc so và lúc ghi. **Số đo**: bỏ `@Version` thì hai `PUT` chen nhau cùng ra 200 và Member còn Role `[MANAGER, ACCOUNTANT]`, trạng thái không ai gửi, vì Role ở bảng con nên hai lần ghi trộn vào nhau; có `@Version` thì luôn một 200, một 412. Chỉ đổi Role (bảng con) Hibernate 7.4 vẫn `UPDATE member set version=…`; 188 test xanh.
