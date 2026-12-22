# Kế hoạch phần Cổng Quản trị, Khung lõi & Triển khai

Bùi Thành Đạt — 2410060219 (Trưởng nhóm), thực hiện cho học phần CMP186.

## Phạm vi

Quản lý khung cấu hình dự án Spring Boot (`pom.xml`, `mvnw*`, `.mvn/`, `database/`, `platform/`, `identity/` lõi), phát triển toàn bộ **Cổng Quản trị** (`billing/`, `reporting/`, `operations/`, `**/presentation/admin/`, `templates/admin/`), bộ công cụ kiểm thử/bảo mật (`scripts/`, `tools/`, `SecurityAccessTest`, `ArchitectureTest`) và triển khai hệ thống.

Nhánh Git: `feature/admin-deploy` (tách từ `develop`) và `hotfix/home-csrf-session` (tách từ `main` để thực hành `git cherry-pick -x`).

## Các bước

1. Khởi tạo khung nhánh `main`, `develop` và bảng phân công 5 nhánh cho nhóm.
2. Đưa khung lõi, Cổng Quản trị và bộ test Bảo mật/Kiến trúc vào `feature/admin-deploy`.
3. Chạy kiểm thử cục bộ (`SecurityAccessTest` 41 tests + `ArchitectureTest` 3 tests) và rà soát toàn bộ PR của 4 thành viên.
4. Merge đủ 5 nhánh vào `develop`, xác nhận toàn hệ thống build xanh, phát hành `develop` → `main` kèm tag `v1.0.0`.
5. Tạo nhánh `hotfix/home-csrf-session`, merge vào `main` và `git cherry-pick -x` sang `develop`.

## Tiêu chí kiểm tra

- Dashboard (`/admin/dashboard`), Bác sĩ (`/admin/doctors`), Điều phối (`/admin/operations`), Doanh thu (`/admin/reports`) và Audit Log (`/admin/activity`) hoạt động đúng phân quyền `ADMIN`.
- Tài khoản `CUSTOMER` truy cập `/admin/dashboard` bị chặn `403`.
- Không đưa `.env`, `target/`, JAR hay cấu hình IDE lên Git.
