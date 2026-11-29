# 34: Cổng ADR-0004 và đóng G0

Status: resolved
Blocked by: 29, 30, 32 (bỏ 16, 20 ngày 2026-11-15: Kafka, Apicurio, contract Avro sang đầu G1, spec G0 mục "Sửa phạm vi 2026-11-15")
Repos: docs, gitops
Spec: [G0](../spec.md)

## Mô tả

Đóng G0 bằng kiểm cổng, số đo và tài liệu. Kiểm tay từng điều kiện của mục "Cổng ra khỏi G0" trong spec. Đo **một lần** `kubectl top` toàn cụm khi hạ tầng G0 cộng `hello` đang chạy, so với bảng của [ADR-0004](../../../adr/0004-single-instance-by-default-on-homelab.md) và phần dự kiến cho G1; đo RSS của `hello` ở `MaxRAMPercentage=60`. Thiếu quá 1 GiB so với ngân sách G1 thì sửa ADR-0004 trước khi viết spec G1. Viết bản ghi thí nghiệm tổng của G0 (giả thuyết, cách đo, số đo, kết luận), arc42 mục 7, runbook còn thiếu, và cập nhật `docs/standards/`. Ghi rằng Deployment `hello` sẽ gỡ khỏi `gitops` khi service G1 đầu tiên lên lab.

Ghi chú về cạnh chặn: thêm 29 và 30 vì trước đây ticket này nhận chúng gián tiếp qua 31 và 33.

## Mục tiêu học

- Lập kế hoạch dung lượng bằng số đo thật, và khi nào số đo buộc phải sửa một quyết định.

## Thu hẹp 2026-11-15

Theo quyết định D9, D10 (spec G0 mục "Sửa phạm vi 2026-11-15").

- Giữ: cổng ra khỏi G0 theo danh sách mới, đo một lần `kubectl top` và RSS `hello` so với ADR-0004, tài liệu đóng G0.
- Đổi: cổng không còn chờ ticket 09, 31, 33. Hành vi trước đây smoke e2e kiểm thì nay kiểm tay.
- Hoãn tới G7: bản đo sau 24 giờ chạy tải nền; các điểm **chưa xác minh** ngoài danh sách phải đóng ở G0 (attestation, k6 trên macOS đọc root trong Keychain, giới hạn 360 phút của `timeout-minutes`, và phần còn lại của danh sách cũ trong spec).

Tiêu chí hoãn tới G7:

- `kubectl top pod -A` sau 24 giờ chạy tải nền, theo nhóm của bảng ngân sách; không pod nào OOMKilled trong 24 giờ.
- Các điểm **chưa xác minh** hoãn ở trên đã có kết quả trong `docs/standards/`.

## Tiêu chí nghiệm thu

- [x] Cổng, kiểm tay và ghi bằng chứng vào bản ghi thí nghiệm G0:
  - [x] Merge vào `hello` → CI push image lên GHCR → commit trong `gitops` → app `Synced/Healthy`.
  - [x] Qua `https://hello.lab.internal`: không token trả 401 Problem Details; token client credentials của realm `commerce-hub` tạo được lời chào.
  - [x] Request đó có trace trên Tempo (span HTTP server và span DB), log trên Loki, metric và dashboard "Service overview" có dữ liệu.
  - ~~Kafka 3 broker và Apicurio `Ready`; pipeline Avro của `contracts` chặn thay đổi phá vỡ (bằng chứng từ ticket 20).~~ Sang đầu G1 cùng ticket 15, 16, 20. (Sửa 2026-11-24, [ADR-0019](../../../adr/0019-no-contracts-repo.md): ticket 16 và 20 bỏ; đầu G1 chỉ còn Kafka, ticket 15.)
  - [x] Vòng dev bằng `platform/compose` chạy được (bằng chứng từ ticket 32).
