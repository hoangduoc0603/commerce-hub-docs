# 30: `gitops` của `catalog`, màn Master SKU và Listing

Status: ready-for-agent
Đổi 2026-12-09: phần UI tạm dừng; phần gitops Claude làm khi case cần ([ADR-0021](../../../adr/0021-learn-by-technical-case-not-by-ticket.md)).
Blocked by: 25, 28
Repos: gitops, frontend/seller-web, docs
Spec: [G1](../spec.md), story 58–66

## Mô tả

`gitops`: DB `catalog` (extension `pg_trgm`), role, `KafkaTopic` `catalog.listing-mappings` (compact) và DLT của consumer `channel.listings`, values; DLT của consumer Mapping ở `order`. `seller-web`: Master SKU (danh sách, tìm, tạo, sửa, archive), Listing chưa ghép (lọc Shop, số đếm trên menu), ghép, bỏ ghép.

## Tiêu chí nghiệm thu

- [ ] Trên lab: Listing của sim hiện ở màn chưa ghép; tạo Master SKU cùng `seller_sku` thì tự ghép.
- [ ] Ghép tay một Listing có đơn đang mở: dòng đơn hết Unmapped trên màn đơn.
