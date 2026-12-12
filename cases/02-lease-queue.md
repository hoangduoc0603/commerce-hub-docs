# Case 2: Hàng đợi có lease — `SKIP LOCKED`, lease hết hạn, checkpoint at-least-once

Trạng thái: **xong (2026-12-13)**. 31/31 test xanh. Claude viết phần lõi theo yêu cầu của chủ repo, trên khung chủ repo đã bắt đầu. Chủ repo kết case mà không làm vòng hỏi vặn, không viết ghi chú và không tự viết test; mục `## Quyết định` và `## Điểm cần học` thay cho ghi chú.
Service: `channel-connector` (repo [`commerce-hub-channel-connector`](https://github.com/hoangduoc0603/commerce-hub-channel-connector), thư mục `services/channel-connector`), việc `ORDER` (F2.4a, F5.2b, [ADR-0015](../adr/0015-marketplace-sync-as-postgres-work-queue.md)). Ticket tham khảo: [G1-19](../.scratch/g1-core-sync/issues/19-connector-lease-token.md) (phần hàng đợi; phần TOKEN thuộc case 4), [G1-20](../.scratch/g1-core-sync/issues/20-connector-pull-orders.md) (phần checkpoint).

## Vấn đề production

Tối 11.11, connector chạy 2 replica với vòng lặp cũ: mỗi 5 phút mỗi pod tự liệt kê mọi Shop `Active` rồi kéo đơn. 1.200 Shop bị gọi sàn hai lần mỗi vòng, Shopee trả 429 cho khoảng 30% request, và Shop vừa kết nối chạy Backfill 30 ngày trên cả hai pod cùng lúc. 21:40, pod-1 bị OOMKilled giữa cửa sổ 14:00–15:00 của một Shop: 40 trong 130 đơn đã lên Kafka, nhưng checkpoint đã dời tới `update_time` lớn nhất của trang đầu. 90 đơn còn lại không bao giờ được kéo, và nhà bán chỉ biết khi khách khiếu nại không nhận được hàng. Cùng đêm, pod-2 bị GC pause 6 phút; tỉnh lại, nó ghi checkpoint cũ của nó đè lên tiến độ pod-1 vừa ghi, Shop đó kéo lại 3 giờ dữ liệu và tiêu hết quota API của buổi tối.

## Ràng buộc

**Cố định** (ADR-0015, spec G1 mục "channel-connector")

- Bảng `sync_cursor` một dòng cho mỗi (Shop, loại việc), cột `checkpoint`, `next_run_at`, `lease_owner`, `lease_until`. Case này chỉ làm loại `ORDER`.
- Nhận việc bằng một hàm `SECURITY DEFINER` của `channel_connector_lookup`: lấy dòng tới hạn của Shop `Active` bằng `FOR UPDATE SKIP LOCKED`, đặt lease, **commit ngay**, chỉ trả ID. Hàm chỉ ghi cột lease.
- Không giữ transaction trong lúc gọi sàn. Mỗi instance chạy song song có giới hạn (`max-concurrent`).
- Chỉ ghi tiến độ khi còn giữ lease.
- Checkpoint là `time_to` của cửa sổ đã xong, theo **đồng hồ connector**. Cửa sổ kế bắt đầu từ `checkpoint − 10 phút`. Cửa sổ dài cắt thành đoạn tối đa 1 ngày, luôn ≤ 15 ngày (giới hạn Shopee). Checkpoint chỉ dời sau khi **mọi trang** của cửa sổ đã gửi Kafka và có ack (`acks=all`).
- Còn tụt lại thì tới hạn lại ngay; đã đuổi kịp thì chạy lại sau 5 phút cộng jitter tới 30 s. Lỗi tạm thời (sàn 5xx, 429, Kafka) thì lùi `next_run_at` theo backoff (khởi đầu 30 s, trần 15 phút), checkpoint không đổi.
- Phát `ChannelOrderSynced` lên `channel.orders`, key `orderId`. `syncSource` là `Backfill` khi còn tụt lại, `Poll` khi đã đuổi kịp.
- `JdbcClient` (ADR-0012), RLS theo Workspace (ADR-0010): mọi thao tác với một việc chạy trong context Workspace của việc đó. Đi qua PgBouncer `transaction`; `channel_connector_app` có `lock_timeout = 2s`.
- Giá trị cấu hình ở `SyncProperties` (`connector.sync.*`); test đặt lease 5 s, `max-concurrent` 3.

**Hành vi mà test chốt**

1. Nhiều instance cùng nhận việc thì không việc nào bị nhận hai lần, không việc nào bị bỏ sót; `lease_owner` là instance đã nhận.
2. Không nhận việc chưa tới hạn, việc của Shop không `Active`, việc có lease còn hạn (kể cả chính instance đang giữ). Lease hết hạn thì instance khác nhận được.
3. Sau khi nhận việc: không còn khóa dòng, không còn transaction mở. Trong lúc chờ sàn cũng vậy.
4. Instance mất lease (treo lâu hơn TTL) tỉnh lại thì không thay đổi gì trong `sync_cursor` mà instance sau đã ghi.
5. Việc xong (thành công hay lỗi) thì nhả: tới hạn lần sau, instance nào cũng nhận được ngay.
6. Kéo bù 30 ngày: mỗi cửa sổ ≤ 1 ngày cộng phần chồng lấn, các cửa sổ nối nhau không hở, mọi đơn lên topic, đơn cũ mang `Backfill`.
7. Cửa sổ bắt đầu đúng `checkpoint − 10 phút`; checkpoint mới bằng `time_to` đã hỏi sàn (sai số 1 ms).
8. Mọi trang và mọi lô chi tiết của cửa sổ đều lên topic; key là `orderId` (UUIDv5, ADR-0009); không type header.
9. Kafka lỗi giữa cửa sổ: checkpoint không đổi, lịch lùi; lần sau kéo lại đủ đơn.
10. Sàn lỗi ba lần liền: checkpoint không đổi, lần lùi thứ ba xa hơn lần đầu, không vượt trần.
11. Một instance chạy song song từ 2 tới `max-concurrent` việc; hai instance cùng chạy không bao giờ làm cùng một Shop cùng lúc.

**Chủ repo tự chọn**: câu SQL nhận việc và chữ ký hàm; TTL truyền vào hay cố định; có gia hạn lease không (ADR-0015 chọn không; đổi thì sửa ADR); nhả việc thế nào; phát hiện mất lease ở đâu và làm gì sau đó; công thức backoff và chỗ lưu số lần lỗi; cơ chế chạy song song; gửi Kafka theo trang hay theo cửa sổ; lấy giờ ở đâu cho `next_run_at` và `lease_until` (đồng hồ DB hay JVM); giá trị `instance-id` (khung đặt `${HOSTNAME:local}`); đổi schema bằng migration mới.

**Ngoài case** (Claude làm khi cần): luồng kết nối Shop và OAuth (F2.1a), token (case 4), việc `LISTING` và `TOKEN`, adapter Shopee và API đơn của `marketplace-sim` (SIM-07, SIM-08, ánh xạ trạng thái BR-32/BR-33), `GET /v1/shops` có tiến độ (F2.4a), metric độ trễ checkpoint, hàng đợi ưu tiên (N7), Dockerfile, CI, gitops. Adapter Shopee và `marketplace-sim` làm khi nối luồng sim → connector → order sau case này.

## Seam và test đỏ

Seam: `SyncQueue.claimDue` (nhận việc) và `SyncWorker.runDueOnce(instanceId)` (một vòng của một instance). Mỗi `instanceId` đóng vai một pod; test tắt vòng lặp lịch để tự gọi. Sàn là `FakeMarketplace` ở cổng `MarketplaceOrders`: giữ giới hạn Shopee (cửa sổ ≤ 15 ngày, ≤ 50 đơn mỗi lần lấy chi tiết, 20 mã mỗi trang), trả đơn **không** theo `update_time`, chặn, làm chậm hoặc làm lỗi được theo Shop. Kafka là container thật; `PublishFaults` bọc publisher của app để giả lập broker lỗi sau N event. Kết quả đọc ở `sync_cursor` (superuser, bỏ qua RLS) và topic `channel.orders`. Mỗi test bắt đầu với bảng rỗng.

| Test | Kiểm |
|---|---|
| `SyncClaimTests` | |
| `F2_4a_concurrentInstancesNeverClaimTheSameSync` | 60 việc, 3 Workspace, 4 instance nhận cùng lúc theo lô 5: không trùng, không sót, `lease_owner` đúng (hành vi 1) |
| `claimReturnsAtMostTheRequestedNumber` | Nhận tối đa `max` việc |
| `F5_2b_syncNotDueYetIsNotClaimed` | `next_run_at` ở tương lai |
| `F2_2a_syncOfDisconnectedShopIsNotClaimed` | Shop `Disconnected` |
| `syncWithLiveLeaseIsNotClaimedByAnotherInstance` | Lease còn hạn: B không nhận, A cũng không nhận lại |
| `syncWithExpiredLeaseIsClaimedByAnotherInstance` | A nhận rồi "chết"; hết lease thì B nhận |
| `claimCommitsAtOnceAndLeavesNoRowLock` | Sau `claimDue`: `FOR UPDATE NOWAIT` của test qua được, không transaction nào của app đang mở |
| `SyncLeaseTests` | |
| `F2_4a_instanceThatLostItsLeaseCannotOverwriteTheSync` | A treo ở lời gọi sàn quá TTL, B làm xong, A tỉnh lại: dòng `sync_cursor` giữ nguyên như B để lại |
| `F5_2b_finishedSyncCanBeClaimedByAnyInstanceAsSoonAsItIsDue` | Việc xong thì nhả |
| `F2_4a_noTransactionIsOpenWhileWaitingForTheMarketplace` | Trong lúc sàn treo: không transaction mở, dòng không bị khóa |
| `OrderSyncTests` | |
| `F2_4a_newShopBackfills30DaysInChunksOfAtMostOneDayWithoutGaps` | 90 đơn rải 30 ngày; chạy tới khi đuổi kịp (< 40 lần) |
| `F5_2b_windowStartsTenMinutesBeforeCheckpointAndCheckpointBecomesItsEnd` | Đơn ở `checkpoint − 8 phút` chỉ lấy được nhờ chồng lấn |
| `F5_2b_caughtUpShopIsPolledAgainAfterPeriodPlusJitter` | `next_run_at` trong [bắt đầu + 5 phút, kết thúc + 5 phút 30 s] |
| `F5_2b_everyPageOfTheWindowIsPublishedKeyedByOrderId` | 130 đơn, 7 trang, 3 lô chi tiết; key, `orderId`, `workspaceId`, không type header |
| `F2_4a_kafkaFailureMidWindowKeepsCheckpointAndRetryPublishesEveryOrder` | Broker lỗi sau 40 event |
| `F5_2b_marketplaceOutageBacksOffLongerEachTimeWithoutMovingCheckpoint` | Sàn 503 ba lần, rồi hồi |
| `SyncConcurrencyTests` | |
| `F2_4a_oneInstanceRunsAtMostMaxConcurrentSyncsInParallel` | 7 Shop, sàn chậm 400 ms: đỉnh song song từ 2 tới 3 |
| `F2_4a_twoInstancesTogetherSyncEveryShopWithoutWorkingOnTheSameShopAtOnce` | 12 Shop kéo bù 2 ngày, hai instance chạy vòng lặp cùng lúc |
| `ChannelIdsTests` (xanh sẵn, phần của Claude) | Cặp mẫu UUIDv5 của ADR-0009 |

Đã kiểm (2026-12-11): 18/18 đỏ vì `UnsupportedOperationException` của khung. Một cách làm hợp lệ (ngoài repo) làm cả 21 xanh trong khoảng 40 s, ba lần liền. Bỏ điều kiện lease khi ghi tiến độ thì test mất lease đỏ; bỏ `SKIP LOCKED` thì test bốn instance đỏ 3/3 lần.

Giới hạn đã biết: lỗi Kafka được giả lập ở lớp bọc **phía trên** publisher, nên test không phân biệt publisher chờ ack thật với publisher bắn rồi quên. Phần đó kiểm khi review.

Thêm khi viết code (2026-12-13):

| Test | Kiểm |
|---|---|
| `KafkaChannelOrderPublisherTests` (2) | `MockProducer`: `publish` chỉ trả về khi mọi event đã ack; một event lỗi thì ném. Lấp giới hạn đã biết ở trên |
| `F2_4a_instanceThatLostItsLeaseAndThenFailsCannotRescheduleTheSync` | Nhánh lỗi cũng bị lease chặn |
| `F2_4a_oneFailingShopDoesNotStopTheOthersInTheSameBatch` | Một Shop lỗi không kéo theo Shop khác |
| `F5_2b_windowWithoutOrdersStillMovesCheckpoint` | Cửa sổ rỗng vẫn dời checkpoint |
| `F5_2b_backoffStartsOverAfterASuccessfulRun` | Số lần lỗi là liên tiếp |
| `SyncWindowTests` (3), `BackoffTests` (1) | Tính cửa sổ và backoff, không cần container |

Đã kiểm (2026-12-13): 31/31 xanh, bốn lần liền, mỗi lần khoảng 45 s. Bảy bản cố ý làm sai, bản nào cũng có test đỏ:

| Làm sai | Số test đỏ |
|---|---|
| Publisher không chờ ack | 2 |
| `complete` không kiểm lease | 1 |
| `retryLater` không kiểm lease | 1 |
| Bỏ `FOR UPDATE … SKIP LOCKED` | 2 |
| Không đưa số lần lỗi về 0 khi xong | 1 |
| Đọc `sync_cursor` ngoài transaction (RLS lọc hết) | 13 |
| Bọc transaction quanh lời gọi sàn | 1 |

## Khung đã dựng

```text
services/channel-connector/                (repo commerce-hub-channel-connector)
  build.gradle, settings.gradle            Boot 4.2.0, Java 25, JDBC, Flyway, Kafka, Actuator, java-uuid-generator
  src/main/resources/application.yaml      producer acks=all, idempotence, JSON không type header; connector.sync.*
  …/db/migration/V202612111200__create_shop_and_sync_cursor.sql   shop, sync_cursor, RLS
  …/db/migration/V202612111210__create_claim_due_syncs.sql        quyền của _lookup; hàm nhận việc ◀── lõi
  …/db/migration/V202612131000__add_sync_cursor_consecutive_failures.sql
  …/application/SyncProperties.java        cấu hình
  …/application/CurrentWorkspace.java      chép từ order
  …/application/ChannelOrderEvents.java    dựng ChannelOrderSynced (UUIDv5, UUIDv7, giờ)
  …/application/port/in/SyncWorker.java    cổng vào
  …/application/port/out/SyncQueue.java, ShopRepository, MarketplaceOrders, ChannelOrderPublisher, ChannelOrderSynced
  …/application/SyncWorkerService.java     ◀── lõi: vòng đời một việc
  …/application/OrderSync.java             ◀── lõi: một cửa sổ đơn
  …/domain/SyncWindow.java, SyncCursor.java
  …/adapter/out/persistence/JdbcSyncQueue.java          ◀── lõi: claim, complete, retryLater
  …/adapter/out/messaging/KafkaChannelOrderPublisher.java   ◀── lõi: chờ ack
  …/adapter/out/persistence/JdbcShopRepository.java, WorkspaceTransactionListener (chép), InstantParameterSource (chép)
  …/adapter/in/scheduling/SyncScheduler.java   vòng lặp @Scheduled gọi SyncWorker; test tắt
  …/domain/Shop.java, ChannelIds.java      ChannelIds theo ADR-0009 (mục bổ sung 2026-12-11)
  src/test/…                               TestcontainersConfiguration (PostgreSQL + PgBouncer + Kafka),
                                           FakeMarketplace, PublishFaults, ConnectorDb, OrderTopicReader, 5 lớp test
```

Test chỉ đi qua `SyncQueue.claimDue` và `SyncWorker.runDueOnce`, trừ ba lớp test đơn vị thêm ngày 2026-12-13.

Chạy test (cần Docker, khoảng 1 phút):

```bash
cd services/channel-connector && ./gradlew test
```

## Lý thuyết đi kèm

1. PostgreSQL 18, [SELECT, mục "The Locking Clause"](https://www.postgresql.org/docs/18/sql-select.html#SQL-FOR-UPDATE-SHARE) (đoạn về `SKIP LOCKED` và hàng đợi) và [13.3 Explicit Locking](https://www.postgresql.org/docs/18/explicit-locking.html), phần row-level lock. Đọc lại [13.2.1 Read Committed](https://www.postgresql.org/docs/18/transaction-iso.html#XACT-READ-COMMITTED) (câu `UPDATE` gặp dòng vừa bị transaction khác sửa thì làm gì). Đọc trước khi viết hàm nhận việc.
2. _Designing Data-Intensive Applications_, chương 8, mục "Process Pauses" và "The Truth Is Defined by the Majority" (đoạn "The leader and the lock", "Fencing tokens"); Martin Kleppmann, [How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html) (2016). Đọc trước khi trả lời phần mất lease.
3. Kafka 4.3, [Producer configs](https://kafka.apache.org/43/configuration/producer-configs/) (`acks`, `enable.idempotence`, `delivery.timeout.ms`) và Spring for Apache Kafka, [Sending messages](https://docs.spring.io/spring-kafka/reference/kafka/sending-messages.html) (`KafkaTemplate.send` trả về gì). Đọc khi viết publisher.

## Quyết định

Claude chọn và viết (2026-12-12 hàm SQL, 2026-12-13 phần còn lại), theo yêu cầu của chủ repo. Không có vòng phản biện.

| Quyết định | Lý do | Đã loại |
|---|---|---|
| Nhận việc: một câu `WITH … FOR UPDATE OF c SKIP LOCKED` → `UPDATE … RETURNING`, chạy autocommit | Chọn, khóa và ghi lease nguyên tử; khóa dòng chỉ sống vài mili giây | Giữ khóa dòng suốt lúc làm việc: chiếm connection, và phải giữ transaction khi gọi sàn |
| Kiểm lease ngay trong câu `UPDATE` của `complete` và `retryLater` (`lease_owner = ? and lease_until > now()`) | Đọc lease rồi mới ghi thì lease có thể hết hạn ở giữa | Kiểm trong Java |
| `next_run_at`, `lease_until` theo đồng hồ DB; `checkpoint` theo đồng hồ JVM | Hai cột đầu chỉ được so với `now()` của DB. `checkpoint` là mốc gửi cho sàn, sai lệch do 10 phút chồng lấn bù | Trộn hai đồng hồ trên một cột |
| `instance-id` = `HOSTNAME` + UUID mỗi lần khởi động | Container khởi động lại trong cùng pod giữ `HOSTNAME` | Chỉ `HOSTNAME` |
| Không gia hạn lease (theo ADR-0015) | Đoạn 1 ngày ngắn hơn TTL 5 phút nhiều | Heartbeat: thêm một luồng có thể hỏng riêng |
| Gửi Kafka theo trang, dời checkpoint theo cửa sổ | Bộ nhớ không tăng theo số đơn; sàn không hứa thứ tự giữa các trang | Dời checkpoint theo trang |
| Số lần lỗi liên tiếp lưu ở cột `consecutive_failures` | Lần thử sau thường ở instance khác | Lưu trong bộ nhớ |
| Giới hạn song song bằng số việc nhận, mỗi việc một virtual thread | Việc đã nhận là lease đang chạy, không được nhận rồi để xếp hàng | Thread pool cố định có hàng đợi |
| `@Transactional` ở từng method của adapter, không ở service | RLS cần transaction, còn lời gọi sàn không được nằm trong transaction | `@Transactional` ở service |

**Rủi ro chấp nhận**

- Đơn vị việc dài hơn `lease-ttl` thì Shop đó không bao giờ tiến lên, mà còn được nhận lại liên tục. Dấu hiệu: log `Lost the lease` lặp lại cho cùng một Shop. Cách xử lý khi gặp: giảm `chunk` hoặc tăng `lease-ttl`; gia hạn lease thì sửa ADR-0015.
- Lỗi **vĩnh viễn** khi gửi Kafka (event quá `max.request.size`, sai quyền topic) không khác gì lỗi tạm thời: cả cửa sổ chạy lại mãi, tối đa 15 phút một lần, nên một đơn hỏng làm cả Shop đứng. Chọn đứng thay vì bỏ qua đơn, để không mất đơn âm thầm. Hiện chỉ có log `ERROR`; cần metric và cảnh báo theo `consecutive_failures` khi đưa connector lên lab.
- `runDueOnce` chờ việc chậm nhất của lượt, nên một Shop chậm làm các chỗ còn lại đứng không. Sửa khi số đo cho thấy cần (case 7 hoặc 8).
- Phân trang của sàn trong lúc đơn đang đổi có thể nhảy cóc một đơn, nếu cursor là vị trí trong danh sách. **Chưa xác minh** với Shopee; kiểm khi viết adapter.
- Instance mất lease vẫn gửi nốt event và gọi sàn tới hết cửa sổ. Dữ liệu đúng nhờ version guard của `order` (case 1); cái mất là quota API.

## Điểm cần học

Xếp theo mức quan trọng. Cột cuối là chỗ xem trong code.

| # | Kỹ thuật | Câu phải trả lời được | Xem ở |
|---|---|---|---|
| 1 | Hàng đợi trên PostgreSQL, `SKIP LOCKED` | `FOR UPDATE` thường khác gì; bỏ khóa thì hai instance cùng nhận ra sao ở Read Committed | `V202612111210`, `SyncClaimTests` |
| 2 | Lease và fencing | Vì sao lease hết hạn không có nghĩa là chủ cũ đã dừng; ai phải kiểm lease | `JdbcSyncQueue.complete`, `SyncLeaseTests` |
| 3 | Checkpoint at-least-once | Thứ tự "gửi, ack, rồi dời checkpoint"; đảo lại thì mất gì; vì sao cần bên nhận idempotent | `OrderSync.run` |
| 4 | Ack của Kafka producer | `send()` trả về lúc nào; `acks=all` bảo đảm gì; vì sao gửi hết rồi mới chờ | `KafkaChannelOrderPublisher` |
| 5 | Ranh giới transaction | Vì sao không `@Transactional` cả luồng; giữ transaction lúc gọi HTTP hại gì | `SyncWorkerService`, `JdbcSyncQueue` |
| 6 | Hai đồng hồ | Mỗi cột thời gian lấy giờ ở đâu và được so với giờ nào | `JdbcSyncQueue`, `SyncWindow` |
| 7 | Backoff, jitter, cô lập lỗi | Vì sao lưu số lần lỗi ở DB; một Shop lỗi có kéo Shop khác không | `SyncWorkerService.runOne`, `Backoff` |
| 8 | Virtual thread, structured executor, `ScopedValue` | Giới hạn song song nằm ở đâu; vì sao khai Workspace bên trong task | `SyncWorkerService.runDueOnce` |
| 9 | Test cho code đồng thời | Dựng "pod treo" thế nào; làm sao biết test bắt được lỗi thật | `FakeMarketplace.Gate`, `KafkaChannelOrderPublisherTests` |

## Hỏi vặn

Không làm (chủ repo chọn khi kết case). Cột "Câu phải trả lời được" ở mục `## Điểm cần học` dùng để tự kiểm.

Một câu chủ repo hỏi sau khi có code: **publish lỗi một hoặc tất cả event thì sao, retry ở đâu?** Retry có hai tầng. Producer tự gửi lại từng event khi lỗi tạm thời, tới `delivery.timeout.ms` (mặc định 2 phút). Quá hạn đó thì `publish` ném, checkpoint giữ nguyên, hàng đợi lùi lịch rồi chạy lại **cả cửa sổ**. Lỗi một event hay lỗi hết đều xử lý như nhau; các event đã ack được gửi lại, `order` áp lại đúng trạng thái đó nên kết quả không đổi (version guard `≥`, case 1). Lỗi vĩnh viễn: xem mục rủi ro.

## Ghi chú

Không viết (chủ repo chọn khi kết case).
