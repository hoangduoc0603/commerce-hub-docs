---
status: accepted
date: 2026-12-15
---

# ADR-0023: Nhận webhook trong `channel-connector`, ghi bền vào bảng inbox PostgreSQL

Phần B của [requirements-and-techniques](../requirements-and-techniques.md) vẽ một service `webhook-ingress` riêng: kiểm HMAC, chống trùng ngắn hạn bằng Redis, ghi Kafka `ChannelNotificationReceived`, rồi `channel-connector` đọc topic đó. Từ case 6, endpoint nhận webhook nằm **trong `channel-connector`** (`POST /webhooks/shopee`), và "ghi bền" nghĩa là **INSERT một dòng vào bảng `webhook_inbox`** của chính connector. `WebhookWorker` nhận dòng từ bảng đó theo mẫu hàng đợi có lease của ADR-0015, lấy chi tiết đơn từ API (BR-31), rồi gửi `ChannelOrderSynced`.

Lý do:

- Bảng inbox gom bốn việc vào một chỗ, bằng thứ đã có sẵn:
  - chống trùng: một ràng buộc `UNIQUE` theo nội dung thay đổi;
  - hàng đợi có lease và backoff: chép mẫu `claim_due_syncs`;
  - lưu lại để điều tra;
  - nguồn cho đối soát đếm webhook mất (F5.2b).
- Với Kafka làm chỗ ghi bền, chống trùng vẫn cần một kho trạng thái (Redis hoặc bảng), và connector vẫn phải tự lo retry và backoff phía consumer.
- Không thêm service, image, chart, Redis hay topic mới. Lab hiện chỉ cần một replica connector.

## Phương án đã cân nhắc

- **Service `webhook-ingress` riêng + Kafka (Phần B).** Đúng về vận hành: ingress nhỏ, ít phụ thuộc, deploy riêng, và connector sập thì ingress vẫn nhận. Hoãn lại vì thêm một service, một topic và một kho chống trùng. Bài học của case 6 (HMAC, ghi bền trước khi trả 2xx, chống trùng, sai thứ tự, đối soát) không cần nó.
- **Endpoint trong connector, ghi thẳng Kafka (acks=all) rồi trả 200.** Ghi bền đủ tốt, nhưng chống trùng và retry phải làm thêm ở consumer, và đối soát không có chỗ tra "đơn này đã có push chưa".
- **Xử lý ngay trong request (gọi `get_order_detail` rồi mới trả 200).** Bị loại vì vi phạm BR-30. Sàn chậm thì quá 3 s, Shopee tính là thất bại, và tỷ lệ thành công thấp thì Shopee tắt subscription.

## Hệ quả

- Ingress chung tiến trình và chung DB với phần gọi sàn. Connector deploy hỏng hoặc PostgreSQL sập thì endpoint trả lỗi, và Shopee gửi lại sau 300 s, 1800 s, 10800 s. Nếu tỷ lệ thành công dưới 30% trên hơn 600 push trong 6 giờ, Shopee tắt subscription, và push bị lỡ không gửi lại. Lúc đó đối soát (poll 5 phút) là đường duy nhất.
- Lên lab cần: ít nhất 2 replica, PodDisruptionBudget, readiness đúng, và route công khai qua Gateway cho đúng một path `/webhooks/shopee`.
- Bảng inbox lớn dần. Dòng đã xong bị xóa sau 7 ngày (`purge_webhook_inbox`).
- Xét lại khi:
  - thêm TikTok hoặc lưu lượng push đủ lớn để ingress cần scale riêng;
  - deploy connector làm rớt push;
  - cần nhận push khi connector đang sập.

  Khi đó tách `webhook-ingress` như Phần B. Bảng inbox có thể giữ nguyên làm phía consumer.
