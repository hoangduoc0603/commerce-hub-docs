# 14: `marketplace-sim`: Listing, vòng đời đơn, API lấy đơn (SIM-07, SIM-08)

Status: ready-for-agent
Đổi 2026-12-09: Claude làm khi case cần ([learning-plan](../../../learning-plan.md) mục "Việc nền của Claude"); 40 rút gọn thành smoke bằng script.
Blocked by: 13
Repos: simulators/marketplace-sim, docs
Spec: [G1](../spec.md), story 100–102

## Mô tả

`get_item_list` (phân trang `offset`), `get_model_list`, `get_order_list` (khoảng tối đa 15 ngày, lọc `update_time`), `get_order_detail` (tối đa 50 đơn, field `warning` khi quá tải). Vòng đời đơn theo SRS mục 4.1: luồng duyệt COD, `PENDING` chỉ trả khi `request_order_status_pending=true`, đơn chưa thanh toán tự hủy theo AS-03, `IN_CANCEL`. Admin API: seed Listing, tạo đơn, chuyển trạng thái (thanh toán, hủy, duyệt COD), xóa Listing.

## Tiêu chí nghiệm thu

- [ ] `SIM07_…`, `SIM08_…` trong bộ test tuân thủ.
- [ ] Khoảng thời gian > 15 ngày bị từ chối đúng mã lỗi; > 50 đơn bị từ chối.
- [ ] Đóng điểm chưa xác minh `get_order_list` và `get_item_list` (đọc tài liệu bằng trình duyệt tích hợp, ghi nguồn và ngày tra).
- [ ] Đơn đổi trạng thái thì `update_time` đổi và xuất hiện trong `get_order_list` của khoảng đó.
