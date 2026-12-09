# 11: `seller-web`: BFF đăng nhập và màn Workspace

Status: ready-for-agent
Hoãn tới: khi mở lại frontend (tạm dừng 2026-12-09, [ADR-0021](../../../adr/0021-learn-by-technical-case-not-by-ticket.md)).
Blocked by: 04, 08
Repos: frontend/seller-web, platform, docs
Spec: [G1](../spec.md), mục "`seller-web`", story 12, 14, 16, 19–20, 29, 103–105

## Mô tả

Next.js 16.4.x, BFF mỏng (ADR-0011). `openid-client` 6, Authorization Code + PKCE `S256`. Cookie `__Host-session` (Lax), bảng phiên trong DB `seller_web` (token mã hóa AES-GCM với `key_id`), refresh tuần tự hóa bằng `FOR UPDATE`, backchannel logout. Route `/auth/login`, `/auth/callback`, `/auth/logout`, `/auth/session`, `/auth/backchannel-logout`; proxy `/api/*` đổi `/api/v1/…` thành `/v1/…`, chỉ chuyển tiếp các header đã liệt kê trong spec. CSRF bằng `Sec-Fetch-Site`/`Origin`.

Màn hình: chọn Workspace (một Workspace thì vào thẳng), tạo Workspace (gửi `Idempotency-Key`), khung `/w/{workspaceId}/…`, đổi mật khẩu bằng `kc_action=UPDATE_PASSWORD`, đăng xuất. Màn đầu của Workspace vừa tạo đọc từ `workspace`. Migration Flyway Job, workflow CI `node-app` trong `platform`.

## Tiêu chí nghiệm thu

- [ ] vitest + testcontainers-node: tạo phiên, refresh song song nhiều tab chỉ một lần gọi Keycloak, backchannel logout xóa phiên.
- [ ] Unit: CSRF từ chối `Sec-Fetch-Site: cross-site`; `returnTo` chỉ nhận đường dẫn nội bộ.
- [ ] Trình duyệt chỉ giữ cookie `HttpOnly`, không thấy token.
- [ ] Chạy trên compose: đăng nhập, tạo Workspace, chuyển Workspace bằng URL.
- [ ] CI `node-app` xanh, image lên GHCR.
