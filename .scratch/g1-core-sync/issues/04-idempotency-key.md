# 04: `Idempotency-Key` cho `POST /v1/workspaces`

Status: ready-for-human
Blocked by: 03
Repos: services/workspace, docs
Spec: [G1](../spec.md), mục "REST" (dòng `Idempotency-Key`)
Yêu cầu: F1.1c

## Mô tả

`POST` tạo mới nhận header `Idempotency-Key`. Bảng `idempotency_key` (`workspace_id`, `key`, `request_hash`, `status`, `response`, `created_at`) giữ 24 giờ. Cùng key, cùng body thì trả lại response lần đầu, không tạo thêm. Cùng key khác body trả 422. Request đầu đang xử lý thì request trùng trả 409. Bảng này là mẫu cho mọi `POST` tạo mới của G1 (trừ "Đặt số tồn" và "Điều chỉnh" của `inventory`, lưu key trong `ledger_entry`).

`POST /v1/workspaces` chưa có Workspace trong context, nên `workspace_id` của dòng key xác định theo cách chốt khi làm (ví dụ theo Account), ghi lý do tại chỗ. Có job dọn key quá 24 giờ.

## Mục tiêu học

- Idempotency của request HTTP: vì sao client mạng chập chờn gửi lại, lưu key và hash body cùng transaction với tài nguyên, phân biệt 409 và 422.

## Tiêu chí nghiệm thu

- [ ] Gửi hai lần cùng key, cùng body: một Workspace, hai response giống nhau.
- [ ] Cùng key khác body: 422 Problem Details.
- [ ] Hai request song song cùng key: một 201, một 409 hoặc response lần đầu; không bao giờ hai Workspace.
- [ ] Key quá 24 giờ bị dọn.
- [ ] `rest-api.md` có mục `Idempotency-Key` (cách lưu, mã trả, thời gian giữ, ngoại lệ của `inventory`).
