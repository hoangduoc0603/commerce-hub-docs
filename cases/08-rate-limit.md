# Case 8: Rate limit phân tán — token bucket trên Redis, 429 và `Retry-After`, fairness giữa Shop

Trạng thái: **xong (2026-12-15)**. Theo yêu cầu của chủ repo, Claude làm cả case sau khi ra đề: phần lõi, test cốt lõi, rồi kết case. Không có vòng phản biện, không hỏi vặn, không có ghi chú; mục `## Quyết định

Chủ repo giao Claude làm cả case (2026-12-15), nên các quyết định dưới là của Claude, chưa qua phản biện.

Code:

- `adapter/out/ratelimit/RedisRateLimiter`, `src/main/resources/scripts/gcra-reserve.lua`, `gcra-penalize.lua`.
- `adapter/out/shopee/ShopeeResilience`, `ShopeeClient`, `ShopeeThrottledException`, `ShopeeProperties.RateLimit`.
- `application/port/out/MarketplaceRateLimitedException`; `SyncQueue.postpone`, `WebhookInbox.postpone`; `SyncWorkerService`, `WebhookWorkerService`.

Luồng một lời gọi sàn:

```
┌───────────────────┐ runOne   ┌──────────────┐ getShop(shopId) ┌──────────────┐
│ SyncWorkerService │─────────▶│ OrderSync    │────────────────▶│ ShopeeClient │
│ WebhookWorker…    │          │ ShopeeOrders │                 └──────┬───────┘
└───────────────────┘          └──────────────┘                        │
          ▲ MarketplaceRateLimitedException                            ▼
          │                    ┌──────────────────┐ EVALSHA  ┌──────────────────┐
          └────────────────────│ ShopeeResilience │─────────▶│ Redis: GCRA (Lua)│
                               │ .Guard           │          └──────────────────┘
                               └──────────────────┘
