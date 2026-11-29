# 12: Đưa `seller-web` lên lab, kiểm lát cắt đầu qua `edge`

Status: ready-for-agent
Blocked by: 10, 11
Repos: gitops, docs
Spec: [G1](../spec.md), story 7–20, 108

## Mô tả

`gitops` của `seller-web` (DB `seller_web`, Sealed Secret, values không bật `jvm`, 256 Mi, route qua `edge`). Kiểm lát cắt dọc đầu tiên trên lab: trình duyệt → `edge` → `seller-web` → `gateway` → `workspace`.

## Tiêu chí nghiệm thu

- [ ] Trên lab: đăng ký → đăng nhập → tạo Workspace → thấy Workspace ở màn chọn.
- [ ] Đổi mật khẩu: trình duyệt khác bị đăng xuất ở request kế tiếp; đóng điểm chưa xác minh ô `logout-sessions` với `kc_action=UPDATE_PASSWORD`.
- [ ] Đăng xuất kết thúc phiên ở cả `seller-web` và Keycloak.
- [ ] Chỉ `seller-web`, Keycloak (và sau này sim) ra ngoài qua `edge`.
- [ ] Trace của request tạo Workspace có trên Tempo; ghi vào bản ghi thí nghiệm G1.