- [x] `kubectl top pod -A` đo một lần, theo nhóm của bảng ngân sách; không pod nào OOMKilled lúc đo.
- [x] RSS của `hello` dưới 90% limit (NMT summary); chốt `MaxRAMPercentage` cho G1.
- [x] Ghi số đo so với bảng ADR-0004, nói rõ thiếu Kafka. Quyết định giữ hay sửa ADR-0004 dời tới lúc Kafka lên ở đầu G1 (sửa 2026-11-15).
- [x] Các điểm **chưa xác minh** phải đóng ở G0 đã có kết quả trong `docs/standards/` (đã xác minh, hoặc lệch chuẩn có lý do): RSS `hello` (ticket này); span JDBC với Spring Boot 4.1 (30); ~~`nullif` với `''` (25)~~ sang G1 cùng ticket 25 (2026-11-15); đọc package GitHub Packages chéo repo bằng `GITHUB_TOKEN` (19); chart monolithic của Tempo (14); package GHCR của repo public có tự public không (17, [ADR-0017](../../../adr/0017-images-and-charts-on-ghcr.md)). UI Apicurio tắt được không (16) sang G1.
- [x] arc42 mục 7 (deployment view) và mục 9 cập nhật; runbook bootstrap, khóa sealing, thêm service, admin realm đầy đủ.
- [x] Bản ghi thí nghiệm G0 trong `docs/experiments/` link tới các bản ghi theo chủ đề.
- [x] Dòng "Phase hiện tại" trong CLAUDE.md và ma trận truy vết phản ánh G0 xong.

## Chuyển từ G0-05

- RAM lúc rảnh (2026-11-14): controller Envoy Gateway 56/256 Mi, Envoy 21/128 Mi, **shutdown-manager 23/32 Mi** (đã thêm `GOMEMLIMIT` 28MiB). Đo lại trong lần đo `kubectl top` của ticket này (theo dõi 24 giờ sang G7); nếu shutdown-manager OOMKilled thì nâng limit và sửa bảng ADR-0004.

## Chuyển từ G0-10

- Dòng "Tài nguyên" trong bảng "Bằng chứng cần có" của `keycloak.md` thuộc G0 (spec G0, mục Testing) nhưng G0-10 chưa đo: `kubectl top pod -n keycloak` khi chạy k6 đăng nhập 5 lượt/s trong 10 phút. Đạt khi không OOMKilled, ghi RAM và CPU thật, so với sizing (1 vCPU cho khoảng 15 lượt đăng nhập mật khẩu/s); kiểm `http-max-queued-requests=100` (giá trị khởi đầu) có trả 503 khi quá tải không.
- RAM lúc rảnh (2026-11-27, [bản ghi G0-10](../../../experiments/2026-11-g0-10-keycloak.md)): `keycloak-0` 508–591 Mi trên request = limit 1 536 Mi; operator 205–226 Mi trên 450 Mi. Bảng RAM của ADR-0004 ghi "Keycloak 1 instance + operator ~2 GB"; request thật là 1 986 Mi.

## Chuyển từ G0-11

- Mailpit chưa cài trên `gw` (2026-11-27 chỉ có dnsmasq; `platform/docs/homelab-hyperv.md` mục 8.9 mô tả cách cài). Chủ repo bỏ qua tiêu chí "email thử tới Mailpit, đo RAM Mailpit" ở G0-11. Story 83 (RAM của Mailpit trên `gw`) cần Mailpit chạy trước. Kiểm gửi email: `PUT /admin/realms/commerce-hub/users/{id}/execute-actions-email` với `["VERIFY_EMAIL"]` cho một user thử có email, rồi `curl -s http://10.20.0.5:8025/api/v1/messages`. Không dùng nút "Test connection" của realm bằng client service account: endpoint đó gửi tới email của admin đang đăng nhập.

## Chuyển từ G0-13

