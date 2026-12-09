# 37: F3.3c: lấy tồn từ sàn làm tồn ban đầu (BR-21)

Status: ready-for-human
Hoãn tới: sau case 9 (saga), theo [learning-plan](../../../learning-plan.md) 2026-12-09.
Blocked by: 08, 31, 36
Repos: services/catalog, services/inventory, docs
Spec: [G1](../spec.md), mục "F3.3c", story 68, 110

## Mô tả

Tùy chọn "lấy tồn hiện tại trên sàn làm tồn ban đầu" khi tạo job. Cần thêm quyền khai báo tồn (Owner, Quản lý, Kho); `catalog` kiểm bằng `MemberContext` của người tạo job trước khi gọi, vì `inventory` không kiểm Member với service account. Thứ tự mỗi Master SKU: tạo → gọi "Đặt số tồn" của `inventory` (token client credentials của service account `catalog`, `X-Workspace-Id`, `expectedOnHand = 0`, lý do "Lấy từ sàn", `Idempotency-Key = f33c:<jobId>:<masterSkuId>`, số nhỏ nhất của `channelStock` các Listing trong nhóm, kèm `onBehalfOf`) → ghép và phát event.

`inventory` nhận service account trong danh sách cho phép mà không kiểm Member; chỉ service account dùng được lý do "Lấy từ sàn".

## Mục tiêu học

- Gọi service-to-service có xác thực: client credentials, danh sách service account cho phép, ai chịu trách nhiệm kiểm quyền của người dùng gốc.

## Tiêu chí nghiệm thu

- [ ] `BR21_takesMinimumChannelStock`: tồn 12 và 9 → On hand 9, bút toán lý do "Lấy từ sàn", `onBehalfOf` là người tạo job.
- [ ] Vận hành chọn tùy chọn này bị từ chối trước khi gọi `inventory`.
- [ ] Chạy lại job không tạo bút toán thứ hai (cùng `Idempotency-Key`).
- [ ] Member thường gửi lý do "Lấy từ sàn" bị từ chối.
- [ ] Gọi `inventory` bằng token không thuộc danh sách cho phép mà không phải Member → 404.
- [ ] Không có Short order giả: ghép xảy ra sau khai báo tồn.
