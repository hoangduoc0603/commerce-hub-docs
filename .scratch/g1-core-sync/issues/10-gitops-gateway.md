# 10: `gitops` của `gateway`

Status: ready-for-agent
Blocked by: 06, 09
Repos: gitops
Spec: [G1](../spec.md), mục "`gateway`", "`gitops` và lab"

## Mô tả

Values chart `app` cho `gateway` (không DB, ClusterIP, 512 Mi, `maxRAMPercentage: 50`), bảng route trỏ tới Service trong cụm. Service chưa có thì route vẫn khai, request tới trả lỗi kết nối như thật.

## Tiêu chí nghiệm thu

- [ ] Argo CD `Synced/Healthy`.
- [ ] Từ trong cụm, `GET /v1/me` qua gateway với token thật trả 200 từ `workspace`.
- [ ] Gateway không ra ngoài qua `edge`.
