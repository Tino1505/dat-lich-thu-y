# HƯỚNG DẪN DEMO & VIẾT BÁO CÁO CÁ NHÂN — BÙI THÀNH ĐẠT

| Thông tin | Chi tiết |
|---|---|
| **Thành viên** | Bùi Thành Đạt — MSSV: `2410060219` |
| **Đề tài** | Xây dựng Website Đặt lịch khám bệnh Thú y |
| **Vai trò** | Quản lý mã nguồn, Triển khai & Phụ trách **Cổng Quản trị (Admin Portal)** |
| **Nhánh Git** | `feature/admin-deploy`, `hotfix/home-csrf-session` |
| **Repository** | https://github.com/Tino1505/dat-lich-thu-y.git |
| **Thời lượng Demo** | **2 phút – 2 phút 30 giây** *(trình bày liền mạch 1 lượt, bật camera xuyên suốt)* |

---

## PHẦN A — PHẦN DEMO

### 1. Yêu cầu bắt buộc để đạt điểm tối đa
- Trình bày **liền mạch trong 1 lượt** đủ 4 phần: **Phân công → UX/UI (Figma) → IDE AI Agent → Git Tools**.
- **Bật camera xuyên suốt** buổi quay (kể cả khi thành viên khác đang nói).
- Giao diện thiết kế trên **Figma phải khớp với web chạy thực tế**.
- **Bắt buộc** mở và demo **lịch sử chat với AI Agent**.

---

### 2. Mở sẵn 4 cửa sổ trước khi đến lượt (đúng thứ tự)

1. **Tab 1 — Figma:**  
   - Thiết kế: https://www.figma.com/design/LSBuSkJ7a9ZkEEZzNKD9hI?node-id=6-2  
   - Prototype: https://www.figma.com/proto/LSBuSkJ7a9ZkEEZzNKD9hI?node-id=6-2&starting-point-node-id=6%3A2  
   *(Zoom sẵn khu vực Cổng Quản trị & tab Components/Tokens.)*
2. **Tab 2 — Web Localhost (`http://localhost:8080/admin/dashboard`):**  
   - Chạy sẵn web (`.\mvnw.cmd spring-boot:run` hoặc `start.bat`) và đăng nhập sẵn tài khoản Quản trị (`admin@cuncung.vn` / `Test@123`).
3. **Tab 3 — IDE AI Agent:**  
   - Mở sẵn 2–3 file tiêu biểu (`AdminDashboardController.java`, `AdminAppointmentController.java`, `templates/admin/dashboard.html`).  
   - Mở sẵn **panel Lịch sử Chat với AI Agent** (hiện rõ bước Plan, Preview Code và chạy Test).
4. **Tab 4 — GitHub Desktop (hoặc SourceTree) & GitHub Web:**  
   - Mở sẵn nhánh `feature/admin-deploy`, `hotfix/home-csrf-session`, lịch sử Commit và tab Pull Requests trên repo `dat-lich-thu-y`.

---

### 3. Nội dung chi tiết 4 phần cần trình bày

#### 3.1. Nội dung phân công (~20 giây)
- **Vai trò:** Chủ trì quản lý mã nguồn (GitFlow, review PR, kiểm soát merge), triển khai hệ thống, phát triển **Cổng Quản trị** và vá lỗi bảo mật (`hotfix/home-csrf-session`).
- **4 nhóm chức năng chính phụ trách:**

| STT | Chức năng | Đường dẫn | Nghiệp vụ chính | File code chính |
|---:|---|---|---|---|
| 1 | **Dashboard tổng quan** | `/admin/dashboard` | Thống kê khách hàng, thú cưng, lịch hẹn, doanh thu tháng & lọc theo ngày | `AdminDashboardController.java`<br>`templates/admin/dashboard.html` |
| 2 | **Quản lý bác sĩ & lịch trực** | `/admin/doctors` | Tìm kiếm, lọc, phân trang, thêm bác sĩ, bật/tắt nhận lịch & xếp ca trực Thứ 2 – CN | `AdminDoctorController.java`<br>`templates/admin/doctors.html` |
| 3 | **Điều phối lịch hẹn** | `/admin/appointments`<br>`/admin/operations` | Lọc lịch theo trạng thái/bác sĩ/dịch vụ; điều phối; xác nhận thu tiền & cấp lại tài khoản | `AdminAppointmentController.java`<br>`OperationsController.java` |
| 4 | **Báo cáo doanh thu & Nhật ký** | `/admin/reports`<br>`/admin/expenses`<br>`/admin/activity` | Tổng hợp thu chi dịch vụ & cửa hàng theo kỳ, tra cứu nhật ký hoạt động (Audit Log) | `AdminReportController.java`<br>`AdminExpenseController.java` |

