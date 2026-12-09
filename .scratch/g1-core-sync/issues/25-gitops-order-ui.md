# 25: `gitops` của `order` và màn đơn

Status: ready-for-agent
Đổi 2026-12-09: phần UI tạm dừng; phần gitops Claude làm khi case cần ([ADR-0021](../../../adr/0021-learn-by-technical-case-not-by-ticket.md)).
Blocked by: 22, 24
Repos: gitops, frontend/seller-web, docs
Spec: [G1](../spec.md), story 87–91

## Mô tả

`gitops`: DB `order`, role, `KafkaTopic` DLT `channel.orders.order-dlt` (14 ngày), values. `seller-web`: danh sách đơn (bộ lọc, cursor, số đếm làm mới mỗi 30 giây bằng TanStack Query), chi tiết đơn; nhãn Shop lấy theo lô `GET /v1/shops?ids=`.

## Tiêu chí nghiệm thu

- [ ] Trên lab: tạo đơn trên sim, đơn hiện ở `seller-web` trong ≤ 5 phút.
- [ ] Đổi trạng thái đơn trên sim, trạng thái chuẩn hóa đổi sau một chu kỳ (F5.2b bản G1).
- [ ] Trace từ connector và order có trên Tempo.
