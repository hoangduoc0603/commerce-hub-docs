# 33: Short order và Oversell (BR-19, N5)

Status: ready-for-human
Gộp vào: case 3 ([learning-plan](../../../learning-plan.md), 2026-12-09). Chủ repo viết phần lõi; khung do Claude làm. Ticket này chỉ còn là tài liệu tham khảo.
Blocked by: 32
Repos: services/inventory, services/order, docs
Spec: [G1](../spec.md), mục "Short order", "`order`" (nhập `ShortOrderChanged`), story 77–79, 82, 86

## Mô tả

Giữ tồn làm Available của item đã khai báo âm thì gắn cờ Short order cho Order đó, bút toán `caused_oversell = true`. Item chưa khai báo thì không gắn cờ, không tính Oversell. Khai báo lần đầu mà Available âm thì gắn cờ cho mọi Order có Reservation mở trên item đó, không tính Oversell. Gỡ cờ khi mọi item liên quan của Order ≥ 0. Mỗi lần cờ đổi, `inventory` phát `ShortOrderChanged` lên `inventory.short-orders` (key `orderId`, version `stateVersion`); `order` nhận (guard `stateVersion`) và đặt cờ. Metric Oversell (N5) đếm từ bút toán `caused_oversell`.

## Mục tiêu học

- Trạng thái suy ra gửi ngược qua event: cờ do `inventory` quyết, `order` chỉ hiển thị; version để cờ cũ không ghi đè cờ mới.

## Tiêu chí nghiệm thu

- [ ] `BR19_lastUnitSoldTwice`: hai đơn từ hai Shop cùng mua món cuối → Available −1, đúng một đơn Short order, Oversell tăng 1.
- [ ] Item chưa khai báo: không cờ, không Oversell.
- [ ] Khai báo lần đầu âm: mọi Order đang giữ có cờ, Oversell không tăng.
- [ ] Điều chỉnh tăng tồn về ≥ 0: cờ gỡ, `order` nhận `short=false`.
- [ ] `ShortOrderChanged` cũ đến sau không ghi đè.
- [ ] Bộ lọc Short order của ticket 24 đúng.
