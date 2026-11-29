# 01: Kafka trên lab và compose, kiểm toán RAM

Status: ready-for-agent
Blocked by: — (có thể bắt đầu ngay)
Repos: gitops, platform, docs
Spec: [G1](../spec.md), mục "Kafka" và story 1–6, 116–117
Thay cho: [G0-15](../../g0-platform/issues/15-kafka-strimzi.md) (bỏ mTLS, ACL, Drain Cleaner theo rà phạm vi 2026-11-29)

## Mô tả

Dựng Kafka cho G1 bằng Strimzi 1.3.1: Kafka 4.3.2 KRaft 3 node dual-role, mỗi broker 1 Gi với heap 512m, `default.replication.factor: 3`. Listener nội bộ không xác thực, chỉ trong cụm (lệch có chủ đích, ghi trong [kafka.md](../../../standards/kafka.md)). Entity Operator có limit. Chưa có topic nghiệp vụ; mỗi service tự khai `KafkaTopic` trong ticket `gitops` của nó, và `min.insync.replicas: "2"` đặt trong từng `KafkaTopic` (từ Kafka 4.1 có ELR, giá trị mức broker bị bỏ qua).

Compose trên Mac (`platform/compose`) có Kafka 1 broker KRaft plaintext. Một script tạo topic từ mọi CR `KafkaTopic` trong `gitops`, để lab và Mac lấy cấu hình topic từ cùng một nguồn.

Sau khi Kafka lên, chạy `gitops/scripts/memory-audit.sh` và so với bảng "Ngân sách G1" của ADR-0004.

## Tiêu chí nghiệm thu

- [ ] CR `Kafka` `Ready=True`; `kafka-metadata-quorum.sh describe --status` có 3 voter, 1 leader, lag 0.
- [ ] Topic `perf` tạm (`min.insync.replicas: "2"`): `kafka-producer-perf-test` 2 triệu record với `acks=all`, xóa một broker giữa chừng: 0 lỗi gửi, đọc lại đủ số đã ack, `UnderReplicatedPartitions` về 0.
- [ ] Tắt 2 broker, gửi với `acks=all`: producer nhận `NotEnoughReplicas`.
- [ ] Topic `perf` đã xóa; kết quả vào bản ghi thí nghiệm G1 trong `docs/experiments/`.
- [ ] Compose: Kafka 1 broker lên, script tạo topic từ CR `KafkaTopic` chạy idempotent (chạy lại không lỗi).
- [ ] Kiểm toán RAM sau Kafka: ghi đỉnh của broker, Strimzi operator, Entity Operator, `kube-apiserver` (Strimzi thêm CRD). Lệch quá 1 GiB so với bảng G1 thì mở lại ADR-0004.
- [ ] `kafka.md`: tick các mục đã đạt, ghi lệch listener không xác thực kèm rủi ro.
