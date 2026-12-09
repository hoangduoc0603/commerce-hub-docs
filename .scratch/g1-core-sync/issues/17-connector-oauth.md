# 17: Kết nối Shop qua OAuth (F2.1a, BR-08, BR-09)

Status: ready-for-human
Gộp vào: case 4 ([learning-plan](../../../learning-plan.md), 2026-12-09). Chủ repo viết phần lõi; khung do Claude làm. Ticket này chỉ còn là tài liệu tham khảo.
Blocked by: 16
Repos: services/channel-connector, docs
Spec: [G1](../spec.md), mục "`channel-connector`" (Shop, OAuth), story 37–41

## Mô tả

`POST /v1/shops/connections` (Owner, Quản lý) tạo `state` ngẫu nhiên, lưu hash cùng `workspace_id`, `account_id`, hạn 10 phút, trả URL ủy quyền của sàn với `redirect_uri` là trang `/w/{workspaceId}/shops/callback` của `seller-web`. `POST /v1/shops/connections/callback` nhận `code`, `state`, `shop_id`: kiểm `state` đúng Workspace và Account, chưa hết hạn; đổi `code` lấy token qua adapter Shopee; tạo hoặc kích hoạt lại `shop`; tạo ba dòng `sync_cursor` (`ORDER`, `LISTING`, `TOKEN`). `state` đã dùng thì trả lại kết quả lần đầu, không tạo kết nối thứ hai.

BR-08: unique `(marketplace, channel_shop_id) WHERE status = 'Active'` trên toàn bảng; vi phạm trả Problem Details chung không nêu Workspace cũ. BR-09: kết nối lại trong cùng Workspace dùng lại dòng `shop` và checkpoint cũ.

Token lưu tạm trên dòng `shop_authorization`; ticket 18 mã hóa trước khi connector lên lab. Sàn giả bằng WireMock dựng từ bản chép tài liệu Shopee riêng của connector.

## Mục tiêu học

- OAuth authorization code phía server: `state` chống CSRF và gắn sai Workspace, callback idempotent khi trình duyệt gửi lại.

## Tiêu chí nghiệm thu

- [ ] `F2_1a_connectShopActivatesShop`: tạo connection, callback đúng thì Shop `Active`, có ba dòng `sync_cursor`.
- [ ] `state` sai, hết hạn, hoặc của Workspace khác bị từ chối.
- [ ] Callback gửi lại trả cùng kết quả, không tạo dòng mới, không lỗi.
- [ ] `BR08_…`: Shop đang `Active` ở Workspace khác bị từ chối, response không chứa ID hay tên Workspace kia.
- [ ] `BR09_…`: kết nối lại dùng lại `shop` và checkpoint cũ.
- [ ] Vận hành, Kho, Kế toán gọi tạo connection trả 404.
