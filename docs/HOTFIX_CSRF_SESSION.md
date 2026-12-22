# Hotfix: Xác minh bảo mật CSRF & Phiên đăng nhập (Home / Public Entry)

- **Nhánh:** `hotfix/home-csrf-session` (tách từ `main`)
- **Người thực hiện:** Bùi Thành Đạt (`2410060219`)
- **Mục tiêu:** Đảm bảo phiên đăng nhập (`JSESSIONID`) và mã chống giả mạo `CSRF` hoạt động nhất quán khi người dùng truy cập từ trang chủ công khai (`/`) sang `/login`, `/register` và các biểu mẫu `POST`.
- **Kiểm chứng:** Xác nhận 41/41 bài test `SecurityAccessTest` và 3/3 bài test `ArchitectureTest` đạt `PASS`.
- **Đồng bộ nhánh:** Merge vào `main` qua Pull Request và đồng bộ ngược sang `develop` bằng kỹ thuật `git cherry-pick -x`.