# Case 1: Consumer idempotent — version guard, DLT, rebalance

Trạng thái: **xong (2026-12-11)**. 15/15 test xanh. Kết không có ghi chú một trang và không có test do chủ repo viết (chủ repo chọn khi kết case); mục `## Quyết định` và `## Hỏi vặn` thay cho ghi chú.
Service: `order` (repo `services/order`), nhập `ChannelOrderSynced` (F5.2c, BR-32, BR-33). Ticket tham khảo: [G1-23](../.scratch/g1-core-sync/issues/23-order-ingest.md).

Đổi chỗ so với `learning-plan.md` bản đầu (`channel-connector`, bản sao Member): [ADR-0008](../adr/0008-keycloak-authn-only-members-replicated-via-kafka.md) giữ bản sao Member trong bộ nhớ, tự gán mọi partition, không consumer group. Bản sao đó không có rebalance, cũng không có lỗi DB tạm thời để phân loại. Chủ repo chọn `order` ngày 2026-12-09.

## Vấn đề production

Tuần 12.12, connector chạy Backfill 30 ngày cho một Shop mới song song với vòng Poll 5 phút. Cùng một đơn được phát hai, ba lần trong vài phút, và bản Backfill (cũ) thường tới **sau** bản Poll (mới). Giữa giờ cao điểm, rollout `order` 3 replica gây rebalance; khoảng 2.000 record đã ghi DB nhưng chưa commit offset được giao lại. Sau buổi tối đó, đơn đã "Đang giao" quay về "Chờ xử lý", một dòng đơn đã hủy sống lại và lịch sử trạng thái có dòng lặp. Cùng đêm, một bản connector lỗi phát một JSON hỏng: partition 2 đứng 40 phút, 3.000 đơn phía sau trễ theo.

## Ràng buộc

**Cố định**

- Topic `channel.orders`, key `orderId`, 3 partition trong test. Consumer group `order`, nên DLT là `channel.orders.order-dlt` (spec G1: `<topic>.<group>-dlt`).
- Event mang **trạng thái đầy đủ** của Order, version là `channelUpdateTime` ([danh mục event G1](../.scratch/g1-core-sync/spec.md)). Record chép sẵn ở `ChannelOrderSynced`.
- **Không có bảng inbox** (spec G1, mục "Nhận event"). Idempotent phải đến từ chính cách áp event.
- Mọi thay đổi của một event nằm trong một transaction; offset commit sau commit DB.
- Thứ tự theo `orderId` phải giữ, nên retry là retry chặn (không `@RetryableTopic`, [kafka.md](../standards/kafka.md) mục "Retry và DLT"). Lỗi tạm thời: backoff mũ 1 s → 60 s, tổng khoảng 5 phút, rồi DLT (spec G1).
- `order_app` có `lock_timeout = 2s` theo role (`order-roles.sql`); lab sẽ khai cùng giá trị.
- `JdbcClient` (ADR-0012), RLS theo Workspace của event (đã gắn sẵn ở listener).

**Hành vi mà test chốt**

1. Áp khi `channelUpdateTime` **≥** bản đang lưu; nhỏ hơn thì bỏ **toàn bộ** event: `orders`, `order_line`, `order_status_history` đều không đổi.
2. Sau khi áp, `order_line` của Order đúng bằng các dòng trong event.
3. `order_status_history` thêm một dòng khi `channel_status` khác bản đang lưu (hoặc lần đầu gặp); cột `status` là trạng thái chuẩn hóa sau khi áp.
4. `status` null: giữ trạng thái chuẩn hóa cũ, vẫn lưu trạng thái gốc và áp phần còn lại (BR-33). Lần đầu gặp thì `status` là NULL.
5. Lỗi vĩnh viễn vào DLT ngay, không chặn record phía sau. Với JSON hỏng, DLT giữ đúng byte gốc. Record DLT có header exception.
6. Lỗi DB tạm thời được retry tới khi thành công, không vào DLT.
7. Hai luồng áp hai version của cùng một Order cùng lúc: không luồng nào ném lỗi, kết quả luôn là version mới.

