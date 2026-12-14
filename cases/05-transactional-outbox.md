# Case 5: Transactional outbox thay dual-write

Trạng thái: **xong (2026-12-14)**, chỉ có bản polling. Chủ repo kết case mà không làm Debezium (CDC); câu hỏi CDC ở mục `## Điểm cần học` vẫn dùng để tự kiểm. 203/203 test của `workspace` xanh, cả ở máy lẫn job `check` của CI. Job `image` của commit `0be636c` đỏ ở bước Trivy, do 3 CVE HIGH của glibc trong base image `eclipse-temurin:25-jre-noble`, không do code của case. Chủ repo bắt đầu tự làm (outbox + `@Scheduled` + ShedLock) rồi dừng giữa chừng và giao Claude rollback, làm nốt cả case. Không có vòng phản biện, không hỏi vặn, không có ghi chú; mục `## Quyết định` và `## Điểm cần học` thay cho ghi chú.
Service: `workspace` (repo `services/workspace`), event `MemberChanged` trên `workspace.members`. Yêu cầu liên quan: F1.2a, N11, N12, [ADR-0005](../adr/0005-kafka-from-g1-with-deliberate-dual-write.md), [ADR-0008](../adr/0008-keycloak-authn-only-members-replicated-via-kafka.md).

Chọn `workspace`, không chọn `order`: `order` chưa phát event nào. `workspace` đã có đúng bản "trước" mà ADR-0005 dựng sẵn để đo: port `MemberEventPublisher` gọi trong transaction, bản cài đặt gửi sau commit (`@TransactionalEventListener(AFTER_COMMIT)`), và lệnh phát lại để vá event mất.

## Vấn đề production

9:02 sáng, Owner gán Scope Shop A cho một nhân viên mới. Đúng lúc đó Kafka rolling restart, leader của partition 3 vắng gần ba phút. `workspace` commit Member, response 200, rồi gửi `MemberChanged` sau commit. Producer hết `delivery.timeout.ms` (120 s) và log `MemberChanged not sent`. Bản sao Member ở service khác (ADR-0008) không biết nhân viên đó, nên nhân viên nhận 403 cả buổi sáng, tới khi có người nhớ ra lệnh "phát lại". Cùng tuần, một pod `workspace` bị OOMKill ngay sau commit hạ một Quản lý xuống Vận hành. Event còn trong buffer của producer và mất theo pod. Người bị hạ quyền vẫn duyệt được thao tác của Quản lý ở service khác trong hai ngày (N11), và không log nào báo.

## Ràng buộc

**Cố định**

- Topic `workspace.members`: compact, 6 partition, key `workspaceId:accountId`. JSON của `MemberChanged` giữ nguyên (`MemberChangedEventTests` canh từng trường).
- Code domain gọi `MemberEventPublisher.publish()` **bên trong** transaction, như hiện nay. `MemberService` và `WorkspaceService` không đổi; chỉ thay bản cài đặt của port (ADR-0005: phải sửa domain nghĩa là ranh giới port đã rò).
- Commit lỗi thì không có event. Gọi `publish()` ngoài transaction thì lỗi ngay.
- Record mang `traceparent` của request đã gây ra thay đổi, kể cả khi record lên Kafka muộn (N12).
- Mọi lần gửi lên Kafka đi qua `ProducerFactory` của Boot (`KafkaTemplate` của Boot dùng nó). Đây là chỗ test bơm lỗi, cũng là chỗ có observation của Spring Kafka.
- PgBouncer `transaction`. RLS: bảng có cột `workspace_id` phải bật và FORCE RLS với đúng policy `app.workspace_id`. Bảng không có `workspace_id` phải nằm trong `GLOBAL_TABLES` của `RlsCatalogTests`, kèm lý do. `workspace_app` không có BYPASSRLS (`RlsCatalogTests` canh cả ba điều).
- Lab chạy 1 replica, nhưng thiết kế phải đúng khi chạy 2 replica: không mất event, thứ tự theo key giữ được.
- Khi Kafka khỏe, event lên topic trong vài giây (test chờ tối đa 15 s). Sau khi Kafka nhận lại, event dồn lên trong 30 s.
- Dữ liệu dùng để gửi event không được phình mãi theo thời gian.

**Hành vi mà test chốt**

1. Thay đổi commit lúc Kafka không nhận: request không chờ Kafka. Sau khi Kafka nhận lại, event lên topic và vẫn thuộc trace của request.
2. Nhiều thay đổi của một Member lúc Kafka không nhận: mọi version đều lên topic, và record cuối của key là bản mới nhất. Trùng thì chấp nhận được (consumer có version guard).
3. Transaction bắt đầu và ghi trước nhưng commit sau một transaction khác: event của nó vẫn lên topic.
4. Các hành vi đã có giữ nguyên: commit lỗi không có event, `publish()` ngoài transaction lỗi, đúng contract JSON, có `traceparent`, không có `__TypeId__`, PUT không đổi gì thì không phát, lệnh phát lại vẫn chạy.

