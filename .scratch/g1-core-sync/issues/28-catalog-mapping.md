# 28: Ghép Listing với Master SKU (F3.3a, F3.3b, BR-14, BR-15)

Status: ready-for-agent
Đổi 2026-12-09: Claude làm khi case cần đầu vào thật ([learning-plan](../../../learning-plan.md)); không còn là ticket học của chủ repo.
Blocked by: 27
Repos: services/catalog, docs
Spec: [G1](../spec.md), mục "`catalog` (JPA)" (ghép), story 62–63, 65–66, 70

## Mô tả

Mapping trên Listing, có `mapping_version`. Tự ghép (BR-14) khi Listing mới về hoặc Master SKU mới tạo bằng tay hoặc qua API mà `seller_sku` chuẩn hóa trùng đúng một Master SKU. `PUT /v1/listings/{id}/mapping` (ghép tay, BR-15) và `DELETE` (bỏ ghép), cả hai bắt buộc `If-Match` theo `mappingVersion`. Archive Master SKU bị từ chối khi còn Mapping. Mọi lần đổi phát `ListingMappingChanged` lên `catalog.listing-mappings` (compact, key `listingId`, `masterSkuId` null là chưa ghép hoặc đã bỏ ghép; dual-write sau commit). Lệnh phát lại Mapping của một Workspace (Platform Admin).

## Mục tiêu học

- Giữ bất biến ghép khi có nhiều đường ghi (tự ghép từ hai phía, ghép tay đồng thời): khóa hoặc ràng buộc nào chặn ghép hai lần, event phát theo version.

## Tiêu chí nghiệm thu

- [ ] `BR14_autoMapOnListingArrival`, `BR14_autoMapOnMasterSkuCreate`; trùng hai Master SKU thì không tự ghép.
- [ ] `BR15_manualMap`; `If-Match` cũ trả 412.
- [ ] Bỏ ghép phát event `masterSkuId` null với version tăng.
- [ ] Archive khi còn Mapping bị từ chối; hết Mapping thì archive được.
- [ ] Tự ghép và ghép tay đồng thời cho đúng một Mapping và các event có version tăng dần.
- [ ] Lệnh phát lại phát mọi Mapping của Workspace.
