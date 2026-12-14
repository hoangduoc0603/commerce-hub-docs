# Case 7: Resilience — timeout, retry budget, circuit breaker, bulkhead

Trạng thái: **đề bài (2026-12-14)**. Làm trước case 6 theo yêu cầu của chủ repo.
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
| Sàn lỗi 50%: số request gửi đi so với số lời gọi khác nhau | ≤ 1,2 × + 3 |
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

**Ngoài case**

- 429 và `Retry-After`, hạn mức theo Shop: case 8.
- Adapter TikTok. N7 viết "một sàn chậm không làm chậm sàn khác"; ở đây hai nhóm endpoint của Shopee thay cho hai sàn.
- Nút chaos SIM-17 trong `marketplace-sim` và thí nghiệm trên lab: Claude làm khi kết case nếu cần số đo; test dùng `FakeShopeeServer`.
- Đường 401 → refresh, metric `channel_status_unmapped_total` (BR-33), API đơn của `marketplace-sim` (SIM-07, SIM-08).

## Seam và test

Seam: `SyncWorker.runDueOnce` (như `SyncScheduler`) → adapter Shopee thật → HTTP → `FakeShopeeServer`. Kết quả đọc ở bộ đếm request của sàn giả, dòng `sync_cursor`, `shop_authorization`, `shop` và topic `channel.orders`. Test không biết lớp chịu lỗi nằm ở đâu, tên gì, hay dùng thư viện nào.

`FakeShopeeServer` là sàn Shopee giả qua HTTP thật, chạy trong JVM của test. Nó kiểm chữ ký, access token và giới hạn như sàn thật. Nút bơm lỗi theo nhóm endpoint (`ORDER` gồm list và detail; `AUTH` là refresh): `hang` (nhóm `AUTH` xoay vòng token xong rồi mới treo), `failAll`, `failNext`, `failAlternate`, `failShop`. Sàn giả đếm request theo nhóm và theo Shop. Nó cũng đếm số lời gọi khác nhau: bỏ `timestamp`, `sign` và token đi, thì một lần thử lại có cùng khóa với lời gọi gốc.

`MarketplaceResilienceTests` (2026-12-14: 5 đỏ, 4 xanh sẵn):

| Hành vi | Test | Hiện tại |
|---|---|---|
| 1 | `N7_hangingOrderApiReleasesTheJobWithinItsTimeBudget` | Đỏ: treo |
| 2 | `F2_4a_oneTransientErrorIsRetriedWithinTheSameJob` | Đỏ: checkpoint không dời |
| 3 | `F2_4a_permanentErrorIsNotRetried` | Xanh sẵn; đỏ khi thử lại mọi lỗi |
| 4 | `BR10_refreshThatTimedOutIsNotSentAgain` | Đỏ: treo |
| 5 | `N8_fullOutageStopsRequestsAfterAFewFailures` | Đỏ: 20 request |
| 6 | `N4_requestsResumeSoonAfterTheMarketplaceRecovers` | Xanh sẵn; đỏ khi breaker không đóng lại kịp |
| 7 | `N7_errorsOfOneShopDoNotStopCallsForOtherShops` | Xanh sẵn; đỏ khi lỗi của Shop bị tính là lỗi của sàn |
| 8 | `N8_partialOutageDoesNotMultiplyRequests` | Xanh sẵn; đỏ khi thử lại không có giới hạn tổng |
| 9 | `N7_hangingOrderApiDoesNotDelayTokenRefresh` | Đỏ: token không được làm mới |

Test "xanh sẵn" chốt các bẫy mà lớp chịu lỗi ngây thơ hay mắc. Chúng phải còn xanh khi các test đỏ đã xanh.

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

Cả repo: `./gradlew test` (70 test, khoảng 1,5 phút).

## Lý thuyết đi kèm

1. Michael Nygard, _Release It!_ (bản 2, 2018): chương 4, các mục "Integration Points", "Blocked Threads" và "Cascading Failures"; chương 5, các mục "Timeouts", "Circuit Breaker", "Bulkheads" và "Fail Fast".
2. _Site Reliability Engineering_ (Google), chương 22 "Addressing Cascading Failures", mục về retry: [sre.google/sre-book/addressing-cascading-failures](https://sre.google/sre-book/addressing-cascading-failures/). Đọc kèm Marc Brooker, "Timeouts, retries, and backoff with jitter" (Amazon Builders' Library).
3. Tài liệu Resilience4j: CircuitBreaker (sliding window, các trạng thái, ngoại lệ nào được ghi nhận), Bulkhead, Retry. Javadoc JDK 25 của `java.net.http.HttpClient.Builder` và `HttpRequest.Builder` (các loại timeout).

## Quyết định

Chưa có. Claude ghi ở đây các quyết định chủ repo chốt trong vòng phản biện.

## Hỏi vặn

Chưa làm.

## Ghi chú

Chủ repo viết sau khi qua vòng hỏi vặn.
