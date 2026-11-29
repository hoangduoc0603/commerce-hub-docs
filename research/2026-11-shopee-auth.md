# Tra cứu: ủy quyền, token và ký request của Shopee Open Platform v2

- Ngày tra: 2026-11-29, bằng trình duyệt tích hợp (open.shopee.com đọc được khi chạy JavaScript; lần tra 2026-11-13 bằng fetch thì không, xem AS-10).
- Phục vụ: [ticket 13 G1](../.scratch/g1-core-sync/issues/13-sim-auth-token.md) (`marketplace-sim`, SIM-01..06), và adapter Shopee của `channel-connector` (ticket 17, 19).
- Ví dụ chép nguyên văn nằm ở `ShopeeDocFixtures` trong repo `simulators/marketplace-sim` (fixture của bộ test tuân thủ).

## Nguồn

| Trang | URL | Mốc phiên bản |
|---|---|---|
| Authorization and Authentication | https://open.shopee.com/developer-guide/20 | Last Updated 2026-07-24 |
| API calls (tham số chung, ký) | https://open.shopee.com/developer-guide/16 | Last Updated 2025-11-21 |
| v2.public.get_access_token | https://open.shopee.com/documents/v2/v2.public.get_access_token?module=104&type=1 | Update Log mới nhất 2026-07-13 |
| v2.public.refresh_access_token | https://open.shopee.com/documents/v2/v2.public.refresh_access_token?module=104&type=1 | Update Log mới nhất 2026-07-13 |
| v2.shop.get_shop_info (kèm bảng Common Error Codes) | https://open.shopee.com/documents/v2/v2.shop.get_shop_info?module=92&type=1 | Update Log mới nhất 2026-05-19 |

Trang API reference không có dòng "Last Updated"; ghi ngày mới nhất trong bảng "Update Log".

## Đã xác minh

### Link ủy quyền

- **Link hiện hành**: `https://open.shopee.com/auth?partner_id=…&auth_type=seller&redirect_uri=…&response_type=code[&state=…]`. Không ký. `auth_type`: `seller` (shop, merchant), `supplier`, `user`. `response_type` cố định `code`. `state` tùy chọn, "returned as-is to the redirect_uri" để chống CSRF.
- **Link cũ** (demo code và câu "the redirect parameter in legacy links"): `/api/v2/shop/auth_partner?partner_id&timestamp&sign&redirect`, ký kiểu Public API; timestamp quá 5 phút thì link hết hiệu lực.
- **Domain của `redirect_uri`**: App khai "Redirect URL Domain" trong Console. Khai rồi thì domain của `redirect_uri` phải khớp, sai thì trả thông báo "The domain of redirect_uri is not consistent with the Redirect URL Domain declared in console"; chưa khai thì không kiểm. **Chỉ kiểm domain, không kiểm đường dẫn.**
- Nhà bán chọn hạn ủy quyền: 7, 30, 90, 180, 365 ngày, hoặc ngày tùy chọn trong vòng 365 ngày.
- Xong thì chuyển về `redirect_uri?code=…&shop_id=…` (shop account) hoặc `…&main_account_id=…` (main account).
- `code`: dùng một lần, hết hạn sau 10 phút.

### Token

- `POST /api/v2/auth/token/get` (GetAccessToken) và `POST /api/v2/auth/access_token/get` (RefreshAccessToken), đều là Public API: `partner_id`, `timestamp`, `sign` ở query; `partner_id` lặp lại trong body.
- Access token 4 giờ, dùng nhiều lần. Refresh token 30 ngày, "can only be used once"; mỗi lần refresh nhận cặp mới.
- "After a new access_token is generated, the previous access_token will remain valid for another 5 minutes".
- "Re-authorization will refresh both the refresh_token and access_token".
- "The RefreshAccessToken API must be called within the authorization validity period".
- Mã lỗi của refresh có `refresh_token_expired`, `shop_access_expired`, `error_shop_refresh_token`; "Error Example" là `error_auth` / "Invalid refresh_token.".

### Ký request

- Shop API: `partner_id + api path + timestamp + access_token + shop_id`. Merchant API: thay `shop_id` bằng `merchant_id`. Public API: `partner_id + api path + timestamp`.
- `sign` = HMAC-SHA256 với partner key làm khóa (chuỗi UTF-8, không decode hex), xuất hex thường. Không ký body, không ký tham số khác.
- Ví dụ base string của tài liệu: `2001887/api/v2/shop/get_shop_info165571443159777174636562737266615546704c6d14701711`. Tài liệu cho một `sign=56f31d01…` nhưng không cho partner key, nên không kiểm lại được; sim kiểm bằng vector tự tính.
- "Each API request needs to be requested within 5 minutes of a timestamp".
- Response luôn có `request_id`, `error` (rỗng khi thành công), `message`; có thể có `warning`, `response`.

## Mâu thuẫn trong tài liệu

