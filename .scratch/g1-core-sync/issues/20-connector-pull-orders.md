# 20: Kéo Order từ Shopee (F2.4a, F5.2b, F5.2c, BR-32, BR-33)

Status: ready-for-human
Gộp vào: case 2 ([learning-plan](../../../learning-plan.md), 2026-12-09). Chủ repo viết phần lõi; khung do Claude làm. Ticket này chỉ còn là tài liệu tham khảo.
Blocked by: 19
Repos: services/channel-connector, docs
Spec: [G1](../spec.md), mục "Checkpoint", "ORDER", "Ánh xạ trạng thái", "ID", story 46–49, 52–54, 57

## Mô tả

Việc `ORDER` chu kỳ 5 phút có jitter. Kết nối lần đầu đặt checkpoint `now − 30 ngày`; mỗi đoạn xong thì `next_run_at = now` cho tới khi đuổi kịp. Checkpoint là `time_to` theo đồng hồ connector; cửa sổ kế bắt đầu từ `checkpoint − 10 phút`; cửa sổ dài cắt đoạn 1 ngày, luôn ≤ 15 ngày; chỉ dời sau khi mọi trang của cửa sổ đã được Kafka ack (`acks=all`). Chi tiết lấy theo lô 50 đơn.

Adapter Shopee ánh xạ trạng thái sang trạng thái chuẩn hóa theo SRS mục 4.1, luôn đi theo sàn kể cả đi lùi (BR-32); `IN_CANCEL` giữ trạng thái trước và bật `cancellationRequested`; trạng thái lạ thì `status` null và tăng `channel_status_unmapped_total{marketplace,status}` (BR-33). Phát `ChannelOrderSynced` lên `channel.orders` (key `orderId`), `syncSource` `Backfill` khi còn tụt lại, `Poll` khi đã đuổi kịp.

ID UUIDv5 (ADR-0009): `orderId = v5(shopId, mã đơn)`, `listingId = v5(shopId, mã sản phẩm, mã biến thể)`, `orderLineId = v5(orderId, listingId)`. Ghi namespace và 2–3 cặp mẫu vào ADR-0009. `GET /v1/shops` trả độ trễ checkpoint của `ORDER` làm tiến độ (F2.4a). Metric độ trễ checkpoint lớn nhất.

## Mục tiêu học

- Đồng bộ at-least-once bằng checkpoint: chỉ dời checkpoint sau ack, cửa sổ chồng lấn, kéo lại thay vì bỏ sót.

## Tiêu chí nghiệm thu

- [ ] `F2_4a_backfills30Days`: Shop mới kéo đủ đơn cập nhật trong 30 ngày, cắt đoạn 1 ngày.
- [ ] `F2_4a_resumesAfterCrashWithoutGapOrDuplicate`: dừng giữa cửa sổ (lỗi Kafka giả) rồi chạy tiếp: mọi đơn có mặt, checkpoint không dời trước ack.
- [ ] `F5_2b_overlapsTenMinutes`: cửa sổ kế bắt đầu từ `checkpoint − 10 phút`.
- [ ] Không gọi sàn với khoảng > 15 ngày hoặc > 50 đơn một lô.
- [ ] `BR32_…` đi lùi theo sàn; `BR33_…` trạng thái lạ: `status` null, metric tăng.
- [ ] UUIDv5 khớp cặp mẫu trong ADR-0009.
- [ ] Payload `ChannelOrderSynced` (có `recipient`) không ra log.
