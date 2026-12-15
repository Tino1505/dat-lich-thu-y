# HƯỚNG DẪN TRÌNH BÀY CÁ NHÂN ĐẠT 10 ĐIỂM — NGUYỄN THỊ NGỌC ANH

> **Thành viên:** Nguyễn Thị Ngọc Anh — **MSSV:** `2410060302`  
> **Vai trò trong nhóm:** CI/CD GitHub Actions – Cổng bác sĩ  
> **Phân hệ phụ trách:** **Cổng bác sĩ (Doctor Portal)** — Dashboard trong ngày, Ca trực & nghỉ phép, Quản lý lịch khám (Tiếp nhận / Bắt đầu khám), Bệnh án & Lịch sử bệnh án (Nháp / Chốt / Điều chỉnh)  
> **Hạng mục Báo cáo chủ trì:** **2.6 CI/CD GitHub Actions (0.5đ)** & **Phần I Giới thiệu đề tài & Công nghệ (3–5 trang)**  
> **Nhánh Git phụ trách:** `feature/doctor-ci`  
> **Thời lượng cá nhân lý tưởng:** **1 phút 45 giây – 2 phút** *(trình bày liền mạch 4 ý trong 1 lượt, bật camera xuyên suốt)*

---

## 1. Yêu cầu bắt buộc từ Đề cương (tránh bị trừ điểm oan)

Theo `ĐỀ CƯƠNG BÁO CÁO ĐỒ ÁN CUỐI KỲ.pdf` (Trang 1–2):
1. **Trình bày liền mạch trong 1 lượt** đầy đủ 4 phần:
   - **(1) Nội dung phân công** (chức năng Cổng bác sĩ phụ trách trong đề tài)
   - **(2) UX/UI Tools** (các màn hình Cổng bác sĩ trên Figma, giải thích Wireframe & Flow khám bệnh: Tiếp nhận → Bắt đầu khám → Lưu nháp → Chốt bệnh án)
   - **(3) IDE AI AGENT** (tên IDE + Model chính, chuyển hóa Giao diện → Mã nguồn Spring Boot/Thymeleaf, **bắt buộc demo lịch sử chat với AI Agent** và tính năng tích hợp IDE như Plan / Preview / Test Debug)
   - **(4) Git Tools** (tên Tool sử dụng như GitHub Desktop / SourceTree, giải thích nhánh `feature/doctor-ci` + lịch sử Commit, Push, PR, Merge)
2. **Bật camera xuyên suốt** trong suốt quá trình trình bày (và cả khi các thành viên khác báo cáo).
3. **UI Figma phải khớp với code thực tế** — đăng nhập sẵn tài khoản bác sĩ (`bs.minh@cuncung.vn`) để đối chiếu mượt giữa Figma và web đang chạy!

---

## 2. Chuẩn bị 4 cửa sổ sẵn trước khi đến lượt (mở theo đúng thứ tự)

1. **Tab 1 — Figma (UX/UI Cổng Bác sĩ):**
   - File thiết kế: https://www.figma.com/design/LSBuSkJ7a9ZkEEZzNKD9hI?node-id=6-2
   - Prototype Desktop: https://www.figma.com/proto/LSBuSkJ7a9ZkEEZzNKD9hI?node-id=6-2&starting-point-node-id=6%3A2
   - Zoom sẵn vào luồng **Bác sĩ — Điều phối → Mở lịch đầu tiên → Tiếp nhận → Bắt đầu khám → Lưu bản nháp → Chốt bệnh án**, cùng màn hình Ca trực & Lịch sử bệnh án.
2. **Tab 2 — Ứng dụng Web đang chạy (`http://localhost:8080/doctor/dashboard`):**
   - Chạy sẵn bằng `./mvnw spring-boot:run` hoặc `start.bat`.
   - Đăng nhập sẵn tài khoản Bác sĩ: `bs.minh@cuncung.vn` / `Test@123`.
   - Mở sẵn **Dashboard bác sĩ** hoặc **Bàn điều phối / Lịch khám** (`/doctor/dashboard`, `/doctor/appointments`, `/doctor/schedule`, `/doctor/history`).