- RAM thành phần quan sát (2026-11-28, 25 phút sau reboot, [bản ghi G0 mục 10](../../../experiments/2026-11-g0.md)): tổng limit `observability` **2 256 Mi** so với 1 872 Mi trong bảng ticket kiến trúc 04. Lệch chính: Grafana 13 và hai sidecar 640 Mi thay vì 320 (224 + 2 × 48 OOMKilled lúc khởi động); hai config-reloader × 32 Mi không có trong bảng. Prometheus 693/1 024 Mi working set ở 96 293 series. Đo lại sau 24 giờ chạy nền rồi mới chốt ADR-0004. Phương án bớt 128 Mi: tắt sidecar datasources, khai datasource bằng file provisioning.
- cainjector của cert-manager: 15–16 Mi sau khi tắt theo dõi CRD, APIService (trước đó 58/64 Mi và một lần SIGKILL khi áp CRD của Prometheus Operator).
- Metric của etcd, scheduler, controller-manager, kube-proxy tắt (kubeadm nghe 127.0.0.1): Hoãn tới G7, nằm ngoài GitOps (static pod manifest, ConfigMap kube-proxy).

## Chuyển từ G0-14

- RAM (2026-11-28, tải 3 phút: 150 span/s, 450 dòng log/s, [bản ghi G0 mục 11](../../../experiments/2026-11-g0.md)): đỉnh Collector 110/192 Mi, Loki 151/512, Tempo 418/512 (heap về 91 MB sau 4 phút; tải G1 có thể vượt 512). 0 restart, 0 OOMKilled cho cả năm pod.
- Grafana 384 Mi bị OOMKilled 5 lần trong 6 giờ chạy rỗi (RSS 260–370 Mi): G0-14 nâng 512 Mi, GOMEMLIMIT 460 MiB (gitops `e9ceb63`). Pod Grafana và hai sidecar nay 768 Mi so với ngân sách 320.
- Tổng limit `observability` **3 984 Mi** so với khoảng 3 482 của ticket kiến trúc 04. Đo 24 giờ trước khi chốt ADR-0004; cân nhắc giới hạn ingest hoặc sampling cho Tempo ở tải G1.

## Ghi chú thực hiện (2026-11-29)