- **Bảo mật (`hotfix/home-csrf-session`):** Xử lý lỗi CSRF/phiên đăng nhập (`SecurityConfig.java`), xác minh bằng 41 bài test `SecurityAccessTest`.

---

#### 3.2. UX/UI Tools: Figma (~35 giây)
> **Thao tác:** Mở **Figma** → chỉ Wireframe & màn hình Admin → bấm chạy nhanh **Prototype** → chuyển qua **Web localhost** đối chiếu.

- **Design System chung:** 56 màn hình, 183 component, 12 CSS tokens, font **Be Vietnam Pro**.
- **Màn hình Admin phụ trách:** Dashboard, Bàn điều phối (*Chờ thu tiền → Đã thu tiền*), Quản lý bác sĩ & ca trực, Quản lý lịch hẹn, Báo cáo doanh thu & Nhật ký.
- **Wireframe:** Bố cục 2 cột cố định — Sidebar 5 nhóm chức năng bên trái, nội dung chính chia thẻ KPI và bảng dữ liệu bên phải.
- **Flow Prototype:** `Đăng nhập` → `Dashboard` → `Bàn điều phối (Chờ thu tiền)` → bấm **`Xác nhận đã thu tiền`** → cập nhật `Đã thu tiền` → xem số liệu mới ở `Báo cáo doanh thu`.
- **Đối chiếu thực tế:** Lướt nhanh `/admin/dashboard` trên localhost — màu sắc, bố cục và bảng điều phối khớp hoàn toàn với Figma.

---

#### 3.3. IDE AI Agent (~45 giây)
> **Thao tác:** Mở **IDE** → nêu tên IDE & Model → cuộn **Lịch sử chat** → chỉ bước **Plan**, **Preview Code** và kết quả **Test** trong Terminal.

- **IDE & Model sử dụng:** `[Tên IDE: Antigravity / Cursor / VS Code]` + `[Model: Gemini / Claude / GPT]`.
- **Quy trình chuyển Giao diện → Mã nguồn:**
  1. **Lên kế hoạch (Plan):** Mô tả yêu cầu Cổng Quản trị theo kiến trúc 4 tầng (`presentation → application → domain → infrastructure`) để AI lập kế hoạch tách Controller, Service, DTO và template.
  2. **Xem trước mã (Preview Code):** Rà soát diff HTML/Thymeleaf (`templates/admin/*.html`) dùng đúng CSS tokens từ Figma và các Java Controller trước khi chấp nhận.
  3. **Tích hợp IDE (MCP / Terminal / Test & Debug):** Dùng Terminal ngay trong IDE chạy `./mvnw spotless:check verify`, nhờ AI hỗ trợ debug lỗi CSRF/session và vượt qua **99/99 bài test** (gồm `ArchitectureTest` và 41 test `SecurityAccessTest`).

---

#### 3.4. Git Tools (~40 giây)
> **Thao tác:** Mở **GitHub Desktop / SourceTree** → chỉ nhánh & Commit History → chuyển qua **GitHub Web (Pull Requests)**.

- **Công cụ:** GitHub Desktop *(hoặc SourceTree)* + Git CLI + GitHub.
- **Mô hình nhánh (GitFlow):** `main` (ổn định) ← `develop` (tích hợp) ← `feature/*` (tính năng) & `hotfix/*` (vá lỗi khẩn).
- **Nhánh phụ trách:** `feature/admin-deploy` (Cổng Quản trị & khung dự án) và `hotfix/home-csrf-session` (vá lỗi bảo mật).
- **Quy trình & Kỹ thuật nâng cao:**
  - Commit rõ ràng theo chuẩn Conventional Commits (`feat(admin): ...`, `fix(security): ...`).
  - Push lên remote → tạo **Pull Request** → thành viên khác **Code Review (Files changed)** & **Approve** → **Merge**.
  - Áp dụng **`git cherry-pick`** đưa bản vá từ `hotfix/home-csrf-session` sang cả `main` và `develop`, đồng thời gắn tag phát hành `v1.0.0`.