**Chủ repo tự chọn**: cách viết SQL áp event; lớp nào phân loại lỗi và danh sách lỗi vĩnh viễn đầy đủ (test chỉ nêu bốn ví dụ); cấu hình error handler và DLT; validate ở đâu, bằng gì; đổi schema (thêm hoặc bỏ cột, index, constraint) bằng migration mới.

**Ngoài case**: bản sao `listing_mapping` và `masterSkuId`, phát `OrderStockDemandChanged`, REST `GET /v1/orders`, che `recipient` (N11), metric và alert DLT, Dockerfile, CI, gitops. Claude làm khi case sau cần.

## Seam và test đỏ

Seam: JSON vào topic `channel.orders` → trạng thái trong PostgreSQL (đọc bằng superuser, bỏ qua RLS). Riêng test tranh chấp gọi thẳng cổng `OrderIngest` từ hai luồng. Mỗi lớp test gửi vào một partition riêng; test dùng "rào chắn" (một Order khác gửi sau, cùng partition) để biết các message trước đó đã xử lý xong.

| Test                                                                   | Kiểm                                                                                                              |
| ---------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `ChannelOrderIngestTests` (partition 0)                                |                                                                                                                   |
| `F5_2c_newOrderIsStoredWithLinesAndHistory`                            | Event đầu tiên tạo Order, dòng đơn, một dòng lịch sử, đúng Workspace                                              |
| `F5_2c_unknownFieldsAreIgnored`                                        | Trường lạ ở Order và ở dòng đơn không làm gãy                                                                     |
| `F5_2c_redeliveryOfSameEventChangesNothing`                            | Cùng record giao hai lần: không nhân dòng đơn, không nhân lịch sử                                                 |
| `F5_2c_olderEventArrivingLateIsIgnoredEntirely`                        | Bản cũ tới sau bản mới: Order, dòng đơn (số lượng đã hủy), lịch sử giữ bản mới                                    |
| `F5_2c_eventWithSameUpdateTimeIsApplied`                               | Version bằng nhau vẫn áp (≥)                                                                                      |
| `BR32_statusFollowsChannelEvenWhenGoingBackwards`                      | `SHIPPED` → `RETRY_SHIP`: trạng thái đi lùi theo sàn, lịch sử đủ ba bước                                          |
| `BR33_unknownChannelStatusKeepsNormalizedStatusAndStoresRaw`           | `status` null giữ `ToProcess`, lưu gốc, cờ hủy vẫn áp                                                             |
| `BR33_unknownChannelStatusOnFirstSightIsStoredWithoutNormalizedStatus` | Lần đầu đã là trạng thái lạ                                                                                       |
| `ChannelOrderDeadLetterTests` (partition 1)                            | Mỗi test: message lỗi, rồi một event hợp lệ phía sau phải áp trong 10 s                                           |
| `malformedJsonGoesToDltAtOnceWithOriginalBytes`                        | JSON hỏng vào DLT, đúng byte gốc, có header exception                                                             |
| `eventWithoutWorkspaceIdGoesToDltAtOnce`                               | Thiếu `workspaceId`                                                                                               |
| `eventWithoutChannelUpdateTimeGoesToDltAtOnce`                         | Thiếu version                                                                                                     |
| `eventWithNegativeLineQuantityGoesToDltAtOnce`                         | Số lượng âm                                                                                                       |
| `ChannelOrderTransientFailureTests` (partition 2)                      |                                                                                                                   |
| `transientDatabaseErrorIsRetriedNotDeadLettered`                       | Test khóa bảng `orders` 6 s; consumer nhận lỗi `55P03` vài lần, rồi áp được, DLT không có gì                      |
| `OrderIngestConcurrencyTests`                                          |                                                                                                                   |
| `F5_2c_twoConsumersApplyingSameOrderConcurrentlyKeepNewest`            | 30 vòng, mỗi vòng một Order mới, hai luồng cùng áp bản cũ và bản mới (giả lập consumer cũ và mới trong rebalance) |

