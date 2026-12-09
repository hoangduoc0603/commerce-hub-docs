# 07: Phát `MemberChanged` và lệnh phát lại

Status: ready-for-human
Blocked by: 05, 06
Repos: services/workspace, docs
Spec: [G1](../spec.md), mục "Event JSON", "Danh mục event G1", "Phát event", story 22, 28, 112
Yêu cầu: F1.2a, N12 (chuẩn bị)

## Mô tả

Mỗi khi Member được tạo hoặc đổi Role, Scope, `workspace` phát `MemberChanged` lên `workspace.members`: key `workspaceId:accountId`, version `memberVersion`; trường `accountId` (ID của Account), `subject` (`sub` của JWT, để service khác so với token; [quyết định ticket 02](02-workspace-account.md)), `roles[]`, `shopScope`, `warehouseScope`, kèm envelope phẳng `eventId` (UUIDv7), `occurredAt`, `workspaceId`. Không mang email hay tên.

Domain gọi port `publish(event)` trong `@Transactional`; bản G1 gửi ở `AFTER_COMMIT` (cố ý dual-write, ADR-0005; outbox ở G2). Producer `acks=all`, `enable.idempotence=true` tường minh; serializer JSON Jackson tắt type header; bật observation của Spring Kafka để `traceparent` đi trong header.

Lệnh phát lại trạng thái Member của một Workspace (chỉ Owner) để vá event bị mất do dual-write. Đường cho Platform Admin hoãn tới khi có ứng dụng admin (chốt 2026-12-08): Platform Admin không là Member nên filter `X-Workspace-Id` trả 404, và realm role `platform-admin` chưa có (ticket 08); Owner tự vá được vì `workspace` có DB riêng, nên case kỹ thuật vẫn giữ.

Ghi định dạng event JSON vào [kafka.md](../../../standards/kafka.md), thay mục Avro.

## Mục tiêu học

- Phát event từ service: dual-write sau commit và cái giá của nó (event mất khi crash giữa commit và gửi), vì sao event mang trạng thái đầy đủ kèm version, cách vá bằng phát lại.

## Tiêu chí nghiệm thu

- [ ] Tạo Workspace và đổi Role đều phát đúng một `MemberChanged` (Kafka Testcontainers), JSON đúng tên trường, có header `traceparent`, không có type header.
- [ ] Transaction rollback thì không phát event.
- [ ] Lệnh phát lại phát lại mọi Member của Workspace với version hiện tại.
- [ ] Trên lab (sau khi push image): event hiện trên topic `workspace.members`.
- [ ] `kafka.md` có mục định dạng event JSON; tick các mục producer đã đạt.

## Lộ trình

Duyệt 2026-12-08. Lệnh phát lại chỉ cho Owner (phương án B).

- [x] 1. Spring Kafka và cấu hình producer: `acks=all`, `enable.idempotence=true` tường minh, serializer JSON tắt type header, `admin.auto-create=false`, bootstrap qua env. Kiểm: test cấu hình xanh, `MigrateProfileTests` vẫn xanh.
- [x] 2. (Claude làm hộ, 2026-12-08) Record `MemberChanged`, port `MemberEventPublisher`, adapter `KafkaTemplate`, bật observation của template; `WorkspaceService.create` phát cho Owner. Kiểm: Kafka Testcontainers thấy đúng một event, đúng tên trường, có `traceparent`, không type header.
- [x] 3. (Claude làm hộ, 2026-12-08) Hoãn gửi tới sau commit (`@TransactionalEventListener(AFTER_COMMIT)`); gọi `publish` ngoài transaction thì ném lỗi. Kiểm: commit lỗi sau khi đã gọi `publish` (INSERT member trùng khóa) không phát event.
- [x] 4. (Claude làm hộ, 2026-12-08) Phát ở `MemberService.change` và `add`; version không đổi thì không phát. Kiểm: PUT đổi Role ra đúng một event với version mới.
- [x] 5. (Claude làm hộ, 2026-12-08) `POST /v1/workspaces/{id}/members/replay` (chỉ Owner, 202 kèm `{"replayed": n}`) phát lại mọi Member với version hiện tại. Kiểm: test phát lại; không phải Owner nhận 404 và không phát gì.
- [x] 6. (Claude, 2026-12-08) `kafka.md`: mục định dạng event JSON thay mục Avro, tick mục producer đã đạt.
- [ ] 7. Push image (chủ repo); smoke trên lab (Claude, sau ticket 06): event hiện trên `workspace.members` kèm header.
  - Image đã push 2026-12-08: `commerce-hub-workspace` `0a60664` (CI run 48104147249 xanh, `containerimage.digest` sha256:9424fae4c7b28ee4716ab1367d7254610227a88e9ceaf9bbbd405c4615c582d7). Lần push đầu `ed2bf50` bị Trivy chặn: `kafka-clients` 4.4.0 kéo `lz4-java` 1.11.2 và `snappy-java` 1.1.10.7 có CVE HIGH; `0a60664` ghim 1.11.4 và 1.1.10.12 bằng constraint của Gradle. Còn chờ ticket 06 để smoke.
