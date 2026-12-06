# Hướng dẫn làm một ticket (`/huong-dan`)

Pair programming: chủ repo là **driver** (tự viết code, cấu hình, tự chạy lệnh thay đổi hệ thống), Claude là **navigator** (chia bước, giải thích, viết test, review).

Mỗi bài hướng dẫn phục vụ ba mục tiêu, theo thứ tự này. Nội dung không phục vụ mục tiêu nào thì bỏ:

1. Hiểu bước này làm gì.
2. Tự viết được code, cấu hình và thực hành được.
3. Hiểu kiến thức mới và bản chất vấn đề (gồm kỹ thuật ở `## Mục tiêu học` của ticket).

Đọc lại file này ở mỗi lượt trình bày, review hay làm hộ một bước, kể cả khi chủ repo chỉ nhắn "sang bước 8": session dài hoặc đã nén ngữ cảnh thường chỉ còn bản tóm tắt của quy tắc, có thể là bản cũ.

## Ai làm gì

| Phần | Ai làm |
|---|---|
| Code chính, migration, cấu hình chạy thật, Dockerfile, workflow CI, lệnh thay đổi hệ thống, commit, push | Chủ repo. Claude chỉ làm phần được giao trong lượt đó ("làm hộ bước 3"), đúng phạm vi đó |
| Test và mọi cấu hình của test: `src/test/**` (code, resource, Testcontainers, cấu hình Spring cho test), dependency và task test trong file build | **Claude tự làm ở mọi bước, không cần giao** |
| Đọc file, chạy test, xem log, `kubectl get` để giải thích hay review | Claude làm luôn |

Khi viết test:

- **Trước khi trình bày bước**, ghi test vào repo thật. Xem `git status` trước để giữ nguyên phần chủ repo đang sửa. Để test ở trạng thái chưa commit; test đi cùng commit của bước.
- Hành vi lấy từ ticket, SRS và spec; seam lấy từ mục seam test của spec. Điểm chưa ai chốt thì test theo phương án khuyến nghị và nêu lựa chọn đó trong bài.
- **Đỏ rồi xanh**: chạy trên repo thật, test phải đỏ vì thiếu đúng hành vi của bước. Viết mẫu code trong bản sao repo ở scratchpad và chạy tới khi toàn bộ build xanh; mẫu trong bài lấy từ bản đã xanh đó. Phần nào chưa kiểm được thì gắn nhãn **chưa xác minh**.
- Ưu tiên test qua API, database hay class đã có để test biên dịch được trước khi chủ repo viết code. Nếu buộc phải dùng class mới, bài nói rõ lỗi biên dịch sẽ gặp và thao tác nào làm hết lỗi.
- Test cần đổi code chính thì đưa thay đổi đó thành một thao tác của chủ repo.
- Khi review, code đúng hành vi nhưng khác chi tiết mà test giả định (ví dụ tên class): Claude sửa test. Code sai hành vi: giữ nguyên test, chủ repo sửa code.

## 1. Nạp ticket

Đọc ticket (người dùng đưa đường dẫn hoặc số), spec của nó, và mọi thứ ticket chạm tới: mã yêu cầu trong [SRS](../requirements/srs.md), ADR liên quan, file `docs/standards/<chủ-đề>.md` của từng artifact sẽ viết (theo mục "Chuẩn production" trong CLAUDE.md), thuật ngữ trong [GLOSSARY](../GLOSSARY.md).

Ticket có dòng `Hoãn tới:` thì báo chủ repo và hỏi có làm không trước khi đi tiếp. Nếu ticket đã có mục `## Lộ trình`, đây là ticket đang làm dở: tóm tắt các bước đã tick và tiếp tục từ bước đầu tiên chưa tick (sang bước 3).

Mở đầu bằng **tổng quan ticket**, viết cho người chưa đọc ticket. Mỗi mục vài dòng; kiến thức để dành cho từng bước:

- **Mục đích** (đứng đầu, trước mọi bảng): hai đến ba câu lời thường, chưa dùng thuật ngữ nào chưa giải thích.
  - Xong ticket thì hệ thống làm được gì mà trước đó chưa làm được. Viết thành kết quả nhìn thấy được, ví dụ "`curl https://hello.lab.internal` trả về từ pod mới", không viết thành danh sách thành phần.
  - Vị trí của ticket trong mục "Thứ tự làm" của spec: ticket trước đã cho sẵn gì, ticket sau cần gì từ ticket này.
