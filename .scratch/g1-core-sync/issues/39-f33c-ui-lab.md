# 39: Màn tạo hàng loạt và kiểm F3.3c trên lab

Status: ready-for-agent
Hoãn tới: sau case 9 (saga), theo [learning-plan](../../../learning-plan.md) 2026-12-09.
Blocked by: 35, 37
Repos: frontend/seller-web, gitops, docs
Spec: [G1](../spec.md), story 67–69

## Mô tả

`seller-web`: chọn nhiều Listing chưa ghép → tạo Master SKU hàng loạt, tùy chọn lấy tồn từ sàn (ẩn với Member không có quyền khai báo tồn), màn tiến độ, chạy lại phần lỗi. Cấu hình secret client credentials của `catalog` trên lab.

## Tiêu chí nghiệm thu

- [ ] Trên lab: hai Shop của sim với `AO-01` (12) và `ao-01 ` (9) → một Master SKU, On hand 9.
- [ ] Trace của job có span gọi `inventory`.
