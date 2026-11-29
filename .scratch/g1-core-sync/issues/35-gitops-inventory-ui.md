# 35: `gitops` của `inventory`, màn tồn

Status: ready-for-agent
Blocked by: 30, 33
Repos: gitops, frontend/seller-web, docs
Spec: [G1](../spec.md), story 71–83

## Mô tả

`gitops`: DB `inventory`, role, `KafkaTopic` `order.stock-demands`, `inventory.short-orders` và DLT của các consumer, values, alert khi `inventory_invariant_violations` > 0. `seller-web`: danh sách tồn (lọc âm), "Đặt số tồn" (gửi `expectedOnHand`, `Idempotency-Key` sinh mỗi lần mở form), "Điều chỉnh", lịch sử bút toán; cờ Short order trên màn đơn.

## Tiêu chí nghiệm thu

- [ ] Trên lab: khai báo tồn 1, tạo hai đơn trên hai Shop của sim → Available −1, một đơn có cờ Short order, metric Oversell 1.
- [ ] Mở form, Member khác điều chỉnh, lưu → giao diện báo số đã đổi.
