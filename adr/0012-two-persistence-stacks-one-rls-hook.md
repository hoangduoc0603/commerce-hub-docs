---
status: accepted
date: 2026-11-13
---

# ADR-0012: Hai công nghệ persistence theo loại service, một hook RLS chung

Service có thao tác khó dùng **`JdbcClient` với SQL viết tay**: inventory (khóa `FOR UPDATE` theo thứ tự, số dư và sổ cái), order (upsert có điều kiện version ở ba luồng), channel-connector (token, checkpoint). Service CRUD dùng **Spring Data JPA/Hibernate**: workspace, catalog, marketplace-sim. Riêng catalog viết upsert có version guard của `ChannelListingSynced` bằng `@Query(nativeQuery = true)`.

Cả hai đường đặt Workspace cho RLS ([ADR-0010](0010-workspace-isolation-shared-schema-with-mandatory-rls.md)) ở **cùng một điểm**: một `TransactionExecutionListener` (Spring Framework 6.1+) trong `libs/service-kit` module `workspace-access` (**sửa 2026-11-15:** chưa có thư viện dùng chung; hook viết trong service đầu tiên có bảng theo Workspace ở Giai đoạn 1, xem [ADR-0018](0018-self-contained-services-no-shared-library-yet.md)). Ở `afterBegin`, listener lấy connection đang gắn với transaction qua `DataSourceUtils`, rồi chạy `set_config('app.workspace_id', ?, true)`. Listener chạy cho cả `DataSourceTransactionManager` lẫn `JpaTransactionManager`, vì `JpaTransactionManager` gắn JDBC connection vào `DataSource` ngay lúc begin.

Service JPA bắt buộc ba điều sau, và test của `service-kit` kiểm chúng (**sửa 2026-11-15:** test của chính service JPA kiểm, [ADR-0018](0018-self-contained-services-no-shared-library-yet.md)):
- `spring.jpa.open-in-view=false`;
- không bật second-level cache, vì cache dùng chung giữa các Workspace mà RLS không che được;
- `spring.jpa.hibernate.ddl-auto=validate`, vì Flyway sở hữu schema.

Bối cảnh ở ticket [11 Template service Spring Boot](../.scratch/architecture-g0-g1/issues/11-service-template.md).

## Phương án đã cân nhắc

- **`JdbcClient` cho mọi service.** Đường cô lập Workspace đơn giản nhất. Bị loại vì mục tiêu học: dự án muốn hiểu cả ORM, và workspace/catalog/marketplace-sim chủ yếu là CRUD.
- **JPA cho mọi service.** Bị loại vì JPA che SQL và khóa. Thứ tự `FOR UPDATE` của ticket 10 và upsert `WHERE version < :v` là các case kỹ thuật cần thấy rõ trong code. `@Version` cũng bị ticket 10 loại vì retry dồn dập khi flash sale.
- **jOOQ.** Bị loại vì phải sinh code từ schema lúc build (Flyway + Testcontainers ngay trong bước build), trong khi phần học được về SQL đã có ở `JdbcClient`.
- **Mỗi công nghệ một hook** (lớp con `DataSourceTransactionManager`, `MultiTenantConnectionProvider` của Hibernate). Bị loại vì hai đường cô lập thì gấp đôi chỗ sai. Hơn nữa, `MultiTenantConnectionProvider` lấy connection *trước* khi Hibernate tắt autocommit, nên `set_config(..., true)` rơi vào một transaction ngầm rồi mất.

## Hệ quả

- Có hai cách viết tầng persistence. Người đọc code phải biết service đang thuộc loại nào. Template `services/hello` minh họa cả hai (**sửa 2026-11-15:** `hello` ở G0 chỉ có `JdbcClient` và bảng toàn cục; mẫu JPA có ở service JPA đầu tiên của G1).
- Với service JPA, ArchUnit cho phép annotation `jakarta.persistence.*` nằm trong `domain`, để khỏi nhân đôi class. Spring và adapter vẫn bị cấm trong `domain` (**sửa 2026-11-15:** không có ArchUnit, layout hexagonal là quy ước, [ADR-0018](0018-self-contained-services-no-shared-library-yet.md); quy ước về `jakarta.persistence.*` giữ nguyên).
- **Đã xác minh với JPA (2026-12-01, [G1-03 bước 4](../.scratch/g1-core-sync/issues/03-workspace-rls.md#kết-quả))**: với Spring Boot 4.2.0, Spring 7.1.0 và Hibernate 7.4.15, connection đã gắn với `DataSource` lúc `afterBegin`. Trong transaction của `JpaTransactionManager`, Hibernate và `JdbcClient` dùng cùng một connection, và cả hai chỉ thấy Workspace mà hook đặt, kể cả trong transaction chỉ đọc. Test `WorkspaceTransactionListenerTests` của `workspace` chạy qua PgBouncer `transaction` với pool một connection. Không cần lớp con `JpaTransactionManager`. **Còn phải kiểm** `DataSourceTransactionManager` ở service `JdbcClient` đầu tiên.
- **Hook phải tự rollback khi `set_config` lỗi (thêm 2026-12-01, [G1-03 bước 5](../.scratch/g1-core-sync/issues/03-workspace-rls.md#kết-quả))**. Spring gọi `afterBegin(status, null)` ngoài khối dọn của `doBegin`, nên exception ném từ đó gây rò connection và để transaction dở trên luồng. Hook ghi log lỗi gốc, gọi `rollback(status)` của transaction manager (lấy qua `ObjectProvider`), rồi ném lại lỗi. Không nuốt lỗi rồi gọi `setRollbackOnly()`: `persist()` bị hoãn tới lúc commit, commit lại rollback mà không báo lỗi, nên API báo thành công dù chưa lưu gì. Đánh đổi: với `REQUIRES_NEW`, hoặc khi nằm trong method `SUPPORTS`, nơi gọi nhận `IllegalStateException` của Spring thay cho lỗi gốc; lỗi gốc nằm trong log của hook. Mới kiểm với `JpaTransactionManager`.
- Đổi công nghệ của một service về sau nghĩa là viết lại adapter persistence của service đó. Domain và hook giữ nguyên.
