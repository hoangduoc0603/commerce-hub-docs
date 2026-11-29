# 02: `workspace`: khung service và Account (F1.1a, BR-01)

Status: ready-for-human
Blocked by: — (có thể bắt đầu ngay)
Repos: services/workspace, docs
Spec: [G1](../spec.md), mục "Quy ước chung của service G1" và "`workspace` (JPA)"
Yêu cầu: F1.1a, BR-01

## Mô tả

Tạo service `workspace` bằng Spring Initializr theo [spring-service.md](../../../standards/spring-service.md) (Gradle Groovy, Java 25, cùng bản Spring Boot với `hello`, virtual thread, layout hexagonal theo quy ước). Chép từ `hello`: Problem Details, resource server JWT (audience `commerce-hub-api`), UUIDv7, observability, Dockerfile, workflow CI (gồm `migration-guard`).

Persistence là JPA (ADR-0012): `open-in-view=false`, `ddl-auto=validate`, không second-level cache. Migration Flyway profile `migrate`, role `workspace_migrator` / `workspace_owner` / `workspace_app` như `hello`.

Bảng `account` toàn cục, không `workspace_id`, không RLS. `GET /v1/me` (không cần `X-Workspace-Id`) tạo Account ở lần gọi đầu theo `sub` của JWT (JIT), lưu email chuẩn hóa: bỏ khoảng trắng hai đầu, chữ thường (BR-01). Gọi lại trả cùng Account; hai request đồng thời lần đầu không tạo hai dòng.

## Mục tiêu học

- JPA/Hibernate trong service production: entity, repository, `ddl-auto=validate` khớp migration, vì sao tắt `open-in-view`, JIT provisioning an toàn khi đồng thời.

## Tiêu chí nghiệm thu

- [ ] `F1_1a_meCreatesAccountOnFirstCall`: `GET /v1/me` với JWT mới trả 200 kèm `id`, `email` đã chuẩn hóa; gọi lại trả cùng `id`.
- [ ] `BR01_…`: email ` Seller@Example.COM ` lưu thành `seller@example.com`.
- [ ] Hai request đồng thời lần đầu với cùng `sub` cho đúng một dòng `account`.
- [ ] Thiếu JWT trả 401 Problem Details có `traceId`.
- [ ] Test chạy trên PostgreSQL 18.x qua PgBouncer `transaction` với role `workspace_app` (Testcontainers); migration chạy từ đầu xanh; `ddl-auto=validate` pass.
- [ ] Profile `migrate` chạy Flyway rồi thoát; CI xanh, image lên GHCR.
- [ ] Checklist `spring-service.md`, `db-migration.md` tick phần đã đạt.
