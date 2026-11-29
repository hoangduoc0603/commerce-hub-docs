# 06: `gitops` của `workspace`, gỡ `hello` khỏi lab

Status: ready-for-agent
Blocked by: 01, 03
Repos: gitops, docs
Spec: [G1](../spec.md), mục "`gitops` và lab", "Triển khai"

## Mô tả

Đưa `workspace` lên lab qua GitOps. Database `workspace` và bốn role (`_owner`, `_migrator`, `_app`, `_lookup`) khai trong app `platform`, `Pooler` PgBouncer `transaction`. Secret qua Sealed Secret. Values trong `envs/lab` cho chart `app` 0.4.x: `jvm.enabled`, `jvm.maxRAMPercentage: 50`, request = limit 512 Mi, `replicaCount: 1`, ClusterIP, Job Flyway `PreSync`. Cấu hình bootstrap Kafka sẵn, và `KafkaTopic` `workspace.members` (compact, 6 partition, RF 3, `min.insync.replicas: "2"`) đặt cùng chỗ với service, để ticket 07 chỉ cần push image.

Gỡ Deployment `hello` khỏi lab, trả 512 Mi cho ngân sách. Repo `hello` giữ làm template.

## Tiêu chí nghiệm thu

- [ ] Argo CD `Synced/Healthy`; Job migrate chạy xong trước Deployment.
- [ ] Từ trong cụm, `GET /v1/me` với token thật của realm trả 200.
- [ ] Pod chạy với `workspace_app`; bảng thuộc `workspace_owner`.
- [ ] `KafkaTopic` `workspace.members` `Ready`.
- [ ] `hello` không còn trên lab; Argo CD không còn app của nó.
- [ ] Dashboard "Service overview" hiện `workspace`.
