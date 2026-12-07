# 09: `gateway`: định tuyến theo tiền tố và timeout

Status: resolved (2026-12-08). `commerce-hub-gateway` `7fd09b8`, CI run 47872754359 xanh, image `ghcr.io/hoangduoc0603/commerce-hub-gateway@sha256:10c3c1d5bfaf2d10084b01be6f497943c0dcb74a7bbff0d9a351ae3d539dcf08` (167,2 MB nén)
Blocked by: — (có thể bắt đầu ngay)
Repos: services/gateway, docs
Spec: [G1](../spec.md), mục "`gateway`", story 106–107

## Mô tả

Service `gateway` bằng Spring Cloud Gateway Server MVC, train mới nhất tương thích bản Spring Boot đang dùng, virtual thread. Sinh từ `hello`, bỏ persistence, Kafka, RLS.

Mọi route bắt buộc JWT, chuyển nguyên `Authorization` và `X-Workspace-Id`. Không kiểm Member, không rate limit (G3). Bảng route theo tiền tố đọc từ cấu hình (values trong `gitops`): `/v1/me/**`, `/v1/workspaces/**` → workspace; `/v1/shops/**` → channel-connector; `/v1/master-skus/**`, `/v1/listings/**` → catalog; `/v1/stock-items/**` → inventory; `/v1/orders/**` → order. Path không khớp trả 404. Timeout connect 2 s, read 10 s; quá thì 504 Problem Details. Không retry, không circuit breaker. Actuator trên management port, không định tuyến.

## Mục tiêu học

- API gateway trong microservice: chỉ làm việc chung (xác thực, định tuyến, timeout), vì sao không retry và không kiểm quyền ở gateway.

## Tiêu chí nghiệm thu

- [x] Đóng điểm chưa xác minh: train Spring Cloud tương thích Spring Boot 4.2.0 (nguồn, ngày tra).
- [x] Route theo tiền tố tới đúng backend (WireMock), giữ nguyên `Authorization`, `X-Workspace-Id`, path và query.
- [x] Thiếu hoặc sai JWT trả 401; path không khớp trả 404.
- [x] Backend chậm quá read timeout trả 504 Problem Details có `traceId` (đóng điểm chưa xác minh về mã trả); backend chỉ nhận một request.
- [x] Actuator không truy cập được qua cổng định tuyến.
- [x] CI xanh, image lên GHCR.

## Quyết định

Chủ repo duyệt 2026-12-07 cùng lộ trình.

- **Q1. Bảng route nằm ở đâu?** Bảng tiền tố → backend nằm trong `application.yaml` của `gateway`; values ở `gitops` chỉ đặt địa chỉ của từng backend qua env. Lý do: tiền tố là một phần API công khai, đổi cùng code, nên test của repo kiểm đúng bảng thật thay vì một bản chép. Phương án loại: toàn bộ route trong values (bảng thật chỉ kiểm được trên lab). Spec G1 mục "`gateway`" và ticket 10 đã sửa theo.
- **Q2. Backend không kết nối được (connection refused) trả gì?** 502 Problem Details có `traceId`, cùng handler với 504. Mặc định của Gateway Server MVC là ném lại `IOException` (thành 500), tức là báo lỗi ở gateway trong khi chỗ hỏng là backend. Ticket 10 khai sẵn địa chỉ của service chưa chạy, nên trường hợp này gặp ngay trên lab.

## Lộ trình