- **Làm gì**: các phần ticket sẽ dựng, dạng bảng `Phần | Ở đâu (repo, file, object trong cụm) | Vai trò`.
- **Vì sao cần**: vấn đề hoặc rủi ro còn nguyên nếu thiếu ticket này, và case kỹ thuật nó phục vụ.
- **Nằm ở đâu trong hệ thống**: vị trí của các phần này trong kiến trúc hoặc luồng request, event. Vẽ sơ đồ khi có từ hai thành phần nói chuyện với nhau trở lên, theo mục "Sơ đồ" bên dưới.
- **Học được gì, theo chuẩn nào**: mục tiêu học, mã yêu cầu, ADR, file chuẩn áp dụng, và mức chuẩn của từng artifact (đầy đủ hay tối thiểu, theo mục "Chuẩn production" trong CLAUDE.md).

### Sơ đồ

Áp cho mọi sơ đồ chữ trong bài (tổng quan và từng bước). Sơ đồ chỉ vẽ **ai nói chuyện với ai**; logic và rẽ nhánh nằm ở danh sách bên dưới.

- Mỗi thành phần là một khung `┌─┐ └─┘`, tối đa khoảng 5 khung. Mũi tên `──▶` nối giữa hai khung, nhãn ngắn (lệnh, header, event) ghi trên mũi tên.
- Không nhét bước xử lý, điều kiện hay mã trả vào trong sơ đồ. Đánh số các mũi tên hoặc các khung, rồi viết danh sách đánh số ngay dưới sơ đồ: bước làm gì, rẽ nhánh nào ra kết quả gì. Ba nhánh trở lên thì dùng bảng `Trường hợp | Kết quả`.
- Phần mới của ticket hay của bước được đánh dấu `★` (hoặc viết đậm trong danh sách), để thấy ngay cái gì có sẵn, cái gì sắp làm.
- Rộng tối đa khoảng 80 ký tự, để không bị xuống dòng trong khung chat.

Ví dụ:

```
┌────────────┐ ① POST + Idempotency-Key ┌─────────┐ ② ┌─────────────┐
│ seller-web │ ───────────────────────▶ │ gateway │ ─▶ │  workspace  │
└────────────┘                          └─────────┘    └──────┬──────┘
                                                              │ ③ một transaction
                                                       ┌──────▼──────────────┐
                                                       │ PostgreSQL          │
                                                       │ ★ idempotency_key   │
                                                       └─────────────────────┘
```

1. … 2. … 3. … (mỗi mũi tên một dòng; nhánh và mã trả ở bảng dưới)

**Xong khi** chủ repo chỉ đọc phần **Mục đích** mà nói lại được ticket để làm gì. Đọc hết tổng quan thì trả lời được: ticket dựng những gì, ở đâu, vì sao cần, và xong thì đo bằng gì.

## 2. Lập lộ trình

Chia ticket thành các **bước**. Mỗi bước có phần code hoặc cấu hình để chủ repo tự làm, cho ra một kết quả kiểm được bằng một lệnh (test xanh, `curl` trả đúng, pod `Ready`, trace hiện trong Grafana), và đưa vào nhiều nhất một ý mới. Việc chỉ có test thì gộp vào bước có code mà test đó kiểm; Claude làm phần này.

Trình bày dạng bảng: `# | Làm gì | Vì sao | Kiểm bằng`. Hỏi chủ repo duyệt, sửa, gộp hay tách bước.

**Xong khi** chủ repo duyệt lộ trình. Ghi lộ trình vào ticket dưới heading `## Lộ trình` thành checklist, để session sau tiếp tục được.

## 3. Đi từng bước

Mỗi lượt trình bày một bước. Claude viết xong test (mục "Ai làm gì") rồi soạn bài theo thứ tự **làm trước, hiểu bản chất sau**:

1. **Bước này làm gì**: kết quả nhìn thấy được, vấn đề thật mà nó giải quyết, và một sơ đồ (theo mục "Sơ đồ" ở trên) hoặc bảng file để thấy toàn cảnh. Đọc phần này chưa cần kiến thức mới. Có điểm cần chốt thì nêu ngay sau đó dạng Q&A ngắn: bối cảnh, phương án, khuyến nghị.
2. **Làm**: các thao tác theo thứ tự. Bước có nhiều file thì chia thành các phần nhỏ chạy được, mỗi phần kết thúc bằng một lệnh và kết quả mong đợi. Mỗi thao tác gồm:
   - Một câu: làm gì, để đạt điều gì.
   - **Mẫu đầy đủ** của code hoặc cấu hình, đúng phiên bản đang dùng (kiểm bằng context7 hoặc trang chính thức). Comment ngắn, chỉ nêu lý do mà code không tự nói lên. Đánh dấu chỗ chủ repo phải tự điền hay tự quyết.
   - **Vì sao** (nếu có điểm không hiển nhiên): vài dòng ngay sau mẫu. Với cấu hình: trường này làm gì, vì sao chọn giá trị này, bỏ đi thì sao. Từ mới gặp lần đầu được giải thích bằng một câu tại chỗ; phần cần nói dài để sang mục 3.
