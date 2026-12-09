# 08: Realm G1 trên Keycloak (F1.1a, F1.1b, BR-02)

Status: resolved
Blocked by: — (có thể bắt đầu ngay)
Repos: gitops, platform, docs
Spec: [G1](../spec.md), mục "Keycloak", story 7–16, 110

## Mô tả

Cập nhật realm `commerce-hub` dạng code trên image Keycloak chính thức: đăng ký bật (`prompt=create`), `verifyEmail: false`, `resetPasswordAllowed: false`, không SMTP, chính sách mật khẩu `length(10)`, brute force theo BR-02, không bật Terms and Conditions. Client `seller-web` (confidential, backchannel logout session required, tắt front channel). Client service account cho `catalog` (gọi `inventory`, audience `commerce-hub-api`). Realm role `platform-admin` bắt buộc OTP; client `admin-web` khai sẵn. Compose dùng cùng YAML realm.

## Tiêu chí nghiệm thu

- [x] Đăng ký trên trang Keycloak tạo được user, vào được ngay (không xác minh email).
- [x] Email trùng (khác hoa thường, có khoảng trắng) bị từ chối (BR-01). Khoảng trắng do trình duyệt cắt (ô `type="email"`); gửi thẳng thì bị từ chối là email không hợp lệ.
- [x] Mật khẩu 9 ký tự bị từ chối.
- [x] BR-02: 5 lần sai liên tiếp khóa 15 phút; hai lần sai cách dưới 1 giây phải chờ 1 phút (kiểm bằng script, ghi vào bản ghi thí nghiệm).
- [x] Service account `catalog` lấy được token client credentials với audience `commerce-hub-api`.
- [x] Compose import cùng realm, không lỗi.
- [x] `keycloak.md` tick mục G1.

## Kết quả (2026-12-09)

Commit `gitops` `9f934f0`, `772792d`, `platform` `15fba3c`. Test: `gitops/scripts/test_realm_commerce_hub.py`, 19 test qua trang đăng ký, form đăng nhập và token endpoint; xanh trên compose và lab. Số đo ở [bản ghi G1 mục 3](../../../experiments/2026-11-g1.md#3-realm-g1-trên-keycloak-g1-08-2026-12-09).

Quyết định trong lúc làm (ghi ngay trong file realm):

- **OTP của `platform-admin` đặt ở browser flow của cả realm** (`browser-commerce-hub`, điều kiện theo role), không ở flow riêng của `admin-web`. Lý do: các client dùng chung phiên SSO, nên đòi OTP chỉ ở `admin-web` thì đăng nhập qua `seller-web` rồi mở `admin-web` là bỏ qua được OTP.
- **Tắt `account`, `account-console`, `admin-cli` của realm** (phát hiện khi review):
  - Trang Account cho nhà bán tự đổi email, làm lệch với `workspace`, và tự cài OTP mà flow không dùng tới.
  - `admin-cli` cấp token bằng mật khẩu, vòng qua OTP.
- **User profile chỉ có email**: bỏ `firstName`, `lastName`, vốn mặc định bắt buộc khi đăng ký. Ô email có `type="email"` để trình duyệt cắt khoảng trắng (BR-01).
- **PKCE bắt theo từng client** (attribute), chưa dùng client policy: lệch `keycloak.md` ở mức tối thiểu.
- **`admin-web` khai sẵn nhưng tắt**: không redirect URI, không secret.

Ràng buộc cho ticket sau:

- **G1-11/12 (`seller-web`)**:
  - Ô `logout-sessions` trên form đổi mật khẩu **không tick sẵn**. **Chốt 2026-12-09 (chủ repo): chấp nhận, chờ G7.** AC F1.1b đạt khi người dùng tick ô; G1 không bù ở `seller-web`, theme G7 ép ô luôn bật.
  - `post_logout_redirect_uri` phải là `https://app.lab.internal/`, có dấu `/` cuối vì Keycloak so khớp chính xác.
  - Values phải khai `ports.http: 3000` (URL backchannel trong Job giả định cổng này), hoặc đổi URL cùng commit.
  - Secret lấy từ Secret `realm-commerce-hub` của namespace `keycloak` rồi seal lại cho namespace `seller-web`.
  - Trên Mac chạy ở cổng 3001 (`platform/compose/.env.example`).
- **G1-39 (`catalog` trên lab)**: `CATALOG_CLIENT_SECRET` lấy theo cách tương tự.
- **Platform Admin đặt mật khẩu tạm (story 15)**: ở G1 người làm là admin realm `master` ([runbook](../../../runbooks/keycloak-admin.md#platform-admin)).

