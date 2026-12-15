# Case 6: Webhook trùng, mất, sai thứ tự — HMAC, inbox, đối soát

Trạng thái: **xong (2026-12-15)**. Theo yêu cầu của chủ repo, Claude viết cả đề bài, phần lõi và test, rồi kết case luôn. Không có vòng phản biện, không hỏi vặn, không có ghi chú; mục `## Quyết định` và `## Điểm cần học` thay cho ghi chú.
Service: `channel-connector` (repo [`commerce-hub-channel-connector`](https://github.com/hoangduoc0603/commerce-hub-channel-connector), thư mục `services/channel-connector`). Yêu cầu liên quan: F5.2a, F5.2b, BR-30, BR-31, BR-20, N1, N2, N4, SIM-14; [ADR-0015](../adr/0015-marketplace-sync-as-postgres-work-queue.md), [ADR-0023](../adr/0023-webhook-inbox-in-channel-connector.md); Phần C5.1 của [requirements-and-techniques](../requirements-and-techniques.md).

## Vấn đề production

Flash sale 12.12, 20:00. Shopee bắn 40.000 `order_status_push` trong 15 phút. Endpoint cũ gọi `get_order_detail` ngay trong request, nên khi API đơn chậm (case 7), request quá 3 s. Shopee tính là thất bại và gửi lại sau 300 s, làm số push tăng gấp đôi. Đơn bị nhận hai lần thì giữ tồn hai lần. Một đơn bị đổi ngược từ "Chờ lấy hàng" về "Chờ thanh toán": push `UNPAID` gửi lại tới sau push `READY_TO_SHIP`, và endpoint tin trạng thái trong push. 21:30, tỷ lệ thành công còn 25% trên hơn 600 push trong 6 giờ, và Shopee **tắt subscription**. Push bị lỡ không bao giờ được gửi lại. Không ai biết đơn đang mất, vì không có số đo nào. Cùng lúc, một kẻ lạ POST hàng nghìn push giả vào endpoint công khai, và connector gọi sàn hộ cho từng cái.

## Ràng buộc

**Cố định**

- Push của Shopee, tra 2026-12-15 bằng trình duyệt tích hợp:
  - [developer-guide/18](https://open.shopee.com/developer-guide/18) (Last Updated 2023-01-16):
    - header `Authorization` = hex(HMAC-SHA256(partner_key, callback_url + "|" + body));
    - thành công là 2xx **và** body rỗng;
    - dưới 70% trên hơn 600 push trong 6 giờ thì có email cảnh báo, dưới 30% thì tắt subscription, push lỡ không gửi lại.
  - [push-mechanism/1](https://open.shopee.com/push-mechanism/1) (`order_status_push`, code 3, Last Updated 2023-08-14):
    - timeout 3 s, gửi lại sau 300 s, 1800 s, 10800 s;
    - "Sequence Guaranteed: No", "Can Repeated Same Message: Yes";
    - body `{"data":{"ordersn","status","update_time",…},"shop_id","code":3,"timestamp"}`.
- BR-30: kiểm chữ ký, ghi bền, trả lời; sai chữ ký thì 401 và không ghi gì; không bao giờ trả 2xx khi chưa ghi bền.
- BR-31: webhook chỉ là tín hiệu; lấy chi tiết từ API; Order chỉ đổi khi `update_time` mới hơn hoặc bằng bản đang lưu. Phía `order` đã có version guard (case 1).
- F5.2b: việc `ORDER` poll mỗi 5 phút với 10 phút chồng lấn (case 2) là đối soát; số đơn đối soát thấy thiếu phải đo được.
- Dùng lại adapter Shopee và lớp chịu lỗi của case 7, hàng đợi có lease của case 2, RLS theo Workspace.

**Ngoài case**

- Push loại khác: code 2 (thu hồi ủy quyền, BR-12), 12 (sắp hết hạn, BR-11), 4 (mã vận đơn). Endpoint trả 200 và bỏ qua.
- TikTok. SIM-14, SIM-15 trong `marketplace-sim`: test dùng `ShopeePusher` trong JVM.
- Tách service `webhook-ingress` riêng (ADR-0023). Đo N1 trên lab.

## Seam và test

Seam:
- endpoint `POST /webhooks/shopee` qua HTTP thật (`ShopeePusher` ký và gửi như Shopee);
- `WebhookWorker.processDueOnce` (như `WebhookScheduler`), `SyncWorker.runDueOnce` (việc `ORDER`, cũng là đối soát);
- kết quả đọc ở topic `channel.orders`, bộ đếm request của `FakeShopeeServer`, và bảng `webhook_inbox` (chỉ để kiểm "đã ghi bền").

`WebhookTests`, 12 test, xanh lúc kết case. Cả repo: 85 test, xanh 2 lần liên tiếp.

| Test | Kiểm điều gì |
|---|---|
| `BR30_validPushIsStoredAndAcknowledgedWithAnEmptyBody` | 200, body rỗng, có dòng `Pending`, không gọi sàn trong request |
| `BR30_pushWithAWrongSignatureIsRejectedAndNothingIsStored` | Sai khóa, ký trên URL nội bộ, lệch một ký tự, không phải hex, thiếu header, sửa body sau khi ký: đều 401 và không ghi gì. Hex hoa vẫn đúng |
| `N1_acknowledgementDoesNotWaitForTheMarketplace` | API đơn treo, push vẫn được trả 200 dưới 1 s |
| `F5_2a_pushForAnUnknownShopIsAcknowledgedAndDropped` | Shop không kết nối: 200, không ghi |
| `F5_2a_pushedOrderIsFetchedFromTheApiAndPublished` | Event mang trạng thái của API (`PROCESSED`), không của push |
| `BR31_pushesInReverseOrderEndWithTheLatestStatus` | AC của F5.2a: push `UNPAID` cũ tới sau, không event nào lùi về `PendingPayment` |
| `BR20_duplicatePushesCostOneFetchAndOneEvent` | 5 lần gửi cùng thay đổi, `timestamp` khác nhau: 1 dòng, 1 lần gọi sàn, 1 event |
| `F5_2a_pushesForOneOrderInOneBatchCostOneFetch` | 3 push khác nhau của một đơn trong một lô: 1 lần gọi sàn, 1 event |
| `F5_2a_twoInstancesDoNotProcessTheSamePush` | Hai instance, 20 dòng: mỗi Shop đúng một event, mỗi dòng `Done` |
| `F5_2a_fetchThatFailsIsRetriedLaterNotLost` | Sàn lỗi: dòng giữ `Pending`, trả lease, lùi lịch; sàn khỏe lại thì gửi được |
| `N4_reconciliationPublishesLostPushesAndCountsThemOnce` | Mất 2/3 push: poll kéo đủ 3 đơn, đếm đúng 2; poll chồng lấn lần sau không đếm lại |
| `F5_2a_oldProcessedPushesArePurgedButPendingOnesAreKept` | Dòng xong quá 7 ngày bị xóa, dòng `Pending` thì không |

**Bản cố ý làm sai** (script phá từng phần rồi chạy `WebhookTests`):

| Bản sai | Test đỏ |
|---|---|
| A. Chữ ký luôn đúng | `BR30_pushWithAWrongSignature…` |
| B. So chữ ký bằng `String.equals` trên hex | `BR30_pushWithAWrongSignature…` (hex hoa bị từ chối) |
| C. Chống trùng theo cả body | `BR20_duplicatePushes…` |
| D. Không gom đơn trong lô | `F5_2a_pushesForOneOrderInOneBatch…` |
| E. Nhận dòng không xét lease | `F5_2a_twoInstancesDoNotProcess…` |
| F. Lỗi gọi sàn mà vẫn đánh `Done` | `F5_2a_fetchThatFailsIsRetriedLater…` |
| G. Đối soát đếm cả phần chồng lấn | `N4_reconciliation…CountsThemOnce` |
| H. Dọn cả dòng `Pending` | `F5_2a_oldProcessedPushesArePurged…` |
| I. Shop lạ trả 404 | `F5_2a_pushForAnUnknownShop…` |

Bản B chỉ bị bắt ở chỗ hex hoa và hex thường. Tính chất "so sánh thời gian hằng" thì không test được bằng test chức năng; nó được giữ bằng review và bằng chú thích ở `ShopeePushSignature`.

## Khung đã dựng

Lệnh chạy (cần Docker):

```bash
cd services/channel-connector && ./gradlew test --tests '*WebhookTests'
```

## Lý thuyết đi kèm

1. Martin Kleppmann, _Designing Data-Intensive Applications_, chương 11: các mục "Idempotence" và "Fault Tolerance" (exactly-once là at-least-once cộng xử lý idempotent); chương 12: mục "Enforcing Constraints" (định danh của request, xử lý trùng end-to-end).
2. Tài liệu push của Shopee ở mục Ràng buộc. Đọc thêm phần webhook của Stripe ("Verify webhook signatures", "Handle duplicate events"), để thấy cùng các vấn đề này ở một bên gửi khác.
3. Chris Richardson, _Microservices Patterns_, chương 3: mục "Handling duplicate messages" (idempotent consumer, bảng message đã xử lý), đối chiếu với inbox ở đây.

## Quyết định

Chủ repo giao Claude làm cả case (2026-12-15), nên các quyết định dưới là của Claude, chưa qua phản biện. Code:
- `adapter/in/shopee/` (`ShopeePushController`, `ShopeePushSignature`, `ShopeePushProperties`);
- `application/WebhookIngressService`, `WebhookWorkerService`, `WebhookReconciliation`, `OrderSync`;
- `adapter/out/persistence/JdbcWebhookInbox`, `JdbcShopRepository`;
- `adapter/in/scheduling/WebhookScheduler`;
- migration `V202612151000__create_webhook_inbox.sql`.

```
┌────────┐ POST + HMAC  ┌──────────┐  INSERT   ┌───────────────┐
│ Shopee │─────────────▶│ endpoint │──────────▶│ webhook_inbox │
└────────┘◀── 200 ──────└──────────┘           └───────────────┘
    ▲                                                  │ claim, lease
    │ get_order_detail  ┌───────────────┐              │
    └───────────────────│ WebhookWorker │◀─────────────┘
                        └───────────────┘──▶ Kafka channel.orders
```

1. **Endpoint chỉ làm ba việc** (`ShopeePushController`). Thứ tự xử lý:
   1. Kiểm chữ ký trên **byte gốc** của body (`@RequestBody byte[]`, không để Spring parse JSON trước).
   2. Đọc vài field.
   3. Một câu tìm Shop, một câu `INSERT … ON CONFLICT DO NOTHING`.
   4. Trả 200 với body rỗng.

   Không gọi sàn. Mã trả về:

   | Tình huống | Trả về |
   |---|---|
   | Sai chữ ký | 401 |
   | DB lỗi | 500, để Shopee gửi lại |
   | Chữ ký đúng nhưng không dùng được: loại push khác, Shop không kết nối, body hỏng | 200 và bỏ qua |

   Gửi lại cũng không khác đi, mà mỗi lần không 2xx kéo tỷ lệ thành công tới ngưỡng tắt subscription. Đối soát kéo bù các đơn này.
2. **Chữ ký.** HMAC-SHA256 trên `callback_url + "|" + body`.
   - `callback_url` lấy từ cấu hình (`connector.shopee.push.callback-url`), đúng URL đã khai trên Console. Không suy ra từ request: sau Gateway, URL mà service thấy (`http://pod:8080/…`) khác URL Shopee đã ký.
   - So sánh bằng `MessageDigest.isEqual` trên byte, sau khi decode hex (hoa hay thường đều được).
   - Thiếu partner key thì mọi push bị từ chối; app vẫn khởi động.
3. **Không chống replay bằng timestamp.** Shopee gửi lại cùng một thay đổi tới 3 giờ sau, nên một cửa sổ thời gian chặt sẽ từ chối cả lần gửi lại hợp lệ. Replay một push thật cũng vô hại: nó chỉ là tín hiệu, bị chống trùng, và kết quả luôn là trạng thái mới nhất từ API.
4. **Chống trùng ba lớp:**
   1. `UNIQUE (workspace_id, shop_id, push_code, channel_order_id, channel_status, channel_update_time)`: khóa theo **nội dung thay đổi**, không theo byte của body, vì field `timestamp` có thể khác giữa các lần gửi (AS-14).
   2. Trong một lô, gom theo đơn: nhiều push của cùng một đơn chỉ tốn một mã trong `get_order_detail`.
   3. `order` chỉ áp event khi `channelUpdateTime` lớn hơn hoặc bằng bản đang lưu (case 1).

   Lớp 1 và 2 chỉ để tiết kiệm lời gọi sàn. Đúng đắn nằm ở lớp 3.
5. **Sai thứ tự: không dùng trạng thái trong push** (BR-31). Worker luôn lấy chi tiết mới nhất. Push cũ tới sau chỉ làm connector hỏi lại sàn và nhận trạng thái mới. Connector không tự so `update_time`, vì nó không giữ trạng thái đơn; `order` giữ.
6. **Inbox là một hàng đợi có lease**, chép mẫu `claim_due_syncs`:
   - Hàm `claim_webhook_inbox` là `SECURITY DEFINER` và dùng `FOR UPDATE SKIP LOCKED`.
   - Ghi kết quả trong transaction của Workspace, kèm điều kiện "lease còn hạn và còn là của mình".
   - Gửi Kafka (chờ ack) **rồi** mới đánh `Done`. Chết ở giữa thì gửi lại: at-least-once, vô hại nhờ lớp 3.
   - Hạn chót gọi sàn bằng 80% lease, tính từ lúc nhận lô (case 7). Mỗi lô tối đa 100 dòng và 8 Shop song song.
7. **Lỗi:**
   - Backoff theo `attempts` của từng dòng: 10 s, gấp đôi mỗi lần, trần 15 phút.
   - Quá 10 lần thì chuyển `Abandoned`, tăng `connector_webhook_abandoned_total` và log ERROR; đối soát lo phần còn lại.
   - Shop đã ngắt kết nối thì đánh `Done`.
8. **Đối soát đo được** (`WebhookReconciliation`, gọi từ `OrderSync` khi cửa sổ đã đuổi kịp):
   - Đếm đơn có `update_time` thuộc `(checkpoint cũ − grace, checkpoint mới − grace]` mà inbox chưa có push nào với `update_time` lớn hơn hoặc bằng. Kết quả vào `connector_reconciliation_found_missing_total{marketplace}`.
   - Các khoảng này nối tiếp nhau, nên mỗi đơn chỉ được xét một lần, dù cửa sổ kéo chồng lấn 10 phút.
   - `grace` 1 phút cho push tới trễ vài giây.
   - Đếm lỗi thì chỉ log, không làm hỏng việc kéo đơn.
9. **Dọn inbox:** `purge_webhook_inbox` xóa dòng `Done` hoặc `Abandoned` cũ hơn 7 ngày, mỗi lần tối đa 10.000 dòng, mỗi giờ một lần. Dòng `Pending` không bao giờ bị xóa ở đây. Giữ 7 ngày vì phải dài hơn khoảng đối soát nhìn lại (15 phút) và lịch gửi lại của Shopee (3 giờ).
10. **Quan sát:**
    - `connector_webhook_received_total{outcome=stored|duplicate|unknown_shop|ignored|invalid|bad_signature}`;
    - `http_server_requests_seconds{uri="/webhooks/shopee"}` cho N1;
    - `connector_webhook_abandoned_total`, `connector_reconciliation_found_missing_total`.

    Cảnh báo nên đặt:
    - tỷ lệ 2xx của endpoint dưới 90% trong 15 phút (còn xa ngưỡng 70% của Shopee);
    - `found_missing` tăng liên tục (webhook đang mất);
    - `bad_signature` tăng đột ngột (bị dò, hoặc partner key đã đổi).

**Rủi ro chấp nhận**

- Ingress chung tiến trình và DB với connector (ADR-0023). Connector hoặc PostgreSQL sập lâu thì có thể bị tắt subscription.
- Thứ tự trong lô theo `next_attempt_at` toàn cục: một Shop có flash sale đẩy Shop khác ra sau. Fairness thuộc case 8.
- Chưa giới hạn kích thước body ở endpoint công khai. Lên lab thì giới hạn ở Gateway.
- Push tới sau `grace` (ví dụ lần gửi lại 300 s của Shopee) bị đếm là mất. Đó là đúng ý: nó đã mất ở lần gửi đầu.
- BR-08 chưa được DB ép. Nếu một `shop_id` của sàn đang Active ở hai Workspace, push được ghi cho cả hai.

## Điểm cần học

Mỗi kỹ thuật dưới đây gồm: vấn đề, cách giải, và cách giải đó nằm ở đâu trong code. Bảng cuối mục là câu hỏi để tự kiểm.

### 1. Xác thực webhook bằng HMAC

**Vấn đề.** Endpoint webhook là URL công khai, không có đăng nhập. Ai biết URL cũng POST được, và mỗi push giả làm connector gọi sàn một lần.

**Cách giải.**
- Sàn và app cùng giữ một bí mật (partner key). Sàn gửi kèm HMAC của nội dung; app tính lại rồi so sánh. Không có khóa thì không tạo được chữ ký đúng, và sửa một byte là chữ ký sai.
- Ba chỗ hay sai:
  1. Ký trên JSON đã parse rồi in lại, thay vì trên **byte gốc**.
  2. Ký trên URL mà service thấy, thay vì URL đã khai với sàn.
  3. So sánh bằng `equals`. `equals` dừng ở byte sai đầu tiên, nên thời gian trả lời cho biết đã đúng bao nhiêu byte (timing attack). `MessageDigest.isEqual` luôn so hết.

**Trong code:** `ShopeePushSignature`, `ShopeePushController.receive` (`byte[]`, không phải DTO).

### 2. Trả lời nhanh, ghi bền trước khi trả 2xx

**Vấn đề.** Bên gửi đặt timeout (Shopee: 3 s) và tính tỷ lệ thành công. Xử lý trong request thì chậm theo sàn. Trả 2xx trước khi ghi bền thì pod chết là mất push: bên gửi đã coi là xong nên không gửi lại.

**Cách giải.**
- Trong request chỉ có kiểm chữ ký, một câu đọc và một câu ghi. Mọi thứ chậm (gọi API, gửi Kafka) chạy sau, ở worker.
- Mã trả về là một hợp đồng:

  | Tình huống | Trả về | Bên gửi làm gì |
  |---|---|---|
  | Đã ghi bền | 2xx | Coi là xong |
  | Chưa ghi được | 5xx | Gửi lại |
  | Không bao giờ dùng được | 2xx | Coi là xong, để không bị phạt vì tỷ lệ thành công |

**Trong code:** `ShopeePushController`, `WebhookIngressService`; test `N1_acknowledgementDoesNotWaitForTheMarketplace`.

### 3. Inbox: hàng đợi bền phía nhận

**Vấn đề.** Nhận xong rồi mới xử lý, nghĩa là cần một chỗ giữ việc qua crash và deploy, cho nhiều instance cùng lấy mà không trùng, và có retry.

**Cách giải.**
- Bảng `webhook_inbox` vừa là bản ghi vừa là hàng đợi, đúng mẫu case 2: claim bằng `SKIP LOCKED` và lease; ghi kết quả có kiểm lease; lùi lịch bằng backoff; quá số lần thì bỏ.
- Thứ tự "gửi Kafka rồi mới đánh `Done`" chọn at-least-once. Đảo lại (đánh `Done` trước) là at-most-once, tức có thể mất.
- Đây là bản đối xứng của outbox (case 5): outbox giữ việc **gửi đi** trong cùng transaction với thay đổi; inbox giữ việc **nhận về** trước khi xử lý.

**Trong code:** migration `V202612151000`, `JdbcWebhookInbox`, `WebhookWorkerService`.

### 4. Chống trùng nhiều lớp

**Vấn đề.** Webhook là at-least-once ("Can Repeated Same Message: Yes"). Thêm vào đó, đối soát và poll cũng gửi cùng đơn đó.

**Cách giải.**
- Chọn khóa trùng theo **danh tính nghiệp vụ** của sự kiện (đơn, trạng thái, `update_time`), không theo byte hay `timestamp` lúc gửi.
- Gom trong lô để bớt lời gọi.
- Sự đúng đắn cuối cùng đặt ở chỗ áp thay đổi: version guard ở `order`. Chống trùng ở đầu vào chỉ là tối ưu chi phí: lọt qua vẫn đúng, chỉ tốn thêm.

**Trong code:** ràng buộc `webhook_inbox_change_key`, `.distinct()` trong `WebhookWorkerService.processShop`, case 1.

### 5. Sai thứ tự: webhook là tín hiệu, API là sự thật

**Vấn đề.** Push không có thứ tự ("Sequence Guaranteed: No"), và lần gửi lại tới sau 5 phút tới 3 giờ. Tin trạng thái trong push thì đơn bị lùi trạng thái.

**Cách giải.**
- Coi push là "đơn X vừa đổi". Hỏi API trạng thái hiện tại rồi phát event mang trạng thái đầy đủ (event-carried state). Push cũ tới muộn chỉ dẫn tới một lần hỏi lại, và câu trả lời vẫn là trạng thái mới nhất.
- Nếu hai event vẫn tới `order` sai thứ tự, version guard theo `update_time` chặn bản cũ.
- Trade-off: thêm một lời gọi API cho mỗi đơn đổi. Đổi lại, không phải giữ hay sắp xếp gì ở connector.

**Trong code:** `WebhookWorkerService.fetch`; test `BR31_pushesInReverseOrderEndWithTheLatestStatus`.

### 6. Mất webhook: đối soát và đo nó

**Vấn đề.** Push có thể mất hẳn: sàn lỗi, subscription bị tắt, endpoint sập quá 3 giờ. Không có push thì không ai biết đang thiếu đơn.

**Cách giải.**
- Poll định kỳ theo `update_time`, có chồng lấn, là lưới an toàn. N4 (không mất đơn quá 15 phút) dựa vào nó, không dựa vào webhook.
- Webhook làm đơn tới nhanh (N2: p95 dưới 10 s). Poll làm đơn không bao giờ mất.
- Đo chênh lệch giữa hai đường: đơn poll thấy mà inbox chưa có push. Số này khác 0 nghĩa là webhook đang có vấn đề.
- Cái bẫy là đếm trùng do cửa sổ chồng lấn. Cách giải: mỗi lần poll chỉ "sở hữu" một khoảng nối tiếp `(c − grace, t − grace]`.

**Trong code:** `WebhookReconciliation`, `OrderSync.run`; test `N4_reconciliationPublishesLostPushesAndCountsThemOnce`.

### 7. Vòng đời dữ liệu của inbox

**Vấn đề.** Bảng nhận mỗi push một dòng thì lớn mãi, và câu claim chậm dần.

**Cách giải.**
- Index một phần (`WHERE status = 'Pending'`) giữ câu claim nhanh, dù bảng lớn.
- Xóa theo lô các dòng đã xong và quá hạn giữ. Hạn giữ phải dài hơn mọi thứ còn tra bảng: đối soát và lịch gửi lại của sàn.
- Không bao giờ xóa dòng chưa xong.

**Trong code:** `purge_webhook_inbox`, `WebhookScheduler.purge`, `WebhookWorkerService.purgeOld`.

### Tự kiểm

| # | Câu phải trả lời được |
|---|---|
| 1 | Vì sao phải kiểm chữ ký trên `byte[]` thay vì trên DTO? Vì sao `callback_url` lấy từ cấu hình? `String.equals` sai ở đâu, và vì sao test chức năng không bắt được? |
| 2 | Endpoint trả gì khi: sai chữ ký, DB sập, push code 2, Shop không tồn tại, body hỏng? Mỗi lựa chọn ảnh hưởng tỷ lệ thành công Shopee tính thế nào? |
| 3 | Vì sao không chống replay bằng `timestamp` trong 5 phút như Open API? Replay một push thật thì hậu quả là gì? |
| 4 | Khóa trùng của inbox là gì, vì sao không phải hash của body? Nếu khóa trùng sai và để lọt bản trùng thì hệ thống còn đúng không, nhờ đâu? |
| 5 | Pod chết sau khi gửi Kafka nhưng trước khi đánh `Done`: chuyện gì xảy ra? Đảo thứ tự hai bước thì sao? Đó là at-least-once hay at-most-once? |
| 6 | Push `UNPAID` (cũ) tới sau `READY_TO_SHIP`: đi qua những bước nào, và vì sao Order không lùi? Nếu connector dùng trạng thái trong push thì test nào đỏ? |
| 7 | Inbox khác outbox (case 5) ở đâu? Khác "bảng message đã xử lý" của idempotent consumer ở đâu? |
| 8 | Vì sao cửa sổ poll chồng lấn 10 phút mà metric không đếm trùng? `grace` để làm gì, đặt 0 thì sao? |
| 9 | Hạn giữ 7 ngày đến từ đâu? Đặt 10 phút thì metric đối soát sai thế nào? |
| 10 | Khi nào nên tách `webhook-ingress` thành service riêng (ADR-0023)? Kafka thay bảng inbox thì được gì, mất gì? |

## Hỏi vặn

Không làm (chủ repo giao Claude làm cả case). Bảng "Tự kiểm" ở trên dùng thay.

## Ghi chú

Không viết (như trên).