3. **Tab 3 — IDE AI Agent (`Antigravity` / `Cursor` / `VS Code + Copilot`):**
   - Mở sẵn các file tiêu biểu bạn phụ trách:
     - `src/main/java/com/cuncung/scheduling/presentation/doctor/DoctorDashboardController.java`
     - `src/main/java/com/cuncung/scheduling/presentation/doctor/DoctorScheduleController.java`
     - `src/main/java/com/cuncung/clinical/presentation/doctor/DoctorAppointmentController.java`
     - `src/main/java/com/cuncung/clinical/presentation/doctor/MedicalRecordController.java`
     - `src/main/java/com/cuncung/clinical/application/MedicalRecordService.java`
     - `src/main/resources/templates/doctor/dashboard.html` & `appointment-detail.html`
   - **Mở sẵn panel Lịch sử Chat với AI Agent** (hiển thị rõ đoạn bạn dùng AI Agent lên **Plan**, sinh code quy trình khám bệnh + lưu nháp/chốt/điều chỉnh bệnh án có phiên bản `MedicalRecordRevision`, và chạy test).
   - *(Lưu ý khi chụp ảnh cho Báo cáo mục 2.2: chuyển IDE sang **Light Theme / nền trắng** theo đúng yêu cầu đề cương!)*
4. **Tab 4 — Git Tool (`GitHub Desktop` hoặc `SourceTree`) + Tab GitHub Repo:**
   - Repo: https://github.com/Tino1505/dat-lich-thu-y.git
   - Mở sẵn nhánh **`feature/doctor-ci`**, lịch sử Commit và Pull Request đã review/merge vào `develop` (có thể thấy dấu tick xanh CI/CD pass ngay trên PR!).

---

## 3. Nội dung chi tiết 4 phần cần trình bày (bám sát Source Code thật)

### Phần A — Nội dung phân công (~15 giây)
- **Vai trò:** Chủ trì **CI/CD với GitHub Actions** (viết workflow Build/Test/Docker/Deploy, quản lý lịch sử pipeline), viết **Phần I Giới thiệu đề tài & Công nghệ**, và phát triển toàn bộ **Cổng bác sĩ (Doctor Portal)**.
- **4 nhóm chức năng chính đã hiện thực trong source code:**
  1. **Dashboard trong ngày & Điều phối (`/doctor/dashboard`, `/doctor/operations`):** Thống kê lịch hẹn trong ngày của bác sĩ, lọc theo khoảng ngày và truy cập nhanh các ca sắp khám — xử lý tại `DoctorDashboardController.java`, `templates/doctor/dashboard.html`, `operations.html`.
  2. **Ca trực & Nghỉ phép (`/doctor/schedule`, `/doctor/profile`):** Xem/cập nhật lịch trực theo ngày trong tuần và đăng ký ngày nghỉ phép (`DoctorTimeOff`), tự động đồng bộ vào bộ tính giờ trống khi khách đặt lịch — xử lý tại `DoctorScheduleController.java`, `DoctorScheduleService.java`, `DoctorProfileController.java`, `templates/doctor/schedule.html`.
  3. **Quản lý lịch khám (`/doctor/appointments`, `/doctor/appointments/{id}`):** Xác nhận lịch được phân công, thực hiện tuần tự máy trạng thái **Tiếp nhận → Bắt đầu khám → Hoàn tất** — xử lý tại `DoctorAppointmentController.java`, `templates/doctor/appointments.html`, `appointment-detail.html`.
  4. **Bệnh án & Lịch sử bệnh án (`/doctor/history`):** Hỗ trợ **Lưu bản nháp** (lịch vẫn đang khám, chưa lộ cho khách), **Chốt bệnh án** (tự động hoàn tất lịch hẹn và mở quyền xem cho khách hàng), và **Điều chỉnh bệnh án kèm lý do** lưu lịch sử phiên bản (`MedicalRecordRevision`) — xử lý tại `MedicalRecordController.java`, `MedicalRecordService.java`, `templates/doctor/history.html`.

