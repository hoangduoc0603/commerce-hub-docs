---
status: accepted
date: 2026-12-14
---

# ADR-0022: Single-flight làm mới token bằng quyền refresh trên dòng `shop_authorization`

BR-10 đòi mỗi Shop có nhiều nhất một lần làm mới token đang chạy, bất kể bao nhiêu instance. Refresh token của Shopee xoay vòng: lần refresh thứ hai với cùng refresh token bị từ chối, và connector hiểu đó là lỗi vĩnh viễn nên ngắt kết nối Shop. Từ case 4, `channel-connector` bảo đảm BR-10 bằng hai tầng:

1. **Quyền refresh nằm trên dòng của tài nguyên, không trên dòng của việc.** Bảng `shop_authorization` có thêm hai cột `refresh_owner` và `refresh_until`. Instance muốn gọi sàn phải chạy được câu sau, và câu này commit ngay:

   ```sql
   UPDATE … SET refresh_owner = me, refresh_until = now() + ttl
   WHERE token_version = <bản đã đọc> AND (refresh_until IS NULL OR refresh_until <= now())
   ```

   Không chạy được thì instance đó không gọi sàn. Nó đọc lại token: token còn hạn thì xong, còn không thì báo "đang có instance khác làm". Mọi đường dẫn tới refresh đều phải qua câu này: việc `TOKEN`, luồng gặp 401 sau này, và nút "làm mới ngay".
2. **Trong một JVM, các luồng cùng hỏi một Shop chờ chung một `CompletableFuture`.** Tầng này chỉ để gộp: luồng tới sau nhận đúng kết quả của luồng đầu. Nếu bỏ tầng này, hệ thống vẫn đúng.

Ghi token mới và ngắt kết nối đều là compare-and-set theo `token_version`. Ghi token mới **không** đòi quyền refresh còn hạn, vì cặp token vừa nhận có thể là cặp duy nhất còn dùng được. Việc `TOKEN` của ADR-0015 chỉ còn là bộ hẹn giờ cho cách làm mới chủ động; nó không còn là cơ chế single-flight.

Bối cảnh, test và bản cố ý làm sai: [case 4](../cases/04-token-refresh.md).

## Phương án đã cân nhắc

- **Dựa vào lease của dòng `TOKEN` (ADR-0015, bản G1).** Bị loại vì lease gắn với việc, không gắn với tài nguyên. Mọi đường dẫn khác tới refresh (401 giữa lúc poll, nút bấm) sẽ không được bảo vệ. Đây cũng là lý do ADR-0015 phải cấm việc poll tự refresh.
- **Khóa trong JVM (`synchronized`, map future) và không có gì khác.** Bị loại vì không có tác dụng giữa các pod.
- **`SELECT … FOR UPDATE` trên dòng token rồi gọi sàn trong cùng transaction.** Bị loại vì giữ transaction và connection trong lúc gọi HTTP (ADR-0015). Qua PgBouncer `transaction`, mỗi Shop đang refresh sẽ chiếm một server connection.
- **`pg_advisory_lock` mức session.** Bị loại vì không dùng được qua PgBouncer `transaction`. Bản `_xact_` thì quay về phương án trên.
- **Redis lock (Redisson) hoặc ShedLock.** Bị loại ở case 4: lab chưa có Redis, và PostgreSQL đã có sẵn. Hai cách này mang cùng rủi ro lock hết hạn giữa chừng như cách đã chọn.
- **Owner theo Shop qua partition Kafka.** Vẫn là ứng viên khi cần bỏ hẳn tranh chấp (C5.3), nhưng cần topic điều khiển và phải xử lý rebalance.

## Hệ quả

- **Quyền hết hạn giữa chừng.** Pod pause lâu hơn `refresh-claim-ttl` (mặc định 60 s, gấp nhiều lần timeout HTTP) thì instance khác có thể gọi sàn với refresh token đã bị xoay vòng. Lời từ chối khi đó dẫn tới `disconnect` có điều kiện `token_version`. Nếu bên chậm đã ghi xong, câu này không khớp dòng nào và Shop vẫn sống. Nếu bên chậm chưa ghi, Shop mất kết nối. Sàn không nhận fencing token, nên phía connector không chặn được trường hợp này. Ta chấp nhận nó, và phòng bằng TTL dài.
- **Response bị mất sau khi sàn đã xoay vòng.** Connector chỉ thấy timeout và vẫn cầm refresh token cũ. Lần thử sau bị từ chối, nên Shop chuyển `Disconnected` và nhà bán phải ủy quyền lại. Ta chấp nhận rủi ro này; test `BR10_responseLostAfterTheMarketplaceRotatedDisconnectsTheShop` chốt hành vi đó.
- Thêm một lần ghi DB cho mỗi lần refresh. Shopee refresh 4 giờ một lần, nên 5.000 Shop (SIM-03) chỉ tạo khoảng 1.250 câu mỗi giờ.
- ADR-0015 không đổi ở phần hàng đợi. Câu "BR-10 ở G1 dựa vào lease" được thay bằng ADR này.
- Xét lại khi: sàn hỗ trợ grace period cho refresh token cũ, hoặc khi chuyển sang owner theo Shop.
