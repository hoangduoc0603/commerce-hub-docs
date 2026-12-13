---
status: accepted
date: 2026-11-13
---

# ADR-0009: ID tất định (UUIDv5) khi hai context phải cùng biết một ID mà không gọi nhau

Thực thể có gốc ở sàn dùng ID **tất định**, do channel-connector tính bằng UUIDv5 từ khóa tự nhiên:

- `listingId = v5(shopId, mã sản phẩm trên sàn, mã biến thể trên sàn)`
- `orderId = v5(shopId, mã đơn của sàn)`
- `orderLineId = v5(orderId, listingId)`, vì mỗi (Order, Listing) có đúng một dòng đơn canonical

Warehouse mặc định của Workspace cũng theo nguyên tắc này: `warehouseId = v5(workspaceId, "default-warehouse")`. Nhờ vậy `workspace` (Scope của Role Kho), FE và inventory cùng biết ID của nó, dù inventory chỉ tạo Warehouse khi lần đầu chạm tới Workspace.

Mọi thực thể khác tạo bên trong hệ thống (Workspace, Shop, Master SKU, `eventId`…) dùng UUIDv7 do service sở hữu sinh ra.

Lý do: dòng đơn từ connector sang order chỉ mang mã của sàn, còn bản sao Mapping trong order thì theo Listing của catalog. Với ID tất định, cả hai luồng (`ChannelOrderSynced`, `ChannelListingSynced`) cho ra cùng một `listingId` mà không cần bảng tra. Khóa tự nhiên mang dáng của sàn chỉ nằm trong connector (N13). Hai context không phải trao đổi để thống nhất ID, nên không thêm REST đồng bộ hay event nào (ticket 08, quyết định 7). Bối cảnh ở ticket [09 Contract và canonical model của G1](../.scratch/architecture-g0-g1/issues/09-g1-contracts.md).

## Phương án đã cân nhắc

- **Consumer tự sinh ID (catalog sinh `listingId`, order sinh `orderId`).** Bị loại vì order phải tra Listing theo khóa phức hợp (Shop, mã sản phẩm, mã biến thể). Khóa này mang dáng của sàn và lan sang cả order lẫn catalog. Dòng đơn về trước Listing còn phải giữ khóa tự nhiên làm tham chiếu tạm.
- **connector giữ bảng registry cấp UUIDv7.** Bị loại vì connector có thêm trạng thái mà mất là sai: kéo lại sẽ ra ID khác. connector cũng phải đọc DB cho mỗi dòng đơn. Hiện connector không cần outbox chính vì nó không có trạng thái là nguồn sự thật (ADR-0005).
- **Warehouse mặc định do event `WorkspaceCreated` tạo ra.** Bị loại vì phải thêm một contract chỉ để `workspace` biết ID của Warehouse.

## Hệ quả

- Kết nối lại một Shop trong chính Workspace cũ (BR-09) cho ra lại đúng các ID cũ, vì `shopId` được giữ. Shop vào Workspace khác thì có `shopId` mới, nên mọi ID cũng mới (BR-08).
- UUIDv5 là ngẫu nhiên giống v4, nên insert vào B-tree kém cục bộ hơn v7. Ở G1 chuyện này không đáng kể. G5 (1 triệu đơn, 500 đơn/s) đo lại kích thước và độ phân mảnh index của `order` và `order_line`.
- Namespace UUID và cách nối chuỗi (thứ tự, ký tự phân cách) là một phần của contract. Đổi chúng thì mọi ID đổi theo, nên chúng được cố định trong repo `contracts`, kèm test với giá trị mẫu. (**Sửa 2026-11-24**, [ADR-0019](0019-no-contracts-repo.md): không còn repo `contracts`. Namespace, quy tắc nối chuỗi và 2–3 cặp giá trị mẫu (input, UUID mong đợi) ghi ngay trong ADR này khi viết connector ở G1. Service nào tính UUIDv5 (connector, và service tạo Warehouse mặc định) chép hằng số và có test so với đúng các cặp đó; hai bản chép lệch nhau thì test của bên lệch đỏ.)
- Sàn đổi khóa tự nhiên (ví dụ Shopee cấp `model_id` mới khi người bán dựng lại biến thể) thì sinh ra Listing mới và mất Mapping. Cách sinh ID nào cũng gặp chuyện này. Kết quả giống như khi Listing mới về: BR-14 có thể tự ghép lại.

## Quy tắc tính (bổ sung 2026-12-11, case 2)

Ghi theo mục "Hệ quả" ở trên. Bản gốc: `ChannelIds` của `channel-connector`, test `ChannelIdsTests`.

- UUIDv5 theo RFC 9562 mục 5.5 (SHA-1), tên mã hóa UTF-8. **Namespace là ID của thực thể cha**, nên không có hằng số namespace riêng.
- `orderId = v5(shopId, channelOrderId)`: tên là mã đơn của sàn, giữ nguyên.
- `listingId = v5(shopId, channelProductId + "/" + channelVariantId)`. Không có biến thể thì `channelVariantId` là chuỗi rỗng (tên kết thúc bằng `/`).
- `orderLineId = v5(orderId, listingId)`, với `listingId` viết thành chuỗi chữ thường có gạch nối (dạng `UUID.toString()` của Java).
- `orderId` và `listingId` dùng chung namespace `shopId`. Hai ID chỉ trùng khi một mã đơn của sàn trùng đúng chuỗi `sản phẩm/biến thể`; mã đơn Shopee và TikTok không chứa `/`.

Cặp mẫu, với `shopId = 019b0a5e-7c00-7000-8000-000000000001` (kiểm chéo bằng `uuid.uuid5` của Python):

| Đầu vào | UUID |
|---|---|
| `orderId`, mã đơn `251211ABCD1234` | `81d6d976-2f06-5f00-9dfe-2e92e9451a52` |
| `listingId`, sản phẩm `100200300`, biến thể `400500600` | `b619a327-1c00-587e-9b9f-bdec7293e778` |
| `listingId`, sản phẩm `100200301`, không biến thể | `dd7307a1-30cc-5f8d-885a-958d0f813114` |
| `orderLineId` của hai ID ở dòng 1 và 2 | `897703a1-c371-5b94-ae7e-b9ae1e7f987e` |

Warehouse mặc định (bổ sung 2026-12-13, case 3; bản gốc: `WarehouseIds` của `inventory`): `warehouseId = v5(workspaceId, "default-warehouse")`. Cặp mẫu: `workspaceId = 019b0a5e-7c00-7000-8000-0000000000aa` cho `9d843895-401a-56eb-8c9f-b9a76730a9e0`.
