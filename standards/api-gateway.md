# Chuẩn: API gateway (Spring Cloud Gateway Server MVC)

Artifact **mức đầy đủ** (CLAUDE.md, mục Chuẩn production): code service `gateway`. File này nói phần **định tuyến, chuyển request và gọi backend**. Phần chung với mọi service nằm ở chuẩn khác: JWT ở [`keycloak.md`](keycloak.md) mục "Resource server", Problem Details ở [`rest-api.md`](rest-api.md), Actuator và shutdown ở [`zero-downtime.md`](zero-downtime.md), trace và log ở [`observability.md`](observability.md).

- Ngày tra: 2026-12-07 (ticket [G1-09](../.scratch/g1-core-sync/issues/09-gateway.md) bước 3).
- Phiên bản áp dụng: Spring Cloud 2026.0.0 (Gateway 5.1.0), Spring Boot 4.2.0, Java 25. Chỗ ghi "mã nguồn" là đọc `spring-cloud-gateway-server-webmvc-5.1.0-sources.jar` trên Maven Central: docs không nói điều đó.
- Dấu `[x]`: `gateway` đã đạt và có test (ghi tên test). Chưa tick: chưa làm (bước 3–5 của G1-09) hoặc hoãn. Test đã viết trước code, nên tên test có sẵn ở cả mục chưa tick.
- Phạm vi: repo `services/gateway`. Gateway chỉ nhận request từ BFF `seller-web` trong cụm (ClusterIP, spec G1 story 108).

## Checklist

### Gateway chỉ làm việc chung

- [x] Gateway kiểm JWT (chữ ký, `iss`, `aud`, `exp`) và định tuyến theo tiền tố. **Không** kiểm Member, Role, Scope: service tự kiểm bằng bản sao Member ([ADR-0008](../adr/0008-keycloak-authn-only-members-replicated-via-kafka.md)), và vẫn tự kiểm JWT lần nữa. Gateway không thêm header danh tính nào cho service tin. Test: `JwtAuthenticationTests`, `RoutingTests.BR04_requestWithoutTokenNeverReachesBackend`.
- [x] Không rate limit (G3), không gom dữ liệu nhiều service (trình duyệt tự gom, spec G1 mục REST), không đổi body.

### Bảng route