---

## PHẦN CHUẨN BỊ GITHUB

### Hướng dẫn chủ trì Mục 2.3 Quản lý mã nguồn (1.0 điểm)

#### A. Các nhánh bạn cần chuẩn bị trước
1. **`main`:** Chứa `README.md` (tên đề tài). Không ai được push trực tiếp code tính năng vào đây.
2. **`develop`:** Tách từ `main`, chỉ tạo sẵn **khung thư mục rỗng (`.gitkeep`)** theo chuẩn Maven + Spring Boot để 5 bạn tự đẩy bài vào đúng ngăn.
3. **2 nhánh của riêng bạn:**
   - `feature/admin-deploy` *(tách từ `develop`)*: Khung cấu hình dự án + Cổng Quản trị + Triển khai.
   - `hotfix/home-csrf-session` *(tách từ `main`)*: Vá lỗi khẩn cấp để demo **`git cherry-pick`**.

*(Không tạo trước nhánh `feature/*` cho 4 bạn còn lại — để mỗi bạn tự tách từ `develop` mới nhất.)*

#### B. Bảng chia nhánh, file code & ảnh chụp Git (đủ 100%, không trùng lặp)

| Thành viên | Nhánh Git | Phần code đưa lên nhánh | Ảnh chụp Git riêng cho Báo cáo 2.3 |
|---|---|---|---|
| **Châu Trung Tín**<br>`2410060248` | `feature/public-ui` | `site/`, `AuthController.java`, `templates/layout/`, `templates/public/` *(trừ booking)*, `templates/auth/` *(`login`, `register`)*, `templates/error/`, `static/css/`, `fonts/`, `images/`, `vendor/`, `js/app.js` | **Ảnh 1:** Tạo nhánh & lịch sử **Commit** chuẩn Conventional Commits |
| **Đỗ Tấn Phúc**<br>`2410060290` | `feature/booking` | `scheduling/` *(trừ `admin/`, `doctor/`)*, `templates/public/booking*.html`, `templates/customer/booking*.html`, `appointments*.html`, `js/booking-*.js`, `test/.../scheduling/` | **Ảnh 2:** Tạo **Pull Request** (`feature/booking` → `develop`) & **Code Review** (Files changed + Approve) |
| **Võ Nguyễn Cẩm Ty**<br>`2410060278` | `feature/customer-docker` | `customer/`, `commerce/` *(trừ `admin/`)*, `PhoneVerificationController.java`, `templates/customer/` *(pets, medical-records, profile, cart, checkout, orders)*, `verify-phone.html`, `Dockerfile`, `docker-compose.yml`, `.dockerignore`, `test/.../commerce/` | **Ảnh 3:** Thao tác **Rebase / Merge** sạch với `develop` |
| **Nguyễn Thị Ngọc Anh**<br>`2410060302` | `feature/doctor-ci` | `clinical/` *(trừ `admin/`)*, `scheduling/presentation/doctor/`, `templates/doctor/`, `.github/workflows/ci-cd.yml`, `test/.../clinical/` | **Ảnh 4:** **History & Network Graph** kèm tích xanh CI/CD trên PR |
| **Bùi Thành Đạt**<br>`2410060219` | `feature/admin-deploy`<br>`hotfix/home-csrf-session` | **Khung lõi:** `pom.xml`, `mvnw*`, `.mvn/`, `.gitignore`, `.gitattributes`, `.env.example`, `THIRD_PARTY_NOTICES.md`, `start*.bat`, `start*.command`, `database/`, `CunCungApplication.java`, `platform/` lõi, `identity/` lõi, `application*.properties`, `messages.properties`, `db/migration/sqlserver/`, `src/test/resources/application.properties`<br>**Quản trị & Tools:** `billing/`, `reporting/`, `operations/`, `**/presentation/admin/`, `templates/admin/` *(16 file)*, `scripts/`, `tools/`, `docs/`, `test/.../identity/`, `ArchitectureTest.java`, `CunCungApplicationTests.java` | **Ảnh 5:** Kỹ thuật nâng cao **`git cherry-pick`** từ `hotfix` sang `main`/`develop` + Merge `develop` → `main` & tag `v1.0.0` |

