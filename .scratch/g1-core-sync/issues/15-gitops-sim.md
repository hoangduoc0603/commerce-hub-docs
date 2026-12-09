# 15: `gitops` của `marketplace-sim`

Status: ready-for-agent
Đổi 2026-12-09: Claude làm khi case cần ([learning-plan](../../../learning-plan.md) mục "Việc nền của Claude"); 40 rút gọn thành smoke bằng script.
Blocked by: 13
Repos: gitops
Spec: [G1](../spec.md), mục "`marketplace-sim`"

## Mô tả

Namespace `simulators`, DB `marketplace_sim`, values 512 Mi, route `shopee-sim.lab.internal` qua `edge` cho `/api/v2/...` và trang ủy quyền. Admin API không ra ngoài (port-forward hoặc trong cụm).

## Tiêu chí nghiệm thu

- [ ] Argo CD `Synced/Healthy`.
- [ ] Trình duyệt mở được trang ủy quyền qua `https://shopee-sim.lab.internal`.
- [ ] Admin port không truy cập được qua `edge`.