Làm bằng `/implement` (Claude tự đo trên lab và viết tài liệu). Số đo đầy đủ ở [bản ghi G0 mục 12](../../../experiments/2026-11-g0.md#12-đóng-g0-cổng-ra-ram-toàn-cụm-rss-của-hello); đo 2026-11-28 18:19–18:40 UTC, khoảng 16 giờ sau lần khởi động lại lab.

**Cổng (tiêu chí 1):** dùng lần deploy thật của PR #14 repo `hello` (Spring Boot 4.2.0): merge 18:19:33 → CI xanh → bot commit `gitops` `cdbdbd8` 18:24:09 → `svc-hello` `Synced/Healthy` khoảng 18:27:10 (7,5 phút, trong đó Argo CD chờ poll 2 phút 40 giây). Không token → `401 application/problem+json` có `traceId`; token `smoke-test` → `201`. Trace `12ed930f5d20f9e0ff1b640f879e5030` có span SERVER và span `INSERT greeting SELECT`; log "Greeting created" trên Loki cùng `trace_id`; 17/18 truy vấn của "Service overview" có dữ liệu (truy vấn 5xx rỗng đúng). Vòng dev compose: bằng chứng của ticket 32.

**RSS (tiêu chí 3):** pod bản sao tạm `hello-nmt-g0-34` có `-XX:NativeMemoryTracking=summary`, đọc bằng ephemeral container JDK, k6 50 req/s trong 240 s qua `port-forward`: 0 lỗi, RSS đỉnh 303 MiB = **59%** limit, NMT committed 247 MB, heap 76 trên trần 308 MiB, Serial GC. Phần ngoài heap 227 MiB nên ở 60% heap đầy sẽ vượt limit. **Chốt `MaxRAMPercentage=50` cho G1**, áp luôn vào values lab của `hello` (gitops). 50 là số tính (256 + 227 = 483 MiB), chưa đo trực tiếp. Pod tạm đã xóa sau khi đo.

**RAM toàn cụm (tiêu chí 2, 4):** lúc đo không container nào đang ở trạng thái OOMKilled, nhưng lịch sử 15 giờ cho thấy:

- controller Argo CD bị OOMKilled 7 lần trong 16 giờ ở 512 Mi/`GOMEMLIMIT` 460 MiB. Đã nâng 768 Mi/690 MiB trong `gitops` (`bootstrap/argocd/resources-patch.yaml`), theo lệ của shutdown-manager (G0-05).
- shutdown-manager 25/32 Mi, đỉnh 79%, không OOMKilled: giữ nguyên.
- `kube-apiserver` 2,1 GiB so với ngân sách 700 MiB (95 CRD).
- Capacity thật 23 820 MiB, không phải 24 576.

Dự kiến G1 thiếu 2,3 GiB theo working set (0,4 GiB nếu bỏ page cache), vượt ngưỡng 1 GiB. Quyết định giữ hay sửa ADR-0004 dời tới lúc Kafka lên ở đầu G1 như tiêu chí; ADR-0004 có thêm một dòng ghi số đo. Phải xử lý cùng quyết định đó: scheduler không thấy RAM của apiserver trên `k8s-cp` (request 2 644 Mi, working set 5 665 MiB).

**Chưa xác minh (tiêu chí 5):**

- RSS `hello`: container-image.md, dòng heap theo phần trăm (lệch chuẩn ở lab: 50) và bảng bằng chứng.
- Span JDBC: observability.md đã tick, kiểm lại trên Boot 4.2.0.
- Tempo monolithic: đã đóng ở G0-14.
- Package GHCR public: ci-cd.md đã xác minh ở G0-17. gitops-argocd.md còn nhãn cũ, nay đã sửa (Argo CD không có repo secret mà vẫn kéo chart).
- `GITHUB_TOKEN` chéo repo (19) và UI Apicurio (16): không còn ([ADR-0019](../../../adr/0019-no-contracts-repo.md)).

**Tài liệu (tiêu chí 6–8):**

- [arc42 mục 7](../../../architecture/07-deployment-view.md) mới; mục 9 thêm ADR-0020 và câu hỏi ADR-0004 còn mở.
- Runbook mới: [bootstrap-cum.md](../../../runbooks/bootstrap-cum.md), [them-service.md](../../../runbooks/them-service.md). Khóa sealing ([sealing-key.md](../../../runbooks/sealing-key.md)) và admin realm ([keycloak-admin.md](../../../runbooks/keycloak-admin.md)) đã có từ G0-04, G0-11.
- Bản ghi G0 link đủ bản ghi theo chủ đề; ma trận truy vết và CLAUDE.md ghi G0 xong.
- Deployment `hello` gỡ khỏi `gitops` khi service G1 đầu tiên lên lab: ghi ở bản ghi G0, arc42 mục 7 và them-service.md bước 7.

**Chuyển đi hoặc bỏ, chưa đo:**

- Tải đăng nhập Keycloak (chuyển từ G0-10, thuộc G0 theo mục Testing của spec): **không đo** (`wontfix`, chủ repo chốt 2026-11-29). Hàng đợi và băm mật khẩu của Keycloak là vận hành sản phẩm bên thứ ba, không gắn case backend nào; `http-max-queued-requests=100` giữ là giá trị khởi đầu.
- RAM của Mailpit (story 83): **không đo, Mailpit không cài** (`wontfix`, chủ repo chốt 2026-11-29). Keycloak không gửi email nữa: SRS 1.5 bỏ xác minh email và quên mật khẩu, lời mời chấp nhận bằng link có token bí mật.
- Bản đo 24 giờ, và kiểm controller Argo CD không còn OOMKilled sau khi nâng: Hoãn tới G7.

**Commit:**

- `docs`: bản ghi, ADR-0004, standards, arc42, runbook, spec, ticket.
- `gitops` `5befd39`: limit Argo CD, `MaxRAMPercentage` của `hello`.

Ticket 15 (Kafka) và ticket kiến trúc 04 có ghi chú "Chuyển từ G0-34".

Thay đổi `gitops` chỉ có hiệu lực sau khi push. Argo CD tự áp bản vá của chính nó qua app `argocd`, còn `hello` rollout lại với heap 256 MiB.

## Kết quả review (2026-11-29)

Hai trục chạy song song bằng sub-agent (`/code-review`), trên working tree của `docs`, `gitops` và CLAUDE.md.

- **Standards**: không vi phạm cứng ngoài số liệu lệch giữa các file.
- **Spec**: mọi tiêu chí có bằng chứng; quy tắc 1 GiB xử lý đúng theo bản sửa 2026-11-15 (dời quyết định).

Đã sửa:

- Làm tròn MiB sang GiB sai (chia 1 000 thay vì 1 024): thiếu 2 364 MiB là 2,3 GiB, không phải 2,4; lệch 0,9–2,8 GiB.
- Cửa sổ OOMKilled của Argo CD là 16 giờ (02:37–18:37), không phải 15; comment trong `gitops` nói quá ("lần nào cũng chạm"), giờ ghi "đỉnh theo giờ".
- Thống nhất "heap committed 76 MiB"; ghi rõ 50% là số tính, chưa đo trực tiếp.
- observability.md bỏ nhãn "chưa đo" ở mục Ngân sách RAM; container-image.md và helm-chart.md thêm `MaxRAMPercentage=50` vào mục "Lệch chuẩn có chủ đích".
- ADR-0004: dòng số đo rút gọn, trỏ về bản ghi thay vì chép số.
- CLAUDE.md giữ số Phase SDLC ("3. Thiết kế, cho Giai đoạn 1").
- Ticket 15 và ticket kiến trúc 04 có ghi chú "Chuyển từ G0-34" (điều kiện trước khi dựng Kafka; lệch so với bảng).
- Hoãn tải đăng nhập Keycloak và RAM của Mailpit ghi là **đề xuất**, chờ chủ repo duyệt: spec chưa dời hai mục này. Sau review, chủ repo chốt bỏ cả hai (2026-11-29).
- Runbook mới ghi phiên bản và "chưa diễn tập"; sơ đồ 7.3 thêm loại và trách nhiệm cho từng hộp.

Giữ nguyên, có lý do:

- Nâng limit Argo CD trong ticket này: theo lệ shutdown-manager (G0-05). Bảng ngân sách không sửa vì quyết định ADR-0004 dời tới G1; lệch ghi ở comment ticket 04.
- Số đo chép sang vài file (values, standards): mỗi chỗ cần lý do tại chỗ theo CLAUDE.md; số gốc ở bản ghi G0 mục 12.
- "Phiên bản áp dụng" của container-image.md, observability.md vẫn ghi Boot 4.1.2: đổi cần rà toàn checklist, ngoài phạm vi; dòng bằng chứng ghi rõ đo trên 4.2.0.

## Bài học

- Một lần `kubectl top` chỉ là ảnh chụp. Phát hiện quan trọng nhất (controller Argo CD OOMKilled 7 lần) chỉ thấy qua lịch sử Prometheus (`changes` của restart, `max_over_time`), không thấy ở lúc đo. Tiêu chí "không pod nào OOMKilled lúc đo" đạt về chữ mà vẫn có lỗi.
- RSS thấp dưới tải chưa chứng minh `MaxRAMPercentage` an toàn: heap mới dùng một phần nhỏ trần. Con số đúng để chọn là phần ngoài heap đo bằng NMT, rồi trần heap + phần đó ≤ limit.
- `GOMEMLIMIT` là trần mềm. Nó cứu được trường hợp rác chưa gom, không cứu được khi dữ liệu sống vượt nó.
- Thành phần không đặt limit (apiserver) không bao giờ OOMKilled nên dễ bị bỏ quên, nhưng chiếm RAM thật và scheduler không thấy.
- Làm tròn MiB sang GiB phải chia 1 024 (review bắt được 2,4 thay vì 2,3 GiB).

