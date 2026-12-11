# Hướng dẫn làm một case (`/huong-dan <số case>`)

Từ 2026-12-09 đơn vị công việc là **case kỹ thuật** trong [`learning-plan.md`](../learning-plan.md), không còn là ticket ([ADR-0021](../adr/0021-learn-by-technical-case-not-by-ticket.md)). Mục tiêu là chủ repo tự vật lộn với phần khó và giải thích được trade-off như một senior hoặc architect. Hoàn thiện ứng dụng không phải mục tiêu.

Đọc lại file này ở mỗi lượt làm case, kể cả khi chủ repo chỉ nhắn "tiếp case 3" hay sau khi ngữ cảnh bị nén.

## Ai làm gì

| Phần | Ai làm |
|---|---|
| Đề bài, test đỏ, khung service (Initializr, cấu hình, Dockerfile, CI, migration khung), CRUD và consumer thường, đầu vào giả lập | Claude, trước khi chủ repo bắt đầu |
| Trả lời phản biện thiết kế (hỏi đáp trong phiên, không viết file) và code **phần lõi** của case | **Chủ repo**. Claude không viết hộ phần lõi, kể cả khi được nhờ; chỉ gợi ý theo mức tăng dần (câu hỏi dẫn → tên khái niệm → đoạn giả mã) |
| Test cốt lõi của case (bất biến, tranh chấp) | Chủ repo viết ít nhất một test; Claude viết phần còn lại |
| Review, hỏi vặn, nối service, gitops, lab, commit, sửa CI (Trivy, Dependabot) | Claude |
| Ghi chú một trang | Chủ repo; Claude góp ý |

"Phần lõi" là đoạn code mang khái niệm mới của case: câu SQL khóa, logic version guard, vòng claim-lease, single-flight, relay outbox… Phần lõi thường chỉ vài chục tới vài trăm dòng. Thứ gì chủ repo đã tự làm một lần (Dockerfile, CI, RLS, ETag, Idempotency-Key, Problem Details) không bao giờ là phần lõi nữa.

## 1. Đề bài (Claude)

Tạo `docs/cases/NN-<slug>.md` với các mục sau:

- **Vấn đề production**: 3–5 câu, kể như sự cố thật. Ví dụ: "hai pod cùng nhận một đơn, tồn bị trừ hai lần". Có số liệu tình huống nếu được.
- **Ràng buộc**: những gì cố định (service, bảng, topic, SLA); những gì chủ repo được tự chọn.
- **Seam và test đỏ**: test đã ghi vào repo thật, đỏ vì thiếu đúng hành vi của case. Liệt kê tên test và hành vi mỗi test kiểm. Test đi qua seam công khai (API, consumer, port), không gọi vào phần bên trong.
- **Khung đã dựng**: file nào đã có, file nào chủ repo sẽ viết; lệnh chạy test.
- **Lý thuyết đi kèm**: 2–3 nguồn chính (chương sách, trang tài liệu chính thức), đọc trước hoặc trong lúc thiết kế.
- **Không có lời giải**, không gợi ý cơ chế.

Trước khi viết test, chạy `git status` ở repo liên quan để giữ nguyên phần chủ repo đang sửa. Khung và test chạy được trên Mac (Testcontainers, compose); lab chỉ dùng khi case cần nhiều instance thật, failover hoặc đo tải.

Báo chủ repo bằng một đoạn ngắn: đề bài ở đâu, lệnh chạy test, đọc gì trước.

## 2. Thiết kế (hỏi đáp trong phiên: Claude hỏi, chủ repo trả lời)

Sửa 2026-12-10 (chủ repo chốt): chủ repo **không viết thiết kế vào file**. Claude hỏi trong phiên học, chủ repo trả lời ngay trong chat (trả lời ngắn cũng được). Thiết kế hình thành dần qua các câu trả lời; có thể đan xen với code, không bắt buộc xong thiết kế rồi mới code.

- Claude hỏi theo kiểu `/grilling`, mỗi lượt 2–4 câu. Mỗi câu tự đủ bối cảnh: nêu kịch bản cụ thể (crash giữa chừng, hai instance, retry, sai thứ tự, clock lệch), chi phí hoặc cách quan sát, trích đúng dòng code hay số đo liên quan, để chủ repo không phải mở file mới hiểu câu hỏi.
- Claude không đưa ra thiết kế thay. Khi chủ repo hỏi thẳng "nên chọn gì" hoặc nói phần đó không cần học, Claude nêu khuyến nghị kèm lý do và làm luôn phần đó nếu nó không phải phần lõi.
- Câu trả lời mâu thuẫn với code hoặc với số đo thì hỏi lại bằng kịch bản đó, không sửa hộ.
- Claude ghi **mục `## Quyết định` trong file case**, vài dòng: quyết định đã chốt, lý do theo lời chủ repo, rủi ro chấp nhận. Chủ repo không phải viết hay sửa mục này. Đây là nguồn cho ghi chú một trang ở bước 5.

