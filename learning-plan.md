# Kế hoạch học theo case

Chốt 2026-12-09 ([ADR-0021](adr/0021-learn-by-technical-case-not-by-ticket.md)). Mục tiêu: Java senior developer trước, solutions architect sau. commerce-hub là phương tiện để học, không phải sản phẩm cần hoàn thiện.

**Ngân sách:** khoảng 250 giờ (10 giờ/tuần × 6 tháng), gồm khoảng 200 giờ thực hành case và khoảng 50 giờ lý thuyết ghép vào từng case. Xét lại danh sách sau case 2, dựa trên giờ thực tế.

## Danh sách case

| # | Case | Chủ repo tự viết phần lõi | Service | Lý thuyết đi kèm | Giờ dự kiến | Giờ thực tế | Trạng thái |
|---|---|---|---|---|---|---|---|
| 1 | Consumer idempotent: version guard, DLT, rebalance | Áp event bằng upsert có điều kiện; phân loại lỗi retry hay DLT | `order` nhập `ChannelOrderSynced` (đổi 2026-12-09, [case 1](cases/01-consumer-idempotent.md)) | Consumer group, offset, ngữ nghĩa giao nhận (DDIA ch. 11) | 15 | chưa ghi | Xong (2026-12-11) |
| 2 | Hàng đợi có lease: `SKIP LOCKED`, lease hết hạn, checkpoint at-least-once | Claim, gia hạn và nhả job; hai instance không làm trùng | `channel-connector`, việc `ORDER` ([case 2](cases/02-lease-queue.md)) | MVCC và khóa dòng của PostgreSQL; lease và fencing token (DDIA ch. 7–8) | 20 | chưa ghi | Xong (2026-12-13); Claude viết phần lõi, không hỏi vặn |
| 3 | Oversell và sổ cái tồn kho | `reserve`/`release` dưới tranh chấp, invariant, property-based test | `inventory` ([case 3](cases/03-oversell-ledger.md)) | Isolation level, lost update, write skew (DDIA ch. 7); JCIP ch. 2–3 | 25 | chưa ghi | Xong (2026-12-13); Claude viết phần lõi, không hỏi vặn |
| 4 | Token xoay vòng: single-flight refresh, AEAD | Một lần refresh khi nhiều luồng cùng hết hạn | `channel-connector` ([case 4](cases/04-token-refresh.md)) | `java.util.concurrent`, `CompletableFuture`, khóa (JCIP ch. 5, 14); OAuth refresh | 15 | chưa ghi | Xong (2026-12-14); Claude làm cả case, không hỏi vặn |
| 5 | Transactional outbox thay dual-write | Bảng outbox và relay (polling, Debezium nếu còn giờ) | `workspace`, `MemberChanged` ([case 5](cases/05-transactional-outbox.md)) | `@Transactional` bên trong: proxy, propagation, synchronization; CDC (DDIA ch. 11) | 20 | chưa ghi | Xong (2026-12-14), chỉ polling, bỏ Debezium; Claude làm cả case, không hỏi vặn |
| 6 | Webhook trùng, mất, sai thứ tự | HMAC, inbox, đối soát | `channel-connector` ([case 6](cases/06-webhook.md)) | Idempotency, thứ tự, exactly-once thật và giả (DDIA ch. 11–12) | 20 | chưa ghi | Xong (2026-12-15), inbox PostgreSQL trong connector ([ADR-0023](adr/0023-webhook-inbox-in-channel-connector.md)); Claude làm cả case, không hỏi vặn |
| 7 | Resilience: timeout, retry budget, circuit breaker, bulkhead | Bọc lời gọi ra sàn; chứng minh bằng sim bơm lỗi | `channel-connector` ([case 7](cases/07-resilience.md)) | Resilience4j bên trong, thread pool, backpressure (*Release It!*) | 20 | chưa ghi | Xong (2026-12-14), làm trước case 6; Claude làm cả case, không hỏi vặn |
| 8 | Rate limit phân tán: token bucket trên Redis, fairness giữa Shop | Bộ giới hạn đúng khi nhiều instance | `channel-connector` ([case 8](cases/08-rate-limit.md)) | Tính nguyên tử của Redis (Lua), token bucket và GCRA | 20 | chưa ghi | Xong (2026-12-15), GCRA bằng Lua trên Redis, fail open; Claude làm cả case, không hỏi vặn |
| 9 | Saga và compensation: state machine | Luồng nhiều bước có bù trừ khi lỗi giữa chừng | `order`, `inventory` | Mô hình nhất quán (DDIA ch. 9); *Microservices Patterns* ch. 4 | 25 | 0 | Chưa bắt đầu |
| 10 | Hiệu năng: JFR, pool, N+1, virtual thread, tải k6 | Tìm và sửa một nút cổ chai thật bằng số đo | service nóng nhất lúc đó | GC, bộ nhớ, heap dump, JFR (*Java Performance*, Oaks) | 20 | 0 | Chưa bắt đầu |

Ngoài kế hoạch, chỉ làm nếu còn giờ: CQRS, OpenSearch, Kafka Streams (G6); vận hành sâu (G7).

DDIA: *Designing Data-Intensive Applications*. JCIP: *Java Concurrency in Practice*. Lý thuyết Spring đọc ở tài liệu chính thức đúng phiên bản đang dùng.

## Quy trình một case

Chi tiết ở [`agents/huong-dan.md`](agents/huong-dan.md). Mỗi case có một file `docs/cases/NN-<slug>.md`.

1. **Đề bài** (Claude): vấn đề production, ràng buộc, test đỏ ở seam đã thống nhất, khung service và đầu vào giả lập. Không kèm lời giải.
2. **Thiết kế** (hỏi đáp trong phiên, sửa 2026-12-10): Claude hỏi và phản biện, chủ repo trả lời trong chat, không viết file. Claude ghi quyết định đã chốt vào mục `## Quyết định` của file case; quyết định khó đảo ngược thì Claude viết ADR, chủ repo duyệt.
3. **Code** (chủ repo): tự viết phần lõi tới khi test xanh. Kẹt thì hỏi; Claude gợi ý, không viết hộ phần lõi.
4. **Review và hỏi vặn** (Claude): review code, rồi hỏi khoảng 10 câu kiểu phỏng vấn senior hoặc architect. Điểm yếu ghi vào file case.
5. **Ghi chú** (chủ repo): một trang về vấn đề, cách làm, trade-off, phương án đã loại, số đo. Dùng lại khi phỏng vấn.

Sau đó Claude tự làm phần còn lại, không cần giao: nối service, gitops, đưa lên lab khi case cần, commit.

**Một case xong khi:** phần lõi chạy, chủ repo qua vòng hỏi vặn, ghi chú đã viết.

## Nhật ký giờ

Mỗi buổi một dòng: ngày, case, số giờ, việc chính. Chủ repo ghi, hoặc nhắn để Claude ghi.

| Ngày | Case | Giờ | Việc |
|---|---|---|---|

## Việc nền của Claude

Claude làm khi case cần, không chiếm giờ của chủ repo:

- Job `deploy` trong `ci.yml` của `workspace` (từ ticket G1-06, trước đây là việc của chủ repo).
- `gateway` lên lab (G1-10) khi có case cần đi qua gateway.
- `marketplace-sim` (G1-13, 14, 15) trước case 2 và case 4.
- Dependabot của `workspace` đang đỏ (`snappy-java`, `lz4-java`, `commons-lang3`).
