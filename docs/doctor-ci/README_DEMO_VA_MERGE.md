# BÀN GIAO DỰ ÁN & HƯỚNG DẪN DEMO — NGUYỄN THỊ NGỌC ANH (`2410060302`)

- **Thành viên:** Nguyễn Thị Ngọc Anh — MSSV: `2410060302`
- **Vai trò:** Chủ trì **CI/CD GitHub Actions (Mục 2.6)**, viết **Phần I Giới thiệu đề tài & Công nghệ (3–5 trang)**, và phát triển **Cổng Bác sĩ (Doctor Portal)** — Dashboard trong ngày, Ca trực & nghỉ phép, Quản lý lịch khám (Tiếp nhận → Bắt đầu khám → Hoàn tất), Bệnh án & Lịch sử bệnh án (Nháp / Chốt / Điều chỉnh phiên bản)
- **Repository GitHub:** https://github.com/Tino1505/dat-lich-thu-y
- **Nhánh Git phụ trách:** `feature/doctor-ci`
- **Danh sách file thuộc phạm vi nhánh:** xem [BRANCH_FILES_MANIFEST.txt](./BRANCH_FILES_MANIFEST.txt)

---

## 1. CHẠY DEMO CỤC BỘ & KIỂM THỬ CỔNG BÁC SĨ

Thư mục này chứa đầy đủ mã nguồn Spring Boot + file workflow [`.github/workflows/ci-cd.yml`](../../.github/workflows/ci-cd.yml) chạy độc lập:

### Cách 1: Chạy nhanh ứng dụng web
```powershell
.\start.bat
```
*(hoặc `.\mvnw.cmd spring-boot:run` — truy cập http://localhost:8080/login).*

### Cách 2: Chạy kiểm thử Hồ sơ bệnh án (`MedicalRecordServiceTest`)
```powershell
.\mvnw.cmd -B -ntp test -Dtest=com.cuncung.clinical.**
```
*(Kiểm tra đầy đủ quy tắc Lưu bản nháp, Chốt bệnh án tự động hoàn tất lịch hẹn và Điều chỉnh bệnh án có lưu phiên bản `MedicalRecordRevision`).*

### Tài khoản & Đường dẫn Demo Cổng Bác sĩ
- **Tài khoản Bác sĩ:** `bs.minh@cuncung.vn` / `Test@123`

| STT | Chức năng Cổng Bác sĩ | Đường dẫn Demo | File code chính mở trong IDE |
|---:|---|---|---|
| 1 | Dashboard trong ngày & Điều phối | `/doctor/dashboard`, `/doctor/operations` | `DoctorDashboardController.java`, `templates/doctor/dashboard.html`, `operations.html` |
| 2 | Ca trực & Đăng ký nghỉ phép | `/doctor/schedule`, `/doctor/profile` | `DoctorScheduleController.java`, `DoctorProfileController.java`, `templates/doctor/schedule.html` |
| 3 | Quản lý lịch khám (Tiếp nhận → Khám) | `/doctor/appointments`, `/doctor/appointments/{id}` | `DoctorAppointmentController.java`, `templates/doctor/appointments.html`, `appointment-detail.html` |
| 4 | Bệnh án & Lịch sử phiên bản | `/doctor/history` | `MedicalRecordController.java`, `MedicalRecordService.java`, `templates/doctor/history.html` |
| 5 | CI/CD Pipeline (Build → Test → Docker) | Tab **Actions** trên GitHub | `.github/workflows/ci-cd.yml` |

---

## 2. HƯỚNG DẪN MERGE `feature/doctor-ci` & CHẠY LỊCH SỬ CI/CD (MỤC 4.3 & 2.6)

### Bước 1: Đồng bộ nhánh `feature/doctor-ci` & Push
```powershell
# Tại bản clone repo https://github.com/Tino1505/dat-lich-thu-y.git
git fetch origin
git checkout feature/doctor-ci
git pull origin develop --no-edit

# Copy/cập nhật các file thuộc phạm vi feature/doctor-ci (xem BRANCH_FILES_MANIFEST.txt, gồm .github/workflows/ci-cd.yml)
git status
git add .
git commit -m "feat(doctor): finalize doctor portal, medical record tests and GitHub Actions CI/CD workflow"
git push -u origin feature/doctor-ci
```

### Bước 2: Tạo lịch sử CI/CD có cả Failed ❌ và Passed ✅ (Yêu cầu chấm Mục 2.6)
1. Vào **GitHub Repository → Settings → Secrets and variables → Actions** thêm 2 secret: `DOCKERHUB_USERNAME` và `DOCKERHUB_TOKEN`.
2. Mở/Cập nhật **Pull Request** `feature/doctor-ci` → `develop` (hiện đã có PR #2 trên GitHub).
3. Nếu mở PR trước khi đủ 5 nhánh hoặc cố ý push 1 commit sai format Spotless → GitHub Actions báo **Failed ❌** → chụp lại 1 ảnh log lỗi.
4. Sửa lỗi / merge đủ nhánh trên `develop` → GitHub Actions chạy lại báo **Passed ✅** (toàn bộ test PASS) → chụp ảnh PR có dấu tích xanh CI/CD và tab Actions!

### Checklist Ảnh chụp riêng của Nguyễn Thị Ngọc Anh (không trùng 4 bạn kia)
- **Ảnh 4 (Mục 4.3 / 2.3):** Chụp màn hình **History & Network Graph** kèm **tích xanh CI/CD (GitHub Actions)** trên Pull Request `feature/doctor-ci` → `develop`.
- **Ảnh Mục 2.6 (CI/CD):** ≥ 3 ảnh màn hình tab **Actions** thể hiện lịch sử CI/CD gồm các trạng thái khác nhau (**Failed ❌**, **Passed ✅**, và **chi tiết log Build/Test/Docker Push**).
- **Ảnh đóng góp Mục 2.2 (AI Agent):** ≥ 1 ảnh IDE nền trắng (Light Theme) hiển thị lịch sử chat AI Agent + `MedicalRecordServiceTest` PASS.