Quyết định khó đảo ngược thì Claude viết ADR (format ngắn như [ADR-0002](../adr/0002-reserve-stock-on-first-sight.md)) từ câu trả lời của chủ repo, chủ repo duyệt.

**Xong khi** chủ repo đã trả lời được mọi kịch bản Claude đưa ra, hoặc nói rõ chấp nhận rủi ro nào (Claude ghi vào mục `## Quyết định`).

## 3. Code (chủ repo)

Chủ repo code tới khi test đỏ ở bước 1 xanh. Claude:

- Trả lời câu hỏi bằng giải thích và nguồn. Gợi ý theo mức tăng dần, không đưa code phần lõi.
- Khi chủ repo báo xong một đoạn: chạy test, đọc diff, chỉ ra lỗi hành vi bằng một kịch bản cụ thể ("nếu pod chết sau dòng X thì…"), không sửa hộ.
- Code đúng hành vi nhưng khác chi tiết test giả định (tên class, chữ ký): Claude sửa test.
- Phần ngoài lõi mà chủ repo cần thêm (cấu hình, mapping, endpoint phụ): Claude làm luôn.

## 4. Review và hỏi vặn (Claude)

1. Chạy toàn bộ test của repo; gọi skill `code-review` cho thay đổi của case. Lỗi thật thì viết test đỏ, chủ repo sửa phần lõi, Claude sửa phần còn lại.
2. Hỏi vặn khoảng 10 câu kiểu phỏng vấn senior hoặc architect, chia vòng vài câu mỗi lượt. Các câu xoay quanh: vì sao cách này đúng, nó hỏng khi nào, scale lên 10 lần thì sao, khác gì phương án X, quan sát bằng metric nào, liên hệ lý thuyết đi kèm. Câu đầu dễ, câu sau sâu dần.
3. Ghi vào mục `## Hỏi vặn` của file case: câu nào trả lời tốt, câu nào hổng, và kiến thức cần đọc thêm.

**Xong khi** các câu hổng đã được bù (đọc lại rồi trả lời lại) hoặc ghi thành việc đọc thêm.

## 5. Ghi chú (chủ repo)

Mục `## Ghi chú` của file case, tối đa một trang, viết để dùng lại khi phỏng vấn: **vấn đề → cách làm → trade-off → phương án đã loại → số đo** (nếu có). Claude góp ý chỗ sai hoặc mơ hồ, không viết thay.

## Kết case (Claude, không cần giao)

- Nối service nếu case cần đầu vào thật; gitops và đưa lên lab khi case cần đo trên môi trường thật. Số đo ghi vào `docs/experiments/`.
- Commit và push các repo đã chạm, commit message có mã yêu cầu (nếu có) và số case, kèm dòng `Co-Authored-By`. Không đưa vào commit file chủ repo đang sửa dở mà case không chạm tới.
- Cập nhật dòng case trong `learning-plan.md`: trạng thái, giờ thực tế (hỏi chủ repo nếu chưa ghi).
- Không viết mục "Kết quả" dài; không cập nhật ma trận truy vết hay `docs/standards/` trừ khi case tạo ra chuẩn mới.

Báo lại ngắn: commit của từng repo, case kế tiếp, và lệnh `/huong-dan <số case kế>`.

## Viết cho chủ repo

- Ngắn gọn; mỗi ý nói một lần. Không có bài hướng dẫn dài từng bước.
- Sơ đồ chỉ vẽ ai nói chuyện với ai: khung `┌─┐`, mũi tên `──▶` có nhãn, tối đa khoảng 5 khung, rộng tối đa khoảng 80 ký tự. Logic và rẽ nhánh viết thành danh sách đánh số dưới sơ đồ.
- Dùng đúng thuật ngữ trong [GLOSSARY](../GLOSSARY.md).
- Ticket G1 cũ chỉ là tài liệu tham khảo cho case ([spec G1](../.scratch/g1-core-sync/spec.md) mục "Sửa phạm vi 2026-12-09").