1. **`expire_in`** (AS-11). Hướng dẫn và mô tả field ghi "in seconds"; ví dụ refresh trả `14400`. Ví dụ của get_access_token trả `1767001812` và cột Type ghi `timestamp`. Sim mặc định giây, đổi được sang Unix timestamp. Adapter nên chịu được cả hai (ví dụ: giá trị lớn hơn 10^9 thì coi là thời điểm).
2. **`shop_id_list`**. Hướng dẫn: chỉ trả khi gọi bằng `main_account_id`. Ví dụ của API reference có nó khi gọi bằng shop. Sim trả luôn (một phần tử); adapter không nên dựa vào việc có hay không có field này.
3. **Ví dụ get_access_token là JSON hỏng**: thiếu dấu phẩy sau `"message": ""`. Fixture giữ nguyên văn, test chỉ đọc tên khóa.
4. **Demo Java tính sai chữ ký** khi hash bắt đầu bằng nibble 0: `String.format("%032x", new BigInteger(1, hash))` không đệm đủ 64 ký tự. Adapter Java dùng `HexFormat`, không chép demo.

## Chưa xác minh (giả định của sim)

Mỗi ý dưới đây có giả định AS-xx trong SRS chương 9 và giá trị chỉnh được qua admin API của sim (`/admin/settings`), trừ hai ý cuối (lý do ghi ở từng ý).

- **AS-12: HTTP status của response lỗi.** Tài liệu chỉ mô tả `error`/`message`, không nói status. Sim: 403 cho lỗi xác thực, chữ ký, token; 400 cho lỗi tham số và `invalid_code`; 500 cho `error_server`; chỉnh được theo từng mã. Adapter phải quyết định theo field `error`, không theo status.
- **AS-12: trường hợp nào ứng với mã nào** khi tài liệu không nói rõ: dùng lại refresh token cũ (sim: `error_auth` "Invalid refresh_token.", theo Error Example); gọi Shop API khi ủy quyền đã hết hạn (sim: `invalid_acceess_token`); refresh token của shop khác (sim: `error_shop_refresh_token`).
- **AS-13: timestamp ở tương lai.** Tài liệu chỉ nói "within 5 minutes"; sim mặc định từ chối lệch quá 5 phút theo cả hai chiều (`shopee.future-timestamp-tolerance`).
- **AS-13: subdomain** của Redirect URL Domain có được coi là khớp không: sim mặc định không (`shopee.redirect-domain-match`: `EXACT` hoặc `INCLUDE_SUBDOMAINS`).
- **AS-13: `shop_id_list`** khi gọi GetAccessToken bằng `shop_id`: sim mặc định có (`shopee.token-get-shop-id-list`), xem mâu thuẫn 2.
- **Mã lỗi cho từng trường hợp của AS-12** cố định trong code (`ShopeeError.of`), không cấu hình: mỗi mã đều chép từ bảng của tài liệu, và adapter cần xử lý theo nhóm (token hỏng thì refresh hoặc báo mất kết nối) chứ không theo từng mã.
- **Thứ tự kiểm** khi request sai nhiều chỗ (chữ ký sai và timestamp hết hạn cùng lúc): sim kiểm timestamp trước, không cấu hình. Chỉ thấy được khi một request sai từ hai chỗ trở lên, và adapter đúng không dựa vào việc lỗi nào báo trước.

## Đóng điểm chưa xác minh của spec G1

> `redirect_uri` của Shopee có cho đường dẫn chứa `workspaceId` dưới domain đã đăng ký hay không.

**Có.** Shopee chỉ kiểm domain của `redirect_uri` (mục "Redirect URL Domain Validation Requirements"), nên `https://<seller-web>/w/{workspaceId}/shops/callback` hợp lệ khi App khai domain của `seller-web`. Sim làm đúng như vậy (test `SIM04_redirectUriWithWorkspacePathUnderDeclaredDomainIsAccepted`). Ghi thêm cho ticket 17: `state` được trả nguyên văn, nên connector vẫn dùng `state` để chống CSRF và gắn đúng Workspace như ticket đã thiết kế; `workspaceId` trong path chỉ giúp `seller-web` biết trang nào nhận callback.

## Ghi chú cho ticket 15 và 17: hai host

Trên Shopee thật, trang ủy quyền nằm ở `open.shopee.com` (`/auth`), còn API ở `partner.shopeemobile.com` (`/api/v2/...`). Adapter của connector (ticket 17) cần **hai** cấu hình: base URL của trang ủy quyền và base URL của API; SIM-01 ghi "đổi base URL" theo nghĩa cả hai. Trên lab, sim phục vụ cả hai ở cùng `shopee-sim.lab.internal`, nên route của `edge` (ticket 15) phải chuyển cả `/auth` (gồm `/auth/confirm`) lẫn `/api/v2/`, và không chuyển `/admin/`.
