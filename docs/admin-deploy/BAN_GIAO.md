# Bàn giao phần Cổng Quản trị & Triển khai

Bùi Thành Đạt — 2410060219.

- **Nhánh Git:** `feature/admin-deploy` (từ `develop`) và `hotfix/home-csrf-session` (từ `main`).
- **Danh sách file thuộc nhánh:** [BRANCH_FILES_MANIFEST.txt](./BRANCH_FILES_MANIFEST.txt) (139 files).
- **Chạy Demo cục bộ:** chạy `.\start.bat` (hoặc `.\mvnw.cmd spring-boot:run`), đăng nhập `admin@cuncung.vn` / `Test@123`.
- **Kiểm tra phân quyền RBAC:** đăng nhập `khach1@cuncung.vn` / `Test@123`, truy cập `/admin/dashboard` → hệ thống trả `403`.
- **Kết quả kiểm thử:** 44/44 tests PASS (`ArchitectureTest` 3/3 + `SecurityAccessTest` 41/41), chi tiết tại [kiem-thu.json](./kiem-thu.json).
- **Ảnh Git riêng (Mục 4.3):** Ảnh 5 — kỹ thuật `git cherry-pick -x` từ `hotfix/home-csrf-session` sang `develop` + Merge `develop` → `main` kèm tag `v1.0.0`.
