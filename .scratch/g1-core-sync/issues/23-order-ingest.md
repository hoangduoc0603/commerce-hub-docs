# 23: `order`: nhập `ChannelOrderSynced` và chi tiết đơn (F5.2c, BR-32, BR-33, N11)

Status: ready-for-agent
Đổi 2026-12-09: phần nhập `ChannelOrderSynced` (version guard, retry hay DLT) là [case 1](../../../cases/01-consumer-idempotent.md), chủ repo viết phần lõi; phần còn lại (Mapping, REST, N11) Claude làm khi case cần. Ticket này chỉ còn là tài liệu tham khảo.
Blocked by: 16, 20
Repos: services/order, docs
Spec: [G1](../spec.md), mục "Nhận event", "`order`", story 52–53, 91–92, 114–115

## Mô tả

Service `order` (JdbcClient), mang hook RLS và bản sao Member theo ADR của ticket 16. Consumer `channel.orders` deserialize sang record của chính `order` (chép từ connector, chỉ giữ trường cần, bỏ qua trường lạ). Interceptor lấy Workspace từ `workspaceId` của event. Version guard `channelUpdateTime` (≥); mọi thay đổi của một event trong một transaction, offset commit sau commit DB. `status` null thì giữ trạng thái chuẩn hóa cũ và lưu trạng thái gốc. Bảng `order`, `order_line`, `order_status_history`.

Lỗi: `DefaultErrorHandler` backoff mũ 1 s → 60 s rồi `DeadLetterPublishingRecoverer` vào `channel.orders.order-dlt`; deserialize lỗi, thiếu `workspaceId`, validate lỗi vào DLT ngay. Metric số message vào DLT.

`GET /v1/orders/{id}`: dòng đơn, lịch sử trạng thái (gốc và chuẩn hóa). `recipient` bị che với Member không có Role Owner, Quản lý hoặc Vận hành.

## Mục tiêu học

- Consumer idempotent không cần inbox: version guard, transaction một event, retry có backoff rồi DLT, phân loại lỗi không đáng retry.

## Tiêu chí nghiệm thu

- [ ] Gửi JSON mẫu (có bản thêm trường lạ): Order có mặt qua `GET /v1/orders/{id}`.
- [ ] Event cùng hoặc cũ hơn `channelUpdateTime` không đổi dữ liệu (≥ áp, < bỏ).
- [ ] `BR32_…` đi lùi; `BR33_…` `status` null giữ trạng thái cũ, lưu trạng thái gốc.
- [ ] JSON hỏng hoặc thiếu `workspaceId` vào DLT ngay; lỗi DB tạm thời retry rồi thành công.
- [ ] Event mang Workspace B không đổi dữ liệu của A; ID của Workspace khác trả 404.
- [ ] `N11_recipientMaskedForWarehouseKeeper`; tên, điện thoại, địa chỉ không ra log hay span.