**Chủ repo tự chọn**: dữ liệu event lưu ở đâu và lưu gì; bảng có `workspace_id` và RLS hay là bảng toàn cục; phần gửi lên Kafka chạy ở đâu, chu kỳ, kích thước lô; hai replica phối hợp thế nào; xóa hay đánh dấu sau khi gửi, dọn lúc nào; giữ trace bằng cách nào; gửi lỗi giữa lô thì làm gì; lệnh phát lại còn cần hay không. Làm bản polling trước; Debezium là phần mở rộng nếu còn giờ (learning-plan).

**Ngoài case**: Debezium (nếu còn giờ), metric độ trễ và số event tồn đọng kèm alert, số đo trước/sau trên lab (ADR-0005, C19.2), consumer của `workspace.members` ở service khác. Claude làm metric và số đo khi kết case nếu chủ repo muốn.

## Seam và test

Seam: HTTP API và `MemberService` → record trên `workspace.members` (đọc bằng consumer như service khác sẽ đọc, `MemberEvents`).

Bơm lỗi: `MemberChangedDeliveryTests.KafkaOutage` bọc mọi `Producer` mà `ProducerFactory` của Boot tạo. Trong lúc "Kafka không nhận", `send()` không chuyển record cho producer thật, và sau 3 s thì báo `TimeoutException` qua callback và `Future`, như producer thật khi hết `delivery.timeout.ms`. Đã thử và loại hai cách bơm lỗi bằng broker thật (lý do ghi ở đầu file test). Một trong hai cho kết quả đáng nhớ: với `docker pause`, producer báo lỗi `MemberChanged not sent` nhưng record vẫn có trên topic.

| Test | Kiểm | Với bản hiện tại |
|---|---|---|
| `MemberChangedDeliveryTests` (mới, context riêng) | | |
| `ADR0005_workspaceCreatedWhileKafkaIsDownIsPublishedAfterRecovery` | POST tạo Workspace lúc Kafka không nhận trả 201 trong dưới 3 s; metric `workspace.member.outbox.pending` ≥ 1 trong lúc đó; event của Owner lên topic sau khi Kafka nhận lại, `traceparent` cùng trace với request | **đỏ** → xanh |
| `F1_2a_changesCommittedWhileKafkaIsDownArePublishedWithNewestLast` | Thêm Member rồi hai PUT lúc Kafka không nhận; sau đó có đủ version 0, 1, 2 và record cuối của key là version 2 | **đỏ** → xanh |
| `ADR0005_eventOfTransactionThatCommitsLateIsStillPublished` | T1 ghi xong (đã flush) nhưng giữ transaction; T2 bắt đầu sau, commit trước, event của T2 lên topic; rồi T1 commit, event của T1 phải lên topic | xanh, canh (bản relay dùng mốc `id > lastId` làm test này đỏ) |
| `MemberChangedEventTests` (đã có, 8 test) | Contract JSON, `traceparent`, không phát khi không đổi, phát lại, commit lỗi không có event, `publish()` ngoài transaction lỗi | xanh, phải giữ xanh |
| `RlsCatalogTests` (đã có) | Bảng mới qua được kiểm RLS hoặc nằm trong `GLOBAL_TABLES` kèm lý do | xanh, phải giữ xanh |

Đã kiểm (2026-12-14): với bản dual-write hiện tại, 2 test đầu đỏ vì event mất (log `MemberChanged not sent`), không phải lỗi hạ tầng. Một bản outbox nháp hợp lệ làm cả 3 test mới và 16 test cũ liên quan xanh (bản kiểm không nằm trong repo).

Chủ repo viết thêm **ít nhất một test** cốt lõi. Ứng viên: hai relay chạy cùng lúc (giả lập 2 replica) mà không mất event và giữ thứ tự theo key; hoặc một kịch bản mà thiết kế của mình nêu ra nhưng bảng trên chưa có.

## Khung đã dựng

```text
services/workspace/
  …/application/port/out/MemberEventPublisher.java      port, giữ nguyên
  …/adapter/out/messaging/KafkaMemberEventPublisher.java bản dual-write hiện tại  ◀── chủ repo thay
  …/adapter/in/scheduling/ScheduledJobs.java             job nền (đã có @EnableScheduling, tắt ở profile migrate)
  src/main/resources/db/migration/                       ◀── chủ repo thêm migration
  src/test/…/MemberChangedDeliveryTests.java             test mới ở trên, kèm KafkaOutage
  src/test/…/MemberEvents.java                           thêm await(key, atLeast, wait)
```