- [x] Bảng tiền tố → backend nằm trong `application.yaml` của repo (`spring.cloud.gateway.server.webmvc.routes`). Địa chỉ backend lấy từ `gateway.backends.<service>` (env `GATEWAY_BACKENDS_<SERVICE>` trong values `gitops`), **không có mặc định**: thiếu thì gateway không khởi động. Lý do chọn: [ticket 09 Q1](../.scratch/g1-core-sync/issues/09-gateway.md#quyết-định). Test: `RoutingTests.prefixRoutesToItsBackend` chạy trên đúng bảng thật.
- [x] Predicate `Path=/v1/<tài nguyên>/**`. `PathPattern` cho `/**` khớp 0 hoặc nhiều đoạn, nên `/v1/me/**` khớp cả `/v1/me` nhưng không khớp `/v1/meow`. Không dùng `/v1/**` gom mọi thứ về một service. [Gateway MVC – Path predicate](https://docs.spring.io/spring-cloud-gateway/reference/spring-cloud-gateway-server-webmvc/gateway-request-predicates.html), [PathPattern](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/util/pattern/PathPattern.html)
- [x] Path không khớp tiền tố nào thì trả 404 Problem Details của chính gateway, không backend nào nhận request. Test: `RoutingTests.unknownPathIs404AndReachesNoBackend`.
- [x] Actuator không bao giờ bị định tuyến: Actuator ở cổng quản trị 8081, route chỉ có ở cổng chính 8080, không có route nào cho `/actuator/**`. Test: `ActuatorPortTests`, `RoutingTests.unknownPathIs404AndReachesNoBackend` (`/actuator/health`).

### Chuyển request nguyên vẹn

- [x] Path, query, body, `Authorization`, `X-Workspace-Id`, `Idempotency-Key`, `If-Match`, `Content-Type` tới backend nguyên văn. Không dùng `StripPrefix` hay `RewritePath`: đường dẫn công khai trùng đường dẫn của service (rest-api.md: "không chứa tên service"). Mã nguồn: `ProxyExchangeHandlerFunction` lấy path từ request gốc, chỉ thay scheme, host, port bằng `uri` của route; phần path của `uri` bị bỏ qua. Query được giải mã rồi mã hóa lại theo UTF-8 (`MvcUtils.encodeQueryParams`): backend Spring đọc ra cùng giá trị. Test: `RoutingTests.getKeepsPathQueryAndHeaders`, `postKeepsBodyAndCommandHeaders`.
- [x] Response của backend (status, header, body) trả nguyên về client, kể cả lỗi 4xx/5xx: gateway không bọc lỗi của service thành Problem Details của nó. Test: `RoutingTests.backendErrorIsReturnedUnchanged`.
- [x] Header hop-by-hop (`Connection`, `Keep-Alive`, `TE`, `Trailer`, `Transfer-Encoding`, `Upgrade`, `Proxy-*`) bị bỏ theo mặc định. [Gateway MVC – HttpHeadersFilters](https://docs.spring.io/spring-cloud-gateway/reference/spring-cloud-gateway-server-webmvc/httpheadersfilters.html)
- [x] **Không đặt** `spring.cloud.gateway.server.webmvc.trusted-proxies`. Khi không đặt, gateway xóa `Forwarded` và `X-Forwarded-*` do client gửi (`RemoveForwardedRequestHeadersFilter`, `RemoveXForwardedRequestHeadersFilter` trong `GatewayServerMvcAutoConfiguration`), nên client không giả được IP hay host gốc. G1 không service nào cần IP người dùng. Test: `RoutingTests.clientSuppliedForwardedHeadersAreDropped`.
- [x] Không giữ `Host` của client (mặc định, mã nguồn `ProxyExchangeHandlerFunction`): backend nhận `Host` của chính nó.

### Gọi backend

- [x] Không follow redirect. Gateway MVC tự đặt `spring.http.clients.redirects=dont-follow` nếu chưa ai đặt (mã nguồn `GatewayHttpClientEnvironmentPostProcessor`). Không đặt lại property này: follow redirect ở gateway sẽ đi theo `Location` do backend chọn, kể cả ra ngoài cụm. Test: `UpstreamFailureTests.redirectFromBackendIsReturnedNotFollowed`.
- [x] HTTP client là JDK `HttpClient`, chọn tường minh bằng `spring.http.clients.imperative.factory: jdk` (bước 4). Không chọn thì Boot và Gateway tự dò theo classpath, ưu tiên Apache HttpClient 5, Jetty, Reactor Netty trước JDK (mã nguồn `GatewayHttpClientEnvironmentPostProcessor`). Một thư viện kéo theo `httpclient5` là đủ đổi client mà không ai biết, và Apache HttpClient có chiến lược retry mặc định riêng. Test không được đưa client khác lên classpath: dùng `wiremock-standalone` (Jetty đã shade sang `wiremock.org.eclipse.jetty`).
- [x] Timeout connect 2 s, read 10 s qua `spring.http.clients.connect-timeout`, `read-timeout` (Boot `HttpClientsProperties`). Quá timeout trả 504 Problem Details, không kết nối được trả 502 ([ticket 09 Q2](../.scratch/g1-core-sync/issues/09-gateway.md#quyết-định)). Mặc định: proxy (`RestClientProxyExchange`) để `RestClient` bọc `IOException` thành `ResourceAccessException` và ném ra; không có handler riêng thì `handleUnexpected` trả 500 (đo ở test đỏ bước 4). Handler xét `getCause()`: `HttpTimeoutException` (gồm lớp con `HttpConnectTimeoutException`) là 504, còn lại là 502. Với JDK client, Spring áp `read-timeout` là hạn **tổng** từ lúc gửi tới lúc đọc xong body (mã nguồn `JdkClientHttpRequest.TimeoutHandler`, Spring Framework 7.1.0), không phải thời gian im lặng giữa hai gói. Connect timeout kiểm giá trị bằng `HttpClientSettingsTests`; hành vi đo bằng tay (mục "Giới hạn đã biết"), không có trong bộ test. Test: `UpstreamFailureTests`.
- [x] Không retry, không circuit breaker (spec G1 story 107): không khai filter `Retry`, và JDK client không tự gửi lại khi timeout. Test: `UpstreamFailureTests.slowBackendReturns504ProblemAndIsCalledOnlyOnce` (backend chỉ nhận một request trong 2 s sau 504).
- [x] `traceparent` tới backend đúng một lần, trỏ vào span CLIENT của gateway, cùng trace với BFF. Đạt từ mặc định: proxy chép mọi header của client (kể cả `traceparent` của BFF) rồi observation của `RestClient` (proxy là `RestClientProxyExchange` dựng từ `RestClient.Builder` của Boot) **ghi đè** bằng `traceparent` của span CLIENT (đo 2026-12-07). Trace bắt đầu ở gateway mang cờ `03` (sampled + random trace ID, W3C Trace Context level 2). Test: `TracePropagationTests.N12_*`.
- [x] Span CLIENT không mang query: `http.url` mặc định của `DefaultClientRequestObservationConvention.requestUri` là URI đầy đủ, nên query của client (tìm đơn theo số điện thoại) lên Tempo (đo 2026-12-07, vi phạm N11). Bean `ClientRequestObservationConvention` riêng bỏ query; Boot dùng bean này cho mọi `RestClient` dựng từ builder của nó. Span SERVER không bị (`getRequestURI()` không có query); message của `ResourceAccessException` cũng tự cắt query (`DefaultRestClient.createResourceAccessException`). Test: `TracePropagationTests.N11_*`.

### Giới hạn đã biết (review G1-09, 2026-12-07)

- `read-timeout` là hạn tổng tới lúc đọc xong body. Backend trả header kịp rồi stream body quá 10 s thì gateway đã gửi 200, stream bị cắt và client nhận body cụt, không có 504. API G1 là JSON nhỏ; xét lại khi có API trả body lớn (xuất file).
- Client ngắt kết nối giữa lúc gửi body cũng thành `ResourceAccessException` (proxy đọc servlet input stream bên trong lời gọi `RestClient`): ra 502 và WARN "Upstream call failed" dù backend không lỗi. Client đã đi nên response không tới ai; chỉ metric 5xx bị lệch. Xét lại khi alert theo tỉ lệ 5xx của gateway kêu nhầm.
- Connect timeout đã đo bằng tay (2026-12-07, macOS, đích `10.255.255.1` treo ở bước bắt tay TCP, `connect-timeout=500ms`): 504 sau 718 ms, `cause=HttpConnectTimeoutException`. Không đưa vào bộ test vì đích treo có thể hành xử khác trên runner CI.

## Lựa chọn và phương án đã loại

| Quyết định | Chọn | Loại | Lý do | Nguồn |
|---|---|---|---|---|
| Biến thể gateway | Gateway Server MVC (Servlet, virtual thread) | Gateway Server WebFlux | Cùng stack với mọi service (Security servlet, MockMvc, code chép từ `hello`); virtual thread làm chờ I/O rẻ | [Gateway Server MVC](https://docs.spring.io/spring-cloud-gateway/reference/spring-cloud-gateway-server-webmvc.html) |
| Cách khai route | YAML properties | Java DSL (`RouterFunction` bean) | Bảng route đọc được như một bảng, không cần biên dịch để xem; đủ cho tiền tố và `uri` | [Gateway MVC – Path predicate](https://docs.spring.io/spring-cloud-gateway/reference/spring-cloud-gateway-server-webmvc/gateway-request-predicates.html) |
| Nơi giữ bảng route | Repo `gateway`, địa chỉ từ env | Toàn bộ route trong values `gitops` | Test kiểm đúng bảng thật | [ticket 09 Q1](../.scratch/g1-core-sync/issues/09-gateway.md#quyết-định) |
| Backend giả trong test | WireMock 3.13.2 standalone, mỗi backend một instance | `wiremock-spring-boot` 4.4.3; một WireMock chung | Bản tích hợp kéo `wiremock-jetty12` và Jetty 12.1.6 lên classpath test, làm đổi HTTP client; một instance chung không chứng minh được request tới đúng backend | Maven Central POM `wiremock-spring-boot-4.4.3` (tra 2026-12-07) |

## Bằng chứng cần có

| Số đo | Lệnh | Tiêu chí |
|---|---|---|
| Định tuyến và chuyển nguyên vẹn | `./gradlew test --tests '*RoutingTests'` | Xanh |
| Không có client HTTP khác trên classpath | `./gradlew dependencies --configuration runtimeClasspath \| grep -E 'httpclient5\|jetty-client\|reactor-netty'` | Rỗng |
| Timeout và mã trả | Bước 4 của G1-09 | 504 và 502 Problem Details, backend nhận 1 request |
| Từ trong cụm qua gateway tới `workspace` | Ticket 10 | `GET /v1/me` với token thật trả 200 |

## Nguồn

- [Spring Cloud Gateway Server MVC](https://docs.spring.io/spring-cloud-gateway/reference/spring-cloud-gateway-server-webmvc.html): Request Predicates, HttpHeadersFilters, Retry (tra 2026-12-07)
- Mã nguồn `spring-cloud-gateway-server-webmvc` 5.1.0 (sources jar trên Maven Central): `GatewayServerMvcAutoConfiguration`, `ProxyExchangeHandlerFunction`, `RestClientProxyExchange`, `ClientHttpRequestFactoryProxyExchange`, `MvcUtils` (đọc 2026-12-07)
- [Spring Boot – Calling REST services, HTTP client](https://docs.spring.io/spring-boot/reference/io/rest-client.html) (`spring.http.clients.*`)
- [start.spring.io `/actuator/info`](https://start.spring.io/actuator/info): train Spring Cloud cho Boot 4.2.x (tra 2026-12-06)
