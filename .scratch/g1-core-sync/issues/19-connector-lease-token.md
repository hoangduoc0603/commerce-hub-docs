# 19: Hàng đợi có lease và làm mới token (F2.2a, BR-10, ADR-0015)

Status: ready-for-human
Gộp vào: case 2 ([learning-plan](../../../learning-plan.md), 2026-12-09). Chủ repo viết phần lõi; khung do Claude làm. Ticket này chỉ còn là tài liệu tham khảo.
Blocked by: 18
Repos: services/channel-connector, docs
Spec: [G1](../spec.md), mục "Hàng đợi việc", "TOKEN", story 43–45, 55–56

## Mô tả

`sync_cursor` một dòng cho mỗi (Shop, loại việc), cột `checkpoint`, `next_run_at`, `lease_owner`, `lease_until`. Nhận việc bằng `claim_due_syncs(n)` (`SECURITY DEFINER` của `channel_connector_lookup`, `FOR UPDATE SKIP LOCKED`, chỉ Shop `Active`, commit ngay, chỉ trả ID). Không giữ transaction khi gọi sàn. Song song có giới hạn. Không gia hạn lease. Lỗi tạm thời hoặc 429 thì lùi `next_run_at` theo backoff. Ghi tiến độ chỉ khi còn giữ lease (`WHERE lease_owner = ? AND lease_until > now()`).

Việc `TOKEN`: tới hạn ở hạn access token − 30 phút; ghi token mới với `WHERE token_version = ?`; lỗi vĩnh viễn thì Shop `Disconnected` lý do "Ủy quyền hết hạn" và xóa token. Single-flight nhờ lease (BR-10).

## Mục tiêu học

- Hàng đợi việc trên PostgreSQL có lease: `SKIP LOCKED`, lease thay cho khóa dài, chặn instance chậm ghi đè.

## Tiêu chí nghiệm thu

- [ ] Hai instance gọi `claim_due_syncs` song song không nhận trùng dòng.
- [ ] Mất lease (hết `lease_until`) thì không ghi được tiến độ.
- [ ] `F2_2a_…`/`BR10_singleFlightRefresh`: ba luồng song song, WireMock đếm đúng một lần refresh.
- [ ] Refresh lỗi vĩnh viễn: Shop `Disconnected` với lý do đúng, token bị xóa; lỗi tạm thời: `next_run_at` lùi theo backoff.
- [ ] Shop không `Active` không được nhận việc.
