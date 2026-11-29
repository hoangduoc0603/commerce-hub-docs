# 15: Kafka KRaft trên Strimzi

Status: ready-for-human
Thay bởi: [G1-01](../../g1-core-sync/issues/01-kafka-lab.md) (2026-11-29, bỏ mTLS, ACL, Drain Cleaner theo rà phạm vi G1)
Hoãn tới: G1 (quyết định 2026-11-15, spec G0 mục "Sửa phạm vi 2026-11-15")
Lý do: G0 không có producer hay consumer nào; làm khi service G1 đầu tiên phát event (nguyên tắc "hạ tầng làm khi code cần tới", mục "Thứ tự làm" của spec).
Blocked by: 03
Repos: gitops, docs
Spec: [G0](../spec.md)

## Mô tả

Strimzi 1.3.1 chạy Kafka 4.3.2 KRaft 3 node dual-role, mỗi broker 1 Gi với heap 512m, `default.replication.factor: 3`, `min.insync.replicas: 2`. Listener nội bộ bắt xác thực ngay từ G0 (theo mục "Bảo mật" của [kafka.md](../../../standards/kafka.md)). Entity Operator có limit. Có Strimzi Drain Cleaner. Chưa có topic nghiệp vụ; topic `perf` chỉ tạo tạm để đo.

## Mục tiêu học

- Độ bền của Kafka: `acks=all`, ISR, `min.insync.replicas`, và KRaft quorum.

## Tiêu chí nghiệm thu

- [ ] CR `Kafka` `Ready=True`; `kafka-metadata-quorum.sh describe --status` có 3 voter, 1 leader, lag 0.
- [ ] `kafka-producer-perf-test` 2 triệu record với `acks=all`, xóa một broker giữa chừng: 0 lỗi gửi, đọc lại đủ số đã ack, `UnderReplicatedPartitions` về 0.
- [ ] Tắt 2 broker, gửi với `acks=all`: producer nhận `NotEnoughReplicas`.
- [ ] Client không có credential không kết nối được listener nội bộ.
- [ ] `kubectl drain` một node: Drain Cleaner giữ ISR; ghi thời gian.
- [ ] Topic `perf` đã xóa sau khi đo; kết quả vào `docs/experiments/`.

## Chuyển từ G0-34

Ghi 2026-11-29 ([bản ghi G0 mục 12](../../../experiments/2026-11-g0.md#12-đóng-g0-cổng-ra-ram-toàn-cụm-rss-của-hello)). Hai việc phải xong **trước khi dựng broker**:

- ~~Chốt giữ hay sửa [ADR-0004](../../../adr/0004-single-instance-by-default-on-homelab.md). Hạ tầng G0 cộng phần dự kiến của G1 (Kafka lấy theo ngân sách 3 968 MiB) thiếu khoảng 2,3 GiB theo working set, 0,4 GiB nếu bỏ page cache. Lệch chính: `kube-apiserver` 2,1 GiB thay vì 700 MiB; Strimzi thêm CRD nên phần này còn tăng, đo lại apiserver sau khi cài operator.~~ **Xong 2026-11-29:** giữ ADR-0004, sửa con số và cách tính ([bản ghi G0 mục 13](../../../experiments/2026-11-g0.md#13-rà-ram-và-đặt-lại-limit-2026-11-29)); Kafka giữ 3 broker × 1 Gi, dự kiến G1 dư khoảng 330 MiB. Sau khi Kafka lên: chạy `gitops/scripts/memory-audit.sh` và ghi đỉnh của broker, Strimzi operator, Entity Operator, apiserver (Strimzi thêm CRD).
- Scheduler không thấy RAM của apiserver và etcd trên `k8s-cp`: pod trên node đó khai 2 644 Mi request nhưng node dùng 5 665 MiB working set, chỉ còn 2 681 MiB available. Một broker 1 Gi có thể bị xếp vào đó. Xử lý bằng request cho static pod (`kubeadm` patches) hoặc `kubeReserved`, hoặc anti-affinity broker khỏi `k8s-cp`. **2026-11-29:** `systemReserved` 640 Mi đã đặt trên cả 3 node ([homelab](../../../../platform/docs/homelab-hyperv.md) mục 7.6). `kubeReserved` 3 Gi trên `k8s-cp` đã thử và gỡ vì ép cgroup `kubepods` chứa cả static pod, node vào `MemoryPressure` ([bản ghi G0 mục 13](../../../experiments/2026-11-g0.md#13-rà-ram-và-đặt-lại-limit-2026-11-29)). **Xong 2026-11-29:** memory request (không limit) cho static pod trên `k8s-cp`: apiserver 2 560, etcd 256, controller-manager 192, scheduler 64 Mi, giữ qua nâng cấp bằng patch kubeadm (đặt 2026-11-29, [homelab](../../../../platform/docs/homelab-hyperv.md) mục 7.7). Request của node `k8s-cp` 5 216 / 7 200 Mi (72%): broker 1 Gi vẫn có thể xếp vào nếu còn chỗ, nhưng scheduler giờ thấy đúng phần đã dùng.