> **Lưu ý về biên dịch & CI/CD:** Vì các module Java có `import` chéo nhau, dự án chỉ build xanh sau khi **merge đủ cả 5 nhánh vào `develop`**. Ngọc Anh có thể tạo `.github/workflows/ci-cd.yml` ở bước 5 để lấy sẵn 1 ảnh **Pipeline Failed ❌** (trước khi Đạt merge nhánh cuối), rồi ngay khi Đạt merge đủ nhánh thứ 5 thì CI/CD sẽ tự chạy lại báo **Passed ✅ (99/99 tests)**.

#### C. Thứ tự Merge chuẩn (8 bước)
1. **Đạt** khởi tạo `main` (`README.md`) & `develop` (khung thư mục `.gitkeep`) *(đã xong)*.
2. **Tín (`feature/public-ui`)** push → PR vào `develop` → Đạt review & Merge.
3. **Phúc (`feature/booking`)** pull `develop` → push → PR vào `develop` → Tín review & Merge.
4. **Ty (`feature/customer-docker`)** rebase `develop` → push → PR vào `develop` → Phúc review & Merge.
5. **Ngọc Anh (`feature/doctor-ci`)** pull `develop` → push (kèm `ci-cd.yml`) → PR vào `develop` → Ty review & Merge.
6. **Đạt (`feature/admin-deploy`)** pull `develop` → push (khung lõi + Cổng Quản trị) → PR vào `develop` → Ngọc Anh review & Merge → kiểm tra `./mvnw spotless:check verify` pass **99/99 tests**.
7. **Đạt** tạo PR cuối từ `develop` → `main` → Merge & gắn tag `v1.0.0`.
8. **Đạt** tách `hotfix/home-csrf-session` từ `main` → commit bản vá nhỏ → PR vào `main` → chạy `git checkout develop; git cherry-pick <commit-hash>; git push origin develop`.

---

## PHẦN SCRIPT THUYẾT TRÌNH

### Kịch bản lời thoại mẫu (2 phút 15 giây — đọc tự nhiên)

> **[0:00 – 0:20 | Giới thiệu & Phân công]**  
> *"Em chào thầy/cô, em là **Bùi Thành Đạt**, MSSV **2410060219**. Trong đề tài Website Đặt lịch khám bệnh Thú y, em phụ trách **Quản lý mã nguồn, Triển khai** và phát triển **Cổng Quản trị** với 4 nhóm chức năng chính: Dashboard tổng quan, Quản lý bác sĩ & lịch trực, Điều phối lịch hẹn và Báo cáo doanh thu."*
>
> **[0:20 – 0:55 | Figma & Đối chiếu Web]**  
> *"Về **UX/UI trên Figma**, em thiết kế các màn hình Quản trị theo Design System chung với font Be Vietnam Pro và 12 CSS tokens. Bố cục Wireframe chia 2 cột rõ ràng gồm Sidebar điều hướng bên trái và bảng thao tác bên phải. Trên Prototype, luồng chính đi từ **Dashboard → Bàn điều phối → chọn lịch Chờ thu tiền → bấm Xác nhận đã thu tiền → xem cập nhật tại Báo cáo doanh thu**. Chuyển sang giao diện chạy thực tế trên localhost — mọi chi tiết đều khớp hoàn toàn với bản thiết kế."*
>
> **[0:55 – 1:40 | IDE AI Agent]**  
> *"Về **IDE AI Agent**, em dùng **[Tên IDE]** cùng model **[Tên Model]**. Như lịch sử chat trên màn hình, em bắt đầu bằng chế độ **Plan** để chia rõ Controller, Service và Thymeleaf template theo kiến trúc Modular Monolith, sau đó xem **Preview Code** trước khi áp dụng cho các file `AdminDashboardController`, `AdminDoctorController`, `AdminAppointmentController`, `AdminReportController` và giao diện `admin/*.html`. Em cũng dùng Terminal tích hợp trong IDE để debug lỗi CSRF/session và chạy `mvnw verify` vượt qua toàn bộ **99/99 bài test**."*
>
> **[1:40 – 2:15 | Git Tools]**  
> *"Cuối cùng về **Git Tools**, em dùng **GitHub Desktop** kết hợp GitHub theo mô hình **GitFlow** (`main`, `develop`, `feature/*`). Em làm việc chính trên nhánh **`feature/admin-deploy`** và nhánh **`hotfix/home-csrf-session`**. Mỗi thay đổi đều commit chuẩn Conventional Commits, tạo **Pull Request** để thành viên khác review ở mục Files changed trước khi merge vào `develop`, đồng thời dùng kỹ thuật **`cherry-pick`** để đồng bộ bản vá từ `hotfix` sang cả `main` và `develop`. Em xin hết phần trình bày cá nhân, mời bạn tiếp theo ạ!"*

