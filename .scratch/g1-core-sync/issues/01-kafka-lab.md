# 01: Kafka trên lab và compose, kiểm toán RAM

Status: resolved
Blocked by: — (có thể bắt đầu ngay)
Repos: gitops, platform, docs
Spec: [G1](../spec.md), mục "Kafka" và story 1–6, 116–117
Thay cho: [G0-15](../../g0-platform/issues/15-kafka-strimzi.md) (bỏ mTLS, ACL, Drain Cleaner theo rà phạm vi 2026-11-29)

## Mô tả

Dựng Kafka cho G1 bằng Strimzi 1.3.1: Kafka 4.3.2 KRaft 3 node dual-role, mỗi broker 1 Gi với heap 512m, `default.replication.factor: 3`. Listener nội bộ không xác thực, chỉ trong cụm (lệch có chủ đích, ghi trong [kafka.md](../../../standards/kafka.md)). Entity Operator có limit. Chưa có topic nghiệp vụ; mỗi service tự khai `KafkaTopic` trong ticket `gitops` của nó, và `min.insync.replicas: "2"` đặt trong từng `KafkaTopic` (từ Kafka 4.1 có ELR, giá trị mức broker bị bỏ qua).

Compose trên Mac (`platform/compose`) có Kafka 1 broker KRaft plaintext. Một script tạo topic từ mọi CR `KafkaTopic` trong `gitops`, để lab và Mac lấy cấu hình topic từ cùng một nguồn.

Sau khi Kafka lên, chạy `gitops/scripts/memory-audit.sh` và so với bảng "Ngân sách G1" của ADR-0004.

## Tiêu chí nghiệm thu

- [x] CR `Kafka` `Ready=True`; `kafka-metadata-quorum.sh describe --status` có 3 voter, 1 leader, lag 0.
- [x] Topic `perf` tạm (`min.insync.replicas: "2"`): `kafka-producer-perf-test` 2 triệu record với `acks=all`, xóa một broker giữa chừng: 0 lỗi gửi, đọc lại đủ số đã ack, `UnderReplicatedPartitions` về 0.
- [x] Tắt 2 broker, gửi với `acks=all`: producer nhận `NotEnoughReplicas`.
- [x] Topic `perf` đã xóa; kết quả vào bản ghi thí nghiệm G1 trong `docs/experiments/`.
- [x] Compose: Kafka 1 broker lên, script tạo topic từ CR `KafkaTopic` chạy idempotent (chạy lại không lỗi).
- [x] Kiểm toán RAM sau Kafka: ghi đỉnh của broker, Strimzi operator, Entity Operator, `kube-apiserver` (Strimzi thêm CRD). Lệch quá 1 GiB so với bảng G1 thì mở lại ADR-0004.
- [x] `kafka.md`: tick các mục đã đạt, ghi lệch listener không xác thực kèm rủi ro.

## Ghi chú thực hiện (2026-11-29)

Số đo và kết luận ở [bản ghi G1 mục 1](../../../experiments/2026-11-g1.md#1-kafka-trên-lab-độ-bền-acksall-min-isr-ram-sau-kafka).

- **gitops** (`cd915a3`, `e9a043c`, `7b5d5e6`, `feeb327`): app `strimzi` (wave 6, chart OCI `quay.io/strimzi-helm/strimzi-kafka-operator` 1.3.1, image ghim digest, CRD vendor từ asset release có `Prune=false,Delete=false`, `STRIMZI_POD_SECURITY_PROVIDER_CLASS=restricted`), app `kafka` (wave 7, CR `Kafka` `main` + `KafkaNodePool` `dual-role`). Namespace `kafka` PSA `restricted`, chứa cả operator và cụm. Bootstrap trong cụm: `main-kafka-bootstrap.kafka.svc:9092`.
- **Quyết định nhỏ**: không bật User Operator (G1 không có `KafkaUser`, bớt 256 Mi); image broker ghim ở `spec.kafka.image` của CR, không qua value `kafka.image.digest` của chart (value đó gán cùng digest cho mọi bản Kafka). `delete.topic.enable` tạm `true` ở commit đầu để xóa `perf`, commit sau đặt `false`.
- **Cho ticket gitops của service (G1-06 trở đi)**: Topic Operator chỉ theo dõi namespace `kafka`, nên `KafkaTopic` của service phải có đích namespace `kafka`, mà project `commerce` không deploy được vào đó. Cách đưa lên (file trong app `kafka` hay mở project) chốt ở G1-06.
- **Cho code producer**: producer idempotent mặc định gặp thiếu ISR thì callback chỉ thấy `TimeoutException` sau `delivery.timeout.ms`, `NOT_ENOUGH_REPLICAS` chỉ có trong log WARN. Coi mọi lỗi gửi là chưa ghi.
- **platform**: compose đã có Kafka 1 broker và init topic từ G0-32; chỉ sửa comment và README cho đúng trạng thái lab G1 (listener lab cũng chưa xác thực). Kiểm idempotent bằng 2 `KafkaTopic` thử.
- **Chưa làm** (ngoài tiêu chí của ticket): metric broker, Kafka Exporter, alert `UnderReplicatedPartitions` (kafka.md mục "Giám sát"); dòng RAM "sau 24 giờ tải nền" của kafka.md mới đo ngay sau khi lên.

