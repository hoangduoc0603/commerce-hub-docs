# 10: `gitops` của `gateway`

Status: ready-for-agent
Đổi 2026-12-09: Claude làm khi case cần ([learning-plan](../../../learning-plan.md) mục "Việc nền của Claude"); 40 rút gọn thành smoke bằng script.
Blocked by: 06, 09
Repos: gitops
Spec: [G1](../spec.md), mục "`gateway`", "`gitops` và lab"

## Mô tả

Values chart `app` cho `gateway` (không DB, ClusterIP, 512 Mi, `maxRAMPercentage: 50`), env đặt địa chỉ của từng backend trỏ tới Service trong cụm. Bảng tiền tố nằm trong `application.yaml` của `gateway` (sửa 2026-12-07, [ticket 09](09-gateway.md#quyết-định) Q1), values không khai lại. Service chưa có thì địa chỉ vẫn đặt, request tới trả 502 Problem Details như thật (ticket 09 Q2).

## Tiêu chí nghiệm thu

- [ ] Argo CD `Synced/Healthy`.
- [ ] Từ trong cụm, `GET /v1/me` qua gateway với token thật trả 200 từ `workspace`.
- [ ] Gateway không ra ngoài qua `edge`.
