# 36: F3.3c: job tạo Master SKU hàng loạt từ Listing

Status: ready-for-human
Hoãn tới: sau case 9 (saga), theo [learning-plan](../../../learning-plan.md) 2026-12-09.
Blocked by: 28
Repos: services/catalog, docs
Spec: [G1](../spec.md), mục "F3.3c", story 67, 69

## Mô tả

`POST /v1/master-skus/imports` với danh sách Listing chưa ghép (cần quyền tạo Master SKU). Bảng job và từng mục; job chạy nền, có tiến độ, thành công một phần, chạy lại riêng phần lỗi. Gom theo `seller_sku` chuẩn hóa: mỗi nhóm một Master SKU. Listing không có `seller_sku` được liệt kê lại, không tạo. Master SKU do job tạo không tự ghép lúc tạo; job ghép ở bước cuối của mỗi mục (để ticket 37 chen bước khai báo tồn vào giữa mà không sinh Short order giả).

## Mục tiêu học

- Job dài thành công một phần: trạng thái từng mục, chạy lại idempotent, vì sao không gói cả lô trong một transaction.

## Tiêu chí nghiệm thu

- [ ] `F3_3c_groupsBySellerSku`: hai Shop Shopee `seller_sku="AO-01"` và `"ao-01 "` → một Master SKU `AO-01` ghép với cả hai Listing (bản thay AC của SRS).
- [ ] Listing không `seller_sku` nằm trong danh sách trả lại.
- [ ] Một mục lỗi không làm hỏng mục khác; chạy lại chỉ xử lý mục lỗi, không tạo trùng.
- [ ] Tiến độ đọc được qua API.