Đã kiểm (2026-12-09): 14/14 đỏ với khung hiện tại; một cách làm hợp lệ làm cả 14 xanh trong khoảng 1 phút (bản kiểm không nằm trong repo).

Chủ repo viết thêm **ít nhất một test** cốt lõi, ví dụ cho một kịch bản mà thiết kế của mình nêu ra mà bảng trên chưa có.

## Khung đã dựng

```text
services/order/
  build.gradle, settings.gradle            Boot 4.2.0, Java 25, JDBC, Flyway, Kafka, Actuator
  src/main/resources/application.yaml      consumer group order, KIP-848, ErrorHandlingDeserializer + JSON
  src/main/resources/db/migration/V202612091200__create_orders.sql
                                           orders, order_line, order_status_history; RLS
  …/application/CurrentWorkspace.java       chép từ workspace
  …/adapter/out/persistence/WorkspaceTransactionListener.java   chép từ workspace
  …/application/port/in/ChannelOrderSynced.java   record của order
  …/application/port/in/OrderIngest.java   cổng vào
  …/adapter/in/messaging/ChannelOrderListener.java   @KafkaListener, gắn Workspace, gọi cổng
  …/application/OrderIngestService.java    ◀── chủ repo viết (đang ném UnsupportedOperationException)
  src/test/…                               Testcontainers (PostgreSQL 18.7 + PgBouncer + Kafka 4.3.2), test trên
```

Chủ repo viết `OrderIngestService` và mọi thứ nó cần (repository, SQL, migration bổ sung), cấu hình error handler và DLT. `ChannelOrderListener` được sửa thoải mái.

Chạy (cần Docker):

```bash
cd services/order && ./gradlew test
```

Lúc đỏ mất khoảng 6 phút vì mỗi test chờ hết timeout; lúc xanh khoảng 1 phút. Chạy một lớp: `./gradlew test --tests '*ChannelOrderIngestTests'`.

## Lý thuyết đi kèm

