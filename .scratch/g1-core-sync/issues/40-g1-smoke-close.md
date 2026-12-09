# 40: Smoke trên lab, kiểm toán RAM, đóng G1

Status: ready-for-agent
Đổi 2026-12-09: Claude làm khi case cần ([learning-plan](../../../learning-plan.md) mục "Việc nền của Claude"); 40 rút gọn thành smoke bằng script.
Blocked by: 01–39
Repos: docs, gitops
Spec: [G1](../spec.md), mục "Cổng ra khỏi G1"

## Mô tả

Chạy smoke tay trên lab và đối chiếu cổng ra của G1. Cập nhật tài liệu còn lại.

## Tiêu chí nghiệm thu

- [ ] Smoke: đăng ký → tạo Workspace → kết nối Shop trên sim → đơn về trong ≤ 5 phút → Master SKU và khai báo tồn → hai đơn cùng mua món cuối → Available −1, một Short order, Oversell 1. Trace của từng service có trên Tempo. Ghi trace ID và link dashboard vào bản ghi thí nghiệm G1.
- [ ] Mọi AC của yêu cầu G1 có test mang mã; CI xanh ở mọi repo bị đụng.
- [ ] Kiểm toán RAM khi đủ service, so bảng G1 của ADR-0004.
- [ ] Ma trận truy vết điền Thiết kế, Test, Trạng thái cho mọi dòng G1; ghi lệch F5.1a.
- [ ] arc42 mục 6: ba luồng nhập đơn và giữ tồn, ghép Listing, kết nối Shop.
- [ ] Đóng điểm chưa xác minh còn lại: `/.well-known/oauth-protected-resource`, `service.namespace` của Collector.
- [ ] Cập nhật dòng phase trong CLAUDE.md.
