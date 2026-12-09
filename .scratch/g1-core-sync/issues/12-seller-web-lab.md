# 12: Đưa `seller-web` lên lab, kiểm lát cắt đầu qua `edge`

Status: ready-for-agent
Hoãn tới: khi mở lại frontend (tạm dừng 2026-12-09, [ADR-0021](../../../adr/0021-learn-by-technical-case-not-by-ticket.md)).
Blocked by: 10, 11
Repos: gitops, docs
Spec: [G1](../spec.md), story 7–20, 108

## Mô tả

`gitops` của `seller-web` (DB `seller_web`, Sealed Secret, values không bật `jvm`, 256 Mi, route qua `edge`). Kiểm lát cắt dọc đầu tiên trên lab: trình duyệt → `edge` → `seller-web` → `gateway` → `workspace`.

## Tiêu chí nghiệm thu

- [ ] Trên lab: đăng ký → đăng nhập → tạo Workspace → thấy Workspace ở màn chọn.
- [ ] Đổi mật khẩu **có tick ô `logout-sessions`**: trình duyệt khác bị đăng xuất ở request kế tiếp. (Điểm chưa xác minh đã đóng ở G1-08: ô không tick sẵn; chủ repo chấp nhận tới G7 ngày 2026-12-09, không bù ở `seller-web`.)
- [ ] Đăng xuất kết thúc phiên ở cả `seller-web` và Keycloak.
- [ ] Chỉ `seller-web`, Keycloak (và sau này sim) ra ngoài qua `edge`.
- [ ] Trace của request tạo Workspace có trên Tempo; ghi vào bản ghi thí nghiệm G1.
