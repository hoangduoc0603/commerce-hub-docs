# 22: `gitops` của connector và màn Shop

Status: ready-for-agent
Đổi 2026-12-09: phần UI tạm dừng; phần gitops Claude làm khi case cần ([ADR-0021](../../../adr/0021-learn-by-technical-case-not-by-ticket.md)).
Blocked by: 12, 15, 18
Repos: gitops, frontend/seller-web, docs
Spec: [G1](../spec.md), story 37, 47

## Mô tả

`gitops`: DB `channel_connector` và role (gồm `_lookup` cho `claim_due_syncs`), keyset Tink trong Sealed Secret, `KafkaTopic` `channel.orders`, `channel.listings` (delete 7 ngày) và DLT nếu có consumer, values. Cấu hình base URL và khóa App của sim.

`seller-web`: danh sách Shop (trạng thái, tiến độ "Đang đồng bộ dữ liệu cũ" kèm độ trễ), nút kết nối Shopee, trang `/w/{workspaceId}/shops/callback` gọi callback qua BFF.

## Tiêu chí nghiệm thu

- [ ] Trên lab: kết nối Shop của sim từ `seller-web`, Shop `Active`.
- [ ] Token trong DB là ciphertext.
- [ ] Khi ticket 20 và 21 đã push: event có trên `channel.orders` và `channel.listings`, tiến độ hiện trên màn Shop.
