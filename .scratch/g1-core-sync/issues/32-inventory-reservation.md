# 32: Giữ và nhả tồn (F4.2a, F4.2b, BR-18, BR-20, ADR-0007)

Status: ready-for-human
Gộp vào: case 3 ([learning-plan](../../../learning-plan.md), 2026-12-09). Chủ repo viết phần lõi; khung do Claude làm. Ticket này chỉ còn là tài liệu tham khảo.
Blocked by: 29, 31
Repos: services/inventory, docs
Spec: [G1](../spec.md), mục "Xử lý `OrderStockDemandChanged`", "Khóa", story 76, 80–81

## Mô tả

Consumer `order.stock-demands`. Một transaction mỗi event; bỏ qua nếu `orderVersion` ≤ bản đã áp (`order_inventory_state`). Delta = đích − Reservation hiện có cho từng dòng. `reservation` (`Open`/`Released`/`Consumed`, unique `(order_line_id) WHERE status = 'Open'`). Tự khớp: hủy một phần, bỏ ghép (`masterSkuId` null), ghép lại sang SKU khác, hủy đến trước khi tạo. Mọi thay đổi là bút toán.

Khóa: READ COMMITTED với `SELECT … FOR UPDATE`; mọi luồng khóa `stock_item` theo `(master_sku_id, warehouse_id)` theo thứ tự cố định rồi `order_inventory_state` theo `order_id`; đọc lại Available sau khi khóa. Không dùng `@Version` hay `WHERE available >= :q`. Reservation luôn được tạo kể cả khi Available âm.

## Mục tiêu học

- Khóa bi quan và race: thứ tự khóa cố định để tránh deadlock, đọc lại sau khi khóa, vì sao ở đây không dùng optimistic lock.

## Tiêu chí nghiệm thu

- [ ] `BR18_reservesOnFirstSightIncludingPendingPayment`.
- [ ] `BR20_duplicateDemandNeverReservesMore`: cùng event gửi ba lần, event cũ đến sau, Reservation không đổi.
- [ ] `F4_2b_partialCancelReleases`, `F4_2b_cancelBeforeCreate`: Order tạo ở `Cancelled` không có Reservation.
- [ ] Bỏ ghép nhả Reservation; ghép sang SKU khác chuyển Reservation.
- [ ] `F4_2a_concurrentOrdersOnSameSku`: nhiều luồng song song trên các SKU giao nhau không deadlock, tổng đúng.
- [ ] Reservation vẫn tạo khi Available âm.