- [x] 1. Tạo repo bằng Initializr (Boot 4.2.0, Java 25; Gateway, Actuator, OAuth2 Resource Server), `repo-bootstrap.sh`, checksum wrapper. Kiểm: `./gradlew build` xanh, `spring-cloud-starter-gateway-server-webmvc` 5.1.0 (BOM 2026.0.0), checksum khớp, `major version: 69`, `repo-audit.sh` PASS.
- [x] 2. Chép từ `hello`: `SecurityConfig`, `ApiExceptionHandler`, resource server, virtual thread, Actuator 8081, log ECS, tracing; bỏ DB. Đóng việc tồn G0 `/.well-known/oauth-protected-resource` (để mặc định, `keycloak.md`); việc `/error` (`rest-api.md`) chuyển sang bước 4, nơi lỗi của lời gọi xuống backend lần đầu xuất hiện. Kiểm: thiếu hoặc sai JWT trả 401 Problem Details có `traceId`; 8081 có `health`, `prometheus`.
- [x] 3. Bảng route theo tiền tố trong `application.yaml`, địa chỉ backend từ property (Claude viết `docs/standards/api-gateway.md` trước). Kiểm: WireMock nhận đúng path, query, `Authorization`, `X-Workspace-Id`; path lạ 404; `/actuator/health` ở 8080 là 404.
- [x] 4. Timeout connect 2 s, read 10 s; timeout thành 504, lỗi kết nối thành 502 Problem Details. Kiểm: test đỏ thấy mã mặc định (đóng điểm chưa xác minh), rồi 504 có `traceId`, WireMock đếm đúng 1 request; 502 khi backend tắt.
- [x] 5. Trace xuyên gateway, span CLIENT không mang query (sửa 2026-12-07: lan truyền đã đúng từ mặc định, đo thấy `http.url` của span CLIENT có query, vi phạm N11). Kiểm: backend nhận đúng một `traceparent` trỏ vào span CLIENT của gateway; `http.url` không có query, không span nào chứa số điện thoại trong query.
- [x] 6. Dockerfile, CI, push đầu. Kiểm: `repo-audit.sh` PASS, CI xanh, image trên GHCR, kích thước và kết quả quét.

## Kết quả

### Điểm chưa xác minh: train Spring Cloud (đóng 2026-12-06)

Spring Boot 4.2.x dùng **Spring Cloud 2026.0.0** (Gateway 5.1.0).

