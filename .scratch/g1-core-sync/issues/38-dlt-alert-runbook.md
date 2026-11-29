# 38: Alert DLT, runbook phát lại, panel consumer lag

Status: ready-for-agent
Blocked by: 25
Repos: gitops, docs
Spec: [G1](../spec.md), story 113, 115

## Mô tả

Alert khi DLT có message mới và khi consumer lag vượt ngưỡng; alert cho `channel_status_unmapped_total` (BR-33) và độ trễ checkpoint lớn nhất. Panel consumer lag và DLT trên dashboard. Runbook phát lại DLT bằng CLI (`kafka-console-consumer`/producer hoặc script), gồm cách kiểm idempotent trước khi phát lại.

## Tiêu chí nghiệm thu

- [ ] Gửi một JSON hỏng lên `channel.orders` trên lab: message vào DLT, alert bắn.
- [ ] Làm theo runbook phát lại một message đã sửa, Order có mặt.
- [ ] Runbook nằm trong `docs/`, link từ alert.
