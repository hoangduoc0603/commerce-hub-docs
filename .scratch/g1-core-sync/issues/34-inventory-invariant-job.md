# 34: Job kiểm bất biến sổ cái (BR-29)

Status: ready-for-human
Gộp vào: case 3 ([learning-plan](../../../learning-plan.md), 2026-12-09). Chủ repo viết phần lõi; khung do Claude làm. Ticket này chỉ còn là tài liệu tham khảo.
Blocked by: 32
Repos: services/inventory, docs
Spec: [G1](../spec.md), mục "BR-29", Testing Decisions (inventory), story 85

## Mô tả

Job 5 phút, từng Workspace một (danh sách qua `_lookup`), transaction `REPEATABLE READ READ ONLY`: so On hand và tổng reserved của mỗi `stock_item` với tổng bút toán và Reservation `Open`. Lệch thì xuất `inventory_invariant_violations` và log (không PII), không tự sửa. Property test bằng jqwik trên PostgreSQL thật: chuỗi thao tác ngẫu nhiên (đặt số, điều chỉnh, nhu cầu tồn trùng, hủy, bỏ ghép) giữ bất biến.

## Mục tiêu học

- Property-based testing cho bất biến nghiệp vụ: sinh chuỗi thao tác ngẫu nhiên, seed để tái hiện, thu nhỏ ca lỗi.

## Tiêu chí nghiệm thu

- [ ] `BR29_invariantHoldsForRandomOperations`: jqwik 100 lần thử, có seed, chạy trên PostgreSQL qua PgBouncer.
- [ ] Sửa tay một số dư trong test: job tăng `inventory_invariant_violations`.
- [ ] Job đọc snapshot nhất quán (không thấy nửa transaction).
- [ ] Job không ghi gì.
