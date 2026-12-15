# Case 7: Resilience — timeout, retry budget, circuit breaker, bulkhead

Trạng thái: **xong (2026-12-14)**, làm trước case 6. Theo yêu cầu của chủ repo, Claude viết cả đề bài, phần lõi và test, rồi kết case luôn. Không có vòng phản biện, không hỏi vặn, không có ghi chú; mục `## Quyết định` và `## Điểm cần học` thay cho ghi chú. (Sửa 2026-12-15: commit kết case đã ghi đè nhầm các mục từ đây tới hết "Lý thuyết đi kèm"; các mục này được dựng lại từ commit đề bài và kết quả lúc kết case.)
Service: `channel-connector` (repo [`commerce-hub-channel-connector`](https://github.com/hoangduoc0603/commerce-hub-channel-connector), thư mục `services/channel-connector`). Yêu cầu liên quan: N7, N8, N4, BR-10, F2.4a, F2.2a, SIM-17; [ADR-0015](../adr/0015-marketplace-sync-as-postgres-work-queue.md), [ADR-0022](../adr/0022-token-refresh-claim-on-authorization-row.md); Phần C6 của [requirements-and-techniques](../requirements-and-techniques.md#c6-resilience).

## Vấn đề production

Tối 12/12, 20:00, API đơn của Shopee quá tải: một nửa request treo tới khi load balancer cắt sau 60 giây, nửa còn lại trả `error_server`. Connector không đặt timeout, nên cả 8 slot của mỗi pod nằm chờ trên `get_order_detail`. 1.200 việc `TOKEN` tới hạn trong giờ đó không được nhận; 340 Shop hết access token và ngừng về đơn tới sáng, dù API ủy quyền của Shopee vẫn khỏe. Bản vá vội "retry 3 lần" nhân tải lên sàn gấp ba đúng lúc sàn yếu nhất, và Shopee hạn chế app vì retry dồn dập (N8). Khi Shopee hồi phục lúc 21:10, mọi Shop của mọi Workspace còn đứng thêm 40 phút vì phải chờ backoff của từng việc.

## Ràng buộc

**Cố định**

- Chữ ký của hai cổng `MarketplaceOrders` và `MarketplaceAuth` giữ nguyên. Lỗi tạm thời là `MarketplaceUnavailableException`; lỗi vĩnh viễn của request là `ShopeeApiException`; sàn từ chối refresh token là `RefreshTokenRejectedException`.
- Adapter Shopee (`adapter/out/shopee`, Claude viết) gọi sàn bằng `RestClient` trên JDK `HttpClient`. Adapter **cố ý** không có timeout, retry, circuit breaker hay bulkhead: Boot không đặt connect timeout hay read timeout khi không khai `spring.http.clients.*`.
- Hàng đợi việc (ADR-0015) đã có hai thứ: backoff theo việc (30 s, gấp đôi mỗi lần, trần 15 phút), và giới hạn `max-concurrent` việc mỗi instance (8 ở production, 3 ở test). Việc chạy trên virtual thread, nên không có thread pool nào để cạn.
- Lease của việc: 5 phút ở production, 5 s ở test. Quyền refresh (`refresh-claim-ttl`): 60 s ở production, 5 s ở test. Việc quá hạn lease thì không ghi được kết quả.
- Refresh token xoay vòng (case 4). Gửi lại một refresh đã tới sàn thì chắc chắn bị từ chối, và Shop mất kết nối.
- Không thêm hạ tầng (Redis…). Lab chạy 1 replica, nhưng thiết kế phải giải thích được khi chạy 3 replica.
- Mốc thời gian ở cấu hình test (chủ repo chọn giá trị cấu hình sao cho đạt, rồi chọn giá trị production riêng):

| Mốc | Giá trị ở test |
|---|---|
| Một việc gặp sàn treo phải trả slot, kể cả các lần thử lại bên trong | ≤ 4 s |
| Sàn sập hoàn toàn: số request sàn nhận trước khi connector ngừng gọi | ≤ 10 |
| Sàn lỗi 1/3 (dưới ngưỡng mở breaker): số request gửi đi so với số lời gọi khác nhau | ≤ 1,2 × + 3 |
| API đơn treo: việc `TOKEN` vẫn làm mới xong trong | ≤ 15 s |
| Sàn hồi phục: mọi Shop kéo được đơn lại trong | ≤ 15 s |

**Chủ repo tự chọn**

- Dùng Resilience4j (module nào, có qua Spring Cloud Circuit Breaker không) hay tự viết.
- Đặt lớp chịu lỗi ở đâu: cấu hình HTTP client, interceptor của `RestClient`, decorator quanh cổng, hay trong `SyncWorkerService` và `claim_due_syncs`.
- Phạm vi từng cơ chế: cả sàn, theo nhóm endpoint, hay theo Shop.
- Lỗi nào thử lại, lỗi nào tính vào breaker, thử mấy lần, chờ bao lâu giữa các lần.
- Giá trị production, và metric hoặc log để biết lớp chịu lỗi đang làm gì.

**Hành vi mà test chốt**

1. Sàn treo: việc trả slot trong ngân sách, checkpoint giữ nguyên, lease được trả, việc lùi lịch.
2. Một lỗi tạm thời lẻ tẻ không làm hỏng cả việc: thử lại và xong ngay trong lần chạy đó.
3. Lỗi vĩnh viễn không được thử lại.
4. Refresh đã tới sàn nhưng hết giờ thì không gửi lại. Shop vẫn `Active`, token giữ nguyên, quyền refresh được trả, việc `TOKEN` lùi lịch.
5. Sàn sập: sau vài lỗi, các Shop còn lại thất bại ngay tại connector, không tạo request.
6. Sàn hồi phục: connector tự phát hiện, không cần restart.
7. Lỗi riêng của một Shop (token bị thu hồi) không làm Shop khác ngừng gọi được sàn.
8. Sàn lỗi một phần: thử lại không nhân tải lên sàn.
9. API đơn treo không làm trễ việc làm mới token (N7, đo bằng hai nhóm endpoint vì chưa có sàn thứ hai).
10. Sàn chậm nhưng chưa tới timeout: việc dừng gọi sàn trước khi lease hết hạn (thêm khi làm lõi).
11. Breaker của API đơn mở không chặn refresh token (thêm khi làm lõi).

**Ngoài case**

- 429 và `Retry-After`, hạn mức theo Shop: case 8.
- Adapter TikTok. N7 viết "một sàn chậm không làm chậm sàn khác"; ở đây hai nhóm endpoint của Shopee thay cho hai sàn.
- Nút chaos SIM-17 trong `marketplace-sim` và thí nghiệm trên lab: Claude làm khi kết case nếu cần số đo; test dùng `FakeShopeeServer`.
- Đường 401 → refresh, metric `channel_status_unmapped_total` (BR-33), API đơn của `marketplace-sim` (SIM-07, SIM-08).

## Seam và test

Seam: `SyncWorker.runDueOnce` (như `SyncScheduler`) → adapter Shopee thật → HTTP → `FakeShopeeServer`. Kết quả đọc ở bộ đếm request của sàn giả, dòng `sync_cursor`, `shop_authorization`, `shop` và topic `channel.orders`. Test không biết lớp chịu lỗi nằm ở đâu, tên gì, hay dùng thư viện nào.

`FakeShopeeServer` là sàn Shopee giả qua HTTP thật, chạy trong JVM của test. Nó kiểm chữ ký, access token và giới hạn như sàn thật. Nút bơm lỗi theo nhóm endpoint (`ORDER` gồm list và detail; `AUTH` là refresh): `hang` (nhóm `AUTH` xoay vòng token xong rồi mới treo), `delay`, `failAll`, `failNext`, `failEvery`, `failShop`. Sàn giả ghi request ngay lúc nhận (request treo cũng được đếm), theo nhóm và theo Shop. Nó cũng đếm số lời gọi khác nhau: bỏ `timestamp`, `sign` và token đi, thì một lần thử lại có cùng khóa với lời gọi gốc.

Lúc ra đề (2026-12-14): 5 đỏ, 4 xanh sẵn. Lúc kết case: 11 test của `MarketplaceResilienceTests` và test mới ở `SyncClaimTests` đều xanh; cả repo 73 test xanh 3 lần liên tiếp.

| Hành vi | Test |
|---|---|
| 1 | `N7_hangingOrderApiReleasesTheJobWithinItsTimeBudget` |
| 2 | `F2_4a_oneTransientErrorIsRetriedWithinTheSameJob` |
| 3 | `F2_4a_permanentErrorIsNotRetried` |
| 4 | `BR10_refreshThatTimedOutIsNotSentAgain` |
| 5 | `N8_fullOutageStopsRequestsAfterAFewFailures` |
| 6 | `N4_requestsResumeSoonAfterTheMarketplaceRecovers` |
| 7 | `N7_errorsOfOneShopDoNotStopCallsForOtherShops` |
| 8 | `N8_partialOutageDoesNotMultiplyRequests` |
| 9 | `N7_hangingOrderApiDoesNotDelayTokenRefresh`; `SyncClaimTests.N7_tokenSyncIsClaimedBeforeOlderOrderSyncs` |
| 10 | `N7_slowApiStopsTheJobBeforeItsLeaseExpires` |
| 11 | `N7_openOrderBreakerDoesNotBlockTokenRefresh` |

**Bản cố ý làm sai.** Sửa code cho sai từng phần, chạy lại test, và mỗi bản đều phải làm ít nhất một test đỏ:

| Bản sai | Test đỏ |
|---|---|
| 1. Bỏ timeout | `BR10_refreshThatTimedOutIsNotSentAgain`, `N7_hangingOrderApiReleasesTheJobWithinItsTimeBudget` |
| 2. Một breaker cho cả Shopee | `BR10_refreshThatTimedOutIsNotSentAgain`, `N7_openOrderBreakerDoesNotBlockTokenRefresh` |
| 3. Breaker tính mọi lỗi, kể cả lỗi của Shop | `N7_errorsOfOneShopDoNotStopCallsForOtherShops` |
| 4. Thử lại mọi lỗi | `F2_4a_permanentErrorIsNotRetried` |
| 5. Thử lại 3 lần, không có retry budget | `BR10_refreshThatTimedOutIsNotSentAgain`, `N8_partialOutageDoesNotMultiplyRequests` |
| 5b. Không có retry budget, vẫn 2 lần | `N8_partialOutageDoesNotMultiplyRequests` |
| 6. Không có hạn chót theo việc | `N7_slowApiStopsTheJobBeforeItsLeaseExpires` |
| 7. Thử lại refresh | `BR10_refreshThatTimedOutIsNotSentAgain` |
| 8. Không ưu tiên việc `TOKEN` | `N7_tokenSyncIsClaimedBeforeOlderOrderSyncs` |
| 9. Không có circuit breaker | `N8_fullOutageStopsRequestsAfterAFewFailures` |

Lần đầu, bản 5 chỉ làm đỏ `BR10`: sàn lỗi 50% đã làm breaker mở, che mất phần retry budget. Test lỗi một phần được đổi sang lỗi 1/3 với 60 Shop (dưới ngưỡng breaker), và từ đó cả hai bản 5 và 5b đều bị bắt.

## Khung đã dựng

Claude viết, chủ repo không cần đọc trừ khi muốn:

- `build.gradle`: thêm `spring-boot-starter-restclient`.
- `adapter/out/shopee/`: `ShopeeClient` (ký, gửi, đọc phong bì, phân loại lỗi), `ShopeeOrders`, `ShopeeAuth`, `ShopeeSigner`, `ShopeeProperties`, `ShopeeApiException`. Định dạng `get_order_list` và `get_order_detail` tra tài liệu Shopee ngày 2026-12-14 (nguồn ghi ở đầu `ShopeeOrders`).
- `application.yaml`: `connector.shopee.base-url`, `partner-id`, `partner-key`.
- Test: `FakeShopeeServer`, `FakeShopeeConfiguration`, `ShopeeTestSupport`, `ShopeeAdapterTests` (adapter đúng khi sàn khỏe), `adapter/out/shopee/ShopeeOrdersMappingTests` (ánh xạ trạng thái SRS 4.1). Sàn giả ở cổng của case 2 và case 4 chuyển sang `FakePortsConfiguration` (`@Primary`), nên bộ test cũ vẫn dùng chúng.

Chủ repo viết: lớp chịu lỗi (phần lõi), cấu hình của nó ở `application.yaml` và `src/test/resources/config/application.yaml`, và ít nhất một test cốt lõi.

Chạy (cần Docker; context của case 7 khởi động container riêng, khoảng 1 phút):

```bash
cd services/channel-connector && ./gradlew test --tests '*MarketplaceResilienceTests'
```

Cả repo: `./gradlew test` (73 test lúc kết case 7, khoảng 1,5 phút).

## Lý thuyết đi kèm

1. Michael Nygard, _Release It!_ (bản 2, 2018): chương 4, các mục "Integration Points", "Blocked Threads" và "Cascading Failures"; chương 5, các mục "Timeouts", "Circuit Breaker", "Bulkheads" và "Fail Fast".
2. _Site Reliability Engineering_ (Google), chương 22 "Addressing Cascading Failures", mục về retry: [sre.google/sre-book/addressing-cascading-failures](https://sre.google/sre-book/addressing-cascading-failures/). Đọc kèm Marc Brooker, "Timeouts, retries, and backoff with jitter" (Amazon Builders' Library).
3. Tài liệu Resilience4j: CircuitBreaker (sliding window, các trạng thái, ngoại lệ nào được ghi nhận), Bulkhead, Retry. Javadoc JDK 25 của `java.net.http.HttpClient.Builder` và `HttpRequest.Builder` (các loại timeout).

## Quyết định

Chủ repo giao Claude làm cả case (2026-12-14), nên các quyết định dưới là của Claude, chưa qua phản biện. Code: `adapter/out/shopee/ShopeeResilience`, `RetryBudget`, `ShopeeClient`, `ShopeeProperties`; `application/CallDeadline`, `SyncWorkerService`; migration `V202612141200__claim_due_syncs_token_first.sql`. Cấu hình production ở `application.yaml`, cấu hình test ở `src/test/resources/config/application.yaml`.

Mỗi lời gọi tới sàn đi qua bốn lớp, từ ngoài vào trong:

```
┌───────────────────┐ còn ≥ 1 timeout ┌─────────────────────┐
│ Hạn chót của việc │────────────────▶│ Vòng thử lại        │
└───────────────────┘                 │ + retry budget      │
                                      └─────────────────────┘
                                                 │ mỗi lần gửi
                                                 ▼
┌───────────────────┐ CLOSED/HALF_OPEN┌─────────────────────┐
│ HTTP có timeout   │◀────────────────│ Breaker theo nhóm   │
└───────────────────┘                 └─────────────────────┘
          │ request
          ▼
        sàn
```

1. **Timeout ở HTTP client riêng của Shopee**: connect 2 s, read 5 s. Với `JdkClientHttpRequestFactory` của Spring 7.1, read timeout tính cho cả request, gồm cả đọc body: `TimeoutHandler` đóng response khi hết giờ (đã đọc mã nguồn `spring-web` 7.1.0). Vì thế sàn trả header rồi nhỏ giọt body cũng bị cắt. Riêng `HttpRequest.timeout` của JDK chỉ tính tới lúc có header. Số 5 s: p99 bình thường khoảng 0,5 s, nên 5 s nghĩa là "chắc chắn có chuyện".
2. **Hạn chót theo việc** (`CallDeadline`, một `ScopedValue`): `SyncWorkerService` đặt hạn ở 80% lease. Adapter không bắt đầu một lần gửi nếu thời gian còn lại ít hơn một read timeout. Nó chỉ thử lại khi còn đủ thời gian chờ cộng một timeout. Timeout từng lời gọi không chặn được tổng: 60 lời gọi × 4,9 s vẫn quá lease 5 phút.
3. **Thử lại** (vòng tự viết): chỉ thử lại `MarketplaceUnavailableException` (5xx, 429, `error_server`, I/O, timeout), và chỉ ở nhóm đơn. Tối đa 2 lần gửi. Chờ theo exponential backoff có jitter "equal", tức ngẫu nhiên trong [w/2, w], với w = 200 ms × 2^(n−1). Ký lại ở mỗi lần gửi để timestamp còn mới. `ShopeeApiException` (tham số sai, token hỏng) không bao giờ được thử lại.
4. **Retry budget** (`RetryBudget`, token bucket): mỗi lời gọi nạp 0,1 lượt, mỗi lần thử lại tiêu 1 lượt, trần là 10 lượt và lúc đầu có đủ 10. Tổng số lần thử lại vì thế không vượt khoảng 10% số lời gọi, cộng 10 (theo sách SRE, chương 22). Ngân sách nằm trong từng JVM: 3 replica có 3 ngân sách, nhưng tổng vẫn tỷ lệ với tổng số lời gọi.
5. **Refresh không bao giờ được thử lại trong cùng lời gọi** (`auth.max-attempts: 1`). Lý do: refresh token xoay vòng, nên gửi lại một refresh đã tới sàn chắc chắn bị từ chối. Lỗi tạm thời được xử lý bằng backoff của việc `TOKEN`. Rủi ro của case 4 vẫn còn: nếu sàn đã xoay vòng mà response mất, thì lần sau Shop mất kết nối.
6. **Circuit breaker (Resilience4j 2.4.0, count-based), mỗi nhóm endpoint một cái**: `shopee-orders` và `shopee-auth`, không đặt cho cả sàn, cũng không đặt theo Shop.
   - Một breaker cho cả sàn: API đơn hỏng sẽ chặn luôn refresh (N7).
   - Breaker theo Shop: khi sàn sập, mỗi Shop phải tự hỏng một lần, tức 5.000 request mới dừng được (N8).
   - Cấu hình nhóm đơn: cửa sổ 20, tối thiểu 10 lời gọi, mở khi lỗi ≥ 50% hoặc khi ≥ 80% lời gọi chậm hơn 3 s, mở 30 s, half-open cho 3 lời gọi.
   - Chỉ `MarketplaceUnavailableException` được ghi là lỗi. `ShopeeApiException` bị **bỏ qua** (`ignoreExceptions`), không tính là lỗi mà cũng không tính là thành công. Nếu không khai thì Resilience4j coi ngoại lệ không được ghi là thành công, và tỷ lệ lỗi bị kéo xuống.
   - Breaker nằm trong vòng thử lại, nên mỗi lần gửi là một mẫu. Breaker đang mở thì ném `CallNotPermittedException`; ngoại lệ này được đổi thành `MarketplaceUnavailableException` và không được thử lại.
7. **Vách ngăn (bulkhead) ở chỗ tài nguyên thật sự bị chia**: các slot `max-concurrent` của hàng đợi. Việc chạy trên virtual thread nên không có thread pool nào để cạn. Có hai cách ngăn:
   - Mỗi nhóm endpoint có breaker riêng.
   - `claim_due_syncs` nhận việc `TOKEN` trước việc `ORDER` (migration `V202612141200`). Token hết hạn thì mất Shop; ORDER trễ vài phút thì không mất gì nhờ có checkpoint.
   
   Chưa đặt semaphore theo nhóm, vì hiện chỉ có hàng đợi gọi sàn, và số việc nó nhận đã có giới hạn. Khi webhook (case 6) hoặc đẩy tồn (F4.1) cũng gọi sàn, thì thêm semaphore cho từng nhóm.
8. **Quan sát**:
   - `resilience4j_circuitbreaker_state{name}`, `resilience4j_circuitbreaker_calls_seconds_count{name,kind}` (từ `resilience4j-micrometer`).
   - `connector_marketplace_retries_total{group,outcome=retried|budget_exhausted|deadline}`.
   - Log WARN mỗi lần breaker đổi trạng thái.
   - Cảnh báo nên đặt: breaker `open` quá 5 phút; `budget_exhausted` tăng liên tục.

**Rủi ro chấp nhận**

- Breaker mở làm việc thất bại, nên `consecutive_failures` tăng và backoff của việc dài dần (trần 15 phút). Sau khi sàn hồi, một Shop có thể chờ tới hết backoff của nó, vẫn nằm trong N4 (15 phút). Muốn tốt hơn thì: khi breaker mở, lùi lịch tới lúc breaker thử lại và không tăng `consecutive_failures`.
- Ba replica có ba breaker riêng. Khi sàn sập, sàn nhận khoảng 3 × 10 request trước khi cả ba mở. Đã loại phương án breaker chung qua Redis: thêm một phụ thuộc mới (mà phụ thuộc đó cũng có thể hỏng), trong khi góc nhìn cục bộ của từng pod đã đủ để bảo vệ slot của chính pod đó.
- 429 đang tính như lỗi tạm thời: được thử lại và làm breaker xấu đi. Việc tôn trọng `Retry-After` và hạn mức theo Shop thuộc case 8.
- Một việc kéo bù gặp sàn chậm sẽ dừng ở hạn chót và kéo lại cả cửa sổ từ đầu, vì checkpoint chỉ dời khi xong cả cửa sổ (ADR-0015). Nếu chuyện này hay xảy ra thì giảm `chunk`.

## Điểm cần học

Mỗi kỹ thuật dưới đây gồm: vấn đề, cách giải, và cách giải đó nằm ở đâu trong code. Bảng cuối mục là câu hỏi để tự kiểm.

### 1. Timeout: đừng bao giờ chờ mãi

**Vấn đề.** Gọi ra ngoài mà không có timeout thì khi sàn im lặng, luồng gọi chờ mãi. Vài phút đầu không có gì lỗi, không có log, không có exception, chỉ có mọi thứ chậm dần. Trong connector, mỗi việc đang treo giữ một slot (`max-concurrent`) và một lease. Hết slot thì không Shop nào được đồng bộ, kể cả Shop không dính tới API đang treo. _Release It!_ gọi đây là "Blocked Threads": một điểm tích hợp chậm kéo sập cả hệ thống.

**Cách giải.** Có hai loại timeout:

- **Connect timeout**: thời gian mở kết nối TCP và TLS. Ngắn (2 s), vì sàn khỏe thì mở kết nối rất nhanh.
- **Read timeout**: thời gian chờ response. Nên đặt khoảng 5–10 lần p99 lúc bình thường, đủ lớn để không cắt nhầm request chậm nhưng vẫn khỏe.

Cần biết thư viện tính read timeout tới đâu. JDK chỉ tính tới lúc có header. Spring 7.1 tính cả body. Nếu chỉ tính tới header, sàn trả header rồi nhỏ giọt body vẫn giữ luồng mãi.

**Trong code:** `ShopeeClient` (request factory riêng), `connector.shopee.connect-timeout` và `read-timeout`.

### 2. Ngân sách thời gian theo việc (deadline)

**Vấn đề.** Timeout từng lời gọi không giới hạn tổng. Một việc gọi sàn 60 lần, mỗi lần 4,9 s (dưới timeout 5 s), mất gần 5 phút, vượt lease. Hết lease thì kết quả không ghi được, mọi lời gọi thành vô ích, và instance khác có thể đã nhận Shop này.

**Cách giải.** Đặt một hạn chót cho cả việc, rồi truyền nó xuống mọi lời gọi. gRPC gọi cách này là deadline propagation. Trước mỗi lần gửi, hỏi "còn đủ thời gian cho một lần trọn timeout không?". Không đủ thì dừng sớm và lùi lịch sạch sẽ.

Hạn chót đặt nhỏ hơn lease (80%) để còn thời gian ghi kết quả. Truyền bằng `ScopedValue`, vì nó gắn với luồng đang chạy việc mà không phải đổi chữ ký của các cổng.

**Trong code:** `CallDeadline`, `SyncWorkerService.runOne`, `ShopeeResilience.Guard.call` và `mayRetry`. Test: `N7_slowApiStopsTheJobBeforeItsLeaseExpires`.

### 3. Thử lại: lỗi nào, bao nhiêu lần, chờ thế nào

**Vấn đề.** Lỗi lẻ tẻ (một 500 giữa 20 trang) mà làm hỏng cả việc thì phải kéo lại cả cửa sổ sau 30 s, tốn hơn nhiều so với gửi lại một request. Ngược lại, thử lại sai chỗ gây hại theo hai kiểu:

- Thử lại lỗi vĩnh viễn (tham số sai, token bị thu hồi) không bao giờ thành công, chỉ tốn hạn mức.
- Thử lại một thao tác **không idempotent** có thể làm hỏng dữ liệu.

**Cách giải.**

1. **Phân loại lỗi.** Tạm thời (5xx, `error_server`, timeout, I/O) thì được thử lại. Vĩnh viễn (`ShopeeApiException`) thì không bao giờ.
2. **Chỉ thử lại thao tác idempotent.** `get_order_*` chỉ đọc, gửi lại an toàn. Refresh token thì không: sàn xoay vòng ngay khi nhận request, nên gửi lại cùng refresh token chắc chắn bị từ chối và Shop mất kết nối. Timeout không cho biết sàn đã xử lý hay chưa: đó là lỗi mơ hồ, và với thao tác không idempotent thì lỗi mơ hồ phải được coi là "có thể đã làm".
3. **Ít lần** (2 lần gửi), vì hàng đợi đã có backoff của cả việc. Thử lại ở hai tầng nhân nhau: 3 lần trong lời gọi × 5 lần của việc là 15 lần.
4. **Exponential backoff có jitter.** Thời gian chờ tăng dần để sàn kịp thở. Phần ngẫu nhiên giúp các việc lỗi cùng lúc không thử lại cùng lúc, tránh một "đàn" request ập vào sàn cùng một khoảnh khắc (thundering herd).

**Trong code:** `ShopeeResilience.Guard.call`, `backoff`; `connector.shopee.orders.max-attempts`, `auth.max-attempts: 1`. Test: lỗi tạm thời, lỗi vĩnh viễn, refresh treo.

### 4. Retry budget: giới hạn tổng, không chỉ từng lời gọi

**Vấn đề.** "Mỗi lời gọi thử lại tối đa 2 lần" nghe an toàn, nhưng khi sàn lỗi 30% thì gần như mọi lỗi đều sinh thêm request. Tải lên sàn tăng đúng lúc sàn yếu nhất, sàn càng yếu hơn, lỗi càng nhiều: một vòng xoáy (retry storm). Shopee còn phạt app retry dồn dập (N8).

**Cách giải.** Dùng token bucket cho cả nhóm endpoint. Mỗi lời gọi mới nạp 0,1 lượt; mỗi lần thử lại tiêu 1 lượt; hết lượt thì không thử lại nữa mà trả lỗi lên. Kết quả là tổng số lần thử lại không vượt khoảng 10% tổng số lời gọi. Khi sàn khỏe, ngân sách luôn đầy, nên lỗi lẻ tẻ vẫn được thử lại. Khi sàn lỗi diện rộng, ngân sách cạn nhanh, và tải thêm do thử lại bị chặn ở khoảng 10%.

Budget khác breaker ở chỗ: breaker chỉ mở khi lỗi vượt ngưỡng (50%). Budget bảo vệ cả vùng lỗi 10–50%, nơi breaker còn đóng.

**Trong code:** `RetryBudget`, metric `connector_marketplace_retries_total{outcome="budget_exhausted"}`. Test: `N8_partialOutageDoesNotMultiplyRequests` (lỗi 1/3, dưới ngưỡng breaker).

### 5. Circuit breaker: biết khi nào thôi gọi

**Vấn đề.** Sàn sập hẳn thì mọi lời gọi đều chờ hết timeout rồi lỗi. Kết quả:

- Slot bị phí.
- Sàn đang hồi phục lại bị đổ thêm tải.
- Hai mươi Shop tạo hai mươi request vô ích.

**Cách giải.** Breaker là một máy trạng thái đặt trước lời gọi:

- **CLOSED** (bình thường): cho qua, và ghi kết quả vào một cửa sổ trượt (20 lời gọi gần nhất). Khi đủ số lời gọi tối thiểu (10) và tỷ lệ lỗi ≥ 50% (hoặc ≥ 80% lời gọi chậm hơn 3 s), breaker chuyển sang OPEN.
- **OPEN**: từ chối ngay mà không gửi request (fail fast). Lỗi trả về tức thì, việc lùi lịch, slot được giải phóng. Sau 30 s, breaker chuyển sang HALF_OPEN.
- **HALF_OPEN**: cho vài lời gọi thử (3). Nếu chúng thành công, breaker về CLOSED; nếu lỗi, về OPEN. Nhờ đó hệ thống tự phát hiện sàn sống lại mà không cần restart.

Ba quyết định quan trọng hơn chính các con số:

1. **Phạm vi.** Một breaker cho mỗi nhóm endpoint của mỗi sàn. Đặt cho cả sàn thì API đơn hỏng chặn luôn refresh token. Đặt theo Shop thì sàn sập phải "dạy" từng breaker một.
2. **Lỗi nào được tính.** Chỉ lỗi phía sàn. Token bị thu hồi của một Shop không nói gì về sức khỏe của sàn, nên phải **bỏ qua**, không tính là thành công.
3. **Vị trí so với retry.** Breaker nằm trong vòng thử lại, nên mỗi lần gửi là một mẫu. Breaker mở thì lần thử lại kế tiếp dừng ngay.

**Trong code:** `ShopeeResilience.Guard` (Resilience4j `CircuitBreakerConfig`), `connector.shopee.*.breaker`. Test: sàn sập, hồi phục, lỗi của một Shop, breaker đơn mở không chặn refresh.

### 6. Bulkhead: ngăn khoang để một chỗ thủng không chìm cả tàu

**Vấn đề.** Nhiều loại việc dùng chung một tài nguyên có hạn. Một loại hỏng thì chiếm hết tài nguyên đó, và loại đang khỏe chết theo. Ở đây tài nguyên chung là slot của hàng đợi, mà việc nhận theo "chờ lâu nhất trước". Khi API đơn hỏng, việc ORDER lùi lịch và chất đống với `next_run_at` cũ, nên việc `TOKEN` vừa tới hạn xếp sau tất cả.

**Cách giải.** Trước hết xác định đúng tài nguyên chung. Với thread pool cổ điển, bulkhead là mỗi loại việc một pool. Với virtual thread thì thread gần như vô hạn, nên tài nguyên thật là slot việc, kết nối, và hạn mức của sàn. Có hai lớp ngăn:

1. **Breaker riêng cho từng nhóm endpoint**: lỗi của nhóm này không đóng cửa nhóm kia.
2. **Ưu tiên khi chia slot**: `claim_due_syncs` nhận `TOKEN` trước. Ưu tiên theo hậu quả: token hết hạn thì mất Shop, ORDER trễ thì checkpoint sẽ bù.

Khi có thêm nơi gọi sàn (webhook, đẩy tồn), mới cần thêm semaphore giới hạn số lời gọi đồng thời cho từng nhóm. Đó là dạng bulkhead của Resilience4j cho virtual thread.

**Trong code:** migration `V202612141200`, `ShopeeResilience` (hai `Guard`). Test: `N7_hangingOrderApiDoesNotDelayTokenRefresh`, `N7_openOrderBreakerDoesNotBlockTokenRefresh`, `N7_tokenSyncIsClaimedBeforeOlderOrderSyncs`.

### 7. Kiểm chứng: bơm lỗi và bản cố ý làm sai

**Vấn đề.** Lớp chịu lỗi chỉ chạy khi có sự cố, nên bug của nó thường không ai thấy cho tới đúng hôm sàn sập.

**Cách giải.**

- Dựng một sàn giả qua HTTP thật (`FakeShopeeServer`) có nút bơm lỗi: treo, chậm, 5xx toàn bộ, lỗi một phần, lỗi theo Shop. Kiểm bằng bộ đếm phía sàn: sàn nhận bao nhiêu request, bao nhiêu trong đó là lời gọi khác nhau.
- Rồi cố ý phá từng phần (bỏ timeout, gộp breaker, bỏ budget…) để chắc mỗi phần có ít nhất một test đỏ. Bảng ở mục Seam và test cho thấy cả mười bản sai đều bị bắt.

**Trong code:** `FakeShopeeServer`, `MarketplaceResilienceTests`.

### Tự kiểm

| # | Câu phải trả lời được |
|---|---|
| 1 | Connect timeout và read timeout khác nhau thế nào? Read timeout của JDK `HttpRequest.timeout` và của Spring 7.1 khác nhau ở đâu? Sàn nhỏ giọt body thì cái nào bắt được? |
| 2 | Vì sao timeout từng lời gọi không đủ? Hạn chót 80% lease đến từ đâu? Vì sao không bắt đầu một lần gửi khi thời gian còn lại ít hơn một timeout? |
| 3 | Vì sao refresh token không được thử lại, còn `get_order_detail` thì được? "Lỗi mơ hồ" là gì? Với connection refused (chắc chắn chưa tới sàn) thì thử lại refresh có an toàn không? |
| 4 | Retry ở hai tầng (trong lời gọi và backoff của việc) nhân nhau thế nào? Vì sao để ít lần ở tầng trong? |
| 5 | Retry budget chặn được gì mà breaker không chặn? Thử tính số request khi sàn lỗi 30%, có và không có budget. |
| 6 | Vẽ ba trạng thái của breaker và điều kiện chuyển. `minimumNumberOfCalls` mặc định là 100 thì test "sàn sập" ra sao? |
| 7 | Vì sao breaker theo nhóm endpoint, không theo sàn, không theo Shop? Ba replica thì sàn nhận bao nhiêu request trước khi cả ba mở? Có nên dùng breaker chung qua Redis? |
| 8 | Vì sao `ShopeeApiException` phải nằm trong `ignoreExceptions` chứ không chỉ "không nằm trong `recordExceptions`"? |
| 9 | Với virtual thread, bulkhead bảo vệ tài nguyên nào? Khi nào cần thêm semaphore? |
| 10 | Breaker mở làm `consecutive_failures` tăng. Sau khi sàn hồi, Shop chờ tối đa bao lâu? Sửa thế nào? |

## Hỏi vặn

Không làm (chủ repo giao Claude làm cả case). Bảng "Tự kiểm" ở trên dùng thay.

## Ghi chú

Không viết (như trên).
