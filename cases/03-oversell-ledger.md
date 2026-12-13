# Case 3: Oversell và sổ cái tồn kho — khóa, bất biến, property-based test

Trạng thái: **xong (2026-12-13)**. 66/66 test xanh. Theo yêu cầu của chủ repo, Claude viết cả phần lõi và `StockPropertyTests`, bỏ qua vòng phản biện. Chủ repo kết case mà không làm vòng hỏi vặn và không viết ghi chú; mục `## Quyết định` và `## Điểm cần học` thay cho ghi chú.
Service: `inventory` (repo [`commerce-hub-inventory`](https://github.com/hoangduoc0603/commerce-hub-inventory), thư mục `services/inventory`), yêu cầu F4.1a, F4.1b, F4.2a, F4.2b, F4.3a, BR-16 tới BR-21, BR-28, BR-29, N5, N16, [ADR-0007](../adr/0007-stock-balance-plus-ledger-in-one-transaction.md). Ticket tham khảo: [G1-31](../.scratch/g1-core-sync/issues/31-inventory-ledger.md), [32](../.scratch/g1-core-sync/issues/32-inventory-reservation.md), [33](../.scratch/g1-core-sync/issues/33-inventory-short-order.md), [34](../.scratch/g1-core-sync/issues/34-inventory-invariant-job.md).

## Vấn đề production

0:00 ngày 12.12, áo mã A còn 1 chiếc. Trong cùng một giây, một khách đặt trên Shopee và một khách đặt trên TikTok. Hai đơn nằm ở hai partition nên hai pod xử lý song song: pod nào cũng thấy còn 1 và ghi đã giữ 1. Màn hình báo Available bằng 0, không đơn nào bị đánh dấu thiếu hàng, và kho chỉ biết khi đi nhặt chiếc thứ hai. Cùng đêm, các đơn mua chung vài SKU hot làm 3% transaction chết vì deadlock. Sáng hôm sau, hai nhân viên cùng nhập bù hai SKU của một đơn thiếu hàng; cả hai SKU đã đủ nhưng đơn vẫn mang cờ thiếu hàng và nằm lại cả ngày. Kế toán cộng sổ cái thì ra số khác số trên màn hình, và không ai biết bên nào đúng.

## Ràng buộc

**Cố định**

- Bốn bảng trong `V202612131200__create_stock_tables.sql`: `stock_item` (số dư), `reservation`, `ledger_entry`, `order_inventory_state`. Số dư, Reservation và bút toán của một thao tác nằm trong **một transaction**; lệch nhau thì sổ cái thắng.
- ADR-0007 (chốt 2026-11-13): READ COMMITTED, khóa bi quan `SELECT … FOR UPDATE`, thứ tự khóa cố định cho mọi luồng: `stock_item` trước, `order_inventory_state` sau. Chủ repo phải bảo vệ được lựa chọn này. Thấy nó sai hoặc thiếu thì nêu kịch bản, sửa ADR.
- Event `OrderStockDemandChanged` mang **trạng thái đích** của cả Order kèm `orderVersion`. Không có bảng inbox.
- `JdbcClient` (ADR-0012), RLS theo Workspace (ADR-0010), đi qua PgBouncer `transaction`. `inventory_app` có `lock_timeout = 2s`; `deadlock_timeout` của PostgreSQL là 1 s.
- Một Warehouse mặc định mỗi Workspace, ID ở `WarehouseIds` (BR-17).
- `inventory_app` không có quyền `UPDATE`, `DELETE` trên `ledger_entry` (BR-28).

**Hành vi mà test chốt**

1. Sau khi áp event, Reservation đang mở của Order khớp đúng event: dòng giảm thì nhả phần chênh, dòng vắng mặt, bằng 0 hoặc chưa ghép thì nhả hết, dòng ghép sang SKU khác thì chuyển. `orderVersion` nhỏ hơn hoặc bằng bản đã áp thì không đổi gì.
2. Luôn giữ tồn, kể cả khi Available âm (BR-19).
3. Phần giữ **tăng** trên một SKU đã khai báo mà Available sau đó âm: Order có cờ Short order, bút toán có `caused_oversell`. Đơn tới sau khi đã âm sẵn cũng tính. (Ticket kiến trúc 10 viết "chuyển xuống âm", tức chỉ tính đơn đầu tiên; SRS BR-19 thắng.)
4. SKU chưa khai báo: không cờ, không Oversell, và không cản việc gỡ cờ.
5. Khai báo lần đầu mà Available âm: mọi Order có Reservation mở trên SKU đó có cờ, Oversell không tăng.
6. Gỡ cờ khi không còn SKU đã khai báo nào của Order bị âm, **kể cả khi nguyên nhân là thao tác của người khác** (khai báo, điều chỉnh, Order khác bị hủy).
7. "Đặt số tồn" với `expectedOnHand` đã cũ: ném `StaleOnHandException`, không đổi gì.
8. Không thao tác đồng thời nào được ném lỗi, trừ `StaleOnHandException`.
9. Kiểm bất biến tìm ra số dư bị sửa tay và không báo động giả khi hệ thống đang ghi.

Điều chỉnh **giảm** làm SKU đã khai báo xuống âm: SRS không nói có gắn cờ hay không, test không kiểm.

**Chủ repo tự chọn**: cách viết SQL khóa và cập nhật số dư; chia class; cách tìm các Order cần gỡ cờ; cách viết kiểm bất biến; đổi schema bằng migration mới.

**Ngoài case**: Kafka (consumer, DLT, phát `ShortOrderChanged`), REST, `Idempotency-Key`, quyền, job 5 phút và metric, Dockerfile, CI, gitops. Không làm khi kết case (2026-12-13): test của case đi qua cổng vào, không cần đầu vào thật, và `order` chưa phát `OrderStockDemandChanged`. Nối luồng `order` → `inventory` khi một case cần đầu vào thật: case 5 (outbox ở `order`) hoặc case 9 (saga `order`, `inventory`).

## Seam và test đỏ

Seam: ba cổng vào `StockDemands`, `StockDeclarations`, `StockAudit` → trạng thái trong PostgreSQL (đọc bằng superuser).

| Lớp test | Số test | Kiểm |
|---|---|---|
| `StockDemandTests` | 14 | Hành vi 1–4, 6, từng event một |
| `StockDeclarationTests` | 7 | Khai báo, điều chỉnh, số cũ, gắn và gỡ cờ (hành vi 5–7) |
| `StockConcurrencyTests` | 8 | Xem bảng dưới |
| `StockAuditTests` | 4 | Hành vi 9 |
| `LedgerAppendOnlyTests`, `WarehouseIdsTests` | 3 | Xanh sẵn, phần của Claude |

| Test tranh chấp | Kịch bản |
|---|---|
| `BR19_lastUnitSoldTwice` | Hai đơn cùng mua món cuối: Available −1, đúng một cờ, Oversell 1 |
| `BR18_twoOrdersMeetingANewSkuAtOnceBothReserve` | SKU chưa có dòng nào trong `stock_item` |
| `F4_2a_ordersSharingSkusInDifferentOrderNeverFail` | 8 luồng, 200 đơn, mỗi đơn cùng 4 SKU nhưng thứ tự dòng xáo trộn |
| `BR20_sameDemandAppliedByTwoConsumersAtOnceReservesOnce` | Một event áp hai nơi cùng lúc (rebalance) |
| `BR20_twoVersionsOfOneOrderAppliedAtOnceKeepTheNewest` | Hai version, mỗi version ghép dòng sang một SKU khác |
| `F4_1b_twoPeopleSettingOnHandFromTheSameFormOnlyOneWins` | Hai người cùng lưu từ một số On hand |
| `BR19_twoSkusRestockedAtOnceClearTheShortOrder` | Nhập bù hai SKU của một đơn thiếu cùng lúc |
| `BR29_mixedLoadKeepsBalancesEqualToLedger` | Trộn mọi thao tác trên 3 SKU, rồi cộng lại sổ cái |

Đã kiểm (2026-12-13): 33/36 đỏ vì `UnsupportedOperationException` của khung, 3 test còn lại xanh sẵn. Một cách làm hợp lệ (ngoài repo) làm cả 36 xanh ba lần liền. Mười một bản cố ý làm sai, bản nào cũng có test đỏ.

**Property-based test** (Claude viết theo yêu cầu): `StockPropertyTests`, cho BR-29. Sinh chuỗi thao tác ngẫu nhiên, kiểm bất biến, tái hiện được ca lỗi bằng seed. Viết bằng JUnit thường (`@ParameterizedTest` theo seed). Spec G1 ghi jqwik, nhưng jqwik 1.10.2 còn dựng trên JUnit Platform 1.x trong khi Boot 4.2 dùng JUnit 6, `jqwik-spring` dừng từ 01/2024, và từ bản 1.10 tác giả đề nghị không dùng jqwik cùng AI agent ([release notes](https://github.com/jqwik-team/jqwik/releases), tra 2026-12-13).

## Khung đã dựng

```text
services/inventory/
  build.gradle, application.yaml           Boot 4.2.0, Java 25, JDBC, Flyway
  …/db/migration/V202612131200__create_stock_tables.sql
  …/application/port/in/                   StockDemands, StockDeclarations, StockAudit, event, StaleOnHandException
  …/application/StockDemandService.java        ◀── chủ repo viết
  …/application/StockDeclarationService.java   ◀── chủ repo viết
  …/application/StockAuditService.java         ◀── chủ repo viết
  …/application/port/out/LedgerRepository, ReservationRepository, IdGenerator   (có sẵn bản JDBC, CRUD thường)
  …/domain/                                LedgerEntry, Reservation, StockReason, LedgerEntryType, WarehouseIds
  CurrentWorkspace, WorkspaceTransactionListener   chép từ order
  src/test/…                               Testcontainers (PostgreSQL + PgBouncer), InventoryDb, 6 lớp test
```

Chưa có repository cho `stock_item` và `order_inventory_state`: hai bảng đó phải khóa, nên thuộc phần lõi.

Chạy (cần Docker, khoảng 20 giây):

```bash
cd services/inventory && ./gradlew test
```

## Lý thuyết đi kèm

1. _Designing Data-Intensive Applications_, chương 7, mục "Preventing Lost Updates" và "Write Skew and Phantoms". Đọc trước khi trả lời phản biện.
2. PostgreSQL 18, [13.2.1 Read Committed](https://www.postgresql.org/docs/18/transaction-iso.html#XACT-READ-COMMITTED) và [13.3 Explicit Locking](https://www.postgresql.org/docs/18/explicit-locking.html) (row-level lock, deadlock). Đọc trước khi viết SQL khóa.
3. _Java Concurrency in Practice_, chương 2 (check-then-act, read-modify-write, bất biến nhiều biến) và chương 10 mục 10.1 (thứ tự khóa). Cùng vấn đề, ở trong một JVM.

## Quyết định

Chủ repo giao Claude viết lõi (2026-12-13), nên các quyết định dưới là của Claude, chưa qua phản biện. Code: `StockDemandService`, `StockDeclarationService`, `StockAuditService`, `JdbcStockItemRepository`, `JdbcOrderInventoryStateRepository`, `domain/StockItem`.

1. **Khóa bi quan, READ COMMITTED, đọc số dư bằng `SELECT … FOR UPDATE` rồi mới tính và ghi** (giữ ADR-0007). Số đọc sau khi có khóa là số mới nhất đã commit, nên tính trong Java không mất cập nhật. Cờ Short order cũng quyết từ số này. Loại: `UPDATE … SET reserved = reserved + n` (chống được lost update nhưng cờ vẫn phải đọc lại, và không có chỗ chung để ghi bút toán); optimistic lock (SKU hot trong flash sale thì retry dồn dập); SERIALIZABLE (lỗi 40001 phải retry cả transaction, vi phạm hành vi 8).
2. **Khóa mọi SKU bị chạm trong một câu `ORDER BY master_sku_id FOR UPDATE`**, gồm SKU của Reservation đang mở (có thể phải nhả) và SKU cần giữ. Thứ tự do PostgreSQL sắp, không dựa vào `UUID.compareTo` của Java (so có dấu). Chống deadlock bằng thứ tự toàn cục, không dựa vào retry.
3. **SKU chưa có dòng: `INSERT … ON CONFLICT DO NOTHING` theo cùng thứ tự rồi mới khóa** (BR-18). `FOR UPDATE` không khóa được dòng chưa tồn tại.
4. **Xếp hàng các event của cùng Order bằng `pg_advisory_xact_lock(hash(Workspace, Order))`**, lấy trước khi đọc version và Reservation mở. Không dùng `FOR UPDATE` trên `order_inventory_state`: dòng có thể chưa có, và khóa nó trước `stock_item` sẽ ngược thứ tự với luồng khai báo, sinh deadlock. Khóa tư vấn theo transaction nên chạy được qua PgBouncer `transaction`. Rủi ro chấp nhận: trùng hash 64 bit chỉ làm hai Order chờ nhau.
5. **Idempotent bằng trạng thái đích và `orderVersion`**: version ≤ bản đã áp thì bỏ qua; còn lại tính chênh lệch giữa đích và Reservation mở, nhả trước rồi giữ sau. Không cần inbox.
6. **Gỡ cờ (write skew)**: tìm ứng viên → khóa các dòng `order_inventory_state` theo `order_id` trong một câu → xét lại bằng một câu `UPDATE` **mới**. Câu mới ở READ COMMITTED có snapshot mới nên thấy số dư người vừa nhả khóa đã commit. Chỉ chạy câu `UPDATE` thì mỗi bên thấy SKU kia còn âm, không sửa dòng nào nên không khóa, cờ nằm lại.
7. **Kiểm bất biến bằng một câu SQL** (CTE gộp sổ cái, Reservation mở, nối với `stock_item`). Một câu là một snapshot nên không báo động giả khi đang ghi, không khóa ai. Chỉ báo, không tự sửa.
8. **Property-based test kiểu so với mô hình**, JUnit thường, 30 seed × 40 bước, tái hiện bằng `-Dinventory.seed=<n>`. Kiểm sau mỗi bước: BR-29 (hai cách độc lập), số dư từng SKU, Reservation mở từng Order, không có cờ nằm lại, Order vừa giữ vào SKU âm thì có cờ. Bốn bản cố ý làm sai (bỏ version guard, không gỡ cờ sau khi nhả, Oversell chỉ khi vừa qua 0, tính cả SKU chưa khai báo) làm đỏ 29, 28, 25 và 9 trên 30 seed.

Đo (2026-12-13, Mac, Testcontainers): 66/66 test xanh; `StockPropertyTests` khoảng 11 s, `StockConcurrencyTests` khoảng 6 s.

## Điểm cần học

Xếp theo thứ tự nên học. Cột cuối là chỗ xem trong code (`adapter/out/persistence/` viết tắt là `persistence/`).

| # | Kỹ thuật | Câu phải trả lời được | Xem ở |
|---|---|---|---|
| 1 | Lost update ở READ COMMITTED | Đọc rồi ghi trong Java, cộng tại chỗ (`reserved = reserved + n`) và `SELECT … FOR UPDATE` khác nhau thế nào khi hai đơn cùng mua món cuối; vì sao case này cần cách thứ ba | `persistence/JdbcStockItemRepository.lockAll`, `BR19_lastUnitSoldTwice` |
| 2 | Thứ tự khóa chống deadlock | Vì sao khóa mọi SKU trong một câu `ORDER BY master_sku_id`; thứ tự toàn cục giữa khóa Order, `stock_item`, `order_inventory_state` | `StockDemandService`, `F4_2a_ordersSharingSkusInDifferentOrderNeverFail` |
| 3 | Dòng chưa tồn tại (materializing conflicts) | `FOR UPDATE` trên dòng chưa có khóa được gì (PostgreSQL không có gap lock); `INSERT … ON CONFLICT DO NOTHING` làm bên sau chờ thế nào; khóa tư vấn theo SKU cũng đúng nhưng vì sao không chọn (chỉ là quy ước, thêm nhánh code, dòng đằng nào cũng phải có) | `JdbcStockItemRepository.lockAll`, `BR18_twoOrdersMeetingANewSkuAtOnceBothReserve` |
| 4 | Khóa tư vấn theo transaction | Vì sao dùng cho Order mà không dùng cho `stock_item`; vì sao phải là bản `_xact_` khi đi qua PgBouncer `transaction` | `persistence/JdbcOrderInventoryStateRepository.lockOrder` |
| 5 | Idempotent theo trạng thái đích | Version guard cộng tính chênh lệch thay cho inbox; vì sao nhả trước rồi giữ sau | `StockDemandService`, hai test `BR20_…` |
| 6 | Write skew | Khác lost update ở đâu; vì sao khóa dòng mình ghi không đủ; vì sao phải khóa dòng Order chung rồi xét lại bằng một câu **mới** | `JdbcOrderInventoryStateRepository.clearShortIfCovered`, `BR19_twoSkusRestockedAtOnceClearTheShortOrder` |
| 7 | Sổ cái chỉ thêm và kiểm bất biến | Vì sao `REVOKE` thay vì tin code; vì sao kiểm bằng một câu SQL thì không báo động giả | `StockAuditService`, `LedgerAppendOnlyTests`, `StockAuditTests` |
| 8 | Property-based test so với mô hình | Mô hình là gì; seed dùng để làm gì; làm sao biết test bắt được lỗi thật (bốn bản cố ý làm sai) | `StockPropertyTests` |
| 9 | Chọn cơ chế | Khóa bi quan, ghi nguyên tử, optimistic, SERIALIZABLE: mỗi cách hỏng khi nào; SKU hot trong flash sale thì cách nào chịu được | Mục `## Quyết định`, quyết định 1 |

## Hỏi vặn

Không làm (chủ repo chọn khi kết case). Cột "Câu phải trả lời được" ở mục `## Điểm cần học` dùng để tự kiểm.

Các câu chủ repo hỏi trong phiên (2026-12-13), mỗi câu đã có câu trả lời kèm sơ đồ: ba cách cập nhật tồn (đọc rồi ghi, cộng tại chỗ, `FOR UPDATE`); chèn trước rồi khóa; cấu trúc `INSERT … SELECT … unnest` và bản tương đương ở MySQL; khóa tư vấn thay cho chèn trước; write skew và chỗ chặn trong code. Câu trả lời đã gộp vào cột thứ ba của bảng trên.

## Ghi chú

Không viết (chủ repo chọn khi kết case).
