# 24: Danh sách đơn gộp (F5.1a)

Status: ready-for-agent
Đổi 2026-12-09: Claude làm khi case cần đầu vào thật ([learning-plan](../../../learning-plan.md)); không còn là ticket học của chủ repo.
Blocked by: 23
Repos: services/order, docs
Spec: [G1](../spec.md), mục "REST" (cursor), "`order`", story 87–90

## Mô tả

`GET /v1/orders`: cursor keyset theo thời gian tạo và `id` (base64url của `{v:1,k:[…,id]}`, hỏng trả 400, `limit` mặc định 50, tối đa 200). Lọc theo trạng thái chuẩn hóa, Shop, sàn, khoảng thời gian tạo, cờ Short order, cờ có Unmapped line, cờ có yêu cầu hủy; tìm theo mã đơn sàn. Chỉ trả Order của Shop trong Scope. Endpoint số đếm theo trạng thái. Index phù hợp cho truy vấn keyset.

## Mục tiêu học

- Phân trang keyset: vì sao `OFFSET` trùng và sót khi dữ liệu đổi, index ghép cho điều kiện `(created_at, id) < (?, ?)`, cursor có version.

## Tiêu chí nghiệm thu

- [ ] `F5_1a_cursorNoDuplicateOrGapWhileInserting`: chèn đơn mới giữa hai trang không gây trùng hay sót.
- [ ] Mỗi bộ lọc có test; tìm theo mã đơn sàn.
- [ ] Vận hành có Scope hai Shop chỉ thấy đơn của hai Shop đó (F1.2b).
- [ ] Cursor hỏng trả 400; `limit` > 200 bị chặn.
- [ ] `EXPLAIN` truy vấn trang kế dùng index (ghi vào bản ghi).
- [ ] `rest-api.md` có mục cursor keyset.