1. _Designing Data-Intensive Applications_, chương 11, mục "Fault Tolerance" (microbatching, atomic commit, idempotence) và "Reasoning about time". Đọc trước khi thiết kế.
2. Spring for Apache Kafka, [Handling Exceptions](https://docs.spring.io/spring-kafka/reference/kafka/annotation-error-handling.html) (`DefaultErrorHandler`, `DeadLetterPublishingRecoverer`, lỗi không retry) và [Kafka Consumer configs](https://kafka.apache.org/43/configuration/consumer-configs/) (`enable.auto.commit`, `max.poll.interval.ms`). Đọc khi làm phần DLT.
3. PostgreSQL 18, [13.2 Transaction Isolation](https://www.postgresql.org/docs/18/transaction-iso.html), phần Read Committed. Đọc khi làm test tranh chấp.

## Quyết định

Claude ghi từ phần hỏi đáp trong phiên (từ 2026-12-10 chủ repo không viết thiết kế vào file, [huong-dan.md](../agents/huong-dan.md) mục 2).

**Áp hay bỏ một event (chốt 2026-12-10; 14/14 test xanh)**

- Idempotent bằng version guard theo `channelUpdateTime` (≥ thì áp), không có bảng inbox.
- Tuần tự hóa hai consumer cùng xử lý một Order bằng `SELECT pg_advisory_xact_lock(hashtextextended(workspaceId || orderId, 0))` ở đầu transaction. Không đọc từ bảng `orders`, vì Order chưa tồn tại thì không có dòng nào để khóa (`SELECT … FOR UPDATE` không khóa được dòng chưa có).
- Hai lớp chặn bản cũ:
  - `ON CONFLICT … DO UPDATE … WHERE orders.channel_update_time <= excluded.channel_update_time`. `save` trả 0 dòng thì dừng, không ghi `order_line`, `order_status_history` (Claude sửa theo yêu cầu, chủ repo đã giải thích được cơ chế).
  - Đọc Order sau khi khóa, so `channelUpdateTime` trong Java để dừng sớm, và lấy trạng thái cũ cho BR-33 và cho quyết định ghi lịch sử.
- **Advisory lock mới là thứ giữ kết quả đúng, không phải điều kiện `WHERE`.** Chủ repo trả lời ban đầu là điều kiện `WHERE`; đo bác bỏ. Thí nghiệm 2026-12-10 (scratchpad, không vào repo): hai luồng cùng áp một Order mới, 200 vòng, nửa số vòng là giao trùng cùng một bản:

  | | Lỗi | Kết quả cuối sai | Lịch sử nhân đôi (100 vòng giao trùng) |
  |---|---|---|---|
  | Bỏ advisory lock, giữ `WHERE` + dừng khi `save` trả 0 (2 lần chạy) | 131 và 126 `DuplicateKeyException` trên `orders_shop_channel_order_key` | 34 và 36 | 34 và 42 |
  | Có advisory lock | 0 | 0 | 0 |

  `ON CONFLICT` chỉ bắt xung đột trên khóa đã nêu (`workspace_id, id`); ràng buộc BR-32 `(workspace_id, shop_id, channel_order_id)` vẫn nổ khi hai luồng cùng chèn lần đầu. `DuplicateKeyException` không nằm trong danh sách retry, nên trong Kafka bản đó vào DLT. Lịch sử nhân đôi vì quyết định ghi lịch sử dựa trên Order đọc trước khi bên kia commit. Điều kiện `WHERE` còn lại là lớp phòng hờ.
- Khóa theo transaction (`_xact_`) vì đi qua PgBouncer `transaction`. Khóa session nằm trên server connection: `unlock` chạy ở transaction sau, trên connection khác, thì không nhả được; khóa sống tới khi PgBouncer đóng connection đó. Event sau của Order đó chờ quá `lock_timeout` rồi retry, hết backoff thì vào DLT. Client nào được giao đúng connection đó thì lấy lại khóa ngay (khóa session lấy lại được nhiều lần), nên khóa không còn loại trừ ai.
- Chờ advisory lock cũng chịu `lock_timeout` (2 s): bên chờ nhận `55P03`, thành `CannotAcquireLockException`, được retry; lần sau đọc lại dưới khóa nên kết quả vẫn đúng.
- `orders`, `order_line`, `order_status_history` ghi trong một transaction.
- Còn để vòng hỏi vặn: transaction bảo đảm gì và không bảo đảm gì ở Read Committed.

**Phân loại lỗi (chốt 2026-12-10)**: bảng dưới.

### Phân loại lỗi

Mỗi dòng là một lỗi có thể xảy ra từ lúc nhận record tới lúc commit DB. "Phát hiện ở" là deserializer, listener, service hay DB. "Exception" là kiểu mà error handler nhìn thấy. "Hành động" chọn trong: retry rồi DLT, DLT ngay, dừng consumer, khác (ghi rõ). Mọi exception ném từ listener tới error handler đều được bọc trong `ListenerExecutionFailedException`; khi phân loại, xét kiểu ở trong chuỗi cause. Ô ghi "(hiện tại)" là hành vi của code lúc 2026-12-10, sẽ đổi theo thiết kế.

| Lỗi                                                  | Phát hiện ở                                                                                     | Exception                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Thử lại có thể thành công?       | Hành động                   | Lý do                                                                                                                                                       |
| ---------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------- | --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| JSON hỏng                                            | Deserializer (`ErrorHandlingDeserializer` bọc JSON)                                             | `DeserializationException`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Không                            | DLT ngay                    | Byte hỏng đọc lại bao nhiêu lần cũng hỏng                                                                                                                   |
| Thiếu `workspaceId`                                  | Listener: `CurrentWorkspace.callIn(null)` (hiện tại)                                            | `NullPointerException` (hiện tại)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Không                            | DLT ngay                    | Retry không làm trường tự xuất hiện. Không dùng chung kiểu exception với NPE do bug                                                                         |
| Thiếu `channelUpdateTime`                            | Service, hoặc DB nếu Order chưa có (hiện tại)                                                   | `NullPointerException` ở `isBefore`, hoặc `DataIntegrityViolationException` (NOT NULL, `23502`) (hiện tại)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Không                            | DLT ngay                    | Retry không tác dụng. Chỉ nên có một exception cho dữ liệu sai, không tùy Order đã có trong DB hay chưa                                                     |
| Số lượng dòng đơn âm                                 | Service: kiểm trong Java trước khi ghi (thiết kế); hiện tại DB `order_line_quantity_check` chặn | Exception dữ liệu sai của service (bước 2); hiện tại `DataIntegrityViolationException` (CHECK, `23514`)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Không                            | DLT ngay                    | Retry không thành công. Kiểm trong Java để một loại dữ liệu sai có một exception, như thiếu `channelUpdateTime`                                             |
| Chờ khóa quá `lock_timeout` (`55P03`)                | DB                                                                                              | **`UncategorizedSQLException`** (sửa 2026-12-10, đo bằng header DLT). Bản đầu của bảng ghi `CannotAcquireLockException`: sai. Từ Spring 6, `JdbcTemplate` chỉ dùng `sql-error-codes.xml` (nơi khai `55P03` → `CannotAcquireLockException`) khi ứng dụng tự đặt file đó ở gốc classpath; mặc định là `SQLExceptionSubclassTranslator` rồi tới `SQLStateSQLExceptionTranslator`, mà bộ này chỉ xét lớp SQLState `55`, không có trong bảng nào (mã nguồn `JdbcAccessor.getExceptionTranslator` và `SQLStateSQLExceptionTranslator`, spring-jdbc 7.1.0, đọc 2026-12-10). **Cách sửa (Claude, theo yêu cầu chủ repo):** đặt `src/main/resources/sql-error-codes.xml` chép bean PostgreSQL của Spring; có file này Spring dùng `SQLErrorCodeSQLExceptionTranslator` và `55P03` thành `CannotAcquireLockException` | Có                               | Retry có backoff rồi DLT    | (dòng mẫu)                                                                                                                                                  |
| Mất kết nối DB, pool cạn                             | Lúc mở transaction, hoặc giữa câu SQL                                                           | `CannotCreateTransactionException` (lúc mở; không phải `DataAccessException`), hoặc `DataAccessResourceFailureException` (giữa chừng; Spring xếp vào nhánh **Non**Transient)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Có                               | Retry có backoff rồi DLT    | Failover PostgreSQL hoặc PgBouncer khởi động lại chỉ vài giây, retry sau đó thành công                                                                      |
| Vi phạm CHECK hoặc NOT NULL của DB                   | DB                                                                                              | `DataIntegrityViolationException`; vi phạm UNIQUE (`23505`) là lớp con `DuplicateKeyException`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Không (CHECK, NOT NULL)          | _(chờ chốt, câu 7)_         | Dữ liệu sai đã lọt qua kiểm tra của Java                                                                                                                    |
| Hai consumer cùng `INSERT` một Order mới (rebalance) | DB                                                                                              | `DuplicateKeyException` (`23505`)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Tùy thiết kế nhánh "Order đã có" | Tạm theo mặc định: DLT ngay | Bàn lại khi phản biện check-then-act ở `apply`; thiết kế tốt thì dòng này không xảy ra                                                                      |
| Lỗi do code (`NullPointerException`, SQL sai)        | Service, repository                                                                             | `NullPointerException`; SQL sai là `BadSqlGrammarException` (`42xxx`)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Không                            | DLT ngay                    | Retry không sửa được bug; deploy bản sửa rồi phát lại từ DLT. Phát lại an toàn nhờ version guard: bản cũ tới sau bản mới thì bị bỏ theo `channelUpdateTime` |
| Exception không có trong bảng (mặc định)             |                                                                                                 |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Không giả định                   | DLT ngay                    | Chỉ retry những exception liệt kê là thử lại được; còn lại DLT ngay. Ít rủi ro hơn liệt kê những gì không retry                                             |

**Danh sách được retry (chốt 2026-12-10, Claude khuyến nghị theo yêu cầu của chủ repo).** Liệt kê từng kiểu, không lấy một lớp cha: ba kiểu nằm ở ba nhánh khác nhau, và lớp cha chung duy nhất là `NestedRuntimeException`/`RuntimeException`, rộng tới mức kéo theo `DataIntegrityViolationException` và cả NPE.

- `TransientDataAccessException` (và mọi lớp con): chờ khóa quá `lock_timeout` (`CannotAcquireLockException`), deadlock, hết thời gian câu lệnh. Lớp cha này đúng nghĩa "tạm thời" theo Spring, nên dùng nó thay cho từng lớp con.
- `DataAccessResourceFailureException`: mất kết nối giữa câu SQL. Spring xếp vào nhánh `NonTransient`, nhưng failover hay PgBouncer khởi động lại thì thử lại được.
- `CannotCreateTransactionException`: không lấy được connection lúc mở transaction (pool cạn, DB chưa lên). Không thuộc `DataAccessException`.

Mọi exception khác vào DLT ngay. Chỉ dòng chờ khóa có test (`ChannelOrderTransientFailureTests`); hai dòng mất kết nối chưa có test bao.

## Hỏi vặn

Ba vòng, 9 câu, 2026-12-10 và 2026-12-11. **Tốt**: 2. **Một phần**: 5. **Hổng**: 2.

| # | Câu | Kết quả | Chỗ cần sửa trong câu trả lời |
|---|---|---|---|
| 1 | Khi nào một record xử lý hai lần; vì sao lần hai vô hại | Một phần | Tình huống đúng (pod chết sau commit DB trước commit offset; rebalance). Nhưng advisory lock không liên quan tới giao lại **tuần tự**; lần hai vô hại vì guard `≥` áp lại cùng một trạng thái đầy đủ (ghi đè cùng giá trị, dòng đơn thay đúng như cũ, lịch sử chỉ thêm khi `channel_status` đổi) |
| 2 | Vì sao không cần inbox; khi nào cần | Tốt | Event mang trạng thái đầy đủ thì guard theo version là đủ; event mang delta hay lệnh ("trừ tiền") thì cần inbox |
| 3 | Vì sao retry chặn, không `@RetryableTopic`; giá phải trả | **Hổng** | Lý do là giữ **thứ tự theo key**: retry không chặn làm bản cũ quay lại sau bản mới, guard bỏ nó nhưng bước trạng thái đó mất khỏi lịch sử. Giá: một luồng consumer cho cả 3 partition nên một record kẹt làm đứng cả consumer; người mua vẫn đặt hàng trên sàn, người bán thấy danh sách đơn đứng yên và giữ tồn chậm, tức nguy cơ oversell giữa flash sale |
| 4 | Consumer "xác sống" sau khi bị đá khỏi group | Tốt | Commit offset bị từ chối vì epoch của member đã cũ (Kafka rào bằng epoch), không phải vì "B đã commit". Rào đó không chặn lệnh ghi DB, nên DB tự bảo vệ bằng version guard |
| 5 | Scale 10 lần | Một phần | Thiếu: tăng partition giữa chừng đổi ánh xạ key → partition, mất thứ tự trong lúc chuyển, nên chọn số partition dư từ đầu; giới hạn connection thật là `default_pool_size` của PgBouncer dùng chung mọi pod; hot key không phải vấn đề vì key là `orderId`, không phải `shopId` |
| 6 | Ba metric để biết consumer khỏe | **Hổng** | Cần: consumer lag (quan trọng nhất), số record vào DLT với alert khi > 0, số lần retry theo loại exception. "Số message đã xử lý" và "thời gian xử lý" chỉ báo có gì đó chậm, không báo vì sao |
| 7 | Transaction hứa gì ở Read Committed | Một phần | A trọn vẹn, I một phần: đúng. Advisory lock bù vào **I** (tuần tự hóa các transaction cùng Order), không phải C; C là bất biến của ứng dụng, đạt được nhờ A và I. Lỗi ở vòng 3 của test là **lost update**: quyết định ở Java dựa trên lần đọc đã cũ, Read Committed không chặn |
| 8 | Khi `≥` đi sai (cùng `update_time` theo giây, tới ngược thứ tự) | Một phần | Hậu quả đúng: bản cũ cùng giây được áp sau và ghi đè. Cách sửa "state machine trạng thái" mâu thuẫn BR-32 (trạng thái đi theo sàn, kể cả đi lùi). Hướng đúng hơn là thêm version phụ để phá hòa, ví dụ số thứ tự do connector cấp cho mỗi Order, rồi so cặp `(channelUpdateTime, seq)`. **Lỗ hổng còn mở của thiết kế**, ghi lại cho case 6 (webhook sai thứ tự) |
| 9 | Vì sao không dùng exactly-once của Kafka | Một phần | Ý chính chưa nói: transaction Kafka chỉ bao các thao tác **bên trong Kafka** (đọc offset, ghi topic). PostgreSQL nằm ngoài, nên commit DB và commit offset không thể nguyên tử; giao tới DB vẫn là at-least-once và consumer vẫn phải idempotent |

**Đọc thêm**

- Câu 6: [Spring Boot, Kafka metrics](https://docs.spring.io/spring-boot/reference/actuator/metrics.html) (`records-lag-max`) và [Kafka 4.3, Monitoring](https://kafka.apache.org/43/operations/monitoring/), phần consumer.
- Câu 3, 5: [Spring Kafka, Non-Blocking Retries, "How the pattern works"](https://docs.spring.io/spring-kafka/reference/retrytopic/how-the-pattern-works.html) (đoạn về thứ tự); [Kafka 4.3, Consumer rebalance protocol](https://kafka.apache.org/43/operations/consumer-rebalance-protocol/).
- Câu 7: DDIA chương 7, mục "Preventing Lost Updates" (atomic write, explicit locking, compare-and-set).
- Câu 8: DDIA chương 8, mục "Unreliable Clocks", đoạn "Timestamps for ordering events".
- Câu 9: DDIA chương 11, mục "Exactly-once execution of an operation"; [Kafka 4.3, Design, Message Delivery Semantics](https://kafka.apache.org/43/design/design/).

## Ghi chú

Không viết (chủ repo chọn kết case 2026-12-11). Dùng mục `## Quyết định` và bảng `## Hỏi vặn` để ôn khi phỏng vấn.

## Review khi kết case (Claude, 2026-12-11)

- Thêm test `F5_2c_concurrentRedeliveryOfSameEventDoesNotDuplicateHistory` (hai consumer cùng áp đúng một bản, chồng lên nhau). Đã kiểm: bỏ advisory lock thì cả hai test tranh chấp đỏ (`DuplicateKeyException` trên BR-32 và lịch sử nhân đôi); có khóa thì xanh.
- Không lỗi hành vi mới. Ghi lại, chưa sửa:
  - `InvalidQualityException` nên là `InvalidQuantityException`.
  - Số lượng 0 lọt qua kiểm tra Java (`< 0`), bị CHECK `quantity > 0` của DB chặn, ra `DataIntegrityViolationException`: vẫn vào DLT ngay, nhưng không qua exception dữ liệu sai riêng.
  - `findByWorkspaceIdAndId … FOR UPDATE` thừa khi đã có advisory lock; vô hại.
  - Lỗ hổng `≥` khi hai bản cùng `update_time` (giây) tới ngược thứ tự: còn mở, chuyển sang case 6.

