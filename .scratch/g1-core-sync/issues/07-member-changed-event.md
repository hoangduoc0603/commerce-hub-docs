# 07: Phát `MemberChanged` và lệnh phát lại

Status: resolved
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

- [x] Tạo Workspace và đổi Role đều phát đúng một `MemberChanged` (Kafka Testcontainers), JSON đúng tên trường, có header `traceparent`, không có type header. (`MemberChangedEventTests`: `F1_2a_createWorkspacePublishesOwnerState`, `F1_2a_changePublishesOnlyWhenSomethingChanged`, `F1_2a_addedMemberIsPublished`, `N12_eventCarriesTraceOfRequestAndNoTypeHeader`; CI run 48104147249 xanh ở `0a60664`.)
- [x] Transaction rollback thì không phát event. (`ADR0005_failedCommitPublishesNothing`, `ADR0005_publishOutsideTransactionFails`.)
- [x] Lệnh phát lại phát lại mọi Member của Workspace với version hiện tại. (`F1_2a_ownerReplaysEveryMemberAtCurrentVersion`, `F1_2a_replayByNonOwnerIsNotFoundAndPublishesNothing`.)
- [x] Trên lab (sau khi push image): event hiện trên topic `workspace.members`. (Smoke 2026-12-09, mục "Kết quả".)
- [x] `kafka.md` có mục định dạng event JSON; tick các mục producer đã đạt. (Commit `docs` `f986398`.)

## Lộ trình

Duyệt 2026-12-08. Lệnh phát lại chỉ cho Owner (phương án B).

- [x] 1. Spring Kafka và cấu hình producer: `acks=all`, `enable.idempotence=true` tường minh, serializer JSON tắt type header, `admin.auto-create=false`, bootstrap qua env. Kiểm: test cấu hình xanh, `MigrateProfileTests` vẫn xanh.
- [x] 2. (Claude làm hộ, 2026-12-08) Record `MemberChanged`, port `MemberEventPublisher`, adapter `KafkaTemplate`, bật observation của template; `WorkspaceService.create` phát cho Owner. Kiểm: Kafka Testcontainers thấy đúng một event, đúng tên trường, có `traceparent`, không type header.
- [x] 3. (Claude làm hộ, 2026-12-08) Hoãn gửi tới sau commit (`@TransactionalEventListener(AFTER_COMMIT)`); gọi `publish` ngoài transaction thì ném lỗi. Kiểm: commit lỗi sau khi đã gọi `publish` (INSERT member trùng khóa) không phát event.
- [x] 4. (Claude làm hộ, 2026-12-08) Phát ở `MemberService.change` và `add`; version không đổi thì không phát. Kiểm: PUT đổi Role ra đúng một event với version mới.
- [x] 5. (Claude làm hộ, 2026-12-08) `POST /v1/workspaces/{id}/members/replay` (chỉ Owner, 202 kèm `{"replayed": n}`) phát lại mọi Member với version hiện tại. Kiểm: test phát lại; không phải Owner nhận 404 và không phát gì.
- [x] 6. (Claude, 2026-12-08) `kafka.md`: mục định dạng event JSON thay mục Avro, tick mục producer đã đạt.
- [x] 7. Push image (chủ repo); smoke trên lab (Claude, sau ticket 06): event hiện trên `workspace.members` kèm header. (Smoke 2026-12-09.)
  - Image đã push 2026-12-08: `commerce-hub-workspace` `0a60664` (CI run 48104147249 xanh, `containerimage.digest` sha256:9424fae4c7b28ee4716ab1367d7254610227a88e9ceaf9bbbd405c4615c582d7). Lần push đầu `ed2bf50` bị Trivy chặn: `kafka-clients` 4.4.0 kéo `lz4-java` 1.11.2 và `snappy-java` 1.1.10.7 có CVE HIGH; `0a60664` ghim 1.11.4 và 1.1.10.12 bằng constraint của Gradle. Còn chờ ticket 06 để smoke.

## Kết quả (smoke trên lab, 2026-12-09)

Image `0a60664` (digest `sha256:9424fae4…c582d7`) đang chạy trên lab. Token người dùng thật lấy qua client `seller-web` (realm G1, [ticket 08](08-realm-g1.md)). `POST /v1/workspaces` qua `port-forward` Service `workspace`, kèm `Idempotency-Key` và một `traceparent` tự đặt, trace ID `34294cb954a7ce073f5a7a5dcf93deee`. Kết quả 201, `roles: ["OWNER"]`.

Đọc topic từ đầu bằng `kafka-console-consumer.sh`, in key và header: cả topic có đúng **một** record (partition 1, offset 0):

```text
traceparent:00-34294cb954a7ce073f5a7a5dcf93deee-cdeb32d7c87abcac-01 | 01a258b6-5abb-77f2-9b70-205c1633cc27:01a258b6-58e9-714e-a86e-e32cf07718af |
{"eventId":"01a258b6-5aeb-700f-9d98-8d6d9b93f938","occurredAt":"2026-12-09T02:51:15.563067053Z","workspaceId":"01a258b6-5abb-77f2-9b70-205c1633cc27","accountId":"01a258b6-58e9-714e-a86e-e32cf07718af","subject":"6a49f0f0-778d-4318-b121-98811b76171d","roles":["OWNER"],"shopScope":{"all":true,"ids":[]},"warehouseScope":{"all":true,"ids":[]},"memberVersion":0}
```

- **Key** là `workspaceId:accountId`.
- **Header** chỉ có `traceparent`, không có `__TypeId__`.
- **Trace ID** trùng với trace ID của request HTTP. Span ID khác: đó là span producer con, nên trace nối được từ HTTP sang Kafka.
- **JSON** đúng tên trường như mẫu trong `kafka.md`; `subject` bằng `sub` của token; `memberVersion` là 0.
- **Thời điểm**: `occurredAt` sớm hơn `CreateTime` của record 0,56 s.
- **Dữ liệu thử**: Workspace "Smoke G1-07" và Account `realm-test-smoke07-a4a6591c@shop.test` còn trong DB `workspace` của lab; user Keycloak tương ứng đã xóa.

