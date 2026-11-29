# 08: Realm G1 trên Keycloak (F1.1a, F1.1b, BR-02)

Status: ready-for-agent
Blocked by: — (có thể bắt đầu ngay)
Repos: gitops, platform, docs
Spec: [G1](../spec.md), mục "Keycloak", story 7–16, 110

## Mô tả

Cập nhật realm `commerce-hub` dạng code trên image Keycloak chính thức: đăng ký bật (`prompt=create`), `verifyEmail: false`, `resetPasswordAllowed: false`, không SMTP, chính sách mật khẩu `length(10)`, brute force theo BR-02, không bật Terms and Conditions. Client `seller-web` (confidential, backchannel logout session required, tắt front channel). Client service account cho `catalog` (gọi `inventory`, audience `commerce-hub-api`). Realm role `platform-admin` bắt buộc OTP; client `admin-web` khai sẵn. Compose dùng cùng YAML realm.

## Tiêu chí nghiệm thu

- [ ] Đăng ký trên trang Keycloak tạo được user, vào được ngay (không xác minh email).
- [ ] Email trùng (khác hoa thường, có khoảng trắng) bị từ chối (BR-01).
- [ ] Mật khẩu 9 ký tự bị từ chối.
- [ ] BR-02: 5 lần sai liên tiếp khóa 15 phút; hai lần sai cách dưới 1 giây phải chờ 1 phút (kiểm bằng script, ghi vào bản ghi thí nghiệm).
- [ ] Service account `catalog` lấy được token client credentials với audience `commerce-hub-api`.
- [ ] Compose import cùng realm, không lỗi.
- [ ] `keycloak.md` tick mục G1.