---

### Phần B — UX/UI Tools: Figma (~35 giây)
**Thao tác màn hình:** Chuyển sang **Tab 1 (Figma)** → chỉ các màn hình Cổng Bác sĩ → bấm **Prototype** chạy nhanh kịch bản `Bác sĩ — Điều phối → Mở lịch đầu tiên → Tiếp nhận → Bắt đầu khám → Lưu bản nháp → Chốt bệnh án` → chuyển qua **Tab 2 (Web `localhost:8080/doctor/dashboard`)** đối chiếu thực tế.

**Các ý chính cần nói:**
1. **Các màn hình bạn phụ trách thiết kế trong Figma:**
   - `Bác sĩ — Dashboard & Bàn điều phối` (nhóm ca theo trạng thái: Chờ tiếp nhận, Đã tiếp nhận, Đang khám, Đã hoàn tất).
   - `Chi tiết lịch khám & Form Bệnh án` với đầy đủ các trạng thái nút hành động: **Tiếp nhận → Bắt đầu khám → Lưu bản nháp → Chốt bệnh án**.
   - `Ca trực & Nghỉ phép` (bảng lịch làm việc theo thứ + form đăng ký nghỉ phép).
   - `Lịch sử bệnh án` (tra cứu hồ sơ đã khám theo tên khách/thú cưng).
2. **Giải thích Wireframe & Flow chuyển màn hình:**
   - **Wireframe:** Sử dụng layout riêng cho bác sĩ (`layout/doctor.html`) với Sidebar gọn bên trái và không gian làm việc rộng bên phải để bác sĩ thao tác nhanh khi đang tiếp nhận thú cưng; các nút chuyển trạng thái được tô màu phân biệt rõ để tránh bấm nhầm.
   - **Flow Prototype chính:** `Bác sĩ — Điều phối` → `Mở lịch hẹn đầu tiên` → bấm `Tiếp nhận` → bấm `Bắt đầu khám` → nhập chẩn đoán & bấm `Lưu bản nháp` → bấm `Chốt bệnh án` (chuyển sang trạng thái Hoàn tất, sẵn sàng để Quản trị thu tiền).
3. **Đối chiếu code thực tế:** Chuyển qua `localhost:8080/doctor/dashboard` (đã đăng nhập `bs.minh@cuncung.vn`) lướt nhanh Dashboard, Lịch khám và Ca trực để chứng minh UI thật khớp 100% với Figma.

---

### Phần C — IDE AI AGENT (~40 giây)
**Thao tác màn hình:** Chuyển sang **Tab 3 (IDE)** → chỉ tên IDE & Model → cuộn **Lịch sử chat với AI Agent** → chỉ phần **Plan**, **Preview Code**, và **Test Debug** (chạy `MedicalRecordServiceTest` & kiểm tra luồng khám / chống XSS).

**Các ý chính cần nói:**
1. **Tên IDE & Model chính:**
   - **IDE:** `[Ghi đúng IDE bạn dùng, vd: Antigravity / Cursor / VS Code + GitHub Copilot]`
   - **Model sử dụng chính:** `[Ghi đúng Model bạn dùng, vd: Gemini / Claude Sonnet / GPT-4o]`