Chủ repo viết bản cài đặt mới của `MemberEventPublisher`, migration, phần gửi lên Kafka và cấu hình đi kèm. Được sửa `ScheduledJobs` và `GLOBAL_TABLES` (nếu chọn bảng toàn cục, ghi lý do ngay đó).

Chạy (cần Docker):

```bash
cd services/workspace && ./gradlew test --tests '*MemberChangedDeliveryTests'
```

Lúc đỏ khoảng 1 phút 30 (hai test chờ hết 30 s). Cả nhóm liên quan: `./gradlew test --tests '*MemberChanged*' --tests '*RlsCatalogTests'`.

## Lý thuyết đi kèm

1. *Designing Data-Intensive Applications*, chương 11, mục "Databases and Streams": "Keeping Systems in Sync" (dual write) và "Change Data Capture". Đọc trước khi thiết kế.
2. Spring Framework, tài liệu chính thức: [Understanding the Declarative Transaction Implementation](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-decl-explained.html) (proxy), [Transaction Propagation](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html), [Transaction-bound Events](https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html). Đọc khi trả lời câu hỏi về ranh giới transaction.
3. Chris Richardson, [Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html), [Polling publisher](https://microservices.io/patterns/data/polling-publisher.html), [Transaction log tailing](https://microservices.io/patterns/data/transaction-log-tailing.html) (*Microservices Patterns*, mục 3.3.7). Đọc khi chọn cách gửi.

## Quyết định

Chủ repo giao Claude làm cả case (2026-12-14), nên các quyết định dưới là của Claude, chưa qua phản biện. Code nằm ở `adapter/out/messaging/OutboxMemberEventPublisher`, `adapter/out/messaging/MemberOutboxRelay`, `adapter/in/scheduling/ScheduledJobs` và migration `V202612141000__create_member_outbox.sql`. `MemberService`, `WorkspaceService` và port `MemberEventPublisher` không đổi dòng code nào (chỉ sửa comment).

1. **Ghi dòng outbox bằng `JdbcClient` trong transaction của use case.** `JpaTransactionManager` đưa connection của `EntityManager` cho `DataSourceUtils`, nên câu `INSERT` và các thay đổi JPA commit hoặc rollback cùng nhau. `publish()` ngoài transaction ném `IllegalStateException`, vì nếu không thì `INSERT` sẽ tự commit một mình.
2. **Bảng `member_outbox` là bảng toàn cục, không có RLS** (`GLOBAL_TABLES` ghi lý do). Relay gửi event của mọi Workspace trong một lần quét. Nếu bảng có RLS FORCE thì relay chạy ngoài Workspace sẽ thấy 0 dòng, và muốn đọc được thì phải cấp BYPASSRLS cho `workspace_app`, tức mở luôn bảng `member`. Không endpoint nào đọc bảng này.
3. **Cột:** `id` identity (để sắp xếp và xóa), `event_key`, `payload jsonb` (đúng JSON trên dây), `traceparent`, `created_at` (giờ DB). Không có cột `sent`.
4. **Xóa dòng sau khi broker ack, không đánh dấu `sent`, không dùng mốc `id > lastId`.** Mốc theo id làm mất event của transaction commit muộn: id được cấp lúc `INSERT`, còn dòng chỉ hiện ra lúc `COMMIT` (test 3 chốt điều này). Xóa ngay cũng giải quyết luôn chuyện bảng phình mà không cần job dọn; autovacuum lo phần dead tuple.
5. **Mỗi lần chỉ một relay chạy, chọn bằng `pg_try_advisory_xact_lock(int, int)` ở đầu transaction của relay.** Mọi pod đều chạy job mỗi 500 ms (`fixedDelay`), và pod không lấy được khóa thì bỏ qua lượt đó. Lý do phải có một relay duy nhất: nếu hai relay chạy song song (kể cả khi dùng `FOR UPDATE SKIP LOCKED`), version 1 và 2 của cùng Member có thể rơi vào hai pod khác nhau. Pod giữ version 2 gửi trước, topic compacted giữ bản tới sau, tức version 1 cũ. Khóa `_xact_` tự nhả khi commit, rollback hoặc khi connection chết (pod chết), nên không có thời hạn thuê phải canh, và dùng được qua PgBouncer `transaction`. Hai số `int` nằm ở không gian khóa khác với khóa một số `bigint` của Idempotency-Key.
6. **Gửi tuần tự từng dòng, chờ ack từng dòng (tối đa 10 s), dừng ở dòng lỗi đầu tiên**, rồi xóa những dòng đã gửi và commit. Không gửi tiếp các dòng sau dòng lỗi, vì dòng sau có thể là version mới hơn của cùng Member. Lần quét sau bắt đầu lại đúng từ dòng lỗi. Cái giá là mỗi event tốn một round-trip, chấp nhận được vì `MemberChanged` ít.
7. **At-least-once.** Pod chết sau khi broker ack mà trước khi commit lệnh xóa thì dòng đó được gửi lại. Hết 10 s chờ mà record vẫn tới broker sau đó thì cũng gửi trùng. Consumer bỏ bản trùng nhờ `memberVersion` (ADR-0008). Thứ tự theo key vẫn giữ: các lần gửi đi qua cùng một producer idempotent, theo thứ tự id.
8. **Giữ transaction trong lúc gửi Kafka**, vì khóa advisory phải sống suốt lượt quét. Lúc Kafka chết, relay giữ một connection tối đa khoảng 10 s mỗi lượt. Phương án tách đọc và xóa thành hai transaction thì cần khóa sống qua nhiều transaction (ShedLock hoặc lease trên một dòng), và khi đó phải canh thời hạn thuê.
9. **Trace (N12):** `publish()` lưu `traceparent` của span đang chạy. Relay dựng span `member-outbox send` làm con của trace đó, rồi `KafkaTemplate` (với `observation-enabled`) lấy span này làm cha của span producer và ghi `traceparent` vào header.
10. **Metric độ trễ:** gauge `workspace.member.outbox.pending` (số dòng chờ) và `workspace.member.outbox.oldest.age` (giây, tuổi dòng cũ nhất), cập nhật sau mỗi lượt quét ở mọi pod. Nên cảnh báo theo tuổi (ví dụ > 60 s), không theo số dòng. Alert và dashboard chưa làm.
11. **Lệnh phát lại vẫn giữ.** Nó không còn để vá event mất, mà để vá bản cũ trên topic khi lần phát lại chen với một PUT (xem mục dưới) và để nạp lại cho consumer mới.

**Còn hở, chưa làm**

- Dòng có payload hỏng (không đọc lại được thành `MemberChanged`) sẽ chặn cả hàng đợi, vì relay dừng ở dòng lỗi đầu tiên. Payload do chính service ghi nên khó xảy ra. Metric tuổi sẽ báo khi có chuyện; chưa có bảng dead-letter.
- Lần phát lại chen với một PUT trên cùng Member có thể ghi bản cũ vào outbox sau bản mới (lần phát lại đọc version N, PUT commit N+1 với id nhỏ hơn). Consumer có version guard nên không áp bản cũ, nhưng topic compacted giữ bản cũ cho tới lần đổi sau. Lỗi này có từ G1.
- Job 500 ms tạo một trace (span scheduled và span JDBC) cho mỗi lượt, kể cả khi không có gì để gửi, mà sampling đang ở 100%. Có thể lọc bằng `ObservationPredicate` nếu Tempo bị nhiễu.
- Debezium (transaction log tailing) không làm: kết case khi chưa có. Số đo trước/sau trên lab (C19.2) không làm.

## Điểm cần học

| Chủ đề | Câu phải trả lời được |
|---|---|
| Dual-write | Vì sao gửi sau commit làm mất event, và gửi trước commit làm sinh event ma? Có thứ tự nào của hai lần ghi mà an toàn không? |
| Ranh giới transaction | Cái gì bảo đảm `JdbcClient` và JPA dùng chung một connection? Nếu `JdbcClient` lấy connection từ một `DataSource` khác thì sao? |
| Mốc vs xóa | Vì sao `id > lastId` mất event khi có hai transaction chen nhau, dù id tăng dần? |
| Một relay | Vì sao `SKIP LOCKED` đủ cho hàng đợi việc (case 2) mà không đủ ở đây? Topic compacted làm hậu quả nặng thêm thế nào? |
| Khóa | Khác nhau giữa `pg_advisory_xact_lock`, `pg_advisory_lock` (session) và ShedLock khi chạy qua PgBouncer `transaction`, và khi pod chết giữa chừng? |
| Thứ tự khi lỗi | Vì sao relay dừng ở dòng lỗi đầu tiên thay vì bỏ qua dòng đó? |
| At-least-once | Liệt kê các chỗ có thể gửi trùng. Ai chịu trách nhiệm bỏ bản trùng? |
| Trace | Vì sao phải lưu `traceparent` vào bảng? Nếu không lưu thì trace trên Tempo trông thế nào? |
| CDC | Debezium thay phần nào của thiết kế này, và mang thêm rủi ro gì (replication slot, WAL phình)? |

## Hỏi vặn

Không làm (chủ repo giao Claude làm cả case). Cột "Câu phải trả lời được" ở mục `## Điểm cần học` dùng để tự kiểm.

## Ghi chú

Không viết.
