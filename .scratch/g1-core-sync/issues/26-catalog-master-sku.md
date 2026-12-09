# 26: `catalog`: Master SKU (F3.1a, BR-13)

Status: ready-for-agent
Đổi 2026-12-09: Claude làm khi case cần đầu vào thật ([learning-plan](../../../learning-plan.md)); không còn là ticket học của chủ repo.
Blocked by: 04, 16
Repos: services/catalog, docs
Spec: [G1](../spec.md), mục "`catalog` (JPA)", story 58–62

## Mô tả

Service `catalog` (JPA), mang hook RLS và bản sao Member theo ADR của ticket 16. `master_sku`: mã, mã chuẩn hóa unique `(workspace_id, normalized_code)` (BR-13), tên, giá vốn (`…Minor` + `currency`), mã vạch, ảnh, trạng thái `Active`/`Archived`, `version`. API `/v1/master-skus`: tạo (`Idempotency-Key` theo mẫu ticket 04), sửa với `If-Match`, archive, tìm theo mã hoặc tên bằng index trigram (`pg_trgm`), `?ids=` cho nhãn theo lô. Archive kiểm "không còn Mapping" (Mapping có từ ticket 28; tới lúc đó archive luôn được).

## Mục tiêu học

- Tìm kiếm chuỗi trên PostgreSQL bằng `pg_trgm`: index GIN trigram, `ILIKE '%…%'` và `similarity`, khi nào cần search engine riêng.

## Tiêu chí nghiệm thu

- [ ] `F3_1a_createMasterSku`: 201 kèm `ETag`.
- [ ] `BR13_…`: `AO-01` và ` ao-01 ` trùng trong cùng Workspace, không trùng ở Workspace khác.
- [ ] Hai người sửa: người sau với `If-Match` cũ nhận 412.
- [ ] Tìm theo một phần mã hoặc tên; `EXPLAIN` dùng index trigram.
- [ ] `?ids=` chỉ trả SKU của Workspace hiện tại.
- [ ] Test RLS ba tầng.
