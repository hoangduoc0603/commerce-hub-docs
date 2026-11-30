# 07: Phát `MemberChanged` và lệnh phát lại

Status: ready-for-human
Blocked by: 05, 06
Repos: services/workspace, docs
Spec: [G1](../spec.md), mục "Event JSON", "Danh mục event G1", "Phát event", story 22, 28, 112
Yêu cầu: F1.2a, N12 (chuẩn bị)

## Mô tả

Mỗi khi Member được tạo hoặc đổi Role, Scope, `workspace` phát `MemberChanged` lên `workspace.members`: key `workspaceId:accountId`, version `memberVersion`; trường `accountId` (ID của Account), `subject` (`sub` của JWT, để service khác so với token; [quyết định ticket 02](02-workspace-account.md)), `roles[]`, `shopScope`, `warehouseScope`, kèm envelope phẳng `eventId` (UUIDv7), `occurredAt`, `workspaceId`. Không mang email hay tên.

Domain gọi port `publish(event)` trong `@Transactional`; bản G1 gửi ở `AFTER_COMMIT` (cố ý dual-write, ADR-0005; outbox ở G2). Producer `acks=all`, `enable.idempotence=true` tường minh; serializer JSON Jackson tắt type header; bật observation của Spring Kafka để `traceparent` đi trong header.

Lệnh phát lại trạng thái Member của một Workspace (Owner hoặc Platform Admin) để vá event bị mất do dual-write.

Ghi định dạng event JSON vào [kafka.md](../../../standards/kafka.md), thay mục Avro.

## Mục tiêu học

- Phát event từ service: dual-write sau commit và cái giá của nó (event mất khi crash giữa commit và gửi), vì sao event mang trạng thái đầy đủ kèm version, cách vá bằng phát lại.

## Tiêu chí nghiệm thu

- [ ] Tạo Workspace và đổi Role đều phát đúng một `MemberChanged` (Kafka Testcontainers), JSON đúng tên trường, có header `traceparent`, không có type header.
- [ ] Transaction rollback thì không phát event.
- [ ] Lệnh phát lại phát lại mọi Member của Workspace với version hiện tại.
- [ ] Trên lab (sau khi push image): event hiện trên topic `workspace.members`.
- [ ] `kafka.md` có mục định dạng event JSON; tick các mục producer đã đạt.