2. **Quy trình thực hiện hóa Giao diện (Figma) → Mã nguồn (Spring Boot + Thymeleaf):**
   - **Bước 1 — Lên kế hoạch (Plan):** Từ kịch bản khám bệnh trên Figma, yêu cầu AI Agent lập kế hoạch tách module `clinical` (`MedicalRecordController`, `MedicalRecordService`, `MedicalRecordRevision`) và `scheduling/doctor` (`DoctorDashboardController`, `DoctorScheduleController`), áp dụng khóa dữ liệu chặt chẽ khi cập nhật bệnh án.
   - **Bước 2 — Preview Code:** Kiểm tra diff trước khi chấp nhận các template `doctor/dashboard.html`, `appointments.html`, `appointment-detail.html`, `schedule.html`, `history.html` và đảm bảo không lộ dữ liệu nháp ra ngoài.
   - **Bước 3 — Tính năng tích hợp IDE (Test & Debug):** Dùng Terminal/AI Agent chạy & debug các bài kiểm thử quan trọng:
     - `MedicalRecordServiceTest` (3 tests — kiểm tra quy tắc Nháp / Chốt / Điều chỉnh bệnh án có lưu phiên bản `MedicalRecordRevision`).
     - `tools/browser-check/flow.cjs` (kiểm thử end-to-end toàn bộ hành trình bác sĩ tiếp nhận → khám → chốt bệnh án) & `xss-check.cjs` (xác nhận ô tìm kiếm của bác sĩ escape an toàn khi tên khách chứa mã HTML/JS) — tất cả **PASS**.
3. **Demo lịch sử chat (BẮT BUỘC):** Cuộn chậm 1–2 đoạn hội thoại thật với AI Agent (thấy rõ prompt bạn yêu cầu sinh code quy trình khám bệnh & lịch sử phiên bản bệnh án, bản Plan và kết quả test xanh).

---

### Phần D — Git Tools (~25 giây)
**Thao tác màn hình:** Chuyển sang **Tab 4 (GitHub Desktop / SourceTree)** → chọn nhánh **`feature/doctor-ci`** → lướt **Commit History** → chuyển sang **GitHub Web (Pull Request)** đã merge.

**Các ý chính cần nói:**
1. **Công cụ sử dụng:** **GitHub Desktop** *(hoặc SourceTree)* kết hợp GitHub.
2. **Nhánh chính thực hiện:** Nhánh **`feature/doctor-ci`** được tách từ nhánh `develop`.
3. **Lịch sử thao tác Git:**
   - Commit rõ ràng theo chuẩn Conventional Commits cho cả Cổng bác sĩ và file cấu hình CI/CD (`feat(doctor): ...`, `ci(github): add build-test-docker workflow`).
   - Khi **Push** và mở **Pull Request** từ `feature/doctor-ci` vào `develop`, workflow **GitHub Actions** tự động chạy kiểm tra định dạng Spotless + 99 test xanh trước khi thành viên khác **Code Review** và **Merge**.

---

## 4. Kịch bản lời thoại mẫu hoàn chỉnh (1 phút 55 giây — đọc tự nhiên)

