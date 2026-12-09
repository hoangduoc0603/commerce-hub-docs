# 31: `inventory`: khai báo tồn và sổ cái (F4.1a, F4.1b, F4.3a, BR-17, BR-28)

Status: ready-for-human
Gộp vào: case 3 ([learning-plan](../../../learning-plan.md), 2026-12-09). Chủ repo viết phần lõi; khung do Claude làm. Ticket này chỉ còn là tài liệu tham khảo.
Blocked by: 16
Repos: services/inventory, docs
Spec: [G1](../spec.md), mục "`inventory`", story 71–75, 83–84

## Mô tả

Service `inventory` (JdbcClient), mang hook RLS và bản sao Member theo ADR của ticket 16. Bảng `stock_item` (On hand, tổng reserved, `declared`; tạo bằng `INSERT … ON CONFLICT DO NOTHING`), `ledger_entry` chỉ thêm (`idempotency_key` unique `(workspace_id, idempotency_key)`, người thực hiện, lý do). Warehouse mặc định `v5(workspaceId, "default-warehouse")`, tạo khi lần đầu cần (BR-17).

"Đặt số tồn" là CAS theo `expectedOnHand` (lệch trả 409 kèm số hiện tại). "Điều chỉnh" là delta. Lý do bắt buộc (kiểm kê, nhập hàng, hư hỏng, khác; "Lấy từ sàn" chỉ service account). `Idempotency-Key` lưu trong `ledger_entry`, cùng transaction với bút toán; trùng key trả lại bút toán cũ. Khóa `stock_item` bằng `SELECT … FOR UPDATE`. API `/v1/stock-items` (danh sách On hand, Reservation, Available; lọc Available < 0; `?masterSkuIds=`), lịch sử bút toán của một SKU lọc theo thời gian và loại. Quyền: Owner, Quản lý, Kho.

## Mục tiêu học

- Sổ cái chỉ thêm: số dư là kết quả của bút toán, sửa sai bằng bút toán đối ứng, idempotency key nằm trong chính bút toán.

## Tiêu chí nghiệm thu

- [ ] `F4_1b_setStockRejectsStaleExpectedOnHand`: một "Điều chỉnh" chen giữa lúc mở form và lúc lưu "Đặt số tồn" → 409 kèm số hiện tại (bản thay AC của SRS, spec mục "AC của SRS áp dụng thế nào ở G1").
- [ ] `F4_1a_…`: bấm lưu hai lần cùng key chỉ một bút toán.
- [ ] `BR17_defaultWarehouseCreatedOnce`; hai request đồng thời lần đầu không lỗi.
- [ ] `BR28_…`: không có đường sửa hay xóa bút toán; số dư bằng tổng bút toán.
- [ ] `F4_3a_ledgerHistoryFilters`.
- [ ] Vận hành, Kế toán gọi khai báo tồn trả 404.
