# 13: `marketplace-sim`: ủy quyền, token, ký request, admin App/Shop (SIM-01..06)

Status: ready-for-agent
Đổi 2026-12-09: Claude làm khi case cần ([learning-plan](../../../learning-plan.md) mục "Việc nền của Claude"); 40 rút gọn thành smoke bằng script.
Blocked by: — (có thể bắt đầu ngay)
Repos: simulators/marketplace-sim, docs
Spec: [G1](../spec.md), mục "`marketplace-sim`", story 94–99, 102

## Mô tả

Một deployable `sim-core` + `dialect-shopee` (JPA, DB `marketplace_sim`, không RLS, giờ thật). Đường dẫn, tham số, cách ký, mã lỗi đúng tài liệu Shopee (SIM-01). AS-xx cấu hình hai lớp: thuộc tính và ghi đè qua admin API lưu DB (SIM-02). Nhiều App, ít nhất 5.000 shop (SIM-03). Trang ủy quyền chọn shop, đồng ý, chuyển về `redirect_uri` kèm `code` dùng một lần hết hạn 10 phút (SIM-04). Token: access 4 giờ, refresh 30 ngày xoay vòng, access cũ còn hiệu lực 5 phút sau refresh, ủy quyền tối đa mặc định 365 ngày (SIM-05). Ký sai hoặc `timestamp` lệch quá 5 phút bị từ chối (SIM-06). Admin API port riêng: tạo App, Shop, "hết hạn ngay" token.

## Tiêu chí nghiệm thu

- [x] Bộ test tuân thủ `SIM01_…`..`SIM06_…`, fixture chép ví dụ tài liệu Shopee kèm URL, ngày tra, "Last Updated"; HMAC kiểm bằng vector tự tính.
- [x] Refresh token đã dùng bị từ chối; access cũ còn dùng được trong 5 phút.
- [x] Đóng hoặc ghi giả định AS-xx cho điểm `redirect_uri` có chứa `workspaceId`.
- [x] Seed 5.000 shop không lỗi.
- [x] CI xanh, image lên GHCR.

## Comments

**2026-11-29 (Claude, `/implement`)**: code và test xong ở repo `simulators/marketplace-sim` (commit đầu, chưa có remote). Còn tiêu chí "CI xanh, image lên GHCR": cần tạo repo `commerce-hub-marketplace-sim` bằng `platform/scripts/github/repo-bootstrap.sh` và push, chờ chủ repo đồng ý.

- Bộ test tuân thủ: 66 test (`SIM01_…`..`SIM06_…`), fixture chép nguyên văn ở `ShopeeDocFixtures` kèm URL, ngày tra, Last Updated. Vector HMAC tính độc lập bằng Python. Số đo và lỗi tìm ra: [bản ghi](../../../experiments/2026-11-g1-13-marketplace-sim.md).
- Tài liệu Shopee đọc được bằng trình duyệt tích hợp: [tra cứu](../../../research/2026-11-shopee-auth.md). Thêm AS-11, AS-12, AS-13 vào SRS (1.8).
- `redirect_uri` chứa `workspaceId`: **đóng**, Shopee chỉ kiểm domain. Spec G1 mục "Điểm chưa xác minh" đã gạch.
- Ngoài phạm vi ticket nhưng cần cho chính tiêu chí của nó: `v2.shop.get_shop_info` (Shop API nhỏ nhất để kiểm access token) và link ủy quyền cũ `/api/v2/shop/auth_partner` (có ký, theo SIM-01).
- Cho ticket 15: route của `edge` phải chuyển cả `/auth` (gồm `/auth/confirm`) lẫn `/api/v2/`, không chuyển `/admin/` (cổng 8082). Job deploy trong `ci.yml` chưa thêm, ticket 15 thêm cùng `gitops/envs/lab/marketplace-sim`.
- Cho ticket 17: Shopee thật có hai host (trang ủy quyền `open.shopee.com`, API `partner.shopeemobile.com`), adapter cần hai base URL.
- Review hai trục (chuẩn, spec) tìm ra lỗi vượt cổng admin bằng path mã hóa (`/%61dmin/…`); đã tái hiện bằng test rồi sửa.

**2026-11-29 (Claude)**: chủ repo đồng ý tạo repo và push. Tạo [`commerce-hub-marketplace-sim`](https://github.com/hoangduoc0603/commerce-hub-marketplace-sim) bằng `repo-bootstrap.sh`, `repo-audit.sh --local` PASS mọi mục trừ "license MIT (GitHub nhận diện)" (repo còn rỗng; PASS sau push). CI lần đầu đỏ vì hai lỗi, đã sửa ở commit `5caa618`, CI lần hai [xanh](https://github.com/hoangduoc0603/commerce-hub-marketplace-sim/actions/runs/46276290199): image `ghcr.io/hoangduoc0603/commerce-hub-marketplace-sim:5caa61851a56c107dfeecca2be582ff5f6b8dcfd`, digest `sha256:bee7ea49eb50c509cfe48fae3129e0d36f29390110c97176db65482e8269fa3e`.

1. 7 test SIM05 đỏ trên runner Linux, xanh trên Mac: `Instant.now()` của Linux có nano giây, `timestamptz` làm tròn về micro giây, nên ở đúng biên hạn Java và câu UPDATE có điều kiện cho kết quả khác nhau. Lỗi cũng sẽ có trên lab. Sửa: cắt `now` về micro giây; đồng hồ test có phần lẻ 999 ns để tái hiện trên Mac.
2. `migration-guard` lỗi 128 ở lần push đầu (`event.before` là SHA toàn số 0). Sửa trong `ci.yml` của sim. **`hello` có cùng đoạn này**: service G1 nào chép CI từ `hello` sẽ đỏ ở lần push đầu.

