# 13: `marketplace-sim`: ủy quyền, token, ký request, admin App/Shop (SIM-01..06)

Status: ready-for-agent
Blocked by: — (có thể bắt đầu ngay)
Repos: simulators/marketplace-sim, docs
Spec: [G1](../spec.md), mục "`marketplace-sim`", story 94–99, 102

## Mô tả

Một deployable `sim-core` + `dialect-shopee` (JPA, DB `marketplace_sim`, không RLS, giờ thật). Đường dẫn, tham số, cách ký, mã lỗi đúng tài liệu Shopee (SIM-01). AS-xx cấu hình hai lớp: thuộc tính và ghi đè qua admin API lưu DB (SIM-02). Nhiều App, ít nhất 5.000 shop (SIM-03). Trang ủy quyền chọn shop, đồng ý, chuyển về `redirect_uri` kèm `code` dùng một lần hết hạn 10 phút (SIM-04). Token: access 4 giờ, refresh 30 ngày xoay vòng, access cũ còn hiệu lực 5 phút sau refresh, ủy quyền tối đa mặc định 365 ngày (SIM-05). Ký sai hoặc `timestamp` lệch quá 5 phút bị từ chối (SIM-06). Admin API port riêng: tạo App, Shop, "hết hạn ngay" token.

## Tiêu chí nghiệm thu

- [ ] Bộ test tuân thủ `SIM01_…`..`SIM06_…`, fixture chép ví dụ tài liệu Shopee kèm URL, ngày tra, "Last Updated"; HMAC kiểm bằng vector tự tính.
- [ ] Refresh token đã dùng bị từ chối; access cũ còn dùng được trong 5 phút.
- [ ] Đóng hoặc ghi giả định AS-xx cho điểm `redirect_uri` có chứa `workspaceId`.
- [ ] Seed 5.000 shop không lỗi.
- [ ] CI xanh, image lên GHCR.
