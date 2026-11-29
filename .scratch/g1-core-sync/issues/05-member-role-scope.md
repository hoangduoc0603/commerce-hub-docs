# 05: Đổi Role và Scope của Member (F1.2a, F1.2b)

Status: ready-for-human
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

- [ ] `F1_2a_ownerChangesMemberRoles`: `PUT` với `If-Match` đúng trả 200 kèm `ETag` mới.
- [ ] Thiếu `If-Match` trả 428; `If-Match` cũ trả 412.
- [ ] Member không phải Owner gọi `PUT` trả 404.
- [ ] Scope `{all:false, ids:[…]}` lưu và đọc lại đúng.
- [ ] `rest-api.md` có mục `ETag`/`If-Match`.