```

1. `SyncWorkerService.runOne` nhận việc, đặt hạn chót (80% lease), gọi `OrderSync.run`. `WebhookWorkerService.processShop` làm tương tự cho một lô webhook.
2. `ShopeeOrders` gọi `ShopeeClient.getShop(path, shopId, …)`. Client bọc lần gửi trong `ShopeeResilience.orders(shopId, …)`.
3. `Guard.call` dựng khóa `connector:ratelimit:{shopee-orders:<shopId>}`. Mỗi lần gửi, kể cả lần thử lại, đi qua các bước:
   1. Kiểm hạn chót (case 7).
   2. `awaitPermit` gọi `RedisRateLimiter.reserve(key, limit, maxWait)`. Ở đây, `maxWait` là giá trị nhỏ hơn giữa `max-wait` và (thời gian còn lại tới hạn chót − read timeout).
   3. Có chỗ: ngủ đúng khoảng chờ rồi đi tiếp. Không có chỗ trong `maxWait`: ném `MarketplaceRateLimitedException(retryAfter)`.
   4. Xin phép breaker, gửi HTTP.
4. Sàn trả 429:
   1. `ShopeeClient` đọc `Retry-After` (số giây hoặc HTTP-date, trần 1 giờ) và ném `ShopeeThrottledException`. Breaker bỏ qua ngoại lệ này.
   2. `Guard` gọi `penalize(key, limit, retryAfter)`. Không có header thì dùng `default-retry-after`.
   3. `Guard` ném `MarketplaceRateLimitedException`. Không thử lại, không tiêu retry budget.
5. `SyncWorkerService` bắt `MarketplaceRateLimitedException` và gọi `SyncQueue.postpone(retryAfter + jitter)`: nhả lease, giữ checkpoint, không tăng `consecutive_failures`. `WebhookWorkerService` gọi `WebhookInbox.postpone`: không tăng `attempts`, nên dòng không bị đẩy tới `Abandoned`.

Các quyết định:

1. **Thuật toán: GCRA, không phải token bucket hai trường hay cửa sổ đếm.** Mỗi khóa chỉ lưu một số (TAT), không có tiến trình nạp token. Hành vi giống token bucket (nhịp đều cộng burst), nhưng ít trạng thái và ít phép tính hơn. Cửa sổ cố định cho phép gấp đôi hạn mức ở mép cửa sổ. Sliding log tốn một phần tử cho mỗi request.
2. **Tính toán trong Lua, chạy nguyên tử trong Redis.** Đọc TAT, tính, ghi TAT là một bước; không có khe hở để hai instance cùng đọc một giá trị cũ. Đã loại:
   - `GET` rồi `SET` từ Java: có race giữa hai lệnh.
   - `WATCH`/`MULTI`: đúng, nhưng khi tranh chấp phải thử lại, và mỗi lần thử tốn nhiều vòng mạng.
   - Redisson `RRateLimiter` hoặc Bucket4j: đúng, nhưng giấu mất phần cần học, và thêm phụ thuộc.
3. **Giờ lấy bằng `TIME` của Redis.** Mọi instance cùng một đồng hồ, nên pod lệch giờ không làm sai hạn mức. Redis 7 sao chép script sang replica bằng hiệu ứng (lệnh `SET` với giá trị đã tính), nên được dùng lệnh không tất định.
4. **Giữ chỗ (reservation).** Khi phải chờ không quá `maxWait`, script vẫn ghi TAT mới và trả thời gian chờ; nơi gọi ngủ rồi gửi mà không hỏi lại. Ai hỏi trước được đi trước, mỗi request chỉ tốn một lệnh Redis. Chờ xa hơn `maxWait` thì không giữ chỗ, để không làm phí hạn mức.
5. **`max-wait` 1 s, và không quá phần hạn chót còn lại.** Việc chỉ ngồi chờ khi chỗ ở gần. Xa hơn thì trả slot về hàng đợi và hẹn đúng lúc có chỗ (N7). Ngủ trên virtual thread không tốn luồng nền, nhưng vẫn giữ slot `max-concurrent` và lease.
6. **Hạn mức connector thấp hơn sàn.** Production 8/s, burst 4, trên giả định sàn cho 10/s (AS-08). Test 2,5/s, burst 2, trong khi sàn giả cho 3/s, burst 3. Hai request cách nhau đúng một nhịp ở Redis có thể tới sàn sát nhau hơn vì độ trễ dao động, và sàn đếm theo giờ nó nhận. Bằng chứng: đặt đúng bằng sàn thì test hai instance đỏ 5/5 lần.
7. **Bộ giới hạn đứng ngoài breaker, trong vòng thử lại.** Lần thử lại cũng tiêu chỗ, vì sàn đếm request. Thời gian chờ chỗ không bị breaker tính là lời gọi chậm.
8. **429 không phải lỗi của sàn.** Breaker bỏ qua nó (`ignoreExceptions`); không thử lại trong lời gọi; không tăng `consecutive_failures` hay `attempts`. Việc được hẹn lại đúng `Retry-After`, cộng jitter dương (tối đa 10%, trần 5 s) để nhiều Shop bị chặn cùng lúc không cùng quay lại một khoảnh khắc.
9. **Sau 429, Shop bắt đầu lại với bucket rỗng.** `penalize` đặt TAT = bây giờ + Retry-After + (burst − 1) × nhịp. Request kế tiếp sớm nhất đúng lúc hết chặn, và những request sau đi theo nhịp đều, không dồn cả burst vào một sàn vừa gỡ chặn. Phạt không bao giờ kéo TAT lùi lại.
10. **Redis lỗi thì cho qua (fail open).** Timeout lệnh là 500 ms (mặc định của Lettuce là 60 s). Đếm `connector_ratelimit_errors_total`. Lý do: chặn hết mọi lời gọi sàn vì Redis sập là tự gây sự cố lớn hơn. Sàn vẫn trả 429, và việc vẫn được hoãn theo `Retry-After` ở PostgreSQL; chỉ mất phần chia sẻ hạn mức giữa các instance.
11. **Khóa:** `connector:ratelimit:{<nhóm>:<shopId>}`. Hash tag `{…}` để khi thêm khóa thứ hai cho cùng Shop, các khóa vẫn chung một slot ở Redis Cluster. Khóa tự hết hạn khi TAT đã qua, cộng 1 s, nên Shop nghỉ không chiếm bộ nhớ Redis.
12. **Quan sát:**
    - `connector_ratelimit_permits_total{group,outcome=immediate|waited|denied}`, `connector_ratelimit_wait_seconds{group}`.
    - `connector_marketplace_throttled_total{group}`: số 429; N8 yêu cầu dưới 1% số request.
    - `connector_ratelimit_errors_total`.
    - Không gắn nhãn Shop (5.000 Shop là 5.000 chuỗi metric); Shop bị 429 xem ở log WARN.

**Rủi ro chấp nhận**

- Redis mất dữ liệu (restart không persistence, failover sang replica chưa kịp nhận ghi): hạn mức mọi Shop "đầy" trở lại, và một lệnh chặn đang có bị quên. Hậu quả là vài 429 rồi tự ổn định lại; vẫn còn ngưỡng hạn chế app của sàn, nên `throttled_total` cần cảnh báo.
- Việc ORDER bị hoãn giữa cửa sổ sẽ kéo lại cả cửa sổ từ đầu, vì checkpoint chỉ dời khi xong cả cửa sổ (ADR-0015). Shop có hạn mức thấp mà cửa sổ lớn có thể không bao giờ xong trong một hạn chót. Cách sửa khi gặp: giảm `chunk`, hoặc lưu cursor trang.
- Không có bộ giới hạn thích nghi (AIMD). Sàn hạ hạn mức mà không gửi `Retry-After` thì mỗi Shop nhận một 429 mỗi `default-retry-after`.
- Hạn mức nằm trong cấu hình, không lấy từ sàn. Đổi hạn mức phải deploy.

## Điểm cần học

Mỗi mục: vấn đề, cách giải, và nằm ở đâu trong code. Bảng cuối mục là câu hỏi để tự kiểm.

### 1. Vì sao bộ giới hạn phải phân tán

**Vấn đề.** Hạn mức là của Shop trên sàn, không phải của từng pod. Ba pod, mỗi pod tự đếm "10 request/s" trong bộ nhớ, thì sàn nhận tới 30. Mỗi pod đều tin mình đúng; chỉ sàn nhìn thấy tổng. Các bộ giới hạn trong JVM (`RateLimiter` của Resilience4j, Guava, Bucket4j bản cục bộ) đều có chung lỗi này.

**Cách giải.** Đặt trạng thái giới hạn ở một chỗ mọi pod cùng hỏi: Redis. Mỗi lần gửi, pod hỏi Redis "Shop này còn chỗ không". Redis trả lời cho mọi pod theo cùng một trạng thái.

**Trong code:** `RedisRateLimiter`. Test: `N8_twoInstancesShareOneShopQuota` (hai `ApplicationContext` thật), `RedisRateLimiterTests.N8_manyInstancesAndThreadsNeverExceedTheLimit`.

### 2. Chọn thuật toán

| Thuật toán | Trạng thái mỗi khóa | Điểm yếu |
|---|---|---|
| Cửa sổ cố định (`INCR` + `EXPIRE`) | 1 số | Ở mép hai cửa sổ được gấp đôi hạn mức (cuối giây trước + đầu giây sau) |
| Sliding log (sorted set các mốc thời gian) | 1 phần tử mỗi request | Bộ nhớ tăng theo số request |
| Sliding window counter | 2 số | Gần đúng, giả định request rải đều trong cửa sổ trước |
| Token bucket | 2 số: token, lần nạp cuối | Đúng; phải tính nạp token rồi ghi cả hai |
| **GCRA** | **1 số: TAT** | Khó hiểu lúc đầu; hành vi như token bucket |

**GCRA (Generic Cell Rate Algorithm).** Gọi `T` là nhịp (1/hạn mức) và `b` là burst. Redis giữ một mốc TAT (theoretical arrival time): request kế tiếp "lẽ ra" tới lúc nào nếu mọi request đều đi đúng nhịp. Khi có request lúc `now`:

1. `tat = max(TAT, now)`. Shop nghỉ lâu thì TAT đã ở quá khứ.
2. Request này chiếm khe `[tat, tat + T)`. Nó được đi sớm hơn khe của mình tối đa `(b − 1) × T`. Vì thế thời gian phải chờ là `wait = tat + T − b × T − now`.
3. `wait ≤ 0`: đi ngay. Ngược lại phải chờ `wait`.
4. Ghi `TAT = tat + T`.

Ví dụ với 10/s (`T = 100 ms`) và `b = 3`, Shop nghỉ lâu, 5 request tới cùng lúc `now = 0`:

| Request | tat | wait = tat + T − 3T | TAT mới |
|---|---|---|---|
| 1 | 0 | −200 → 0 | 100 |
| 2 | 100 | −100 → 0 | 200 |
| 3 | 200 | 0 | 300 |
| 4 | 300 | 100 | 400 |
| 5 | 400 | 200 | 500 |

Ba request đầu đi ngay (burst 3), sau đó cứ 100 ms một request. "Token còn lại" chính là `(now + b × T − TAT) / T`, suy ra được mà không phải lưu.

**Trong code:** `scripts/gcra-reserve.lua`. Đọc kèm [brandur.org/rate-limiting](https://brandur.org/rate-limiting).

### 3. Tính nguyên tử: vì sao là Lua

**Vấn đề.** Pod A đọc TAT = 100, pod B cũng đọc TAT = 100. Cả hai tính ra "đi ngay" và cả hai ghi TAT = 200. Sàn nhận hai request trong khi chỉ còn chỗ cho một: lost update kinh điển (DDIA ch. 7), nhưng xảy ra trên Redis.

**Cách giải.** Redis thực thi lệnh trên một luồng. Một script Lua chạy trọn vẹn trước khi lệnh nào khác chen vào, nên đọc, tính, ghi trong script là một bước nguyên tử. Các phương án khác:

- `INCR` nguyên tử, nhưng chỉ đủ cho cửa sổ cố định. Token bucket và GCRA cần "đọc, tính theo giờ, ghi".
- `WATCH` + `MULTI`/`EXEC` (optimistic locking): đúng, nhưng khi tranh chấp `EXEC` thất bại và phải thử lại. Mỗi lần thử là 3–4 vòng mạng, và càng đông càng thử lại nhiều.
- Khóa phân tán (`SET NX`) quanh `GET`/`SET`: thêm vòng mạng, và còn phải lo khóa hết hạn.

Script phải **ngắn**: trong lúc script chạy, Redis không phục vụ ai khác. Script ở đây chỉ có vài lệnh O(1).

**`EVALSHA`.** `RedisScript` của Spring Data Redis gửi `EVALSHA <sha1>` trước. Redis chưa có script trong cache thì trả `NOSCRIPT`, và Spring gửi lại bằng `EVAL` kèm nội dung. Vì thế nội dung script chỉ đi qua mạng lần đầu.

**Khai khóa qua `KEYS`.** Khóa phải truyền qua `KEYS[]`, không dựng bên trong script. Redis Cluster dựa vào `KEYS` để biết script chạy trên node nào; mọi khóa của một script phải cùng slot, và hash tag `{…}` đảm bảo điều đó.

**Trong code:** `gcra-reserve.lua`, `gcra-penalize.lua`, `RedisRateLimiter.RESERVE`.

### 4. Đồng hồ nào

**Vấn đề.** Nếu mỗi pod truyền `now` của mình vào script, pod chạy nhanh 300 ms sẽ đẩy TAT ra xa, còn pod chạy chậm thì thấy "chưa tới giờ" lâu hơn. Hạn mức thực tế méo theo độ lệch giờ.

**Cách giải.** Script lấy `TIME` của Redis: mọi pod dùng chung một đồng hồ. Ngày trước, Redis gửi nguyên script sang replica để chạy lại, nên script gọi lệnh không tất định (`TIME`) rồi ghi thì bị từ chối: replica chạy lại sẽ ra giờ khác. Từ Redis 5, mặc định replica chỉ nhận hiệu ứng (lệnh `SET` với giá trị đã tính), và từ Redis 7 đó là cách duy nhất, nên dùng được.

Đây cũng là bài học chung với case 2: lease dùng đồng hồ của PostgreSQL, không dùng đồng hồ của pod.

### 5. Giữ chỗ và `max-wait`: chờ hay trả việc

**Vấn đề.** Việc kéo 300 đơn cần 9 request, trong khi sàn cho 3/s. Có hai cách sai:

- Gửi dồn: bị 429.
- Hỏi "còn chỗ không", bị từ chối thì ngủ rồi hỏi lại: tốn lệnh Redis. Khi đông người cùng hỏi, ai may mắn thì được, không có thứ tự.

Một cách sai khác theo chiều ngược lại: Shop bị chặn 30 s mà việc ngồi chờ ngay trong slot. Ba Shop như vậy chiếm cả 3 slot, và mọi Shop khỏe phải đứng chờ (N7).

**Cách giải.**

- **Giữ chỗ:** script ghi nhận request ngay cả khi phải chờ, và trả về thời gian chờ. Nơi gọi ngủ đúng chừng đó rồi gửi: một lệnh Redis cho mỗi request, và hàng đợi FIFO tự nhiên theo thứ tự hỏi.
- **`maxWait`:** chỉ giữ chỗ khi chỗ ở gần (≤ 1 s, và không quá phần hạn chót còn lại sau khi chừa một lần trọn timeout). Xa hơn thì không giữ chỗ (không làm phí hạn mức), ném `MarketplaceRateLimitedException(retryAfter)`, và hàng đợi hẹn lại đúng lúc có chỗ. Slot được trả cho Shop khác.

Đây là bulkhead của case 7 nhìn từ phía rate limit: thứ tài nguyên chung thật sự là slot, nên đừng giữ nó để ngủ.

**Trong code:** `ShopeeResilience.Guard.awaitPermit`, `RedisRateLimiter.Granted`/`Denied`. Test: `N8_jobStaysWithinTheShopQuota`, `N7_blockedShopsDoNotHoldSlotsOfHealthyShops`, `RedisRateLimiterTests.reservationsAreSpacedByTheInterval`, `deniedRequestsDoNotReserve`.

### 6. Chừa khoảng dư dưới hạn mức của sàn

**Vấn đề.** Connector cho hai request đi cách nhau đúng 333 ms theo đồng hồ Redis. Request đầu chậm 40 ms trên mạng, request sau không chậm, nên chúng tới sàn cách nhau 293 ms. Lúc đó sàn mới nạp được 0,88 token, và trả 429. Hạn mức của sàn được đếm theo giờ sàn nhận, không theo giờ ta gửi.

**Cách giải.** Đặt hạn mức connector thấp hơn sàn: 80% ở production, và ở test luôn kém sàn ít nhất một chỗ (2,5/s burst 2, trong khi sàn 3/s burst 3). Đánh đổi là thông lượng: Shop lớn kéo bù chậm hơn khoảng 20%. Số đo trong test: đặt bằng sàn thì `N8_twoInstancesShareOneShopQuota` đỏ 5/5 lần.

### 7. 429 và `Retry-After`

**Vấn đề.** Case 7 coi 429 là "sàn lỗi tạm thời", nên sinh ra ba hậu quả:

- **Thử lại sau 200 ms**, lúc Shop còn bị chặn. Đó chính là hành vi Shopee phạt bằng cách hạn chế cả app (N8).
- **429 được ghi vào breaker.** 40 Shop lớn bị 429 làm breaker mở, và 5.000 Shop khác ngừng theo.
- **Việc lùi lịch theo backoff** (30 s, rồi tăng gấp đôi), không theo thời gian sàn yêu cầu: hoặc quay lại quá sớm, hoặc chờ quá lâu, và `consecutive_failures` tăng vì một thứ không phải lỗi.

**Cách giải.**

1. Nhận 429 theo HTTP status, và đọc `Retry-After` dạng số giây hoặc HTTP-date (RFC 9110 mục 10.2.3), trần 1 giờ.
2. Ghi lệnh chặn vào **cùng khóa** trong Redis (`gcra-penalize.lua`): mọi pod, mọi nơi gọi (đồng bộ định kỳ, webhook), đều ngừng gọi Shop đó. Ghi vào bộ nhớ một pod thì pod khác vẫn gửi.
3. Sau khi hết chặn, Shop bắt đầu lại với bucket rỗng, không dồn cả burst vào sàn vừa gỡ chặn.
4. Breaker bỏ qua 429 (`ShopeeThrottledException` nằm trong `ignoreExceptions`). Không thử lại trong lời gọi, không tiêu retry budget.
5. Hàng đợi hoãn việc đúng `Retry-After` cộng jitter, và không tính là lỗi (`postpone`, không phải `retryLater`).

**Trong code:** `ShopeeClient.send` và `retryAfter`, `ShopeeThrottledException`, `ShopeeResilience.Guard.call`, `SyncWorkerService.runOne`, `WebhookWorkerService.processShop`. Test: `N8_retryAfterIsHonouredByEveryInstance`, `N8_jobIsNotDueAgainBeforeRetryAfter`, `N8_rateLimitedShopsDoNotOpenTheBreaker`, `RedisRateLimiterTests.penaltyBlocksEveryInstanceUntilRetryAfterThenRestartsEmpty`.

### 8. Redis lỗi thì sao

Bộ giới hạn phân tán thêm một phụ thuộc vào đường gọi sàn. Có hai lựa chọn:

- **Fail closed** (Redis lỗi thì không gọi sàn): không bao giờ vượt hạn mức, nhưng Redis sập kéo theo mọi Shop ngừng đồng bộ.
- **Fail open** (Redis lỗi thì cho qua): dịch vụ vẫn chạy, nhưng có thể vượt hạn mức và nhận 429.

Ở đây chọn fail open, vì vẫn còn hai lớp bảo vệ khác: sàn trả 429, và hàng đợi hoãn đúng Shop đó trong PostgreSQL. Bắt buộc phải có timeout ngắn (500 ms): mặc định 60 s của Lettuce có nghĩa là Redis treo thì mọi việc treo theo, đúng lỗi "Blocked Threads" của case 7. Hệ thống thanh toán hay chống spam thường chọn fail closed: tùy cái giá của việc vượt hạn mức.

### 9. Thư viện đã dùng

| Thư viện | Dùng làm gì | Ghi chú |
|---|---|---|
| Spring Data Redis (`spring-boot-starter-data-redis`) | `StringRedisTemplate.execute(RedisScript, keys, args)` | `RedisScript.of(Resource, Class)` đọc script từ classpath; kết quả Lua dạng bảng thành `List<Long>`, số thành `Long` |
| Lettuce (client mặc định của Boot) | Kết nối Redis | Một kết nối dùng chung, thread-safe, nhiều luồng ghép lệnh trên một socket; hợp với virtual thread. `spring.data.redis.timeout` là timeout lệnh |
| Redis 7.4 | Lưu TAT, chạy script | `TIME`, `SET … PX` |
| Resilience4j CircuitBreaker | Đã có từ case 7 | Thêm `ShopeeThrottledException` vào `ignoreExceptions` |
| Micrometer | Metric bộ giới hạn | Counter, Timer gắn nhãn `group` |
| Testcontainers | Redis cho test | `GenericContainer` + `@ServiceConnection(name = "redis")`: Boot không đoán được loại container từ `GenericContainer`, nên phải chỉ tên |

**Không dùng:**

- Bucket4j (có bản Redis): đúng, nhưng giấu thuật toán; cũng là một lựa chọn tốt cho production nếu không cần học.
- Redisson `RRateLimiter`: kéo thêm client Redis thứ hai.
- `RateLimiter` của Resilience4j: chỉ đếm trong một JVM.

### 10. Ngoài case, để đọc thêm

- **Rate limit thích nghi (AIMD):** gặp 429 mà không có `Retry-After` thì giảm hạn mức của Shop theo cấp số nhân, ổn định thì tăng dần theo cấp số cộng, như TCP congestion control. Cần cho TikTok (hạn mức động).
- **Hạn mức chung của app và weighted fair queuing giữa Workspace:** khi sàn có hạn mức cho cả app, Workspace lớn không được chiếm hết. Gợi ý: mỗi Workspace một hàng đợi ảo, chia lượt theo trọng số.
- **Redis HA:** Sentinel hoặc Cluster. Failover có thể mất vài ghi cuối, tức hạn mức "đầy" lại một lúc.

### Câu hỏi tự kiểm

| # | Câu hỏi |
|---|---|
| 1 | Vì sao `INCR` đủ cho cửa sổ cố định nhưng không đủ cho token bucket? |
| 2 | Cửa sổ cố định 10/s: ở mép giây, tối đa bao nhiêu request lọt qua trong 1 s? |
| 3 | Viết công thức GCRA cho `wait`. Burst 1 thì công thức thành gì? |
| 4 | Script Lua chạy 50 ms thì ảnh hưởng gì tới các client Redis khác? |
| 5 | Vì sao lấy `TIME` của Redis mà không truyền `now` của pod? Redis bản nào mới cho phép, và vì sao? |
| 6 | Giữ chỗ khác "thử, bị từ chối, ngủ, thử lại" ở đâu: số lệnh Redis, thứ tự, công bằng? |
| 7 | Vì sao có `max-wait`? Bỏ nó đi thì test nào đỏ, và sự cố production nào xảy ra? |
| 8 | Vì sao hạn mức connector phải thấp hơn sàn? Thấp hơn bao nhiêu là đủ, đo bằng gì? |
| 9 | 429 khác 5xx ở đâu, với breaker, với retry, với backoff của việc? |
| 10 | Sau khi hết `Retry-After`, vì sao bắt đầu lại với bucket rỗng mà không phải bucket đầy? |
| 11 | Redis sập: fail open hay fail closed? Với một API thanh toán thì sao? |
| 12 | 3 pod, 5.000 Shop, mỗi Shop 8 request/s: Redis nhận bao nhiêu lệnh mỗi giây ở cao điểm? Nó có thành nút cổ chai không? |
| 13 | Failover Redis làm mất TAT của mọi Shop trong 1 s. Chuyện gì xảy ra, và metric nào cho bạn biết? |
