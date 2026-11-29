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
