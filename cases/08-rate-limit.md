# Case 8: Rate limit phân tán — token bucket trên Redis, 429 và `Retry-After`, fairness giữa Shop

Trạng thái: **đề bài (2026-12-15)**. Bước kế tiếp: phản biện thiết kế trong phiên.
Service: `channel-connector` (repo [`commerce-hub-channel-connector`](https://github.com/hoangduoc0603/commerce-hub-channel-connector), thư mục `services/channel-connector`). Yêu cầu liên quan: N8, N7, N4, SIM-16, AS-08, AS-15; Phần A2 và C5.2 của [requirements-and-techniques](../requirements-and-techniques.md#c52-gọi-api-sàn-và-rate-limit); [case 7](07-resilience.md) (lớp chịu lỗi đang có).

## Vấn đề production

11/11, 20:00. Connector chạy 3 pod. Shopee cho mỗi Shop khoảng 10 request/s trên API đơn. Mỗi pod không biết pod kia gọi gì, nên một Shop lớn vừa kéo bù vừa nhận webhook bị gọi từ cả ba pod, khoảng 25 request/s, và sàn trả 429 hàng loạt. Lớp chịu lỗi của case 7 coi 429 là "sàn lỗi tạm thời": thử lại sau 200 ms, đúng lúc Shop còn đang bị chặn. Chỉ 40 Shop lớn bị 429, nhưng breaker của nhóm đơn thấy 60% lời gọi lỗi và mở, nên 5.000 Shop còn lại cũng ngừng kéo đơn. 20:25, Shopee hạn chế cả app vì gửi dồn dập vào Shop đang bị chặn. Gỡ hạn chế phải mở ticket, mất 6 giờ, và trong 6 giờ đó không Shop nào về đơn.

## Ràng buộc

**Cố định**

- Hạn mức tính theo **Shop × nhóm endpoint** (SIM-16, AS-08). Production: giả định 10 request/s cho mỗi Shop trên nhóm đơn. Ở test, sàn giả cho Shop đang thử 3 request/s, burst 3.
- Trạng thái giới hạn nằm trong **Redis**, dùng chung cho mọi instance. Dùng Spring Data Redis (Lettuce), đã có trong `build.gradle`.
- **Tự viết** thuật toán giới hạn (token bucket hoặc GCRA) bằng script Lua chạy trong Redis. Không dùng Bucket4j hay `RateLimiter` của Resilience4j: đây là phần lõi của case, và `RateLimiter` của Resilience4j chỉ đếm trong một JVM.
- Bốn lớp của case 7 (hạn chót của việc, thử lại có retry budget, breaker theo nhóm endpoint, timeout) giữ nguyên. Mọi test cũ phải xanh.
- Chữ ký method của các cổng `MarketplaceOrders` và `MarketplaceAuth` giữ nguyên. Được thêm loại ngoại lệ mới.
- `ShopeeClient.send` hiện chỉ đọc status và body, bỏ qua header của response.
- Response 429 của Shopee theo giả định AS-15 (chưa xác minh): body có `"error": "error_too_many_request"`, header `Retry-After` tính bằng giây. Sàn có thể không gửi header này.
- Lab chưa có Redis và chạy 1 replica. Test chạy **hai instance thật** trong cùng JVM (hai `ApplicationContext`, xem `SecondInstance`).
- Mốc ở cấu hình test (chủ repo chọn hạn mức và cấu hình của connector sao cho đạt, rồi chọn giá trị production riêng):

| Mốc | Giá trị ở test |
|---|---|
| Một việc 9 request, sàn cho 3 request/s: số lần bị 429 | 0, và việc xong ngay trong lần chạy đó |
| Hai instance cùng gọi một Shop (5 + 4 request): số lần bị 429 | 0 |
| Shop bị chặn 3 s: số request của Shop đó tới sàn trong 3 s, tính mọi instance | 1 (request nhận 429) |
| Shop bị chặn 60 s: việc `ORDER` tới hạn lại sớm nhất | lúc hết chặn (sai số 1 s) |
| Ba Shop bị chặn chiếm cả 3 slot: ba Shop khỏe xong trong | ≤ 1,5 s |
| Số lần 429 cho cùng Shop × nhóm trong 10 s trước khi sàn hạn chế cả app | > 5 thì bị hạn chế |

**Chủ repo tự chọn**

- Token bucket hay GCRA; cấu trúc khóa Redis và TTL của khóa; lấy thời gian từ đồng hồ của instance hay từ `TIME` của Redis.
- Hạn mức của connector so với hạn mức của sàn (bằng, hay thấp hơn bao nhiêu).
- Khi hết token: chờ, hay trả lỗi rồi lùi lịch việc; nếu chờ thì tối đa bao lâu. Bộ giới hạn đứng ở đâu so với bốn lớp của case 7.
- Ghi nhớ `Retry-After` ở đâu, và làm gì khi sàn trả 429 mà không có header.
- 429 có tính vào breaker, retry budget, `consecutive_failures` hay không.
- Redis chậm hoặc mất kết nối thì connector làm gì (chưa có test).
- Metric và log để biết bộ giới hạn đang làm gì.

**Hành vi mà test chốt**

1. Một việc vượt burst của Shop tự giãn request, không bị 429, và vẫn xong trong một lần chạy khi tổng thời gian chờ nằm trong hạn chót.
2. Hai instance gọi cùng một Shop không vượt hạn mức của Shop đó.
3. Sau một lần 429 có `Retry-After`, không instance nào gửi request của Shop đó tới sàn trước khi hết thời gian chờ. Hết chặn thì gọi lại được.
4. Việc `ORDER` của Shop bị chặn không tới hạn lại trước `Retry-After`.
5. 429 của nhiều Shop không làm breaker của nhóm đơn mở; Shop khỏe vẫn gọi được sàn.
6. Shop bị chặn không giữ slot của hàng đợi: Shop khỏe xong gần như ngay.
7. Không bao giờ bị sàn hạn chế cả app (N8).

**Ngoài case**

- Rate limit thích nghi (AIMD) khi sàn hạ hạn mức mà không gửi `Retry-After`. Phần mở rộng nếu còn giờ: tắt header bằng `retryAfterHeader(false)`, hạ `quota` giữa chừng, đo số 429.
- Hạn mức chung của cả app trên sàn và weighted fair queuing giữa Workspace (C5.2). Shopee chưa xác minh có hạn mức theo app; N7 phần "Workspace chiếm 30% tải" để lại.
- Nhóm `AUTH`: refresh 4 giờ một lần cho mỗi Shop, không có test hạn mức.
- SIM-16 trong `marketplace-sim`, Redis trên lab, thí nghiệm 3 replica: Claude làm khi kết case nếu cần số đo.
- Adapter TikTok (mã 36009002).

## Seam và test

Seam như case 7: `SyncWorker.runDueOnce` (như `SyncScheduler`) và `WebhookWorker.processDueOnce` (như `WebhookScheduler`) → adapter Shopee thật → HTTP → `FakeShopeeServer`. Kết quả đọc ở bộ đếm 429 và cờ "app bị hạn chế" của sàn giả, dòng `sync_cursor` và `webhook_inbox`, topic `channel.orders`. Test không biết bộ giới hạn nằm ở đâu, tên gì, hay khóa Redis ra sao.

`FakeShopeeServer` có thêm SIM-16 thu nhỏ, mặc định tắt (test cũ không đổi):

- `quota(shop, nhóm, perSecond)`: token bucket của sàn cho một Shop × nhóm, burst bằng một giây hạn mức. Hết token thì trả 429 kèm `Retry-After` là số giây (làm tròn lên) tới lúc có token.
- `block(shop, nhóm, thời gian)`: mọi request của Shop là 429, `Retry-After` là thời gian chặn còn lại.
- `retryAfterHeader(false)`: 429 không kèm header.
- Hạn chế app: quá 5 lần 429 cho cùng Shop × nhóm trong 10 s thì mọi request sau đó, của mọi Shop, nhận 403 `error_permission`, tới khi `reset`.

`SecondInstance` dựng instance B: một `ApplicationContext` riêng của connector, dùng chung PostgreSQL, Kafka, Redis và sàn giả với instance A. Mọi bean khác là của riêng B, nên thứ gì chỉ đúng vì "cùng một bean" sẽ lộ ra ở đây.

Lúc ra đề (2026-12-15): 6 test của `MarketplaceRateLimitTests` đều đỏ. Chưa có lời giải mẫu; nếu một mốc hóa ra mâu thuẫn với thiết kế hợp lý, Claude sửa test.

| Hành vi | Test | Đỏ lúc ra đề vì |
|---|---|---|
| 1 | `N8_jobStaysWithinTheShopQuota` | Gửi dồn 9 request, sàn trả 429 |
| 2 | `N8_twoInstancesShareOneShopQuota` | Không có bộ giới hạn nào |
| 3, 7 | `N8_retryAfterIsHonouredByEveryInstance` | Thử lại sau 50 ms, lúc Shop còn bị chặn |
| 4 | `N8_jobIsNotDueAgainBeforeRetryAfter` | Việc lùi theo backoff 30 s, ngắn hơn 60 s |
| 5 | `N8_rateLimitedShopsDoNotOpenTheBreaker` | 429 được ghi là lỗi của breaker |
| 6 | `N7_blockedShopsDoNotHoldSlotsOfHealthyShops` | Breaker mở như hàng trên. Sau đó test giữ cho việc khỏi ngồi chờ trong slot |

## Khung đã dựng

Claude viết, chủ repo không cần đọc trừ khi muốn:

- `build.gradle`: `spring-boot-starter-data-redis`. `application.yaml`: `spring.data.redis.host` và `port` (biến `CONNECTOR_REDIS_HOST`, `CONNECTOR_REDIS_PORT`).
- Test: Redis trong `TestcontainersConfiguration` (`redis:7.4-alpine`, `@ServiceConnection`); SIM-16 thu nhỏ trong `FakeShopeeServer`; `SecondInstance`; `MarketplaceRateLimitTests`.
- SRS 1.9: giả định AS-15 về response 429.

Chủ repo viết: script Lua và lớp Java gọi nó (phần lõi), chỗ nối vào lớp chịu lỗi và hàng đợi, cấu hình ở `application.yaml` và `src/test/resources/config/application.yaml`, và ít nhất một test cốt lõi. Gợi ý cho test cốt lõi: test trực tiếp bộ giới hạn với nhiều luồng cùng lấy token trên một Redis thật, đếm số lượt được cho qua trong một khoảng thời gian.

Chạy (cần Docker):

```bash
cd services/channel-connector && ./gradlew test --tests '*MarketplaceRateLimitTests'
```

Cả repo: `./gradlew test`.

## Lý thuyết đi kèm

1. Redis, "Scripting with Lua": [redis.io/docs/latest/develop/interact/programmability/eval-intro](https://redis.io/docs/latest/develop/interact/programmability/eval-intro/). Đọc các mục về tính nguyên tử của script, khai khóa qua `KEYS`, `EVALSHA` và script cache, và cách script được sao chép sang replica (script effects replication).
2. Brandur Leach, "Rate Limiting, Cells, and GCRA": [brandur.org/rate-limiting](https://brandur.org/rate-limiting). Đọc kèm bài của Stripe, "Scaling your API with rate limiters": [stripe.com/blog/rate-limiters](https://stripe.com/blog/rate-limiters).
3. RFC 6585 mục 4 (429 Too Many Requests) và RFC 9110 mục 10.2.3 (`Retry-After`). Đọc lại mục "Retry budget" và "Circuit breaker" của [case 7](07-resilience.md#điểm-cần-học) để thấy 429 khác 5xx ở đâu.

## Quyết định

Chưa có. Claude ghi ở đây sau mỗi vòng phản biện.
