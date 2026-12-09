# 29: `order`: bản sao Mapping và phát nhu cầu tồn (BR-16)

Status: ready-for-agent
Đổi 2026-12-09: Claude làm khi case cần đầu vào thật ([learning-plan](../../../learning-plan.md)); không còn là ticket học của chủ repo.
Blocked by: 23, 28
Repos: services/order, docs
Spec: [G1](../spec.md), mục "`order`" (nhập `ListingMappingChanged`), "Danh mục event" (`OrderStockDemandChanged`), story 65–66, 93

## Mô tả

`order` giữ bản sao `listing_mapping` (một dòng cho mỗi Listing kể cả chưa ghép, `mapping_version`) từ `catalog.listing-mappings`. Nhập `ChannelOrderSynced` đọc Mapping `FOR SHARE` để gắn `masterSkuId` vào dòng; dòng chưa ghép là Unmapped line (cờ trên Order). Nhập `ListingMappingChanged` (`FOR UPDATE`, guard `mappingVersion`) tính lại các Order đang mở có dòng của Listing đó.

Khi nhu cầu tồn của Order đổi thì tăng `orderVersion` và phát `OrderStockDemandChanged` lên `order.stock-demands` (key `orderId`): `lines[]` (`orderLineId`, `masterSkuId` có thể null, `quantity` = đặt − đã hủy, 0 khi Order `Cancelled`). Mang trạng thái đích của cả Order, không mang delta.

## Mục tiêu học

- Event mang trạng thái đích thay vì delta: consumer tự tính chênh lệch nên event trùng, mất hay đến lại đều tự khớp; khóa đọc `FOR SHARE` với bản sao.

## Tiêu chí nghiệm thu

- [ ] Đơn về khi Listing đã ghép: dòng có `masterSkuId`, phát `OrderStockDemandChanged`.
- [ ] Ghép sau khi đơn về: Unmapped line được gắn Master SKU, phát event với `orderVersion` tăng (BR-16).
- [ ] Bỏ ghép: dòng trở lại Unmapped line, event có `masterSkuId` null.
- [ ] Hủy một phần và hủy cả Order cho `quantity` đúng.
- [ ] Event không đổi nhu cầu (ví dụ chỉ đổi trạng thái giao) thì không phát.
- [ ] Bộ lọc "có Unmapped line" của ticket 24 đúng.
