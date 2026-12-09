# 18: Mã hóa token sàn bằng Tink (N11, ADR-0016)

Status: ready-for-human
Gộp vào: case 4 ([learning-plan](../../../learning-plan.md), 2026-12-09). Chủ repo viết phần lõi; khung do Claude làm. Ticket này chỉ còn là tài liệu tham khảo.
Blocked by: 17
Repos: services/channel-connector, docs
Spec: [G1](../spec.md), mục "Token", story 36

## Mô tả

Tink 1.24.0, AEAD `AES256_GCM`. Một ciphertext cho cả cặp token trên dòng `shop_authorization`, cột `key_id`, mốc hết hạn để rõ. Associated data `workspace_id|shop_id|shop_authorization.tokens`, để ciphertext chép sang dòng khác không giải mã được. Keyset cleartext đọc từ Secret; compose commit một keyset chỉ cho dev. Một khóa; xoay khóa ở G7.

## Mục tiêu học

- Mã hóa khi lưu bằng AEAD: associated data gắn ciphertext với ngữ cảnh của nó, quản lý keyset, phân biệt với mã hóa đĩa của database.

## Tiêu chí nghiệm thu

- [ ] `N11_tokenStoredEncrypted`: đọc thẳng DB không thấy token rõ.
- [ ] Chép ciphertext sang `shop` khác thì giải mã thất bại.
- [ ] Đóng điểm chưa xác minh `TinkJsonProtoKeysetFormat.parseKeyset` với keyset cleartext.
- [ ] Token không ra log, span hay thông báo lỗi.
- [ ] Không còn cột token dạng rõ trong schema.
