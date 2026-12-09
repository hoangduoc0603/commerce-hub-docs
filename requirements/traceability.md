# commerce-hub: Ma trận truy vết

- Phiên bản: 1.0, ngày 2026-11-12
- Nối mỗi yêu cầu P0 trong [SRS](srs.md) với: thành phần sở hữu (theo [B1](../requirements-and-techniques.md#b1-bounded-context-và-service)), giai đoạn làm (theo [C18](../requirements-and-techniques.md#c18-lộ-trình-gợi-ý)), yêu cầu phi chức năng và Simulator liên quan, và kỹ thuật trọng tâm.
- Cột **Thiết kế**, **Test** và **Trạng thái** được điền khi làm từng increment. Cập nhật bảng này là một phần của Definition of Done ([Charter](../project-charter.md#5-mô-hình-phát-triển-sdlc)).

Thành phần sở hữu đã chốt cho G0–G1 ở phase thiết kế: mỗi service của B1 là một đơn vị triển khai riêng, không gộp ([arc42 mục 4.2](../architecture/04-solution-strategy.md#42-vì-sao-bỏ-modular-monolith)).

## 1. Yêu cầu chức năng

| Yêu cầu | Sở hữu | Giai đoạn | NFR / SIM | Kỹ thuật trọng tâm | Thiết kế | Test | Trạng thái |
|---|---|---|---|---|---|---|---|
| F1.1a Đăng ký | workspace, Keycloak | 1 | N11 | OIDC. Không xác minh email, Keycloak không gửi email (SRS 1.5). Không lưu đồng ý chính sách, Keycloak image gốc (SRS 1.7) | Account tạo ở lần gọi `GET /v1/me` đầu tiên theo `sub`; JPA ([ADR-0012](../adr/0012-two-persistence-stacks-one-rls-hook.md)); quyết định ở [ticket 02 G1](../.scratch/g1-core-sync/issues/02-workspace-account.md) | `workspace`: `F1_1a_…` (`MeApiTests`, `MeConcurrencyTests`, `JwtAuthenticationTests`), `BR01_…` (`MeApiTests`); realm: `test_F1_1a_…`, `test_BR01_…` (`gitops/scripts/test_realm_commerce_hub.py`) | Đang làm: có phần Account của `workspace` (ticket 02); `workspace` chạy trên lab qua GitOps, `GET /v1/me` trong cụm nhận token của realm (2026-12-08, [ticket 06](../.scratch/g1-core-sync/issues/06-gitops-workspace.md); 200 với token người dùng chờ realm có client người dùng); realm có đăng ký, `length(10)`, BR-01 và `GET /v1/me` trên lab trả 200 với token người dùng thật (2026-12-09, [ticket 08](../.scratch/g1-core-sync/issues/08-realm-g1.md)); còn màn hình `seller-web` |
| F1.1b Đăng nhập, đổi mật khẩu | Keycloak, seller-web | 1 | | OIDC, chống brute force, đổi mật khẩu đăng xuất phiên khác (backchannel logout) | Realm dạng code: browser flow `browser-commerce-hub`, brute force BR-02, client `seller-web` có backchannel logout ([`keycloak.md`](../standards/keycloak.md), [ticket 08](../.scratch/g1-core-sync/issues/08-realm-g1.md)) | realm: `test_BR02_…`, `test_F1_1b_…`, `test_story15_…`, `test_story16_…` (`gitops/scripts/test_realm_commerce_hub.py`) | Đang làm: phía Keycloak đạt trên lab và compose (2026-12-09); ô `logout-sessions` không tick sẵn, AC đạt khi người dùng tick ô (chấp nhận tới G7, chốt 2026-12-09); còn BFF `seller-web` (ticket 11, 12) |
| F1.1c Tạo và chuyển Workspace | workspace, gateway | 1 | N11 | Multi-tenancy, RLS | Schema chung, RLS bắt buộc ([ADR-0010](../adr/0010-workspace-isolation-shared-schema-with-mandatory-rls.md)); một hook `TransactionExecutionListener` ([ADR-0012](../adr/0012-two-persistence-stacks-one-rls-hook.md)); filter `X-Workspace-Id` kiểm Member, mọi lỗi cùng một 404 (BR-04); khóa dòng Account trước khi đếm (BR-03); quyết định ở [ticket 03 G1](../.scratch/g1-core-sync/issues/03-workspace-rls.md); `Idempotency-Key` theo Account, lưu cùng transaction, `pg_try_advisory_xact_lock` cho 409, job dọn 24 giờ ([ticket 04 G1](../.scratch/g1-core-sync/issues/04-idempotency-key.md), `rest-api.md`); `gateway` chỉ kiểm JWT rồi định tuyến `/v1/me/**`, `/v1/workspaces/**` tới `workspace`, chuyển nguyên `Authorization` và `X-Workspace-Id`, không kiểm Member ([ADR-0008](../adr/0008-keycloak-authn-only-members-replicated-via-kafka.md), [`api-gateway.md`](../standards/api-gateway.md), [ticket 09 G1](../.scratch/g1-core-sync/issues/09-gateway.md)) | `workspace`: `F1_1c_…` (`WorkspaceApiTests`), `BR03_…` (`WorkspaceLimitTests`, `WorkspaceLimitConcurrencyTests`, `WorkspaceLookupTests`), `BR04_…` (`WorkspaceAccessTests`, `WorkspaceHeaderFilterFailureTests`); `F1_1c_…` (`IdempotencyKeyApiTests`, `IdempotencyKeyConcurrencyTests`, `IdempotencyKeyCleanupTests`, `IdempotencyKeyTableTests`); `gateway`: `RoutingTests`, `BR04_…` (`JwtAuthenticationTests`, `RoutingTests`), `UpstreamFailureTests` | Đang làm: `workspace` tạo, liệt kê, đọc Workspace (ticket 03, 2026-12-03); `Idempotency-Key` cho lệnh tạo (ticket 04, 2026-12-03); `gateway` định tuyến và timeout (ticket 09, 2026-12-07); `workspace` lên lab qua GitOps: DB `workspace` và bốn role trên `pg-main`, Job Flyway `PreSync`, runtime bằng `workspace_app` qua PgBouncer `transaction` (ticket 06, 2026-12-08); còn `gateway` lên lab (ticket 10) và chọn, chuyển Workspace ở `seller-web` (ticket 11) |
| F1.1d Mời Member | workspace | 2 | | Token mời dùng một lần trong link, không gửi email (SRS 1.5) | | | Chưa làm |
| F1.1e Xóa Workspace, Account | workspace, mọi service | 4 | N14 | Xóa phân tán theo event | | | Chưa làm |
| F1.2a–b Vai trò, phạm vi | workspace, mọi service | 1 | | Phân quyền theo phạm vi; Member nhân bản qua Kafka ([ADR-0008](../adr/0008-keycloak-authn-only-members-replicated-via-kafka.md)). G1 chỉ có Owner qua giao diện, Member khác tạo bằng fixture của test; API G1 chỉ đổi Role và Scope, gỡ Member ở G2 cùng lời mời | `GET`/`PUT /v1/workspaces/{id}/members`: ETag mạnh `"<version>"`, `If-Match` bắt buộc (thiếu hoặc `*` 428, cũ 412), 404 trước 428/412, `@Version` cho hai `PUT` chen nhau, Owner không gán hay gỡ `OWNER` (409); quyết định ở [ticket 05 G1](../.scratch/g1-core-sync/issues/05-member-role-scope.md), `rest-api.md` mục ETag | `workspace`: `F1_2a_…`, `F1_2b_…` (`MemberApiTests`, `MemberChangeApiTests`, `MemberChangeConcurrencyTests`, `MemberMappingTests`, `MemberVersionMigrationTests`, `ScopeTests`, `MemberChangedEventTests`) | Đang làm: `workspace` đọc và đổi Role, Scope (ticket 05, 2026-12-06); phát `MemberChanged` lên `workspace.members`, trên lab đạt 2026-12-09 ([ticket 07](../.scratch/g1-core-sync/issues/07-member-changed-event.md)); còn bản sao Member ở các service khác (ticket 16) |
| F1.2c Thu hồi quyền ngay | gateway, notification | 3 | | Thu hồi JWT, đóng SSE | | | Chưa làm |
| F2.1a Kết nối OAuth | channel-connector | 1 | SIM-04 | OAuth code flow, idempotent callback | | | Chưa làm |
| F2.2a Làm mới token | channel-connector | 1 (làm mới theo lịch bằng lease), 3 (single-flight có fencing, thí nghiệm) | SIM-05 | Single-flight, distributed lock | [ADR-0015](../adr/0015-marketplace-sync-as-postgres-work-queue.md), [ADR-0016](../adr/0016-marketplace-token-encryption-with-tink.md) (mã hóa ở G1, xoay khóa ở G7; N11) | | Chưa làm |
| F2.2b Cảnh báo hết hạn | channel-connector, notification | 3 | SIM-17 | Scheduler | | | Chưa làm |
| F2.3a Ngắt kết nối | channel-connector | 3 | SIM-17 | Hủy lệnh đang xếp hàng | | | Chưa làm |
| F2.4a Kéo dữ liệu, kéo bù | channel-connector | 1 (30 ngày theo đoạn, chạy tiếp sau restart, tiến độ bằng độ trễ checkpoint), 3 (đơn mở cũ hơn 30 ngày, ưu tiên, fairness) | SIM-08, N7 | Job có checkpoint, hàng đợi ưu tiên, fairness | [ADR-0015](../adr/0015-marketplace-sync-as-postgres-work-queue.md) | | Chưa làm |
| F3.1a Master SKU | catalog | 1 | N17 | Optimistic locking, tìm kiếm | | | Chưa làm |
| F3.2a Kéo Listing | channel-connector, catalog | 1 (quét toàn bộ hằng ngày), 2 (theo webhook) | SIM-19 | ACL, upsert idempotent | [ADR-0009](../adr/0009-deterministic-ids-for-marketplace-entities.md) | | Chưa làm |
| F3.3a–b Ghép tự động, thủ công | catalog, inventory, order | 1 | | Event bù trừ giữa context | [ADR-0009](../adr/0009-deterministic-ids-for-marketplace-entities.md) | | Chưa làm |
| F3.3c Tạo Master SKU hàng loạt | catalog, inventory | 1 | | Job, thành công một phần | | | Chưa làm |
| F4.1a–b Available, khai báo tồn | inventory | 1 | | Atomic update, xung đột ghi | [ADR-0007](../adr/0007-stock-balance-plus-ledger-in-one-transaction.md) | | Chưa làm |
| F4.1c Đẩy tồn | inventory, channel-connector | 2 | N3, N8, SIM-12, SIM-16 | Coalescing, thứ tự theo key, rate limit | | | Chưa làm |
| F4.1d Lỗi đẩy tồn | channel-connector, notification | 2 | N8, SIM-11 | Phân loại lỗi, retry, DLT | | | Chưa làm |
| F4.1e Đối soát tồn | channel-connector | 3 | SIM-19 | Reconciliation | | | Chưa làm |
| F4.2a–b Giữ, nhả tồn | inventory | 1 | N5, N16, SIM-10 | Reservation, idempotent consumer | [ADR-0007](../adr/0007-stock-balance-plus-ledger-in-one-transaction.md) | | Chưa làm |
| F4.2c Trừ tồn thật | inventory, fulfillment, order | 4 | N16 | Idempotent theo sự kiện đến trước | | | Chưa làm |
| F4.3a Sổ cái | inventory | 1 | N16 | Event sourcing giới hạn, kiểm bất biến | [ADR-0007](../adr/0007-stock-balance-plus-ledger-in-one-transaction.md) | | Chưa làm |
| F5.1a Danh sách đơn | order (+ read model) | 1 (số đếm làm mới định kỳ), 2 (số đếm thời gian thực, SRS 1.6) | N17 | Cursor, CQRS | | | Chưa làm |
| F5.2a Webhook | webhook-ingress, channel-connector | 2 | N1, N2, N15, SIM-14, SIM-15 | HMAC, ghi bền rồi trả lời, dedupe, sai thứ tự | | | Chưa làm |
| F5.2b Kéo bù đơn | channel-connector | 1 (poll), 3 (đối soát: chỉ số đơn thiếu, chaos N4) | N4, SIM-08 | Cửa sổ chồng lấn, checkpoint | [ADR-0015](../adr/0015-marketplace-sync-as-postgres-work-queue.md) | | Chưa làm |
| F5.2c Chuẩn hóa đơn | channel-connector, order | 1 | N13 | ACL, canonical model | [ADR-0009](../adr/0009-deterministic-ids-for-marketplace-entities.md) | | Chưa làm |
| F5.3a Chuẩn bị hàng | order, fulfillment | 4 | SIM-07 | Saga, state machine | | | Chưa làm |
| F5.4a–b Hủy, yêu cầu hủy | order, channel-connector | 4 | SIM-09 | Lệnh idempotent, xác nhận bất đồng bộ | | | Chưa làm |
| F6.1a–d Giao hàng qua sàn | fulfillment, channel-connector | 4 | SIM-13 | Job nhiều bước, object storage, idempotency | | | Chưa làm |
| F10.1a Thông báo | notification | 2 | N17 | SSE, gộp theo cửa sổ, fan-out theo quyền | | | Chưa làm |
| PA-1, PA-2, PA-4 Quản trị Workspace, sức khỏe Shop | workspace, channel-connector | 3 | | Phân tách quyền vận hành | | | Chưa làm |
| PA-3 Hàng đợi lỗi | mọi consumer | 2 | | Công cụ xem và replay DLT | | | Chưa làm |

## 2. Yêu cầu phi chức năng theo giai đoạn

| NFR | Bắt đầu đo ở giai đoạn | Kịch bản |
|---|---|---|
| N1, N2 | 2 | Tải ngày thường, Kafka chậm (Toxiproxy) |
| N3, N5 | 2 | Nhiều đơn cùng SKU trên hai sàn |
| N4 | 3 | Mất 100% webhook trong 30 phút |
| N7, N8 | 3 | Sàn giảm hạn mức, một sàn sập, Workspace lớn chiếm 30% tải |
| N6 | 5 | Flash sale 500 đơn/s |
| N12 | 0 (khung), 2 (xuyên Kafka) | Một đơn đi qua mọi thành phần. **G0 xong phần khung (2026-11-28, [G0-30](../.scratch/g0-platform/issues/30-hello-observability.md)):** `hello` có trace (span HTTP và JDBC trên Tempo), log ECS có `trace_id` trên Loki, metric có exemplar; dashboard [Service overview](https://grafana.lab.internal/d/service-overview/service-overview?var-service=hello); trace mẫu `51e7a2fee892be06eb5e3388419355c5` (Tempo giữ 7 ngày). **Cổng ra khỏi G0 đạt (2026-11-28, [G0-34](../.scratch/g0-platform/issues/34-g0-close-adr-0004-gate.md), [bản ghi G0 mục 12](../experiments/2026-11-g0.md#12-đóng-g0-cổng-ra-ram-toàn-cụm-rss-của-hello)):** kiểm lại qua `edge` sau khi `hello` lên Spring Boot 4.2.0, trace `12ed930f5d20f9e0ff1b640f879e5030`. **G1, `gateway` (2026-12-07, [ticket 09](../.scratch/g1-core-sync/issues/09-gateway.md)):** `traceparent` tới backend đúng một lần, trỏ vào span CLIENT của gateway; span CLIENT không mang query (N11); test `TracePropagationTests`, chưa đo trên lab (ticket 10). **G1, `workspace` trên lab (2026-12-08, [ticket 06](../.scratch/g1-core-sync/issues/06-gitops-workspace.md)):** trace `8575b912b6c05553ce502575d43f3c8f` (`GET /v1/me` trong cụm) có trên Tempo với `service.name=workspace`; dashboard Service overview có `service=workspace` (457 series). **G1, `traceparent` trong header Kafka (2026-12-09, [ticket 07](../.scratch/g1-core-sync/issues/07-member-changed-event.md)):** `MemberChanged` trên `workspace.members` ở lab mang trace ID của request `POST /v1/workspaces` (`34294cb954a7ce073f5a7a5dcf93deee`); trace nối xuyên Kafka sang consumer vẫn là việc của G2 |
| N16 | 4 | Kill pod giữa saga, giữa lúc giữ tồn |
| N9, N10, N15 | 7 | SLO, diễn tập khôi phục, deploy dưới tải |
| N11, N14 | 1 (cô lập, mã hóa), 4 (xóa dữ liệu) | Test cô lập tự động, kiểm job dọn dẹp. **`workspace` có test cô lập (2026-12-03, [G1-03](../.scratch/g1-core-sync/issues/03-workspace-rls.md)):** tầng 1 `N11_catalog…` (`RlsCatalogTests`) đỏ khi bảng có `workspace_id` thiếu `FORCE`, sai policy, FK không ghép, role runtime sở hữu bảng; tầng 2 `N11_…` (`WorkspaceIsolationTests`, `WorkspaceTransactionListenerTests`) qua PgBouncer `transaction` |
| N13 | Mỗi lần review thiết kế | Thêm sàn thứ ba ở mức giấy |
| N17 | 5 | Dữ liệu 1 triệu đơn |

## 3. Simulator theo giai đoạn

| Giai đoạn | SIM |
|---|---|
| 1 | SIM-01 tới SIM-08 cho `shopee-sim` (OAuth, ký, đơn, API lấy đơn). **SIM-01..06 xong 2026-11-29**, CI xanh, image trên GHCR ([ticket 13](../.scratch/g1-core-sync/issues/13-sim-auth-token.md)): repo `simulators/marketplace-sim`, test `SIM01_…`..`SIM06_…` (bộ test tuân thủ, fixture từ [tra cứu](../research/2026-11-shopee-auth.md)), AS-11..AS-13, [bản ghi đo](../experiments/2026-11-g1-13-marketplace-sim.md). SIM-07, SIM-08: ticket 14 |
| 2 | `tiktok-sim`; SIM-10 tới SIM-12 (tồn), SIM-14, SIM-15 (webhook), SIM-18 (người mua ảo), SIM-20 (bộ đếm), SIM-21 |
| 3 | SIM-16, SIM-17 (giới hạn, chaos), SIM-19 (hành vi người bán), SIM-22 |
| 4 | SIM-09 (hủy), SIM-13 (giao hàng) |

## 4. Khác biệt so với lộ trình C18

- `carrier-sim` và đơn tự vận chuyển chuyển sang P1 (F6.2), nên giai đoạn 4 chỉ làm giao hàng qua sàn.
- Giai đoạn 1 đã có giữ tồn (F4.2a) và sổ cái (F4.3a). Lý do: chúng là nền cho mọi luồng sau, và cần có sớm để đo Oversell.
- **(2026-11-29)** Keycloak không gửi email (SRS 1.5): bỏ xác minh email (F1.1a) và quên mật khẩu (F1.1b, thay bằng đổi mật khẩu); lời mời (F1.1d) chấp nhận bằng link có token bí mật, không cần `notification`. Mailpit không cài. Email chỉ còn ở thông báo F10.1a (giai đoạn 2, C3); cách gửi chốt ở spec G2.
- **(2026-11-29)** Giai đoạn 0 xong ([G0-34](../.scratch/g0-platform/issues/34-g0-close-adr-0004-gate.md)). Quyết định giữ hay sửa [ADR-0004](../adr/0004-single-instance-by-default-on-homelab.md) theo bản đo RAM của G0 dời tới đầu giai đoạn 1, khi Kafka lên. **(Sửa 2026-11-29)** Đã quyết ngay sau đó: giữ ADR-0004, sửa con số ([bản ghi G0 mục 13](../experiments/2026-11-g0.md#13-rà-ram-và-đặt-lại-limit-2026-11-29)); Kafka đo lại ở đầu G1 ([spec G1](../.scratch/g1-core-sync/spec.md)). Tải đăng nhập Keycloak và RAM của Mailpit không đo (`wontfix`, chủ repo chốt 2026-11-29): không gắn case backend nào.
- **(2026-11-15)** Phần hạ tầng sâu của giai đoạn 0 xếp sang giai đoạn 7, gồm cả backup `pg-main` (N10 phần archive WAL và base backup). Danh sách ở [spec G0](../.scratch/g0-platform/spec.md) mục "Sửa phạm vi 2026-11-15". N9, N10, N15 vẫn đo ở giai đoạn 7 như bảng mục 2.