---

## PHẦN B — PHẦN VIẾT BÁO CÁO

Checklist 4 hạng mục báo cáo Word/PDF bạn chịu trách nhiệm theo Đề cương CMP186:

### 1. Mục 2.3 — Quản lý mã nguồn (1.0 điểm — Chủ trì)
- [ ] Ghi rõ tên Tool (**Git, GitHub, GitHub Desktop / SourceTree**) & **Link Repository Public**: `https://github.com/Tino1505/dat-lich-thu-y.git`.
- [ ] Trình bày chiến lược nhánh (`main`, `develop`, `feature/*`, `hotfix/*`) và quy trình làm việc (Commit → Push → Pull Request → Code Review → Merge).
- [ ] Chèn **Bảng phân công 5 thành viên** (ai làm gì, nhánh nào, chức năng gì).
- [ ] Gom đủ **5 ảnh chụp Git của 5 thành viên** (mỗi người ≥ 1 ảnh, không trùng nội dung, có chú thích rõ dưới từng hình).

### 2. Mục 2.7 — Triển khai hệ thống & Tool mở rộng (1.0 điểm — Chủ trì)
- [ ] Ghi rõ **Nền tảng deploy** *(vd: Render / Railway / VPS)* và **Link web live**.
- [ ] Vẽ **Sơ đồ kiến trúc Deploy** (`Người dùng → HTTPS → Docker Container Spring Boot → SQL Server/H2 + Flyway + Actuator`) và giải thích ngắn gọn.
- [ ] Trình bày rõ các công cụ mở rộng **đã tích hợp sẵn trong source** và lợi ích mang lại:
  - **Automation:** `Spotless` (chuẩn hóa format Java), `ArchUnit` (kiểm tra tự động 3 luật kiến trúc), `tools/browser-check` (tự động kiểm thử 19 màn hình responsive 390/768/1440px).
  - **Security:** `Spring Security 6` (CSRF, RBAC 3 vai trò, BCrypt, `RequestThrottle`, 41 test `SecurityAccessTest`), `axe-core` (0 lỗi WCAG 2.1 AA), `xss-check.cjs` (kiểm thử chống XSS), Docker non-root user `clinic`.

### 3. Đóng góp ảnh cá nhân cho Mục 2.2 (AI Agent)
- [ ] Chuyển IDE sang **Light Theme (nền trắng)**, chụp **≥ 1 ảnh** thể hiện quá trình dùng AI Agent (Plan + Preview Code + Lịch sử chat phần Cổng Quản trị), ghi chú thích tên IDE & Model rồi gửi **Châu Trung Tín**.

### 4. Phần III — Kết luận & Rà soát toàn bộ báo cáo (Chủ trì)
- [ ] **3.1. Kết quả đạt được:** Hoàn thiện website đủ 4 nhóm người dùng, 99/99 test PASS, 0 lỗi axe-core, áp dụng trọn quy trình công cụ (Figma → AI Agent → Git → Trello → Docker → CI/CD → Deploy).
- [ ] **3.2. Hạn chế:** Chưa tích hợp cổng thanh toán trực tuyến và SMS/Email nhà mạng ngoài; bộ giới hạn tần suất (`RequestThrottle`) hiện chạy trên bộ nhớ một tiến trình.
- [ ] **3.3. Hướng phát triển:** Tích hợp thanh toán VNPay/MoMo, gửi nhắc lịch tự động qua Email/Zalo OA, mở rộng đa instance với Redis & Kubernetes.
- [ ] **Rà soát cuối trước khi nộp PDF:** Kiểm tra mục lục, đánh số hình/bảng, và mở thử **100% link bắt buộc** (Figma, GitHub Repo, Trello Public, Docker Hub Public, Link Deploy) bằng tab ẩn danh.