| Nguồn (tra 2026-12-06) | Nội dung |
|---|---|
| [start.spring.io `/actuator/info`](https://start.spring.io/actuator/info), `bom-ranges.spring-cloud` | `2026.0.0`: `Spring Boot >=4.2.0-M1 and <4.3.0-M1`; `2025.1.5`: `>=4.0.0 and <4.2.0-M1` |
| [`spring-cloud-dependencies-2026.0.0.pom`](https://repo1.maven.org/maven2/org/springframework/cloud/spring-cloud-dependencies/2026.0.0/spring-cloud-dependencies-2026.0.0.pom) (Maven Central, `Last-Modified` 2026-11-19) | `spring-boot.version` 4.2.0, `spring-cloud-gateway.version` 5.1.0 |

### Bước 1 (2026-12-07)

Commit đầu `13f87df` của `commerce-hub-gateway`, đã push. Chủ repo làm 1.1 (generator Spring Boot của IntelliJ, 3 dependency, YAML) và 1.2 (`git init`, `repo-bootstrap.sh`); Claude làm 1.3–1.5 theo yêu cầu.

| Số đo | Kết quả |
|---|---|
| `./gradlew build` | Xanh (`contextLoads`) |
| `dependencyInsight` | `spring-cloud-starter-gateway-server-webmvc:5.1.0`, chọn theo BOM `spring-cloud-dependencies:2026.0.0`; kéo `spring-boot-starter-webmvc` 4.2.0 và Tomcat 11.0.27 (stack Servlet) |
| `distributionSha256Sum` | `4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b`, khớp `gradle-9.9.3-bin.zip.sha256` |
| SHA-256 `gradle-wrapper.jar` | `621008afc4f5d59357fcf06ffa644dd5aade5e091bdc363742710445f73cdaf8`, khớp `gradle-9.9.3-wrapper.jar.sha256` (cùng jar với 9.9.2) |
| `javap … GatewayApplication.class` | `major version: 69` |
| `repo-audit.sh gateway --local . --ecosystems gradle,docker` | Tất cả PASS sau push. Trước push có 1 FAIL "license MIT (GitHub nhận diện)": GitHub chỉ nhận diện LICENSE khi repo có commit; mọi kiểm bản clone (gồm email noreply) đã PASS |

Ghi chú: theo đọc mã nguồn `dependabot-core` (nhánh `main`, 2026-12-07), Groovy `set('springCloudVersion', …)` không khớp regex khai property, nên Dependabot có thể không nâng train Spring Cloud (**chưa xác minh**, xem khi có PR Dependabot đầu tiên).

### Bước 2 (2026-12-07)

Commit `46a409c` (chưa push). Chủ repo giao Claude làm cả bước. `SecurityConfig` chép nguyên văn từ `hello` (diff chỉ khác package và dòng comment nguồn); `ApiExceptionHandler` bỏ hai override validate và sai kiểu tham số (gateway không có controller nhận body hay `@PathVariable`); `application.yaml` là phần không đụng DB của `workspace`, cộng `timeout-per-shutdown-phase: 20s`.

| Số đo | Kết quả |
|---|---|
| Test đỏ trước code (đã thêm starter OTel và Prometheus) | 24/26 đỏ: 401 không body, `POST` không token 403 (CSRF), token sai `aud` lọt thành 404, JWKS hỏng ra 401 thay vì 503, `/actuator/health` ở 8080 trả 200, 8081 và `/livez` đòi token, sample 10/100, thread `http-nio-…-exec-1`, log không phải JSON, shutdown 30 s |
| `./gradlew test` sau code | 26/26 xanh |
| `/.well-known/oauth-protected-resource` | Để mặc định, đóng trong `keycloak.md` (gateway là ClusterIP, client duy nhất là BFF) |

### Bước 3 (2026-12-07)

Commit `35e88cd` (chưa push). Claude viết chuẩn mới [`api-gateway.md`](../../../standards/api-gateway.md) trước khi code (docs Gateway MVC 5.1 và mã nguồn sources jar 5.1.0). Chủ repo giao Claude làm cả bước; `application.yaml` của chủ repo đang sửa dở bị chép đè bằng bản mẫu (cùng khối trong bài), đã báo.

| Số đo | Kết quả |
|---|---|
| Test đỏ trước code | 18/51 đỏ, tất cả `expected 200 but was 404` (chưa có route) |
| `./gradlew test` sau code | 51/51 xanh: 14 tiền tố tới đúng backend, path/query (tham số lặp, tiếng Việt, cursor)/`Authorization`/`X-Workspace-Id`/`Idempotency-Key`/`If-Match`/body đi nguyên, 412 của backend trả nguyên, 6 path lạ 404 không gọi backend, 401 không gọi backend, `Forwarded`/`X-Forwarded-*` của client bị xóa |
| Client HTTP khác trên `runtimeClasspath` | Không có (`httpclient5`, `jetty-client`, `reactor-netty` rỗng) |
| Bẫy test gặp khi tự kiểm | `RestTestClient.uri(String)` mã hóa lại `%` (backend nhận `q=%C3%A1o%20thun` nguyên văn): dùng `URI.create`. `wiremock-spring-boot` kéo Jetty 12 lên classpath test: dùng `wiremock-standalone` |

### Bước 4 (2026-12-07)

Commit `b1bb3bd` (chưa push). Chủ repo tự làm 4.1 (khối `spring.http.clients`), 4.2 chép `handleUpstreamFailure` từ bản mẫu (làm ở side chat, Claude kiểm diff và chạy lại test).

**Đóng điểm chưa xác minh: mã trả khi gateway quá timeout.** Mặc định Gateway MVC 5.1.0 không đổi lỗi gọi backend thành 502 hay 504: `RestClient` của proxy bọc `IOException` thành `ResourceAccessException` và ném ra; exception đi qua `DispatcherServlet` tới `@RestControllerAdvice`, nên ở đây ra **500** từ `handleUnexpected` (không rơi xuống `/error`). Handler mới xét `getCause()`: `HttpTimeoutException` (gồm `HttpConnectTimeoutException`) thành 504, còn lại thành 502. Việc tồn G0 về `/error` đóng trong `rest-api.md`.

| Số đo | Kết quả |
|---|---|
| Test đỏ trước code | 4/56 đỏ: timeout và từ chối kết nối đều 500; `connect-timeout`, `read-timeout`, `factory` chưa đặt (`null`) |
| `./gradlew test` sau code | 56/56 xanh |
| Backend chậm 1,5 s, `read-timeout` 500 ms trong test | 504 Problem Details có `traceId`; backend nhận đúng 1 request trong 2 s sau đó (không retry) |
| Backend không chạy (`localhost:1`) | 502, body không có `localhost` hay `Connection refused` |
| Dòng log | `WARN Upstream call failed: status=504 path=/v1/orders cause=HttpTimeoutException` cùng `traceId` của body; không có query, không có token |
| Ngữ nghĩa `read-timeout` với JDK client | Hạn tổng tới lúc đọc xong body (mã nguồn `JdkClientHttpRequest.TimeoutHandler`, Spring Framework 7.1.0) |
| Connect timeout | Chỉ kiểm giá trị bind (`HttpClientSettingsTests`); hành vi **chưa xác minh** bằng test |
| Backend trả 302 | Trả nguyên 302, không đi theo `Location` (mặc định `dont-follow` của Gateway MVC) |

### Bước 5 (2026-12-07)

Commit `e659f01` (chưa push). Chủ repo giao Claude làm cả bước. Viết test trước cho thấy lan truyền trace đã đúng từ mặc định, còn span CLIENT lộ query; bước đổi phạm vi thành sửa N11 và canh N12.

| Số đo | Kết quả |
|---|---|
| `traceparent` tới backend (BFF gửi `00-4bf9…-00f067aa0ba902b7-01`) | Đúng một giá trị, cùng trace, `parentId` là span CLIENT của gateway: proxy chép header của BFF rồi observation của `RestClient` ghi đè. Đạt từ mặc định |
| Trace bắt đầu ở gateway | Cờ `03` (sampled + random trace ID, W3C level 2), không phải `01` |
| `http.url` của span CLIENT trước sửa | `http://…/v1/orders?q=0912345678&status=Pending`: số điện thoại trong query lên Tempo (N11). Span SERVER chỉ có path; message của `ResourceAccessException` tự cắt query |
| Metric `http_client_requests_seconds` | `uri="none"`, `client_name` theo host backend: không bùng nổ series (`http.url` là key high cardinality, chỉ nằm trên span) |
| Test đỏ trước code | 2/60 (`N11_clientSpanUrlHasNoQuery`, `N11_failedCallSpanHasNoQuery`) |
| `./gradlew test` sau code | 60/60 xanh |

### Bước 6 (2026-12-07)

Commit `8773ad4`, push cùng các commit bước 2–5 (`13f87df..8773ad4`). Chủ repo giao Claude làm cả bước. Dockerfile chép từ `workspace`: bỏ năm `-D` JPA và datasource của lượt train AOT, thêm năm `-D` `gateway.backends.*` (thiếu thì context không lên, kể cả lúc train); base ghim digest mới nhất `22979b66…` (`workspace` còn `f3dd0838…`). CI bỏ job `migration-guard`.

| Số đo | Kết quả |
|---|---|
| Bẫy plain jar | `./gradlew build` không xóa `gateway-…-plain.jar` cũ trong `build/libs` sau khi tắt task `jar`: `COPY build/libs/*.jar` khớp hai file. Build lại bằng `./gradlew clean build`; CI luôn build sạch |
| Image ở máy (arm64), `AOTMode=on`, cấu hình bằng env | Context lên 0,87–0,93 s; `AOTMode=off` 1,87–1,92 s (3 lần mỗi kiểu, `app.aot` 79 MB). `/readyz` UP, `/v1/me` không token 401 có `traceId`, `prometheus` 200, `docker stop` mã 143 và `Graceful shutdown complete` |
| Tên env | `GATEWAY_BACKENDS_CHANNELCONNECTOR` (dạng docs Boot: bỏ `-`) bind được; `…_CHANNEL_CONNECTOR` cũng bind được (đo). Ticket 10 dùng dạng của docs |
| CI run 47871852090 (`8773ad4`) | `check`, `dependency-graph`, `publish` xanh. `ghcr.io/hoangduoc0603/commerce-hub-gateway:8773ad4…`, manifest `sha256:9303d2654da6b5a29bd591ff3f6aa3e7add86567dd20dfeac719d2d48c64816c`: 167,2 MB nén (`workspace` 203,4 MB), 12 layer, `amd64`, UID 10001, đủ nhãn OCI; tải được không cần đăng nhập |
| Trivy, cổng chặn HIGH/CRITICAL đã có bản vá | Không chặn. Code scanning mở 73 medium, 5 low (Trivy) và 1 high của CodeQL `java/spring-disabled-csrf-protection` (cùng cảnh báo `hello` đã dismiss "won't fix": API stateless chỉ nhận bearer token, ADR-0011) |

## Kết quả review (2026-12-07)

`code-review` mức high trên `13f87df..8773ad4`, 7 điểm. Sửa ở commit `7fd09b8`; `./gradlew clean build` 60/60 xanh, `repo-audit.sh` tất cả PASS trước push. CI run 47872754359 (`7fd09b8`) xanh: `check`, `dependency-graph`, `publish`; image `sha256:10c3c1d5…`, 167,2 MB nén.

| Điểm | Xử lý |
|---|---|
| Connect timeout có thể ra 502 thay vì 504 nếu JDK bọc `HttpConnectTimeoutException` | Không cần sửa: đo bằng tay qua gateway, đích treo `10.255.255.1`, `connect-timeout=500ms`: 504 sau 718 ms, `cause=HttpConnectTimeoutException` (JDK đặt nó làm cause trực tiếp). Ghi ở `api-gateway.md` mục "Giới hạn đã biết" |
| Client ngắt kết nối lúc gửi body cũng ra 502 và WARN "Upstream call failed" | Bỏ qua ở G1: client đã đi, chỉ metric 5xx lệch; ghi vào `api-gateway.md` |
| Body stream quá 10 s bị cắt sau khi đã trả 200 (read-timeout của JDK là hạn tổng) | Bỏ qua ở G1: API là JSON nhỏ; ghi vào `api-gateway.md`, xét lại khi có API body lớn |
| Tải JWKS không có timeout (decoder dùng `RestTemplate` mặc định, có từ `hello`) | Có từ trước, ảnh hưởng mọi service: tách thành việc riêng, không sửa riêng gateway |
| Comment `SecurityConfig` nói về profile `migrate` và `MigrateProfileTests` mà gateway không có | Sửa comment |
| `TracePropagationTests`, `TracingExportTests` chờ span bằng vòng `Thread.sleep` (spec G1: Awaitility) | Sửa sang `await().atMost(5 s).until(...)` |
| Convention làm `management.observations.http.client.requests.name` mất tác dụng | Ghi rõ trong comment là cố ý giữ tên mặc định |

## Bài học

- API gateway chỉ làm việc chung: kiểm JWT để chặn rác sớm, còn quyết định quyền nằm ở service (ADR-0008); không retry vì gateway không biết request nào an toàn để gửi lại, và retry ở nhiều tầng nhân tải lên đúng service đang quá tải. Test chứng minh bằng cách đếm: backend chỉ nhận 1 request trong 2 s sau 504.
- Mặc định của framework phải đo, không đoán: Gateway MVC trả 500 cho lỗi gọi backend (không phải 502/504), lan truyền `traceparent` đã đúng sẵn, nhưng span CLIENT mặc định ghi cả query, tức số điện thoại người mua lên Tempo (N11). Cả ba chỉ lộ ra khi viết test trước.
- Classpath quyết định hành vi: thêm `httpclient5` hay `wiremock-spring-boot` (kéo Jetty) là đổi HTTP client của gateway, kéo theo ngữ nghĩa timeout và retry. Chốt `factory: jdk` và dùng `wiremock-standalone`.
- Chỗ đã vấp: Claude chép đè `application.yaml` chủ repo đang sửa dở ở bước 3 vì không đọc diff trước khi ghi; test viết sai hai lần (`uri(String)` mã hóa lại `%`, giả định cờ `traceparent` là `01`).
- Câu chuyện phỏng vấn: "Gateway của tôi trả 500 khi service chậm và ghi query tìm kiếm vào trace. Tôi viết test với backend giả chậm 1,5 s và query chứa số điện thoại, đổi lỗi kết nối thành 502/504 có traceId, bỏ query khỏi span bằng một ObservationConvention, và chứng minh không retry bằng cách đếm request ở backend."
