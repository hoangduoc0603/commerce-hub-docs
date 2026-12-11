# Spec: Giai đoạn 1, lõi đồng bộ

Status: ready-for-agent
Ngày: 2026-11-29, rà phạm vi cùng ngày (xem mục [Sửa phạm vi 2026-11-29](#sửa-phạm-vi-2026-11-29-rà-theo-trọng-tâm-học))
Nguồn: [SRS 1.7](../../requirements/srs.md), [Map kiến trúc G0–G1](../architecture-g0-g1/map.md) (ticket 02–19, áp ghi chú 2026-11-15 và 2026-11-29 ở đầu ticket), [ma trận truy vết](../../requirements/traceability.md) (các dòng giai đoạn 1), [arc42](../../architecture/) mục 4, 5, 8, ADR-0001..0020, [`docs/standards/`](../../standards/). Việc G0 chuyển sang: ticket [G0-15](../g0-platform/issues/15-kafka-strimzi.md) (Kafka), [G0-25](../g0-platform/issues/25-service-kit-rls-hook.md) (hook RLS), story 27 (phần image Keycloak), 60, 61, 62, 76 của [spec G0](../g0-platform/spec.md).
Tickets: [`issues/`](issues/) 01–40 (tạo 2026-11-29 bằng `/to-tickets`; `ready-for-human` là của chủ repo, `ready-for-agent` là của Claude)
Repos: docs, platform, gitops, services/gateway, services/workspace, services/channel-connector, services/catalog, services/inventory, services/order, simulators/marketplace-sim, frontend/seller-web, services/hello (template, gỡ khỏi lab)
Yêu cầu: F1.1a, F1.1b, F1.1c, F1.2a, F1.2b, F2.1a, F2.2a (bản lease), F2.4a (bản 30 ngày), F3.1a, F3.2a, F3.3a, F3.3b, F3.3c, F4.1a, F4.1b, F4.2a, F4.2b, F4.3a, F5.1a, F5.2b (poll), F5.2c; BR-01..04, 08..10, 13..21, 28, 29, 32, 33; N11 (cô lập, mã hóa); SIM-01..08 cho Shopee

## Problem Statement

G0 đã xong: cụm home lab chạy GitOps, có cửa vào `edge` với TLS của lab, PostgreSQL `pg-main`, Keycloak với realm dạng code, stack LGTM, chart `app`, CI đẩy image lên GHCR, và `hello` là một service mẫu có trace, log, metric. Nhưng hệ thống chưa làm được việc nào của nhà bán. Kafka chưa dựng, chưa có service nghiệp vụ, simulator hay giao diện.

Nhà bán trên nhiều sàn hiện phải tự đối chiếu tồn kho giữa các Shop. Hai sàn cùng bán một món hàng cuối cùng thì ít nhất một đơn là oversell, và nhà bán chỉ biết khi đã muộn. Họ cần một chỗ thấy mọi đơn của mọi Shop, biết món nào đang bị giữ cho đơn nào, và biết ngay đơn nào đã bán quá số hàng thật.

Với chủ repo, G1 là lúc học phần lõi của dự án: microservice thật giao tiếp qua Kafka, mỗi service có database riêng và RLS, giữ tồn idempotent và sổ cái có bất biến, đồng bộ với sàn bằng hàng đợi việc có lease và checkpoint. Map kiến trúc đã chốt gần hết các quyết định này, nhưng chúng đang nằm rải ở 19 ticket và 20 ADR, vài chỗ đã bị ghi chú sau sửa lại. Cần gom thành một kế hoạch dựng được, có thứ tự và có cổng ra.

## Solution

Dựng lõi đồng bộ cho một sàn (Shopee, qua `marketplace-sim`), chạy trên lab qua GitOps:

- Nhà bán đăng ký trên trang Keycloak tiếng Việt, đăng nhập vào `seller-web`, tạo Workspace và trở thành Owner.
- Nhà bán kết nối Shop Shopee bằng OAuth với trang ủy quyền của `marketplace-sim`. Hệ thống tự làm mới token trước khi hết hạn và lưu token đã mã hóa.
- `channel-connector` kéo Listing và Order của 30 ngày gần nhất, rồi cứ 5 phút kéo phần thay đổi. Việc kéo chạy tiếp được sau khi pod khởi động lại, không làm lại từ đầu, và hiện tiến độ cho người dùng.
- Nhà bán tạo Master SKU, ghép Listing tự động theo `seller_sku` hoặc bằng tay, hoặc tạo Master SKU hàng loạt từ Listing chưa ghép.
- Nhà bán khai báo tồn. Mỗi Order chưa hủy được giữ tồn ngay lần đầu hệ thống thấy nó. Order làm Available âm bị gắn cờ Short order và được tính vào chỉ số Oversell. Mọi thay đổi tồn là một bút toán trong sổ cái, và một job định kỳ kiểm số dư khớp với sổ cái.
- Nhà bán xem danh sách đơn gộp của mọi Shop, lọc theo trạng thái chuẩn hóa và cờ, phân trang theo cursor.
- Mọi luồng giữa service đi qua Kafka bằng event JSON mang trạng thái đầy đủ kèm version. Mỗi service kiểm Member bằng bản sao trong bộ nhớ và cô lập Workspace bằng RLS `FORCE`.

G1 xong khi mọi AC của các yêu cầu trên có test mang mã, mọi service chạy trên lab, và một kịch bản smoke chạy tay đi được từ đăng ký tới đơn có cờ Short order, kèm trace trên Tempo.

## User Stories

### Kafka trên lab (ticket G0-15)

1. Là người vận hành lab, tôi muốn Kafka 4.3.2 KRaft 3 node dual-role qua Strimzi 1.3.1, mỗi broker 1 Gi với heap 512m, `default.replication.factor: 3`, và `min.insync.replicas: "2"` đặt trong từng `KafkaTopic` (từ Kafka 4.1 có ELR, giá trị ở mức broker bị bỏ qua), để event G1 có độ bền thật (`acks=all`).
2. ~~Listener nội bộ bắt mTLS và ACL theo service~~ Hoãn tới G7 (rà phạm vi 2026-11-29). G1: listener nội bộ không xác thực, chỉ trong cụm.
3. Là người vận hành lab, tôi muốn topic nghiệp vụ và topic DLT khai bằng CR `KafkaTopic` trong `gitops`, để cấu hình topic trên lab và trên compose ở Mac lấy từ cùng một nguồn.
4. ~~Strimzi Drain Cleaner~~ Hoãn tới G7 (rà phạm vi 2026-11-29).
5. Là người vận hành lab, tôi muốn có bằng chứng: perf-test 2 triệu record với `acks=all`, xóa một broker giữa chừng mà không có lỗi; tắt 2 broker thì producer nhận `NotEnoughReplicas`, để biết cấu hình độ bền đúng như khai báo.
6. Là người vận hành lab, tôi muốn chạy lại kiểm toán RAM sau khi Kafka lên và so với bảng "Ngân sách G1" của ADR-0004, để biết sớm nếu ngân sách lệch quá 1 GiB.

### Account và đăng nhập (F1.1a, F1.1b)

7. Là nhà bán, tôi muốn đăng ký bằng email và mật khẩu trên trang đăng ký của Keycloak, để bắt đầu dùng hệ thống.
8. Là nhà bán, tôi muốn đăng ký xong là dùng được ngay, không phải xác minh email, để vào việc nhanh (SRS 1.5).
9. Là nhà bán, tôi muốn bị từ chối khi đăng ký bằng một email đã có, so sánh không phân biệt hoa thường và bỏ khoảng trắng hai đầu (BR-01), để mỗi email chỉ là một Account.
10. Là nhà bán, tôi muốn mật khẩu tối thiểu 10 ký tự, để Account khó bị đoán.
11. ~~Lưu thời điểm và phiên bản đồng ý chính sách~~ Bỏ (SRS 1.7, rà phạm vi 2026-11-29).
12. Là nhà bán, tôi muốn đăng nhập bằng email và mật khẩu, để vào các Workspace của mình.
13. Là nhà bán, tôi muốn bị khóa đăng nhập 15 phút sau 5 lần sai liên tiếp (mỗi lần cách ≤ 15 phút), và phải chờ 1 phút nếu hai lần sai cách nhau dưới 1 giây (BR-02), để kẻ khác không dò được mật khẩu.
14. Là nhà bán, tôi muốn đổi mật khẩu khi đang đăng nhập, và khi đổi xong thì trình duyệt khác của tôi bị đăng xuất ở request kế tiếp, để chặn phiên cũ khi tôi nghi lộ mật khẩu.
15. Là nhà bán quên mật khẩu, tôi muốn Platform Admin đặt cho tôi một mật khẩu tạm, vì hệ thống không gửi email.
16. Là nhà bán, tôi muốn đăng xuất thì phiên ở `seller-web` và ở Keycloak cùng kết thúc, để máy dùng chung không giữ phiên của tôi.

### Workspace, Member, quyền (F1.1c, F1.2a, F1.2b, BR-03, BR-04)

17. Là nhà bán, tôi muốn tạo Workspace bằng một tên và trở thành Owner, để có nơi làm việc riêng.
18. Là nhà bán, tôi muốn bị từ chối khi đã là Owner của 5 Workspace chưa bị xóa (BR-03).
19. Là nhà bán thuộc nhiều Workspace, tôi muốn chọn Workspace sau khi đăng nhập, còn thuộc một Workspace thì vào thẳng, để không phải chọn thừa.
20. Là nhà bán, tôi muốn chuyển Workspace chỉ bằng điều hướng, không phải đăng nhập lại, để làm cùng lúc cho nhiều doanh nghiệp.
21. Là Member của Workspace A, tôi muốn mọi API trả 404 khi tôi dùng ID của dữ liệu thuộc Workspace B, kể cả khi tôi đoán đúng ID, để B không lộ gì ra (BR-04).
22. Là Owner, tôi muốn có API đổi Role và Scope của một Member, để quyền đúng như bảng F1.2a và bản sao Member ở mọi service cập nhật theo. Gỡ Member, luật Quản lý không đụng Role Owner, luật còn ít nhất một Owner: G2 cùng lời mời (rà phạm vi 2026-11-29).
23. Là Member giữ nhiều Role, tôi muốn được hợp quyền của các Role, để không phải chọn vai trò khi làm việc.
24. Là Member vai trò Vận hành có Scope là một danh sách Shop, tôi muốn chỉ thấy và thao tác trên Order và Listing của các Shop đó (F1.2b).
25. Là Member, tôi muốn thao tác không có quyền thì trả 404 như khi không phải Member, để quyền của tôi không lộ cấu trúc dữ liệu.
26. Là developer, tôi muốn mỗi service tự kiểm Member, Role, Scope bằng bản sao Member trong bộ nhớ, đọc từ topic compacted, để gateway không phải gọi `workspace` cho mỗi request.
27. Là developer, tôi muốn pod chỉ `ready` sau khi đã đọc topic Member tới end offset, và không ready khi Kafka không tới được, để không bao giờ cho qua (fail-open) vì bản sao chưa đủ.
28. Là người vận hành, tôi muốn có lệnh phát lại trạng thái Member của một Workspace, để vá event Member bị mất do dual-write.
29. Là developer, tôi muốn màn hình đầu của Workspace vừa tạo đọc từ `workspace`, để người dùng không gặp 404 trong lúc bản sao Member ở service khác chưa kịp cập nhật.

### Cô lập dữ liệu (N11, story G0 60–62)

30. Là chủ hệ thống, tôi muốn mọi bảng có `workspace_id` bật `ENABLE` và `FORCE ROW LEVEL SECURITY` với policy theo `app.workspace_id`, để một lỗi quên `WHERE` trong code không làm lộ dữ liệu.
31. Là developer, tôi muốn Workspace hiện tại được đặt vào `app.workspace_id` ở đầu mỗi transaction, chạy đúng với cả `JdbcClient` lẫn JPA qua PgBouncer `transaction`, để RLS dùng được với pool chung connection.
32. Là developer, tôi muốn thiếu Workspace thì ném exception, còn truy cập ngoài transaction thì thấy 0 dòng, để lỗi lộ ra ngay thay vì đọc nhầm Workspace.
33. Là developer, tôi muốn khai báo tường minh rằng một transaction không thuộc Workspace nào (ví dụ bảng `account`), để bảng toàn cục không phải giả một Workspace.
34. Là developer, tôi muốn một test catalog chạy sau Flyway bắt được bảng thiếu `FORCE`, policy sai mẫu, FK không ghép `workspace_id`, hoặc `_app` sở hữu bảng, để một migration sai không qua được CI.
35. Là developer, tôi muốn consumer Kafka lấy Workspace từ `workspaceId` của event và job nền chạy từng Workspace một, để RLS áp đúng cả ở luồng không có HTTP.
36. Là chủ hệ thống, tôi muốn token sàn được mã hóa khi lưu, để ai đọc được database cũng không dùng được token (N11).

### Kết nối Shop (F2.1a, F2.2a, BR-08, BR-09, BR-10)

37. Là Owner hoặc Quản lý, tôi muốn chọn Shopee rồi được chuyển sang trang ủy quyền của sàn, đồng ý, và quay về với Shop `Active`, để kết nối Shop không cần nhập khóa tay.
38. Là nhà bán, tôi muốn callback có `state` sai thì bị từ chối, để không ai gắn Shop của họ vào Workspace của tôi bằng một link giả.
39. Là nhà bán, tôi muốn trình duyệt gửi lại đúng callback đã dùng thì không tạo kết nối thứ hai và không lộ lỗi ra giao diện.
40. Là nhà bán, tôi muốn kết nối một Shop đang `Active` ở Workspace khác thì bị từ chối kèm hướng dẫn ngắt kết nối ở nơi cũ, mà không biết Workspace đó của ai (BR-08).
41. Là nhà bán, tôi muốn kết nối lại một Shop từng thuộc Workspace này thì dùng lại Listing, Mapping, Order cũ và kéo bù phần bị lỡ (BR-09).
42. ~~Hạn mức 50 Shop~~ Có từ G3 cùng PA-4 (SRS 1.7).
43. Là nhà bán, tôi muốn token được làm mới trước khi hết hạn (Shopee: access token 4 giờ, làm mới ở mốc hết hạn trừ 30 phút), để đồng bộ không bị đứt vì 401.
44. Là nhà bán, tôi muốn mỗi Shop có nhiều nhất một lần làm mới token đang chạy bất kể bao nhiêu instance (BR-10), để refresh token xoay vòng của Shopee không bị dùng hai lần.
45. Là nhà bán, tôi muốn lỗi làm mới vĩnh viễn chuyển Shop sang `Disconnected` với lý do "Ủy quyền hết hạn", còn lỗi tạm thời thì thử lại có backoff.

### Kéo dữ liệu từ sàn (F2.4a, F5.2b, F3.2a, F5.2c)

46. Là nhà bán vừa kết nối Shop, tôi muốn hệ thống kéo toàn bộ Listing và mọi Order cập nhật trong 30 ngày gần nhất, để có dữ liệu ngay mà không nhập tay.
47. Là nhà bán, tôi muốn thấy tiến độ kéo dữ liệu cũ ("Đang đồng bộ dữ liệu cũ", kèm độ trễ so với hiện tại).
48. Là nhà bán, tôi muốn việc kéo chạy tiếp từ chỗ dừng sau khi pod bị kill, không thiếu và không trùng đơn nào.
49. Là nhà bán, tôi muốn cứ 5 phút hệ thống kéo các Order có thay đổi, chồng lấn 10 phút với lần trước, để không lỡ đơn khi đồng hồ hai bên lệch nhau.
50. Là nhà bán, tôi muốn Listing được quét lại toàn bộ mỗi ngày, để danh sách khớp với sàn; Listing không còn trong lần quét được coi là đã gỡ khỏi sàn.
51. Là nhà bán, tôi muốn Listing bị xóa trên sàn chuyển "Đã gỡ khỏi sàn" mà Mapping vẫn giữ để tra cứu.
52. Là nhà bán, tôi muốn trạng thái đơn của sàn được ánh xạ sang trạng thái chuẩn hóa theo SRS mục 4.1 và luôn đi theo sàn, kể cả khi đi lùi (BR-32).
53. Là Platform Admin, tôi muốn gặp trạng thái sàn lạ thì đơn giữ trạng thái chuẩn hóa cũ, lưu trạng thái gốc, và có cảnh báo, mà đơn vẫn được xử lý tiếp (BR-33).
54. Là developer, tôi muốn connector chỉ dời checkpoint sau khi mọi trang của cửa sổ đã được Kafka ack, để pod chết giữa chừng thì cửa sổ được kéo lại chứ không bị bỏ qua.
55. Là developer, tôi muốn việc đồng bộ của mỗi (Shop, loại việc) là một dòng trong hàng đợi Postgres có lease, nhận bằng `SKIP LOCKED`, để nhiều instance chia việc mà không ai làm trùng.
56. Là developer, tôi muốn instance mất lease thì không ghi được checkpoint, để một instance chậm không ghi đè tiến độ của instance khác.
57. Là developer, tôi muốn cửa sổ dài được cắt thành đoạn 1 ngày và không bao giờ vượt 15 ngày, để đúng giới hạn API của Shopee.

### Master SKU và Listing (F3.1a, F3.3a, F3.3b, F3.3c)

58. Là Member có quyền, tôi muốn tạo Master SKU với mã, tên, giá vốn, mã vạch, ảnh, để có danh mục hàng của mình.
59. Là Member, tôi muốn mã SKU duy nhất trong Workspace, so sánh không phân biệt hoa thường và bỏ khoảng trắng hai đầu (BR-13).
60. Là Member, tôi muốn người lưu sau được báo dữ liệu đã thay đổi khi hai người cùng sửa một Master SKU, không bị ghi đè im lặng.
61. Là Member, tôi muốn tìm Master SKU theo mã hoặc tên trên danh mục tới 100.000 SKU.
62. Là Member, tôi muốn archive được Master SKU chỉ khi nó không còn Mapping nào.
63. Là Member, tôi muốn Listing mới về được tự ghép khi `seller_sku` trùng đúng một Master SKU, và Master SKU mới tạo cũng tự ghép với Listing đang chờ (BR-14).
64. Là Member, tôi muốn xem danh sách Listing chưa ghép, lọc theo Shop, và thấy số đếm trên menu.
65. Là Member, tôi muốn ghép tay một Listing với một Master SKU (BR-15), và mọi Unmapped line của Order đang mở thuộc Listing đó được giữ tồn ngay (BR-16).
66. Là Member, tôi muốn bỏ ghép thì Reservation của các dòng đang mở được nhả và các dòng trở lại Unmapped line (BR-16).
67. Là Member, tôi muốn chọn nhiều Listing chưa ghép rồi tạo Master SKU hàng loạt, gom theo `seller_sku` và tự ghép, Listing không có `seller_sku` được liệt kê lại (F3.3c).
68. Là Member có quyền khai báo tồn (Owner, Quản lý, Kho), tôi muốn chọn "lấy tồn hiện tại trên sàn làm tồn ban đầu", lấy số nhỏ nhất khi các Listing cùng Master SKU có số khác nhau, và việc này tính là khai báo tồn (BR-21). Member chỉ có quyền tạo Master SKU (Vận hành) thì không chọn được tùy chọn này.
69. Là Member, tôi muốn việc tạo hàng loạt chạy như một job có tiến độ, thành công một phần, và chạy lại riêng phần lỗi được.
70. Là Platform Admin, tôi muốn có lệnh phát lại Mapping của một Workspace, để vá event Mapping bị mất do dual-write.

### Tồn kho (F4.1a, F4.1b, F4.2a, F4.2b, F4.3a)

71. Là Member vai trò Kho, Quản lý hoặc Owner, tôi muốn xem On hand, Reservation và Available của từng Master SKU, lọc các SKU đang âm.
72. Là Member, tôi muốn mỗi Workspace có sẵn một Warehouse mặc định mà tôi không phải tạo (BR-17).
73. Là Member, tôi muốn "Đặt số tồn" gắn với số On hand tôi thấy lúc mở form, và bị báo khi số đó đã đổi, không bị ghi đè im lặng (F4.1b).
74. Là Member, tôi muốn "Điều chỉnh" cộng hoặc trừ một lượng, kèm lý do bắt buộc và ghi chú tùy chọn.
75. Là Member, tôi muốn bấm lưu hai lần (mạng chập chờn) mà chỉ ghi một bút toán.
76. Là nhà bán, tôi muốn mỗi dòng đã ghép của Order chưa hủy được giữ tồn ngay lần đầu hệ thống thấy đơn, kể cả `PendingPayment` và `OnHold` (BR-18).
77. Là nhà bán, tôi muốn Reservation luôn được tạo kể cả khi Available âm, và Order làm Available của SKU đã khai báo âm được gắn cờ Short order và tính vào Oversell (BR-19).
78. Là nhà bán, tôi muốn SKU chưa khai báo tồn thì không gắn cờ và không tính Oversell; khai báo lần đầu mà Available âm thì gắn cờ cho mọi Order đang giữ SKU đó nhưng không tính Oversell.
79. Là nhà bán, tôi muốn cờ Short order tự gỡ khi mọi SKU liên quan không còn âm.
80. Là nhà bán, tôi muốn cùng một Order về nhiều lần (poll chồng lấn, kéo bù) không bao giờ giữ thêm (BR-20).
81. Là nhà bán, tôi muốn dòng bị hủy một phần hoặc Order bị hủy thì Reservation tương ứng được nhả, idempotent, và tin hủy đến trước tin tạo thì Order được tạo ở `Cancelled` không có Reservation (F4.2b).
82. Là nhà bán, tôi muốn hai đơn từ hai Shop cùng mua món cuối cùng thì Available bằng −1, đúng một đơn có cờ Short order, Oversell tăng 1.
83. Là Member, tôi muốn xem lịch sử bút toán của một SKU, lọc theo thời gian và loại (F4.3a).
84. Là chủ hệ thống, tôi muốn mọi thay đổi On hand hoặc Reservation là một bút toán chỉ thêm, sửa sai bằng bút toán đối ứng (BR-28).
85. Là người vận hành, tôi muốn một job định kỳ kiểm số dư khớp tổng bút toán và xuất metric khi lệch (BR-29).
86. Là người vận hành, tôi muốn đếm được Oversell từ sổ cái, để có chỉ số N5 thật.

### Đơn hàng (F5.1a, F5.2c)

87. Là Member, tôi muốn một danh sách Order của mọi Shop trong Scope của mình, lọc theo trạng thái chuẩn hóa, Shop, sàn, khoảng thời gian tạo, cờ Short order, cờ có Unmapped line, cờ có yêu cầu hủy.
88. Là Member, tôi muốn tìm đơn theo mã đơn của sàn.
89. Là Member, tôi muốn lật trang theo cursor mà không gặp đơn trùng hay sót khi dữ liệu đang thay đổi.
90. Là Member, tôi muốn thấy số đếm theo trạng thái và số này tự cập nhật khi có đơn mới.
91. Là Member, tôi muốn xem chi tiết Order: dòng đơn (Listing, Master SKU, số lượng, số lượng đã hủy, giá), lịch sử trạng thái gồm trạng thái gốc và chuẩn hóa.
92. Là Member không có quyền xử lý giao hàng (Kho, Kế toán), tôi muốn thông tin người nhận bị che (N11).
93. Là developer, tôi muốn `order` giữ bản sao Mapping và tự gắn Master SKU vào dòng đơn, để nhập đơn không phải gọi `catalog`.

### `marketplace-sim` (SIM-01..08, Shopee)

94. Là developer, tôi muốn simulator dùng đúng đường dẫn, tham số, phân trang, cách ký, mã lỗi như tài liệu Shopee, để adapter chạy được với sàn thật chỉ bằng cách đổi base URL và khóa (SIM-01).
95. Là developer, tôi muốn giả định AS-xx chỉnh được bằng cấu hình và qua admin API (SIM-02).
96. Là developer, tôi muốn một simulator phục vụ nhiều app và ít nhất 5.000 shop, mỗi shop dữ liệu riêng (SIM-03).
97. Là developer, tôi muốn trang ủy quyền giả lập chọn shop, đồng ý, chuyển về `redirect_uri` kèm mã dùng một lần hết hạn sau 10 phút (SIM-04).
98. Là developer, tôi muốn token Shopee đúng hành vi: access token 4 giờ, refresh token 30 ngày xoay vòng, access token cũ còn hiệu lực 5 phút sau khi refresh, ủy quyền có hạn tối đa cấu hình được, mặc định 365 ngày (SIM-05).
99. Là developer, tôi muốn request ký sai hoặc `timestamp` lệch quá 5 phút bị từ chối (SIM-06).
100. Là developer, tôi muốn vòng đời đơn đúng SRS mục 4.1, gồm luồng duyệt COD, `PENDING` chỉ trả khi có `request_order_status_pending=true`, đơn chưa thanh toán tự hủy theo AS-03 (SIM-07).
101. Là developer, tôi muốn API lấy đơn đúng giới hạn: khoảng tối đa 15 ngày, `get_order_detail` tối đa 50 đơn, field `warning` khi quá tải (SIM-08).
102. Là developer và test, tôi muốn admin API tạo App, Shop, seed Listing, tạo đơn, chuyển trạng thái (thanh toán, hủy, duyệt COD) và "hết hạn ngay" token, để dựng kịch bản mà không cần sàn thật.

### `seller-web`, gateway, Keycloak

103. Là nhà bán, tôi muốn trình duyệt chỉ giữ một cookie phiên `HttpOnly`, còn token nằm ở server, để script lạ trên trang không đọc được token.
104. Là nhà bán, tôi muốn phiên tự làm mới mà không bị đăng xuất giữa chừng, kể cả khi nhiều tab cùng làm mới.
105. Là developer, tôi muốn `seller-web` là BFF mỏng chuyển `/api/v1/…` xuống gateway 1:1, còn dữ liệu do trình duyệt tự gom bằng TanStack Query, để BFF không thành nơi chứa logic nghiệp vụ.
106. Là developer, tôi muốn gateway chỉ kiểm JWT và định tuyến theo tiền tố đường dẫn, chuyển nguyên `X-Workspace-Id`, để kiểm Member nằm ở một chỗ duy nhất là service.
107. Là developer, tôi muốn gateway trả 504 Problem Details khi service quá timeout, không retry, để lỗi chậm không bị nhân lên.
108. Là người vận hành, tôi muốn chỉ `seller-web`, Keycloak và `marketplace-sim` ra ngoài qua `edge`, gateway và service là ClusterIP.
109. ~~Keycloak image riêng có theme tiếng Việt và `passwordBlacklist`~~ Hoãn tới G7 (rà phạm vi 2026-11-29); G1 dùng image chính thức.
110. Là developer, tôi muốn `catalog` gọi lệnh khai báo tồn của `inventory` bằng token client credentials kèm `X-Workspace-Id`, để lệnh REST nội bộ duy nhất cũng đi qua kiểm JWT.

### Quan sát và vận hành

111. Là developer, tôi muốn mọi service G1 có trace, log ECS nối `trace_id`, metric có exemplar và hiện trên dashboard "Service overview" như `hello`.
112. Là developer, tôi muốn `traceparent` đã đi trong header Kafka từ G1, để G2 chứng minh được trace xuyên Kafka (N12) mà không phải sửa producer và consumer.
113. Là người vận hành, tôi muốn có metric: consumer lag, số message vào DLT, độ trễ checkpoint lớn nhất, Oversell, `inventory_invariant_violations`, số trạng thái sàn lạ.
114. Là chủ hệ thống, tôi muốn tên, số điện thoại và địa chỉ người nhận không bao giờ ra log, trace hay thông báo lỗi (N11).
115. Là người vận hành, tôi muốn DLT có message mới thì có alert, và replay được bằng CLI theo runbook.

### Vòng dev và bằng chứng

116. Là developer, tôi muốn chạy một service cùng các service lân cận trên Mac với `platform/compose` (Kafka 1 broker, PostgreSQL, PgBouncer, Keycloak), để code không cần lab.
117. Là developer, tôi muốn compose tạo topic từ CR `KafkaTopic` và realm từ YAML trong `gitops`, để không có hai nguồn cấu hình.
118. Là developer, tôi muốn profile `local` của `workspace` seed sẵn một Account, một Workspace và Owner, để làm service khác không phải đăng ký mỗi lần.
119. Là chủ repo, tôi muốn mỗi artifact mức đầy đủ (code service, migration, cấu hình Kafka, event, observability phía service, JWT, RLS) có checklist trong `docs/standards/` và số đo, để "chạy được" chỉ là một nửa.
120. Là chủ repo, tôi muốn ma trận truy vết điền cột Thiết kế, Test, Trạng thái cho mọi dòng G1 khi xong, để biết yêu cầu nào đã có bằng chứng.

## Implementation Decisions

Phần lớn quyết định dưới đây đã chốt ở map (ticket 02–19) và ADR. Spec gom lại theo module, áp các ghi chú sửa sau đó, và đánh dấu **(mới)** những quyết định chốt ở spec này (ngày 2026-11-29, chủ repo duyệt khi duyệt seam test). Mọi quyết định **(mới)** đổi lại được với chi phí thấp, nên không viết ADR mới.

### Sửa phạm vi 2026-12-09: học theo case

Chủ repo rà kế hoạch học ([ADR-0021](../../adr/0021-learn-by-technical-case-not-by-ticket.md), [`learning-plan.md`](../../learning-plan.md)). Mục này thắng mọi dòng mâu thuẫn bên dưới, kể cả mục "Sửa phạm vi 2026-11-29".

- **Đích G1 thu lại**: luồng sim → `channel-connector` → `order` → giữ tồn ở `inventory` → Oversell chạy được trên lab, demo bằng script. Bỏ khỏi đích: màn hình `seller-web`, F3.3c, smoke có giao diện.
- **Đơn vị công việc là case**, không còn là ticket. Ticket còn mở chỉ là tài liệu tham khảo cho case; thứ tự theo danh sách case, không theo `Blocked by`.

| Nhóm | Ticket | Xử lý |
|---|---|---|
| Phần lõi của case | 23 (case 1, đổi từ 16 ngày 2026-12-09); 19, 20 (case 2); 31–34 (case 3); 17, 18 (case 4) | Chủ repo viết phần lõi trong case; khung quanh nó do Claude làm |
| Khái niệm chủ repo đã làm (consumer thường, CRUD, REST, upsert) | 21, 23, 24, 26, 27, 28, 29 | Claude làm khi case cần đầu vào thật |
| F3.3c | 36, 37, 39 | Hoãn; job thành công một phần học lại ở case 9 (saga) |
| Frontend | 11, 12; phần UI của 22, 25, 30, 35 | Tạm dừng |
| Gitops, sim, DLT, đóng G1 | 10, 13, 14, 15, 38, 40; phần gitops của 22, 25, 30, 35 | Claude làm khi case cần; 40 rút gọn thành smoke bằng script |

- **Thư viện kiểm Member**: chép sang `channel-connector` theo [ADR-0018](../../adr/0018-self-contained-services-no-shared-library-yet.md), Claude làm khi dựng khung. Xét lại khi có service thứ ba cần.
- **Chia việc**: thay mục "Chia việc" ở dưới bằng mục "Cách làm việc" của CLAUDE.md (2026-12-09).

### Sửa phạm vi 2026-11-29: rà theo trọng tâm học

Chủ repo rà spec trước khi viết ticket, giữ lại phần dạy Java và Spring, microservice, kỹ thuật xử lý vấn đề production; phần còn lại chuyển cho Claude làm hoặc hoãn. Mục này thắng mọi dòng mâu thuẫn bên dưới.

- **Chia việc.** Chủ repo làm sáu service Java (`gateway`, `workspace`, `channel-connector`, `catalog`, `inventory`, `order`): code Spring, migration, Dockerfile, workflow CI, tới image trên GHCR; ticket `ready-for-human`, làm bằng `/huong-dan`. Claude viết test và cấu hình test của các service này (chốt 2026-12-01). Claude làm `seller-web` và `marketplace-sim` (giữ nguyên phạm vi), Kafka trên lab (G0-15), realm Keycloak, phần `gitops` của từng service (database, role, Sealed Secret, values, route của gateway), kiểm toán RAM, smoke trên lab, tài liệu; ticket `ready-for-agent`, làm bằng `/implement`. Ngoại lệ ghi trong CLAUDE.md.
- **Kafka**: bỏ mTLS, ACL theo service, Drain Cleaner (G7). Giữ thí nghiệm độ bền.
- **Keycloak**: image chính thức, mật khẩu `length(10)`, giữ BR-02. Bỏ theme, `passwordBlacklist`, đồng ý chính sách (SRS 1.7; ADR-0008 ghi chú).
- **Token sàn**: Tink AEAD với associated data, một khóa, cột `key_id` giữ sẵn. Xoay khóa và metric theo `key_id` hoãn G7 (ADR-0016 ghi chú).
- **Test RLS**: test catalog chạy trên schema thật, không tự kiểm bằng schema cố ý sai; migration chỉ chạy trên PostgreSQL 18.
- **Kéo Listing**: quét toàn bộ mỗi ngày, không quét tăng dần, không dựa vào AS-10.
- **Hạn mức**: bỏ 50 Shop, 50 Member, 100.000 Master SKU (có từ G3 cùng PA-4, SRS 1.7). Giữ BR-03.
- **Member**: API G1 chỉ `PUT` Role và Scope, Owner gọi. Gỡ Member, luật Quản lý, luật còn ít nhất một Owner ở G2.
- **Đo hạ tầng**: đo khóa migration trên bảng 1 triệu hàng và đo rebalance consumer hoãn G7; giữ `lock_timeout` và `group.protocol=consumer` ở mức cấu hình.

### Đã bị thay so với map (áp dụng trong toàn spec)

- **SRS 1.5 (2026-11-29)**: không xác minh email, không quên mật khẩu qua email, Keycloak không gửi email, realm không khai SMTP. Tạo Workspace không kiểm `email_verified`. F1.1b là đổi mật khẩu qua `kc_action=UPDATE_PASSWORD`. Lời mời F1.1d là link có token bí mật (G2).
- **ADR-0018 (2026-11-15)**: không có thư viện dùng chung, không ArchUnit, không convention plugin. Service là project Spring Initializr bình thường. Code chung (Problem Details, xác thực JWT, UUIDv7) chép từ `hello`. Hook RLS, `ScopedValue`, bản sao Member, filter kiểm Member, interceptor consumer viết trong service.
- **ADR-0019 (2026-11-24)**: không repo `contracts`, không Avro, không Schema Registry, không OpenAPI. REST viết code-first; event là JSON, consumer chép record của producer.
- **Spec G0 (2026-11-15)**: NetworkPolicy, PDB, JSON schema của chart `app`, `kc-admin.`, `BackendTLSPolicy`, backup `pg-main`, e2e tự động trên lab đều ở G7.

### Phạm vi G1

- **Chỉ Shopee.** `marketplace-sim` có dialect Shopee; TikTok và dialect thứ hai ở G2. Connector có cổng adapter theo sàn và chuỗi `marketplace` mở (N13), nhưng chỉ cài adapter Shopee.
- **Chỉ poll.** Không webhook (G2). F5.2b ở G1 là poll 5 phút; chỉ số "đơn đối soát phát hiện thiếu" chỉ có nghĩa khi có webhook nên để G3 (ma trận truy vết, ticket 17).
- **Không đẩy tồn lên sàn** (F4.1c, G2). Giữ tồn, sổ cái, Short order chạy đủ, nhưng Available chưa đi lên sàn.
- **Giao diện chỉ có Owner.** Member khác tạo bằng fixture của test qua API đổi Role và Scope (làm thật ở G1). Lời mời ở G2.
- **Không Package, không fulfillment.** Chi tiết Order chưa có Package (G4).
- **Gỡ `hello` khỏi lab** khi service G1 đầu tiên lên, trả 512 Mi cho ngân sách. Repo `hello` giữ làm template.
- **(mới) Số đếm theo trạng thái "thời gian thực" ở G1 là TanStack Query làm mới định kỳ (30 giây).** SSE có từ G2 cùng `notification` (F10.1a); khi đó đổi sang đẩy. Lệch có thời hạn, đã ghi trong SRS 1.6 F5.1a.
- **Cảnh báo trạng thái sàn lạ (BR-33) ở G1 là metric `channel_status_unmapped_total{marketplace,status}` ở connector kèm alert** (ticket 09, arc42 8.6). Thông báo tới Platform Admin có từ G2 cùng `notification`.

### Kafka (`gitops`, ticket G0-15)

- Strimzi 1.3.1, Kafka 4.3.2 KRaft, 3 node dual-role, mỗi broker 1 Gi, heap 512m. `default.replication.factor: 3`. `min.insync.replicas: "2"` đặt trong **từng** `KafkaTopic`, vì từ Kafka 4.1 bật ELR thì giá trị mức broker bị bỏ qua ([kafka.md](../../standards/kafka.md)). Entity Operator có limit. Ngân sách 3 968 MiB (ADR-0004, bảng G1).
- **(rà phạm vi 2026-11-29)** Listener nội bộ không xác thực, chỉ trong cụm; lệch có chủ đích, ghi trong `kafka.md`. mTLS, `authorization.type: simple`, `KafkaUser` có ACL theo service và Drain Cleaner hoãn tới G7.
- Sáu topic theo arc42 8.5, mặc định 6 partition, RF 3:
  - `channel.orders`, `channel.listings`, `order.stock-demands`, `inventory.short-orders`: delete 7 ngày.
  - `catalog.listing-mappings`: compact, không tombstone.
  - `workspace.members`: compact, gỡ Member là tombstone.
- DLT `<topic>.<group>-dlt`, giữ 14 ngày, mỗi consumer group một topic, khai bằng `KafkaTopic` cùng chỗ với service.
- Client: `acks=all`, `enable.idempotence=true` đặt tường minh; `group.protocol=consumer` (KIP-848); `auto.offset.reset=earliest`; không tự tạo topic.
- Compose trên Mac: 1 broker KRaft, plaintext, topic tạo từ cùng CR. Lệch có chủ đích, chỉ ở dev.
- Sau khi Kafka lên: chạy kiểm toán RAM và ghi vào bản ghi thí nghiệm G1. Lệch quá 1 GiB so với bảng thì xét lại ADR-0004.

### Event JSON (mới, chốt định dạng ADR-0019 để lại "đầu G1")

- Mỗi event là **một object JSON phẳng**: trường envelope (`eventId` UUIDv7, `occurredAt` RFC 3339 UTC, `workspaceId`, trường version của aggregate) nằm cùng cấp với dữ liệu. Tên trường camelCase. Tên record ở thì quá khứ.
- Key là chuỗi (theo bảng topic). `traceparent` đi trong header Kafka. Không `eventType` (mỗi topic một loại record), không `schemaVersion`.
- Serializer JSON Jackson của Spring Kafka, **tắt type header**. Consumer deserialize sang record của chính nó (chép từ producer, chỉ giữ trường cần), bỏ qua trường lạ.
- Deserialize lỗi, thiếu `workspaceId`, validate lỗi: vào DLT ngay, không retry.
- Ghi vào `kafka.md` (thay mục Avro) trong ticket đầu tiên phát event.

### Danh mục event G1 (ticket 09, arc42 8.5)

- `ChannelOrderSynced` (connector → order, key `orderId`, version `channelUpdateTime`, áp khi ≥): `orderId`, `shopId`, `marketplace`, `channelOrderId`, `channelStatus`, `status` (null khi trạng thái lạ, BR-33), `cancellationRequested`, `channelCreatedAt`, `channelUpdateTime`, `syncSource` (`Poll`/`Backfill`), `cod`, `totalAmountMinor`, `currency`, `recipient` (`name`, `phone`, `addressText`, có thể vắng), `lines[]` (`orderLineId`, `listingId`, `channelProductId`, `channelVariantId`, `sellerSku`, `itemName`, `quantity`, `cancelledQuantity`, `lineAmountMinor`).
- `ChannelListingSynced` (connector → catalog, key `listingId`, version `channelUpdateTime`, áp khi ≥): `listingId`, `shopId`, `marketplace`, `channelProductId`, `channelVariantId`, `sellerSku`, `name`, `imageUrl`, `priceMinor`, `currency`, `status` (`Active`/`Inactive`/`Removed`), `channelStatus`, `channelStock`, `channelUpdateTime`.
- `ListingMappingChanged` (catalog → order, key `listingId`, version `mappingVersion`): `listingId`, `shopId`, `masterSkuId` (null là chưa ghép hoặc đã bỏ ghép).
- `OrderStockDemandChanged` (order → inventory, key `orderId`, version `orderVersion` do order tự tăng): `orderId`, `lines[]` (`orderLineId`, `masterSkuId` có thể null, `quantity` = đặt − đã hủy, bằng 0 khi Order `Cancelled`). Mang trạng thái đích của cả Order, không mang delta, không có `warehouseId`.
- `ShortOrderChanged` (inventory → order, key `orderId`, version `stateVersion`): `orderId`, `short`.
- `MemberChanged` (workspace → mọi service, key `workspaceId:accountId`, version `memberVersion`): `accountId` (ID của Account, UUIDv7), `subject` (`sub` của JWT, để service khác so với token; thêm 2026-11-30, quyết định của [ticket 02](issues/02-workspace-account.md)), `roles[]` (`OWNER`, `MANAGER`, `OPERATOR`, `WAREHOUSE_KEEPER`, `ACCOUNTANT`), `shopScope` và `warehouseScope` dạng `{all, ids}`. Không mang email hay tên.
- Không có ở G1: `MasterSkuChanged`, `AvailabilityChanged`, `ShopConnected`, `WorkspaceCreated`.

### Quy ước chung của service G1

- **Khung** ([spring-service.md](../../standards/spring-service.md)): Spring Initializr giữ mặc định, Gradle Groovy, Java 25, cùng bản Spring Boot với `hello` lúc tạo service (hiện 4.2.0), virtual thread bật, layout hexagonal theo quy ước (`domain`, `application`, `adapter.in.*`, `adapter.out.*`). Sinh từ `hello`: chép Problem Details, resource server JWT (audience `commerce-hub-api`), UUIDv7, observability, Dockerfile, workflow CI.
- **Persistence** (ADR-0012): `JdbcClient` cho `inventory`, `order`, `channel-connector`; JPA cho `workspace`, `catalog`, `marketplace-sim`. Service JPA đặt `open-in-view=false`, `ddl-auto=validate`, không second-level cache; upsert có version guard viết bằng native query.
- **Migration** (ADR-0020, [db-migration.md](../../standards/db-migration.md)): Flyway trong Job `PreSync` cùng image digest, profile `migrate`, role `<svc>_migrator` với `SET ROLE <svc>_owner`, `lock_timeout` 5 s. Runtime tắt Flyway, chỉ cầm `<svc>_app` qua PgBouncer `transaction`. Database và bốn role khai bằng code trong app `platform` (ADR-0003, ADR-0010).
- **Hook RLS** (ADR-0010, ADR-0012, G0-25): Workspace giữ trong `ScopedValue`, gắn ở filter HTTP, interceptor consumer và vòng lặp job. `TransactionExecutionListener` chạy `set_config('app.workspace_id', ?, true)` ở đầu transaction cho cả `DataSourceTransactionManager` lẫn `JpaTransactionManager`; thiếu context thì ném exception; không đổi Workspace khi transaction đang mở; có chế độ tường minh "không thuộc Workspace". Policy `workspace_id = nullif(current_setting('app.workspace_id', true), '')::uuid` cho `USING` và `WITH CHECK`. FK ghép `(workspace_id, x_id)`, bảng cha có `UNIQUE (workspace_id, id)`. Job nền lấy danh sách Workspace qua hàm `_lookup`, mỗi Workspace một transaction.
- **Kiểm Member** (ADR-0008): bản sao topic `workspace.members` trong bộ nhớ mỗi pod, tự gán mọi partition, không consumer group, đọc từ đầu khi khởi động; readiness `UP` chỉ khi đã tới end offset. Filter dựng `MemberContext` từ `sub` và `X-Workspace-Id`; không phải Member, header thiếu, sai định dạng hoặc lặp thì 404. Mỗi service tự giữ phần bảng quyền F1.2a cho tài nguyên của mình; Scope lọc danh sách theo `shop_id ∈ Scope`. Gọi bằng service account trong danh sách cho phép (F3.3c) thì không kiểm Member.
- **Code chung giữa các service** (ADR-0018 "Xét lại khi"): hook RLS và kiểm Member viết ở service đầu tiên cần chúng. Khi service thứ hai cần đúng đoạn code đó, viết ADR chọn chép hay tách thư viện, trước khi làm ticket của service thứ hai.
- **Phát event** (ADR-0005): domain gọi port `publish(event)` trong `@Transactional`; bản G1 gửi ở `AFTER_COMMIT` (cố ý dual-write), bản G2 đổi bean sang outbox. Connector gửi, chờ `acks=all`, rồi mới dời checkpoint.
- **Nhận event**: `DefaultErrorHandler` backoff mũ 1 s → 60 s (tổng khoảng 5 phút), rồi `DeadLetterPublishingRecoverer` vào DLT. Không inbox; version guard `WHERE stored_version < :v` (connector: `≤`). Mọi thay đổi của một event trong một transaction, offset commit sau commit DB.
- **REST** ([rest-api.md](../../standards/rest-api.md), ticket 11; bổ sung vào `rest-api.md` ở ticket đầu tiên dùng tới):
  - Đường dẫn tiền tố `/v1`, theo tài nguyên, không chứa tên service.
  - Problem Details: `about:blank` cho lỗi HTTP chung, `urn:commerce-hub:problem:<code>` kèm extension `code` cho lỗi nghiệp vụ; mọi lỗi có `traceId`, lỗi validate có `errors[]`. Danh mục `code` nằm trong từng service.
  - Cursor keyset: base64url của JSON `{v:1,k:[…,id]}`, cursor hỏng trả 400, `limit` mặc định 50, tối đa 200.
  - `ETag` mạnh `"<version>"`; `PUT`, `PATCH`, `DELETE` bắt buộc `If-Match`: thiếu trả 428, lệch trả 412.
  - **(mới)** `Idempotency-Key` cho `POST` tạo mới dùng bảng `idempotency_key` (`workspace_id`, `key`, `request_hash`, `status`, `response`, `created_at`), giữ 24 giờ; cùng key khác body trả 422, đang xử lý trả 409. Riêng "Đặt số tồn" và "Điều chỉnh" của `inventory` lưu key trong `ledger_entry`, cùng transaction với bút toán (ticket 10).
  - Không có REST đọc đồng bộ giữa service. Màn hình cần hai service thì trình duyệt phân trang ở service chính rồi lấy nhãn theo lô ở service kia (`…?ids=`).
- **ID** (ADR-0009): UUIDv5 do connector tính: `listingId = v5(shopId, mã sản phẩm, mã biến thể)`, `orderId = v5(shopId, mã đơn)`, `orderLineId = v5(orderId, listingId)`; Warehouse mặc định `v5(workspaceId, "default-warehouse")` do inventory tính. Còn lại UUIDv7. Namespace và cách nối chuỗi ghi vào ADR-0009 kèm 2–3 cặp mẫu ở ticket connector; service nào tính UUIDv5 thì chép hằng số và có test với cặp mẫu.
- **Tiền và thời gian** (arc42 8.6): `…Minor` kiểu `long` cộng `currency` ISO 4217 (VND mũ 0), DB `bigint`. Thời gian UTC, RFC 3339 có `Z`, DB `timestamptz`; giao diện hiển thị Asia/Ho_Chi_Minh.
- **Observability** ([observability.md](../../standards/observability.md)): như `hello` (OTel bridge, span JDBC, log ECS, Prometheus, exemplar, dashboard "Service overview"). Bật observation của Spring Kafka cho producer và consumer để `traceparent` đi trong header. PII người nhận (tên, điện thoại, địa chỉ) không bao giờ ra log, attribute của span hay thông báo lỗi (N11): không log payload `ChannelOrderSynced`, không log body có `recipient`.
- **Triển khai**: chart `app` bản hiện hành (0.4.x), `jvm.enabled`, `jvm.maxRAMPercentage: 50`, request = limit 512 Mi, `replicaCount: 1` ở values lab. Namespace trùng tên service, do app `platform` tạo. Secret qua Sealed Secret. Gateway và service là ClusterIP.

### `workspace` (JPA)

- Bảng `account` toàn cục, không RLS, tạo JIT ở lần gọi đầu `GET /v1/me` theo `sub`, lưu email chuẩn hóa (BR-01).
- Workspace, Member, Role, Scope có `workspace_id` và RLS. Tạo Workspace thì người tạo thành Member với Role `OWNER`, Scope `{all}`.
- Hàm `_lookup`: danh sách Workspace của một Account, số Workspace một Account sở hữu (BR-03), danh sách Workspace có dữ liệu (cho job).
- API: `GET /v1/me`, `GET /v1/me/workspaces`, `POST /v1/workspaces` (không cần `X-Workspace-Id`); `GET /v1/workspaces/{id}`; `GET /v1/workspaces/{id}/members`, `PUT /v1/workspaces/{id}/members/{accountId}` (Role và Scope, `If-Match`, chỉ Owner). Thêm Member ở G1 chỉ qua fixture của test, cùng đường ghi với API. Lệnh phát lại Member của một Workspace (chỉ Owner; đường cho Platform Admin hoãn tới khi có ứng dụng admin, chốt 2026-12-08 ở [ticket 07](issues/07-member-changed-event.md)).
- Phát `MemberChanged` mỗi khi Member đổi (dual-write sau commit). Là service đầu tiên có bảng theo Workspace, nên mang hook RLS, `ScopedValue`, chế độ "không thuộc Workspace" và test catalog (G0-25).
- Profile `local` seed idempotent một Account, một Workspace, một Owner.

### `gateway` (ticket 18)

- Spring Cloud Gateway Server MVC, train mới nhất tương thích bản Spring Boot đang dùng (**đóng 2026-12-06, [ticket 09](issues/09-gateway.md#kết-quả):** Spring Cloud 2026.0.0, Gateway 5.1.0, cho Boot 4.2.x), virtual thread. Sinh từ `hello`, bỏ persistence, Kafka, RLS.
- Mọi route bắt buộc JWT, chuyển nguyên `Authorization` và `X-Workspace-Id`. Không kiểm Member, không rate limit (G3).
- Bảng route theo tiền tố, nằm trong `application.yaml` của `gateway`; values ở `gitops` chỉ đặt địa chỉ của từng backend (sửa 2026-12-07, [ticket 09](issues/09-gateway.md#quyết-định) Q1): `/v1/me/**` và `/v1/workspaces/**` → workspace; `/v1/shops/**` → channel-connector; `/v1/master-skus/**` và `/v1/listings/**` → catalog; `/v1/stock-items/**` → inventory; `/v1/orders/**` → order. Path không khớp trả 404.
- Timeout chung connect 2 s, read 10 s; quá thì 504 Problem Details (**đóng 2026-12-07, [ticket 09](issues/09-gateway.md#kết-quả):** mặc định Gateway MVC trả 500, handler riêng đổi thành 504; có test). Không kết nối được backend thì 502 Problem Details (thêm 2026-12-07, ticket 09 Q2). Không retry, không circuit breaker. Actuator trên management port, không định tuyến.

### `channel-connector` (JdbcClient, ticket 17, ADR-0015, ADR-0016)

- **Shop**: `shop` có `workspace_id`, `marketplace`, `channel_shop_id`, trạng thái (`Active`/`Disconnected` kèm lý do). **(mới)** Unique `(marketplace, channel_shop_id) WHERE status = 'Active'` trên toàn bảng cho BR-08 (ràng buộc không bị RLS che); vi phạm đổi thành Problem Details chung không nêu Workspace cũ. Kết nối lại trong cùng Workspace dùng lại dòng `shop` cũ và checkpoint cũ (BR-09).
- **(mới) OAuth (F2.1a)**:
  - `POST /v1/shops/connections` (Owner, Quản lý) tạo `state` ngẫu nhiên lưu hash cùng `workspace_id`, `account_id`, hạn 10 phút, trả URL ủy quyền của sàn.
  - `redirect_uri` là trang `/w/{workspaceId}/shops/callback` của `seller-web`. Trang này `POST /v1/shops/connections/callback` qua BFF với `code`, `state`, `shop_id`, nên Workspace đi bằng `X-Workspace-Id` như mọi request.
  - Connector kiểm `state` thuộc đúng Workspace và Account, chưa hết hạn. `state` đã dùng thì trả lại kết quả lần đầu (callback idempotent), không tạo kết nối thứ hai, không lỗi.
  - Đổi `code` lấy token, tạo hoặc kích hoạt lại `shop`, tạo ba dòng `sync_cursor`.
- **Token** (ADR-0016): Tink 1.24.0, AEAD `AES256_GCM`, một ciphertext cho cả cặp token trên dòng `shop_authorization`, cột `key_id`, mốc hết hạn để rõ. Associated data `workspace_id|shop_id|shop_authorization.tokens`. Keyset cleartext trong Sealed Secret; compose commit một keyset chỉ cho dev. Một khóa; cột `key_id` giữ sẵn để xoay sau. Quy trình xoay khóa và metric theo `key_id` hoãn tới G7 (rà phạm vi 2026-11-29).
- **Hàng đợi việc** (ADR-0015): `sync_cursor` một dòng cho mỗi (Shop, loại việc) `ORDER`, `LISTING`, `TOKEN`, cột `checkpoint`, `next_run_at`, `lease_owner`, `lease_until`. Nhận việc bằng `claim_due_syncs(n)` (`SECURITY DEFINER` của `channel_connector_lookup`, `FOR UPDATE SKIP LOCKED`, chỉ Shop `Active`, commit ngay, chỉ trả ID). Không giữ transaction khi gọi sàn. Song song có giới hạn. Không gia hạn lease. Lỗi tạm thời hoặc 429 thì lùi `next_run_at` theo backoff.
- **Checkpoint**: là `time_to` theo đồng hồ connector; cửa sổ kế bắt đầu từ `checkpoint − 10 phút`; chỉ dời sau khi mọi trang đã được ack; cửa sổ dài cắt đoạn 1 ngày, luôn ≤ 15 ngày; chỉ ghi khi còn giữ lease (`WHERE lease_owner = ? AND lease_until > now()`).
- **ORDER**: chu kỳ 5 phút có jitter. Kết nối lần đầu đặt checkpoint `now − 30 ngày`, mỗi đoạn xong thì `next_run_at = now` cho tới khi đuổi kịp. Lấy chi tiết theo lô 50 đơn. Phát `ChannelOrderSynced` với `syncSource` `Backfill` khi còn tụt lại, `Poll` khi đã đuổi kịp.
- **LISTING** (rà phạm vi 2026-11-29): mỗi ngày quét toàn bộ Listing của Shop bằng `offset` (lần đầu chạy ngay khi kết nối); không cần checkpoint, không dựa vào AS-10. Listing có trong hệ thống mà không có trong lần quét trọn vẹn thì phát `ChannelListingSynced` với `status` `Removed`. Phát `ChannelListingSynced` cho mọi Listing quét được.
- **TOKEN** (F2.2a bản G1): tới hạn ở hạn access token − 30 phút; ghi token mới với `WHERE token_version = ?`; lỗi vĩnh viễn thì Shop `Disconnected` lý do "Ủy quyền hết hạn" và xóa token. Single-flight nhờ lease của dòng `TOKEN`; fencing để G3.
- **Ánh xạ trạng thái** Shopee → chuẩn hóa nằm trong adapter (N13), theo SRS mục 4.1; `IN_CANCEL` giữ trạng thái trước và bật `cancellationRequested`; trạng thái lạ thì `status` null.
- API: `GET /v1/shops` (danh sách, kèm độ trễ checkpoint của `ORDER` và `LISTING` làm tiến độ F2.4a), `GET /v1/shops?ids=` (nhãn theo lô), hai endpoint OAuth ở trên.

### `catalog` (JPA)

- `master_sku`: mã, mã chuẩn hóa (BR-13) unique `(workspace_id, normalized_code)`, tên, giá vốn, mã vạch, ảnh, trạng thái `Active`/`Archived`, `version` cho ETag. 
- **(mới)** Tìm kiếm theo mã và tên bằng index trigram (`pg_trgm`). Đo trên 100.000 SKU để G5 cùng N17.
- Archive chỉ kiểm "không còn Mapping" (SRS 1.6 F3.1a). Reservation được nhả theo BR-16 sau khi bỏ ghép, bất đồng bộ; catalog không đọc dữ liệu của inventory.
- `listing`: upsert từ `ChannelListingSynced` có version guard `channelUpdateTime` (native query); `Removed` thì đổi trạng thái "Đã gỡ khỏi sàn", giữ Mapping.
- Ghép tự động BR-14 khi Listing mới về và khi Master SKU mới tạo bằng tay hoặc qua API. Master SKU do job F3.3c tạo **không** tự ghép lúc tạo; job ghép ở bước cuối, sau khi đã khai báo tồn (ticket 08 quyết định 6), để không sinh Short order giả. Mapping có `mapping_version`; mọi lần đổi phát `ListingMappingChanged` (dual-write sau commit).
- API: `/v1/master-skus` (tạo, sửa với `If-Match`, archive, tìm kiếm, `?ids=`); `/v1/listings` (lọc theo Shop hoặc chưa ghép, số đếm chưa ghép); `PUT` và `DELETE /v1/listings/{id}/mapping` với **(mới)** `If-Match` theo `mappingVersion`.
- **F3.3c**: job `POST /v1/master-skus/imports` (bảng job và từng mục, tiến độ, thành công một phần, chạy lại phần lỗi). Tạo job cần quyền tạo Master SKU; chọn "lấy tồn từ sàn" cần thêm quyền khai báo tồn (Owner, Quản lý, Kho), catalog kiểm bằng `MemberContext` của người tạo job trước khi gọi inventory, vì inventory không kiểm Member với service account. Thứ tự cho mỗi Master SKU: tạo Master SKU → nếu chọn lấy tồn thì gọi "Đặt số tồn" của inventory (token client credentials, `X-Workspace-Id`, `expectedOnHand = 0`, lý do "Lấy từ sàn", `Idempotency-Key = f33c:<jobId>:<masterSkuId>`, số nhỏ nhất của `channelStock`) → tạo Mapping và phát event.
- Lệnh phát lại Mapping của một Workspace (chỉ Platform Admin).

### `inventory` (JdbcClient, ticket 10, ADR-0007)

- Bảng: `stock_item` (On hand, tổng reserved, `declared`; tạo bằng `INSERT … ON CONFLICT DO NOTHING`), `reservation` (`Open`/`Released`/`Consumed`, unique `(order_line_id) WHERE status = 'Open'`), `ledger_entry` (chỉ thêm, `idempotency_key` unique `(workspace_id, idempotency_key)`, `caused_oversell`), `order_inventory_state` (`orderVersion` đã áp, cờ short, `stateVersion`). Mọi bảng có `workspace_id`. Sổ cái thắng khi lệch.
- Warehouse mặc định tạo khi lần đầu cần (BR-17), ID tất định.
- **Xử lý `OrderStockDemandChanged`**: một transaction mỗi event; bỏ qua nếu `orderVersion` ≤ bản đã áp; delta = đích − hiện có cho từng dòng. Tự khớp: hủy một phần, bỏ ghép (`masterSkuId` null), ghép lại sang SKU khác, hủy đến trước khi tạo.
- **Khóa**: READ COMMITTED với `SELECT … FOR UPDATE`; mọi luồng khóa `stock_item` theo `(master_sku_id, warehouse_id)` rồi `order_inventory_state` theo `order_id`; đọc lại Available sau khi khóa. Không dùng `@Version` hay `WHERE available >= :q`.
- **Short order** (BR-19): gắn khi giữ tồn làm Available của item đã khai báo âm (bút toán `caused_oversell = true`); khai báo lần đầu mà âm thì gắn cho mọi Order có Reservation mở, không tính Oversell; gỡ khi mọi item liên quan ≥ 0. Mỗi lần cờ đổi phát `ShortOrderChanged`.
- **Khai báo tồn**: "Đặt số tồn" là CAS theo `expectedOnHand` (lệch trả 409 kèm số hiện tại); "Điều chỉnh" là delta; lý do bắt buộc (kiểm kê, nhập hàng, hư hỏng, khác; "Lấy từ sàn" chỉ service account dùng); FE sinh `Idempotency-Key` mỗi lần mở form, trùng key trả lại bút toán cũ. Bút toán ghi người thực hiện (Member, hoặc service account kèm `onBehalfOf`).
- **BR-29**: job 5 phút, `REPEATABLE READ READ ONLY`, xuất `inventory_invariant_violations`, không tự sửa. Oversell (N5) đếm từ bút toán `caused_oversell`.
- API: `/v1/stock-items` (danh sách, lọc Available < 0, `?masterSkuIds=`), "Đặt số tồn", "Điều chỉnh", lịch sử bút toán của một SKU lọc theo thời gian và loại. Quyền theo F1.2a: Owner, Quản lý, Kho.

### `order` (JdbcClient)

- Bảng: `order`, `order_line`, `order_status_history` (trạng thái gốc và chuẩn hóa), `listing_mapping` (bản sao, một dòng cho mỗi Listing kể cả chưa ghép, `mapping_version`), `order_version`. Mọi bảng có `workspace_id`.
- **Nhập `ChannelOrderSynced`**: version guard `channelUpdateTime` (≥); `status` null thì giữ trạng thái chuẩn hóa cũ và lưu trạng thái gốc (BR-33; metric và alert nằm ở connector); đọc Mapping `FOR SHARE` để gắn `masterSkuId`; dòng chưa ghép là Unmapped line. Khi nhu cầu tồn đổi thì tăng `orderVersion` và phát `OrderStockDemandChanged`.
- **Nhập `ListingMappingChanged`**: cập nhật bản sao (`FOR UPDATE`, guard `mappingVersion`), tính lại các Order đang mở có dòng của Listing đó, phát `OrderStockDemandChanged` cho từng Order đổi.
- **Nhập `ShortOrderChanged`**: guard `stateVersion`, đặt cờ Short order.
- API: `GET /v1/orders` (cursor keyset theo thời gian tạo và `id`, bộ lọc F5.1a, tìm theo mã đơn sàn, lọc theo Scope Shop), số đếm theo trạng thái, `GET /v1/orders/{id}` (**(mới)** che `recipient` với Member không có Role Owner, Quản lý hoặc Vận hành, là các Role có quyền "sắp xếp giao, tải vận đơn" ở F1.2a; Kho và Kế toán thấy bản đã che, N11). Nhãn Shop và Master SKU do trình duyệt lấy theo lô.

### `marketplace-sim` (JPA, ticket 12)

- Một deployable `sim-core` + `dialect-shopee`, namespace `simulators`, `shopee-sim.lab.internal` qua `edge`, định tuyến `/api/v2/...`. DB `marketplace_sim`, không RLS. Giờ thật, không đồng hồ ảo.
- Phạm vi SIM-01..08 cho Shopee, cộng `get_item_list`, `get_model_list`.
- AS-xx cấu hình hai lớp: thuộc tính cấu hình và ghi đè qua admin API lưu DB.
- Admin API trên port riêng, không ra ngoài qua `edge` (`port-forward` hoặc trong cụm).
- Không viết OpenAPI cho API Shopee.

### `seller-web` (Next.js, ADR-0011, ticket 07)

- Next.js 16.4.x, BFF mỏng, confidential client `openid-client` 6, Authorization Code + PKCE `S256`. Cookie `__Host-session` (Lax), bảng phiên trong DB `seller_web` (token mã hóa AES-GCM với `key_id`, không RLS), refresh tuần tự hóa bằng `FOR UPDATE`, backchannel logout trong cụm.
- Route `/auth/login`, `/auth/callback`, `/auth/logout`, `/auth/session`, `/auth/backchannel-logout`, proxy `/api/*` đổi `/api/v1/…` thành `/v1/…`. CSRF bằng `Sec-Fetch-Site`/`Origin`. Chỉ chuyển tiếp `Accept`, `Content-Type`, `If-Match`, `If-None-Match`, `X-Workspace-Id`, `Idempotency-Key`.
- Workspace trong URL `/w/{workspaceId}/…`, query key chứa `workspaceId`. Đổi mật khẩu bằng `kc_action=UPDATE_PASSWORD`.
- Màn hình G1: chọn và tạo Workspace; Shop (danh sách, kết nối, callback, tiến độ); Master SKU (danh sách, tìm, tạo, sửa, archive); Listing (chưa ghép, ghép, bỏ ghép, tạo hàng loạt); tồn kho (danh sách, đặt số, điều chỉnh, lịch sử); đơn (danh sách, chi tiết).
- Migration Flyway Job `PreSync` (role không có `_lookup`), driver `pg` qua PgBouncer. Chart `app` không bật `jvm`. Workflow CI `node-app` trong `platform`.

### Keycloak (`gitops`, realm dạng code)

- **(rà phạm vi 2026-11-29)** Dùng image chính thức. Image riêng (story 27 phần "image build sẵn"), theme tiếng Việt, `passwordBlacklist` hoãn tới G7. Ô `logout-sessions` trên form đổi mật khẩu không bị theme ép; template gốc tick sẵn ô này (**chưa xác minh**, kiểm khi làm F1.1b).
- Realm `commerce-hub`: đăng ký bật (`prompt=create`), `verifyEmail: false`, `resetPasswordAllowed: false`, không SMTP, chính sách mật khẩu `length(10)`, brute force theo BR-02. Không bật Terms and Conditions (SRS 1.7).
- Client `seller-web` (confidential, backchannel logout session required, tắt front channel). Client service account cho `catalog` (gọi inventory). Realm role `platform-admin` (bắt buộc OTP), client `admin-web` khai sẵn, chưa có ứng dụng.
- Hành vi ô `logout-sessions` với `kc_action=UPDATE_PASSWORD` **chưa xác minh**, kiểm khi làm F1.1b.

### `gitops` và lab

- Mỗi service một thư mục values trong `envs/lab`, ApplicationSet tự nhận. Database, role, `Pooler` khai trong app `platform`. `KafkaTopic` của service đặt cùng chỗ với service.
- Gỡ Deployment `hello` khi service G1 đầu tiên lên lab.
- Ngân sách ứng dụng G1 4 608 MiB (6 service × 512, sim 512, frontend 256, surge 512, Job Flyway 256). Chạy kiểm toán RAM sau Kafka và khi đóng G1.

### Tài liệu (`docs`)

- `kafka.md`: thay mục Avro bằng định dạng JSON ở trên. `rest-api.md`: thêm cursor, `Idempotency-Key`, `ETag`/`If-Match`.
- ADR-0009: namespace UUIDv5 và cặp mẫu. ADR mới nếu xét lại ADR-0018 khi service thứ hai cần code chung.
- arc42 mục 6 (runtime view) cho ba luồng: nhập đơn và giữ tồn, ghép Listing, kết nối Shop.
- Bản ghi thí nghiệm G1 trong `docs/experiments/`: Kafka (G0-15), RAM, smoke trên lab, các số đo của từng artifact mức đầy đủ.
- Ma trận truy vết: điền Thiết kế, Test, Trạng thái cho mọi dòng G1; ghi lệch F5.1a (làm mới định kỳ thay SSE).

### AC của SRS áp dụng thế nào ở G1 (mới)

Ba AC của SRS dựa vào phần chưa có ở G1, nên test G1 dùng bản thay thế cùng ý:

- **F3.3c**: AC dùng một Listing TikTok. G1 chỉ có Shopee, nên dùng hai Shop Shopee: `seller_sku="AO-01"` tồn 12 và `seller_sku="ao-01 "` tồn 9 → một Master SKU `AO-01` ghép với cả hai Listing, On hand 9.
- **F4.1b**: AC dùng việc bàn giao Package làm đổi On hand (Package có ở G4). G1 thay bằng một lần "Điều chỉnh" của Member khác chen giữa lúc mở form và lúc lưu "Đặt số tồn" → 409 kèm số hiện tại.
- **F5.2b**: AC duy nhất là kịch bản N4 (mất 100% webhook), thuộc G3. G1 kiểm cơ chế poll: cửa sổ chồng lấn 10 phút, checkpoint chỉ dời sau ack, đơn đổi trạng thái trên sim có mặt trong hệ thống sau một chu kỳ.

### Cổng ra khỏi G1

G1 xong khi:

- mọi AC của các yêu cầu G1 có test mang mã yêu cầu, CI xanh ở mọi repo bị đụng;
- mọi service, `marketplace-sim`, `seller-web` chạy trên lab qua GitOps, image từ GHCR;
- smoke chạy tay trên lab đạt, ghi vào bản ghi thí nghiệm: đăng ký → tạo Workspace → kết nối Shop trên sim → đơn về trong ≤ 5 phút → Master SKU và khai báo tồn → hai đơn cùng mua món cuối → Available −1, một Short order, Oversell 1 → trace của từng service có trên Tempo (trace nối xuyên Kafka là N12 của G2, không thuộc cổng này);
- kiểm toán RAM sau khi đủ service, so với bảng G1 của ADR-0004;
- ma trận truy vết, `kafka.md`, `rest-api.md`, ADR-0009, arc42 mục 6 đã cập nhật.

## Testing Decisions

### Thế nào là một test tốt ở đây

- Test hành vi nhìn từ ngoài qua seam cao nhất có thể: HTTP và Kafka của service, SQL thật của PostgreSQL qua PgBouncer. Không test bean nào được gọi hay method private.
- Mỗi test đặt ở tầng thấp nhất chứng minh được điều nó cần (bảng phân tầng của ticket 19, đã áp ADR-0018 và ADR-0019).
- Tên test chứa mã yêu cầu: `F2_4a_resumesAfterCrashWithoutGapOrDuplicate`, `BR20_…`, `N11_…`, `SIM06_…`.
- Chờ nhất quán cuối cùng bằng Awaitility (Java) hoặc `expect.poll` (TS), không `sleep`.
- Không đặt ngưỡng coverage.

### Bốn seam test (chủ repo duyệt 2026-11-29)

1. **Ranh giới của từng service** (`./gradlew check` của service). Đây là seam chính.
   - Đầu vào: HTTP bằng MockMvc, JSON event thật gửi lên Kafka trong Testcontainers.
   - Kiểm: response bằng JsonPath trên đúng tên field, event phát ra trên topic, dữ liệu đọc lại qua API.
   - Phụ thuộc thật: PostgreSQL qua PgBouncer `transaction` (Testcontainers, Flyway từ đầu, role `_app` thật vì user mặc định của Testcontainers là superuser và bỏ qua RLS). HTTP ra ngoài (connector gọi sàn) giả bằng WireMock dựng từ bản chép tài liệu Shopee riêng của connector.
   - Bắt buộc có:
     - N11 tầng 1: test catalog RLS sau Flyway trên schema thật (không tự kiểm bằng schema cố ý sai, rà phạm vi 2026-11-29). Tầng 2: hành vi qua PgBouncer với cả `JdbcClient` lẫn JPA (A rồi B trên cùng server connection, ngoài transaction 0 dòng, `WITH CHECK`, `nullif` với `''`). Tầng 3: ID của Workspace khác trả 404, event mang Workspace khác không đổi dữ liệu của Workspace này.
     - Kiểm Member: không phải Member, ngoài Scope, header thiếu, sai định dạng hoặc lặp đều trả 404; readiness chưa `UP` khi bản sao chưa tới end offset.
     - Inventory: BR-29 bằng jqwik trên PostgreSQL thật (100 lần thử, có seed); race theo thứ tự khóa; mọi AC của F4.2a, F4.2b, F4.1b.
     - Connector: hai instance gọi claim không nhận trùng; mất lease thì không ghi được checkpoint; F2.4a dừng giữa chừng rồi chạy tiếp không thiếu, không trùng (integration với WireMock, không kill pod thật); single-flight của TOKEN (AC F2.2a với ba luồng song song, WireMock đếm đúng một lần refresh); associated data của Tink.
     - Gateway: route theo tiền tố, 401 khi thiếu JWT, 504 Problem Details khi quá timeout.
     - Mỗi consumer có test nhận JSON mẫu theo record chép từ producer, gồm cả bản có trường lạ, và test version guard bỏ bản cũ.
     - Migration chạy với PostgreSQL 18.x (bản đang dùng).
2. **Bộ test tuân thủ của `marketplace-sim`** (`./gradlew check` của sim, Claude viết). SIM-01..08, fixture chép nguyên văn ví dụ tài liệu Shopee kèm URL, ngày tra và "Last Updated"; HMAC kiểm bằng vector tự tính. Connector không lấy sim làm contract; hai bên chỉ chạy thật với nhau trên lab.
3. **BFF `seller-web`** (Claude viết). vitest với testcontainers-node cho bảng phiên, refresh song song, backchannel logout; unit cho CSRF và `returnTo`. Màn hình không có test tự động ở G1.
4. **Lab thật: smoke chạy tay.** Kịch bản ở mục "Cổng ra khỏi G1", chạy sau khi đủ service, ghi kết quả, trace ID và link dashboard vào bản ghi thí nghiệm. e2e tự động bằng Playwright ở G7 (Charter 1.1, spec G0 mục "Sửa phạm vi 2026-11-15"); arc42 8.12 đã sửa theo.

### Hạ tầng và artifact mức tối thiểu: bằng chứng thay cho test

- [kafka.md](../../standards/kafka.md): tiêu chí nghiệm thu của G0-15 trừ mục "client không có credential bị chặn" (không còn xác thực ở G1), cộng DLT. KIP-848 chỉ ở mức cấu hình; đo rebalance và ACL hoãn tới G7.
- [keycloak.md](../../standards/keycloak.md): đăng ký, BR-02, đổi mật khẩu đăng xuất phiên khác. BR-07 để G3; image riêng hoãn tới G7.
- [observability.md](../../standards/observability.md): header trace qua Kafka, PII không ra log.
- [db-migration.md](../../standards/db-migration.md): `lock_timeout` ở mức cấu hình. Phép đo khóa trên bảng 1 triệu hàng và rollback dưới tải hoãn tới G7 (rà phạm vi 2026-11-29).
- Job so lệch tag image (story 76): quét thêm test của từng service G1.

### Prior art

- Test HTTP, test migration, `MigrationPrivilegeTests`, `JwksUnavailableTests` của `hello` (Testcontainers PostgreSQL + PgBouncer).
- Bảng phân tầng và DoD test của [ticket 19](../architecture-g0-g1/issues/19-g1-test-strategy.md#answer), đọc cùng ghi chú ADR-0018 và ADR-0019.
- Các bảng "Bằng chứng cần có" trong `docs/standards/`.
- Test của G1 trở thành prior art cho G2: test consumer với version guard, test RLS ba tầng, test hàng đợi có lease.

## Out of Scope

- Webhook (`webhook-ingress`, F5.2a), đẩy tồn (F4.1c, F4.1d), `notification` và SSE (F10.1a), outbox và Debezium, inbox, đo dual-write: G2.
- Dialect TikTok trong `marketplace-sim` và adapter TikTok trong connector: G2.
- Lời mời Member (F1.1d) và giao diện quản lý Member: G2.
- Thu hồi quyền ngay (F1.2c, BR-07), cảnh báo sắp hết hạn (F2.2b), ngắt kết nối (F2.3a), đối soát tồn (F4.1e), fencing token, hàng đợi ưu tiên và fairness, đơn mở cũ hơn 30 ngày, chaos N4, rate limit gateway, Redis: G3.
- Trừ tồn thật (F4.2c), Package, chuẩn bị hàng, hủy đơn, giao hàng (F5.3a, F5.4a–b, F6): G4. Xóa Workspace và Account (F1.1e): G4.
- SIM-09..23, ứng dụng Platform Admin (PA-1..4), công cụ xem và replay DLT ngoài CLI.
- e2e tự động trên lab, k6, Toxiproxy, Chaos Mesh; NetworkPolicy, PDB, JSON schema của chart; backup `pg-main`; 2 replica; SSO Grafana và Argo CD: G7.
- Thư viện dùng chung, ArchUnit, OpenAPI, Schema Registry, Pact (trừ khi ADR mới xét lại ADR-0018).
- Rà phạm vi 2026-11-29: mTLS, ACL, Drain Cleaner của Kafka; image Keycloak riêng, theme, `passwordBlacklist`; xoay khóa Tink; đo khóa migration và rebalance (G7). Đồng ý chính sách (bỏ). Hạn mức Shop, Member, Master SKU (G3). Gỡ Member và luật Quản lý (G2). Quét Listing tăng dần.
- Đo tìm kiếm trên 100.000 SKU và index UUIDv5 ở 1 triệu đơn: G5.

## Further Notes

- **Thứ tự gợi ý cho `/to-tickets`**, theo phụ thuộc, mỗi bước đưa lát cắt dọc lên lab sớm:
  1. **[Claude]** Kafka trên lab (G0-15), `KafkaTopic`, kiểm toán RAM.
  2. **[chủ repo]** `workspace`: khung, `account`, hook RLS và test catalog (G0-25), Workspace và Member, `MemberChanged`. Gỡ `hello` khỏi lab khi `workspace` lên.
  3. **[Claude]** realm G1 trên Keycloak image chính thức và `seller-web` đăng nhập, tạo, chọn Workspace; **[chủ repo]** `gateway`. Đây là lát cắt dọc đầu tiên đi qua `edge`.
  4. **[Claude]** `marketplace-sim`: ủy quyền, token, ký, đơn, Listing, admin API.
  5. **[chủ repo]** `channel-connector`: kết nối Shop, token mã hóa, hàng đợi có lease, kéo Order và Listing. Trước ticket này, quyết định chép hay tách thư viện cho kiểm Member (ADR-0018), vì connector là service thứ hai cần nó.
  6. **[chủ repo]** `order`: nhập đơn, danh sách và chi tiết.
  7. **[chủ repo]** `catalog`: Listing, Master SKU, ghép, bản sao Mapping ở `order`.
  8. **[chủ repo]** `inventory`: khai báo tồn, giữ và nhả, sổ cái, Short order, BR-29.
  9. **[chủ repo]** F3.3c (catalog gọi inventory).
  10. **[Claude]** Smoke trên lab, kiểm toán RAM, tài liệu, đóng G1.

  Theo [issue-tracker.md](../../agents/issue-tracker.md), ticket của chủ repo chỉ đưa vào một khái niệm mới và là `ready-for-human` có mục "Mục tiêu học"; ticket của Claude là `ready-for-agent`, không cần mục đó. Phần `gitops` của mỗi service là một ticket Claude riêng, đứng ngay trước bước deploy service đó lên lab. Vì vậy vài bước trên tách thành nhiều ticket (ví dụ hook RLS tách khỏi API Workspace, bản sao Member tách khỏi phát `MemberChanged`, hàng đợi có lease tách khỏi adapter Shopee).
- **Điểm chưa xác minh phải đóng trong G1**, mỗi điểm thuộc ticket tương ứng:
  - ~~train Spring Cloud tương thích Spring Boot 4.2.0~~ **Đóng 2026-12-06 ([ticket 09](issues/09-gateway.md#kết-quả)):** 2026.0.0. ~~Mã trả khi gateway quá timeout~~ **Đóng 2026-12-07 (ticket 09):** mặc định 500, nay 504 (502 khi không kết nối được);
  - Shopee `get_order_list` và `get_item_list` (`get_item_list` chỉ cần phân trang `offset`, không cần lọc theo `update_time`), đọc bằng trình duyệt tích hợp;
  - ~~`nullif` với `''` trên connection PgBouncer đã từng đặt tham số~~ **Đóng 2026-11-30 ([ticket 03](issues/03-workspace-rls.md#kết-quả)):** tham số thành `''`, nên policy cần `nullif`;
  - ~~Hibernate 7 đã gắn connection lúc `afterBegin` hay chưa~~ **Đóng 2026-12-01 ([ticket 03](issues/03-workspace-rls.md#kết-quả)):** đã gắn. `DataSourceTransactionManager` kiểm ở service `JdbcClient` đầu tiên;
  - `TinkJsonProtoKeysetFormat.parseKeyset` với keyset cleartext;
  - ô `logout-sessions` với `kc_action=UPDATE_PASSWORD`;
  - ~~`redirect_uri` của Shopee có cho đường dẫn chứa `workspaceId` dưới domain đã đăng ký hay không~~ **Đóng 2026-11-29 (ticket 13):** có, Shopee chỉ kiểm domain ([tra cứu](../../research/2026-11-shopee-auth.md#đóng-điểm-chưa-xác-minh-của-spec-g1));
  - `/.well-known/oauth-protected-resource` (từ G0-29) và `service.namespace` của Collector khi có nhiều service (từ G0-30).
- **Rủi ro ngân sách**: bảng G1 chỉ dư khoảng 330 MiB, và âm khoảng 130 MiB nếu apiserver chạm đỉnh. Thí nghiệm cần thêm RAM thì tạm scale các service không liên quan về 0 qua Git.
- **Đã chủ repo chốt 2026-11-29** (rà spec phát hiện, chủ repo nhận cả ba đề xuất):
  1. Archive Master SKU chỉ cần hết Mapping: SRS 1.6 F3.1a.
  2. Số đếm theo trạng thái làm mới định kỳ ở G1, thời gian thực từ G2: SRS 1.6 F5.1a.
  3. ~~Thời điểm đồng ý chính sách đi bằng claim `terms_accepted_at`~~ Bỏ cùng ngày khi rà phạm vi: SRS 1.7 bỏ lưu đồng ý chính sách; ADR-0008 ghi chú lại.
