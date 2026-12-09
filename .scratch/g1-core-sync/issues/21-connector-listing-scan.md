# 21: Quét Listing hằng ngày (F3.2a)

Status: ready-for-agent
Đổi 2026-12-09: Claude làm khi case cần đầu vào thật ([learning-plan](../../../learning-plan.md)); không còn là ticket học của chủ repo.
Blocked by: 19
Repos: services/channel-connector, docs
Spec: [G1](../spec.md), mục "LISTING", story 50–51

## Mô tả

Việc `LISTING`: mỗi ngày quét toàn bộ Listing của Shop bằng `get_item_list` (`offset`) và `get_model_list`; lần đầu chạy ngay khi kết nối. Không checkpoint, không dựa vào AS-10. Phát `ChannelListingSynced` lên `channel.listings` (key `listingId`, version `channelUpdateTime`) cho mọi Listing quét được. Listing đã biết mà không có trong một lần quét trọn vẹn thì phát `status` `Removed`; lần quét dở dang (lỗi giữa chừng) không được sinh `Removed`. `GET /v1/shops` có thời điểm quét Listing xong gần nhất.

## Mục tiêu học

- Đối soát bằng quét toàn bộ: chỉ suy ra "đã gỡ" từ một lần quét trọn vẹn, vì sao quét dở thì không kết luận gì.

## Tiêu chí nghiệm thu

- [ ] `F3_2a_fullScanPublishesEveryListing`: mỗi biến thể một event, đúng `listingId` UUIDv5.
- [ ] Listing bị xóa trên sàn giả thì lần quét kế phát `Removed`.
- [ ] Quét lỗi giữa chừng không phát `Removed` nào.
- [ ] Lease và backoff áp như việc `ORDER`.
