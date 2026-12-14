# Case 4: Token xoay vòng — single-flight refresh, compare-and-set, AEAD

Trạng thái: **xong (2026-12-14)**. 43/43 test xanh ba lần liền. Theo yêu cầu của chủ repo, Claude viết cả đề bài, phần lõi và test, rồi kết case luôn. Không có vòng phản biện, không hỏi vặn, không có ghi chú; mục `## Quyết định` và `## Điểm cần học` thay cho ghi chú.
Service: `channel-connector` (repo [`commerce-hub-channel-connector`](https://github.com/hoangduoc0603/commerce-hub-channel-connector), thư mục `services/channel-connector`). Yêu cầu liên quan: F2.2a, BR-10, N11, AS-07, AS-12, [ADR-0015](../adr/0015-marketplace-sync-as-postgres-work-queue.md), [ADR-0016](../adr/0016-marketplace-token-encryption-with-tink.md), [ADR-0022](../adr/0022-token-refresh-claim-on-authorization-row.md). Ticket tham khảo: [G1-19](../.scratch/g1-core-sync/issues/19-connector-lease-token.md).

## Vấn đề production

8:00 sáng, access token của Shop S trên Shopee còn 20 phút. Ba pod connector cùng thấy điều đó. Pod A refresh trước với R1: sàn cấp R2 và hủy R1 ngay. Pod B gửi R1 sau A 40 ms và nhận "Invalid refresh_token.". B hiểu đây là lỗi vĩnh viễn nên chuyển S sang `Disconnected`. Đơn của S ngừng về cả buổi sáng, cho tới khi nhà bán thấy cảnh báo và ủy quyền lại. Cùng tuần đó, một bản dump DB gửi cho đối tác phân tích làm lộ token của 3.000 Shop, vì token được lưu dạng rõ.

## Ràng buộc

**Cố định**

- Shopee: access token sống 4 giờ; refresh token sống 30 ngày và xoay vòng. Refresh token cũ mất hiệu lực ngay khi được dùng (SRS 8.2, SIM-05, AS-12). TikTok thiết kế như có xoay vòng (AS-07).
- Không giữ transaction trong lúc gọi sàn (ADR-0015). Đi qua PgBouncer `transaction`. RLS theo Workspace.
- Lỗi tạm thời thì thử lại có backoff. Lỗi vĩnh viễn thì Shop chuyển `Disconnected` với lý do "Ủy quyền hết hạn" và token bị xóa (F2.2a).
- Tink 1.24.0, AEAD `AES256_GCM`, một ciphertext cho cả cặp token. Associated data là `workspace_id|shop_id|shop_authorization.tokens`, kèm cột `key_id` (ADR-0016).

**Hành vi mà test chốt**

1. Ba instance cùng refresh một Shop thì sàn nhận đúng 1 lời gọi, và Shop vẫn `Active` (AC của F2.2a).
2. Trong một instance, các luồng tới sau chờ chung và nhận đúng kết quả của luồng đầu. Luồng đầu lỗi thì mọi luồng chờ nhận cùng lỗi, và lỗi đó không bị nhớ.
3. Việc `TOKEN` làm mới trước khi hết hạn, rồi hẹn lần sau ở mốc hết hạn mới trừ 30 phút. Token còn đủ hạn thì không gọi sàn.
4. Sàn từ chối refresh token thì Shop chuyển `Disconnected`, lý do đúng, token bị xóa.
5. Lỗi tạm thời thì token giữ nguyên, quyền refresh được trả lại, việc `TOKEN` lùi theo backoff, và lần sau thành công.
6. Quyền refresh của instance đã chết hết hạn thì instance khác làm được.
7. Bên ghi muộn không ghi đè được token mới hơn, và không ngắt kết nối được Shop.
8. Rủi ro chấp nhận: sàn đã xoay vòng nhưng response bị mất, thì Shop mất kết nối.
9. DB không chứa token dạng rõ. Ciphertext bị chép sang dòng của Shop khác thì giải mã thất bại.

**Ngoài case**:
- Adapter Shopee gọi `marketplace-sim`, luồng kết nối OAuth (F2.1a), đường 401 gọi refresh, metric theo `key_id`, xoay khóa: chưa làm.
- REST, Dockerfile, CI, gitops: chưa làm. Lý do giống case 2: test đi qua cổng `MarketplaceAuth` với sàn giả.
- Nối thật khi một case cần gọi sàn qua HTTP. Ứng viên là case 6 (webhook) hoặc case 7 (resilience).

## Seam và test

Seam gồm cổng vào `TokenRefresh` và `SyncWorker` (việc `TOKEN`), cổng ra `MarketplaceAuth` và trạng thái trong PostgreSQL (đọc bằng superuser). `FakeMarketplaceAuth` xoay vòng đúng như Shopee, đếm lời gọi, và chặn, làm lỗi hay làm mất response theo từng Shop.

| Lớp test | Test | Hành vi |
|---|---|---|
| `TokenRefreshTests` | `BR10_threeInstancesRefreshingAtOnceCallTheMarketplaceOnce` | 1 |
| | `BR10_threadsOfOneInstanceWaitForTheSameRefresh`, `BR10_failureOfTheRunningRefreshReachesEveryWaitingThreadAndIsNotRemembered` | 2 |
| | `F2_2a_tokenJobRefreshesAndSchedulesTheNextRunBeforeTheNewExpiry`, `F2_2a_tokenThatIsStillFreshIsNotRefreshed` | 3 |
| | `F2_2a_rejectedRefreshTokenDisconnectsTheShopAndDeletesItsTokens` | 4 |
| | `F2_2a_transientErrorKeepsTheTokensAndRetriesWithBackoff` | 5 |
| | `BR10_refreshClaimOfACrashedInstanceExpires` | 6 |
| | `BR10_lateWriterCannotOverwriteNewerTokensNorDisconnectTheShop` | 7 |
| | `BR10_responseLostAfterTheMarketplaceRotatedDisconnectsTheShop` | 8 |
| `TokenEncryptionTests` | `N11_tokensAreStoredEncrypted`, `N11_tokensCopiedToAnotherShopRowCannotBeDecrypted` | 9 |

Test "ba instance" tạo ba `SingleFlightTokenRefresher`, mỗi cái có `instanceId` và map gộp riêng. Như vậy tầng gộp trong JVM không che mất tầng DB. Lời gọi sàn của instance thắng bị giữ ở cổng cho tới khi hai instance kia đã trả lời.

**Sáu bản cố ý làm sai**, bản nào cũng có test đỏ (2026-12-14):

| Bản sai | Test đỏ |
|---|---|
| Bỏ tầng gộp trong JVM | 2 test của hành vi 2 |
| Bỏ điều kiện `refresh_until` của quyền refresh | Ba instance, instance đã chết |
| Ghi token không có `token_version` | Bên ghi muộn |
| Quên `completeExceptionally` | Lỗi của luồng đầu |
| Không trả quyền khi lỗi tạm thời | 3 test (lỗi tạm thời, lỗi luồng đầu, response bị mất) |
| Không đọc lại hạn token trước khi refresh | Token còn hạn |

Chạy (cần Docker, khoảng 45 giây cho cả repo):

```bash
cd services/channel-connector && ./gradlew test
```

## Lý thuyết đi kèm

1. _Java Concurrency in Practice_: mục 5.6 (Memoizer, `putIfAbsent` với `Future`), chương 14 (điều kiện chờ). Javadoc JDK 25 của `CompletableFuture` và `ConcurrentHashMap`.
2. _Designing Data-Intensive Applications_, chương 8, mục "Process Pauses" và "Fencing tokens": vì sao lock có hạn vẫn không đủ khi tài nguyên bên ngoài không kiểm fencing.
3. RFC 9700 (OAuth 2.0 Security BCP), mục 4.14 về refresh token rotation. Tài liệu Tink về [AEAD](https://developers.google.com/tink/aead) và [quản lý khóa](https://developers.google.com/tink/key-management-overview).

## Quyết định

Chủ repo giao Claude làm cả case (2026-12-14), nên các quyết định dưới là của Claude, chưa qua phản biện. Code nằm ở `application/SingleFlightTokenRefresher`, `adapter/out/persistence/JdbcShopAuthorizationRepository`, `adapter/out/crypto/TinkTokenCipher`, `application/TokenSync` và migration `V202612141000__create_shop_authorization.sql`.

1. **Quyền refresh nằm trên dòng `shop_authorization`, nhận bằng một câu `UPDATE` có điều kiện theo `token_version`, commit ngay** (ADR-0022). Bất kỳ đường nào gọi refresh cũng phải qua đây, nên BR-10 không còn phụ thuộc vào lease của việc `TOKEN`. Các phương án đã loại (lease của việc, `FOR UPDATE` trong lúc gọi HTTP, advisory lock mức session, Redis, owner theo Shop) ghi ở ADR-0022.
2. **Tầng gộp trong JVM** dùng `ConcurrentHashMap<UUID, CompletableFuture>` với `putIfAbsent`. Luồng đầu tự chạy (không đẩy sang pool khác), `completeExceptionally` khi lỗi, `remove(key, future)` trong `finally`. Luồng tới sau chờ tối đa bằng `refresh-claim-ttl`. Tầng này chỉ để tối ưu; tầng DB mới là phần bảo đảm đúng.
3. **Idempotent theo trạng thái đích.** Câu hỏi là "token có cần làm mới không", không phải "hãy làm mới". Lời gọi đọc hạn trước khi nhận quyền, và đọc lại khi không nhận được quyền. Vì thế, ai tới sau khi việc đã xong sẽ nhận `StillFresh` và không gọi sàn.
4. **Ghi token mới bằng compare-and-set theo `token_version`, và không đòi quyền còn hạn**: cặp vừa nhận có thể là cặp duy nhất còn sống. Ngắt kết nối cũng là compare-and-set: version đã đổi nghĩa là lời từ chối đến từ refresh token cũ.
5. **Phân loại lỗi.** `RefreshTokenRejectedException` là lỗi vĩnh viễn, dẫn tới ngắt kết nối. Mọi lỗi khác được coi là tạm thời: trả quyền, ném tiếp để hàng đợi lùi theo backoff. Lỗi mơ hồ (timeout sau khi sàn đã xoay vòng) được tính là tạm thời. Hệ quả là Shop có thể mất kết nối ở lần thử sau. Đây là rủi ro chấp nhận, có test chốt.
6. **AEAD bằng Tink.** Plaintext là JSON `{accessToken, refreshToken}`. Associated data gắn ciphertext với Workspace và Shop. `key_id` là ID không dấu của khóa primary. Dùng `AeadConfig.register()` với `RegistryConfiguration`, vì `ConfigurationV0` đã deprecated ở 1.24.0. Keyset của test là `src/test/resources/tink/test-keyset.json`, chỉ để test.
7. **Đồng hồ.** Việc `TOKEN` tới hạn theo đồng hồ DB. Refresher so theo đồng hồ JVM, cộng 2 phút bù lệch, để tránh vòng lặp "chưa tới lúc".

## Điểm cần học

Xếp theo thứ tự nên học. `application/` và `persistence/` là gói trong `services/channel-connector`.

| # | Kỹ thuật | Câu phải trả lời được | Xem ở |
|---|---|---|---|
| 1 | Refresh token xoay vòng | Vì sao hai lần refresh cùng lúc làm Shop mất kết nối; vì sao lỗi từ chối không phân biệt được "đã dùng" với "đã bị thu hồi" | `FakeMarketplaceAuth.refresh`, `BR10_threeInstances…` |
| 2 | Single-flight trong JVM (Memoizer) | Vì sao `putIfAbsent` mà không `get` rồi `put`; điều gì xảy ra nếu quên `completeExceptionally` hoặc quên `remove`; vì sao `remove(key, value)` | `SingleFlightTokenRefresher.refreshIfDue`, hai test hành vi 2 |
| 3 | Single-flight giữa các instance | Vì sao khóa trong JVM không đủ; vì sao quyền đặt trên dòng tài nguyên chứ không trên dòng việc; vì sao commit ngay rồi mới gọi HTTP | `JdbcShopAuthorizationRepository.claimRefresh`, ADR-0022 |
| 4 | Lock có hạn và fencing | Pause dài hơn TTL thì hỏng thế nào; vì sao sàn không nhận fencing token nên chỉ giảm được rủi ro bằng TTL dài và compare-and-set | ADR-0022 mục Hệ quả, `BR10_refreshClaimOfACrashedInstanceExpires` |
| 5 | Compare-and-set (optimistic) | So với `FOR UPDATE` của case 3; vì sao ghi token mới không đòi quyền còn hạn; vì sao ngắt kết nối cũng phải có điều kiện | `replaceTokens`, `disconnect`, `BR10_lateWriter…` |
| 6 | Phân loại lỗi và lỗi mơ hồ | Tạm thời và vĩnh viễn khác nhau ở cách xử lý thế nào; timeout sau khi sàn đã xoay vòng thì làm gì, và vì sao chấp nhận | `SingleFlightTokenRefresher.refreshOnce`, `BR10_responseLost…` |
| 7 | Refresh chủ động và đồng hồ | Vì sao hẹn ở mốc hết hạn trừ 30 phút; vì sao cần phần bù lệch đồng hồ JVM/DB | `TokenSync`, `CLOCK_SLACK` |
| 8 | AEAD và associated data | Nonce, tag, prefix khóa của Tink; associated data chặn được gì (chép ciphertext sang Shop khác); mã hóa ở tầng ứng dụng phòng được ai, không phòng được ai | `TinkTokenCipher`, `TokenEncryptionTests`, ADR-0016 |
| 9 | Test đồng thời | Cổng chặn lời gọi sàn để dựng đúng thứ tự; vì sao mỗi "instance" phải có map gộp riêng; dùng bản cố ý làm sai để biết test có giá trị | `TokenRefreshTests`, bảng sáu bản sai ở trên |

## Hỏi vặn

Không làm (chủ repo chọn khi kết case). Cột "Câu phải trả lời được" ở mục `## Điểm cần học` dùng để tự kiểm.

## Ghi chú

Không viết (chủ repo chọn khi kết case).
