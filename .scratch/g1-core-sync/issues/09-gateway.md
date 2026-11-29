# 09: `gateway`: định tuyến theo tiền tố và timeout

Status: ready-for-human
Blocked by: — (có thể bắt đầu ngay)
Repos: services/gateway, docs
Spec: [G1](../spec.md), mục "`gateway`", story 106–107

## Mô tả

Service `gateway` bằng Spring Cloud Gateway Server MVC, train mới nhất tương thích bản Spring Boot đang dùng, virtual thread. Sinh từ `hello`, bỏ persistence, Kafka, RLS.

Mọi route bắt buộc JWT, chuyển nguyên `Authorization` và `X-Workspace-Id`. Không kiểm Member, không rate limit (G3). Bảng route theo tiền tố đọc từ cấu hình (values trong `gitops`): `/v1/me/**`, `/v1/workspaces/**` → workspace; `/v1/shops/**` → channel-connector; `/v1/master-skus/**`, `/v1/listings/**` → catalog; `/v1/stock-items/**` → inventory; `/v1/orders/**` → order. Path không khớp trả 404. Timeout connect 2 s, read 10 s; quá thì 504 Problem Details. Không retry, không circuit breaker. Actuator trên management port, không định tuyến.

## Mục tiêu học

- API gateway trong microservice: chỉ làm việc chung (xác thực, định tuyến, timeout), vì sao không retry và không kiểm quyền ở gateway.

## Tiêu chí nghiệm thu

- [ ] Đóng điểm chưa xác minh: train Spring Cloud tương thích Spring Boot 4.2.0 (nguồn, ngày tra).
- [ ] Route theo tiền tố tới đúng backend (WireMock), giữ nguyên `Authorization`, `X-Workspace-Id`, path và query.
- [ ] Thiếu hoặc sai JWT trả 401; path không khớp trả 404.
- [ ] Backend chậm quá read timeout trả 504 Problem Details có `traceId` (đóng điểm chưa xác minh về mã trả); backend chỉ nhận một request.
- [ ] Actuator không truy cập được qua cổng định tuyến.
- [ ] CI xanh, image lên GHCR.
