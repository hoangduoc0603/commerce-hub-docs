# 16: `channel-connector`: khung và bản sao Member

Status: ready-for-human
Gộp vào: case 1 ([learning-plan](../../../learning-plan.md), 2026-12-09). Chủ repo viết phần lõi; khung do Claude làm. Ticket này chỉ còn là tài liệu tham khảo.
Blocked by: 07
Repos: services/channel-connector, docs
Spec: [G1](../spec.md), mục "Kiểm Member", "Code chung giữa các service", story 21, 23–27
Yêu cầu: F1.2a, F1.2b, BR-04

## Mô tả

Trước khi code: connector là service thứ hai cần hook RLS, nên quyết định chép hay tách thư viện (ADR-0018 "Xét lại khi"). Chủ repo chốt, Claude viết ADR. Kết quả áp cho mọi service sau.

Tạo service `channel-connector` (JdbcClient, ADR-0012), mang hook RLS theo ADR vừa viết. Bản sao topic `workspace.members` trong bộ nhớ mỗi pod: tự gán mọi partition, không consumer group, đọc từ đầu khi khởi động; tombstone xóa Member. Readiness chỉ `UP` khi đã đọc tới end offset, và không `UP` khi Kafka không tới được. Filter dựng `MemberContext` từ `sub` và `X-Workspace-Id`: không phải Member, header thiếu, sai định dạng hoặc lặp thì 404. Connector tự giữ phần bảng quyền F1.2a cho tài nguyên Shop; Scope lọc theo `shop_id ∈ Scope`.

Bảng `shop` (chưa có OAuth) và `GET /v1/shops` trả danh sách theo Scope.

## Mục tiêu học

- Bản sao dữ liệu trong bộ nhớ đọc từ topic compacted: tự gán partition, đọc tới end offset trước khi ready, vì sao fail-closed thay vì gọi đồng bộ sang `workspace`.

## Tiêu chí nghiệm thu

- [ ] ADR về code chung (chép hay tách) đã viết và chủ repo duyệt.
- [ ] Gửi `MemberChanged` mẫu (JSON như producer, có bản thêm trường lạ) lên Kafka Testcontainers: Member đó gọi `GET /v1/shops` được 200; tombstone thì 404.
- [ ] Version guard: `memberVersion` cũ hơn bị bỏ.
- [ ] Không phải Member, ngoài Scope, header thiếu, sai định dạng hoặc lặp đều 404.
- [ ] Readiness chưa `UP` khi chưa tới end offset hoặc Kafka không tới được.
- [ ] Test RLS ba tầng như `workspace` (catalog, PgBouncer, 404 với ID của Workspace khác).
