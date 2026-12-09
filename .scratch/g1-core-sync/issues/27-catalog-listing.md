# 27: `catalog`: nhận Listing (F3.2a)

Status: ready-for-agent
Đổi 2026-12-09: Claude làm khi case cần đầu vào thật ([learning-plan](../../../learning-plan.md)); không còn là ticket học của chủ repo.
Blocked by: 21, 26
Repos: services/catalog, docs
Spec: [G1](../spec.md), mục "`catalog` (JPA)" (dòng `listing`), story 51, 64

## Mô tả

Consumer `channel.listings`: upsert `listing` từ `ChannelListingSynced` bằng native query có version guard `channelUpdateTime` (≥), một transaction mỗi event, DLT như ticket 23. `Removed` đổi trạng thái "Đã gỡ khỏi sàn". API `/v1/listings`: lọc theo Shop, lọc chưa ghép, số đếm chưa ghép.

## Mục tiêu học

- Upsert có điều kiện trong service JPA: `INSERT … ON CONFLICT DO UPDATE … WHERE` bằng native query, vì sao không đọc-rồi-ghi bằng entity khi consumer chạy đồng thời.

## Tiêu chí nghiệm thu

- [ ] JSON mẫu (có trường lạ) tạo Listing; event cũ hơn bị bỏ.
- [ ] Hai event cùng Listing đồng thời không lỗi trùng khóa, bản mới hơn thắng.
- [ ] `Removed` đổi trạng thái, Listing vẫn đọc được.
- [ ] Danh sách chưa ghép lọc theo Shop; số đếm đúng.