> **[0:00 – 0:15 | Giới thiệu & Phân công]**  
> *"Em chào thầy/cô, em là **Nguyễn Thị Ngọc Anh**, MSSV **2410060302**. Trong dự án Cún Cưng, em phụ trách **CI/CD với GitHub Actions** và phát triển toàn bộ **Cổng bác sĩ** gồm: Dashboard trong ngày, Ca trực & nghỉ phép, Quản lý lịch khám và Lịch sử bệnh án."*
>
> **[0:15 – 0:50 | UX/UI Figma — Chuyển sang Tab Figma & Web]**  
> *"Về **UX/UI trên Figma**, em phụ trách thiết kế các màn hình Dashboard bác sĩ, Bàn điều phối, Chi tiết lịch khám/bệnh án, Ca trực và Lịch sử bệnh án. Về Wireframe, giao diện dùng Sidebar điều hướng gọn và phân nhóm trạng thái lịch khám rõ ràng để bác sĩ thao tác nhanh. Trên Prototype, Flow đi xuyên suốt từ **Bác sĩ — Điều phối → Mở lịch đầu tiên → Tiếp nhận → Bắt đầu khám → Lưu bản nháp → Chốt bệnh án**. Chuyển sang bản chạy thực tế với tài khoản `bs.minh@cuncung.vn` — bố cục, màu sắc và các bước chuyển trạng thái khớp hoàn toàn với Figma."*
>
> **[0:50 – 1:30 | IDE AI Agent — Chuyển sang Tab IDE]**  
> *"Về **IDE AI Agent**, em dùng **[Tên IDE]** với model chính là **[Tên Model]**. Trên màn hình là lịch sử chat thật với AI Agent: em dùng chế độ **Plan** để thiết kế tách rõ `DoctorDashboardController`, `DoctorScheduleController`, `DoctorAppointmentController` và `MedicalRecordService` hỗ trợ lưu nháp, chốt bệnh án và lưu lịch sử phiên bản khi điều chỉnh (`MedicalRecordRevision`), sau đó kiểm tra qua **Preview Code** trước khi áp dụng. Em cũng dùng Terminal trong IDE chạy thành công bộ test `MedicalRecordServiceTest`, kịch bản trình duyệt `flow.cjs` và kiểm thử chống XSS `xss-check.cjs`."*
>
> **[1:30 – 1:55 | Git Tools — Chuyển sang GitHub Desktop & GitHub PR]**  
> *"Cuối cùng về **Git Tools**, em sử dụng **GitHub Desktop** làm việc trên nhánh **`feature/doctor-ci`** tách từ `develop`. Các thay đổi Cổng bác sĩ và workflow CI/CD được commit chuẩn Conventional Commits, push lên GitHub và tạo **Pull Request**; hệ thống GitHub Actions tự động chạy test báo xanh trước khi thành viên khác review và merge vào `develop`. Em xin hết phần trình bày cá nhân, sau đây là phần tổng kết công cụ quản lý vận hành của Nhóm trưởng ạ!"*

---

## 5. Checklist tự kiểm tra của Nguyễn Thị Ngọc Anh (Video + Báo cáo Phần I & Mục 2.6 CI/CD)

- [ ] **CI/CD GitHub Actions (Chủ trì Mục 2.6 — 0.5đ):**
  - [ ] Tạo file `.github/workflows/ci-cd.yml` trong repo (theo mẫu ở `01_TRINH_BAY_NHOM_TRUONG.md`) và thêm Secrets `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN` trên GitHub.
  - [ ] Tạo lịch sử chạy thật có **cả trạng thái Thất bại ❌** (vd: commit lỗi Spotless/test) và **Thành công ✅** (99 tests PASS + Build/Push Docker Hub).
  - [ ] Viết giải thích chi tiết file YAML, các bước **Build → Test → Deploy** và các Action thư viện kèm phiên bản (`actions/checkout@v4`, `actions/setup-java@v4`, `docker/build-push-action@v6`...).
  - [ ] Chụp **≥ 3 ảnh màn hình GitHub Actions** thể hiện lịch sử CI/CD và các trạng thái khác nhau (Failed / Passed / Log chi tiết).
- [ ] **Phần I — Giới thiệu đề tài & Công nghệ (3 – 5 trang):**
  - [ ] Viết đủ **1.1 Tên đề tài**, **1.2 Mô tả hệ thống** (mục tiêu, định hướng, chức năng 3 vai trò + khách vãng lai), **1.3 Công nghệ sử dụng** (FE: Thymeleaf/Bootstrap/CSS/JS; BE: Java 21/Spring Boot 3.5/Spring Security/JPA/Flyway; DB: SQL Server & H2; bảng tổng hợp Tools).
- [ ] **Git thật:** Đã tạo nhánh `feature/doctor-ci` từ `develop`, push lên GitHub, tạo PR có review & merge; gửi **≥ 1 ảnh Git** cho Bùi Thành Đạt (mục 2.3).
- [ ] **Ảnh AI Agent:** Chụp **≥ 1 ảnh IDE nền trắng** (phần Cổng Bác sĩ / Bệnh án + Chat AI Agent) gửi Châu Trung Tín (mục 2.2).
- [ ] **Video Demo:** Bật camera xuyên suốt, mở sẵn 4 tab (Figma Doctor → Localhost `bs.minh@cuncung.vn` → IDE & Lịch sử chat → GitHub Desktop), chạy thử đúng **1 phút 45 giây – 2 phút**.