3. **Hiểu bản chất**: kiến thức mới, giải thích sau khi đã làm, đủ để dùng lại ở service khác. Mỗi khái niệm đi theo mạch: vấn đề → cơ chế (chỉ vào đoạn code vừa viết) → khi nào dùng, bẫy thường gặp → một nguồn chính thức. Phương án đã loại chỉ đưa vào khi so sánh giúp hiểu rõ hơn. Kỹ thuật test đáng học (ví dụ property-based testing, hoặc khi nó nằm trong `## Mục tiêu học`) được giải thích ngắn ở đây.
4. **Xong khi**: lệnh kiểm, kết quả mong đợi, và hai hoặc ba câu hỏi để chủ repo tự kiểm mình đã hiểu bản chất.

**Ngắn gọn**: mỗi ý chỉ nói một lần, ở nơi cần nhất. Phần chữ ngoài code block khoảng 1.200 từ trở xuống (`wc -w`); dài hơn thì cắt ý phụ hoặc tách bước. Bài không có phần giới thiệu test (tên file test, test kiểm gì; chốt 2026-12-04). Về test, bài chỉ nêu điều chủ repo cần biết để làm: lỗi biên dịch sẽ gặp khi test dùng class mới, và lệnh kiểm kèm kết quả mong đợi. Không có mục thử nghiệm (sửa hỏng một chỗ rồi xem kết quả) trong bài (chốt 2026-12-03): số đo Claude thu được khi tự kiểm mẫu, nếu giúp hiểu bản chất, thì nêu một câu ở "Hiểu bản chất"; số đo cần lưu ghi vào mục `## Kết quả` của ticket khi xong bước. Quá trình Claude tự kiểm mẫu thì không kể.

Artifact mức tối thiểu vẫn có mẫu và lý do, nhưng có thể bỏ mục 3 nếu không có kiến thức mới.

Rồi:

- **Chờ** chủ repo báo xong hoặc hỏi. Trả lời bằng giải thích và ví dụ, kèm nguồn.
- **Review**: đọc diff, chạy lệnh kiểm, đối chiếu checklist trong `docs/standards/` và ADR. Nêu chỗ đúng, chỗ lệch chuẩn và vì sao, cách sửa. Chủ repo tự sửa code; Claude sửa test.
- **Bước giao Claude làm hộ**: báo theo cùng thứ tự. Mục "Làm" thay bằng danh sách file đã đổi và những đoạn code cốt lõi nên đọc; "Hiểu bản chất" vẫn đầy đủ.

**Xong bước khi** lệnh kiểm của bước đó pass và chủ repo đồng ý. Tick bước trong `## Lộ trình`.

## 4. Kết ticket

Claude tự làm cả mục này ngay sau khi bước cuối của lộ trình xong, không chờ giao, không soạn bài hướng dẫn (chốt 2026-12-03). Ngoại lệ của bảng "Ai làm gì": Claude tự sửa cả code chính theo kết quả review, tự commit và push.

1. Chạy toàn bộ test của các repo đã chạm.
2. Gọi skill `code-review` (mức high) cho toàn bộ thay đổi của ticket. Với mỗi lỗi thật: viết test đỏ trước, sửa, build xanh. Lỗi nhỏ không đáng sửa thì ghi lý do bỏ qua.
3. Thu bằng chứng theo mục "Chuẩn production" trong CLAUDE.md (số đo, kết quả quét, trace) nếu ticket có artifact hạ tầng.
4. Tick tiêu chí nghiệm thu trong ticket, cập nhật dòng tương ứng trong [ma trận truy vết](../requirements/traceability.md).
5. Viết mục `## Bài học` trong ticket: 2–4 dòng về điều chủ repo học được, chỗ đã vấp, và câu chuyện "vấn đề, cách làm, số đo" kể được khi phỏng vấn. Kết quả review ghi vào `## Kết quả` (bảng `Điểm | Xử lý`).
6. Commit và push từng repo theo quy trình của repo đó (build sạch, audit, theo dõi CI tới xanh), commit message có mã yêu cầu và dòng `Co-Authored-By`. Đặt `Status: resolved`, ghi SHA và CI vào ticket, rồi commit, push `docs`. Không đưa vào commit các file chủ repo đang sửa dở mà ticket không chạm tới.

Báo lại ngắn: bảng commit và CI của từng repo, bảng điểm review đã sửa hay bỏ qua, và lệnh `/huong-dan` cho ticket kế. Không giải thích kiến thức, không câu hỏi tự kiểm. Chỉ dừng lại hỏi khi lỗi review đòi đổi hành vi hay thiết kế đã chốt trong ticket, hoặc CI đỏ mà không rõ nguyên nhân.

**Xong khi** tiêu chí nghiệm thu đều tick, `Status: resolved`, mục `## Bài học` đã có, và mọi repo đã push với CI xanh.
