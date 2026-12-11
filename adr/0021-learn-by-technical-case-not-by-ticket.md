---
status: accepted
date: 2026-12-09
---

# ADR-0021: Học theo case kỹ thuật, không theo việc hoàn thiện ticket

Mục tiêu của dự án là chủ repo trở thành Java senior developer, rồi solutions architect ([Charter mục 1](../project-charter.md#1-vì-sao-có-dự-án-này)). Hoàn thiện commerce-hub không phải mục tiêu. Sau 11 ngày G1, chủ repo xong 6/24 ticket của mình; tự tay viết phần chính ở ba ticket (02, 03, 09) và một phần ticket 07. Phần lớn thời gian còn lại đi vào ba loại việc: nghi thức lặp lại cho mỗi service (Dockerfile, CI, quét image, gitops), tài liệu theo ticket (mục "Kết quả", ma trận truy vết, checklist chuẩn), và đánh bóng chuẩn production. Các chủ đề đáng học nhất với vai architect (outbox, saga, rate limit, resilience) nằm ở G2–G4, sau 18 ticket G1 còn lại, ước chừng thêm một tháng (bản rà soát ngày 2026-12-09).

Quyết định (chủ repo chốt 2026-12-09, phiên rà soát kế hoạch):

- **Đơn vị công việc là case kỹ thuật** trong [`learning-plan.md`](../learning-plan.md): 10 case, khoảng 200 giờ thực hành cộng 50 giờ lý thuyết ghép vào từng case (10 giờ/tuần trong 6 tháng). Ưu tiên nền senior trước, mẫu phân tán sau. Thứ tự theo danh sách case, không theo chuỗi phụ thuộc ticket. Mỗi case chạy trong service của nó với đầu vào giả lập; việc nối các service làm sau.
- **Chia vai**: chủ repo viết thiết kế ngắn và tự code phần lõi khó của case. Claude làm mọi thứ còn lại: đề bài kèm test đỏ, khung service, CRUD và consumer thường, Dockerfile, CI, gitops, lab, simulator, nối service, lỗi CI.
- **Một case xong khi** đủ ba điều: phần lõi chạy, chủ repo qua được vòng hỏi vặn kiểu phỏng vấn, và có ghi chú trade-off một trang. Tiêu chí này thay cho "đạt tiêu chí nghiệm thu của ticket".
- **Cắt và hoãn**:
  - Tạm dừng frontend.
  - Hoãn F3.3c (ticket G1-36, 37, 39).
  - Gitops không còn là ticket riêng.
  - Lab chỉ dùng khi case cần nhiều instance thật, failover hoặc đo tải.
  - Bỏ mục "Kết quả" dài, bỏ cập nhật ma trận truy vết theo ticket, bỏ cập nhật `docs/standards/` sau mỗi việc.
  - Code Java chỉ giữ: đúng hành vi, test, observability khi case cần. Đo image, quét lỗ hổng, zero-downtime chỉ làm khi chính case nói về chúng.

Quyết định này thay mục "Cách làm việc" và phần "Mức đầy đủ" của CLAUDE.md cho code Java service, và thay Definition of Done của [Charter mục 5](../project-charter.md#5-mô-hình-phát-triển-sdlc) từ G1. Phạm vi G1 sửa ở [spec G1](../.scratch/g1-core-sync/spec.md) mục "Sửa phạm vi 2026-12-09".

## Phương án đã cân nhắc

- **Giữ quy trình ticket, chỉ cắt tài liệu.** Bị loại: không giải quyết hai vấn đề lớn nhất, là nghi thức lặp lại và việc các chủ đề quan trọng nằm quá xa.
- **Bỏ ứng dụng, học bằng các bài lab độc lập**, mỗi chủ đề một repo nhỏ. Bị loại: mất bối cảnh nghiệp vụ thật (oversell, cô lập Workspace, token xoay vòng), mất lab và hạ tầng đã đầu tư ở G0, và mất câu chuyện "hệ thống thật, số đo thật" để kể khi phỏng vấn.
- **Claude viết hết, chủ repo chỉ đọc và hỏi.** Bị loại: đọc code không thay được việc tự vật lộn với phần khó; vòng hỏi vặn cần người trả lời đã tự viết.

## Hệ quả

- Ứng dụng sẽ không đủ tính năng G1 như SRS mô tả. Đích G1 thu lại thành luồng sim → order → giữ tồn → Oversell chạy được trên lab.
- Ma trận truy vết lạc hậu dần. Chỉ cập nhật khi đóng một giai đoạn hoặc khi cần trả lời "yêu cầu X đã có chưa".
- Code khung do Claude viết có thể khác phong cách chủ repo. Chủ repo đọc lướt khi review; chỗ nào không hiểu thì hỏi, không bắt buộc phải tự viết lại.
- Phải theo dõi giờ thực tế để biết 250 giờ có đủ không. Xét lại danh sách case sau case 2.

## Ghi chú

- 2026-12-10: Đổi cách làm bước thiết kế (chủ repo chốt, case 1). Chủ repo không viết thiết kế vào file case; Claude hỏi và phản biện trong phiên, chủ repo trả lời trong chat. Claude ghi quyết định đã chốt vào mục `## Quyết định` của file case. Lý do: viết nửa trang trước khi code là việc nặng mà ít học được; hỏi đáp bám theo code và số đo thật thì lộ chỗ hổng nhanh hơn. Chia vai khác giữ nguyên ([huong-dan.md](../agents/huong-dan.md) mục 2).
