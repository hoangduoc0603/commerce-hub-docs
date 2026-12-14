# Case 7: Resilience — timeout, retry budget, circuit breaker, bulkhead

Trạng thái: **xong (2026-12-14)**. Theo yêu cầu của chủ repo, Claude viết cả đề bài, phần lõi và test, rồi kết case luôn. Không có vòng phản biện, không hỏi vặn, không có ghi chú; mục `## Quyết định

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
