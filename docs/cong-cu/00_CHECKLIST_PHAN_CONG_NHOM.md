# CHECKLIST PHÂN CÔNG NHÓM — HOÀN THIỆN BÁO CÁO & VIDEO DEMO ĐẠT 10 ĐIỂM

> **Học phần:** Công cụ và môi trường phát triển phần mềm (CMP186)  
> **Đề tài:** Xây dựng Website Đặt lịch khám bệnh Thú y — **Cún Cưng**  
> **Căn cứ:** `ĐỀ CƯƠNG BÁO CÁO ĐỒ ÁN CUỐI KỲ.pdf` & Bảng phân công tổng quát của nhóm  
> **Repository:** https://github.com/Tino1505/dat-lich-thu-y.git  
> **Figma:** https://www.figma.com/design/LSBuSkJ7a9ZkEEZzNKD9hI?node-id=6-2

---

## 1. BẢNG PHÂN CÔNG TỔNG QUÁT (5 THÀNH VIÊN)

| STT | MSSV | Họ và tên | Vai trò chính | Hạng mục Báo cáo chủ trì | Chức năng / Cổng phụ trách | Branch Git | File hướng dẫn |
|---:|---|---|---|---|---|---|---|
| ★ | — | **`[Tên Nhóm Trưởng]`** | **Đại diện Nhóm trưởng** | **Phần 1** Mở đầu (2–3 slide)<br>**Phần 2** Trình bày nhóm (Trello, Docker, CI/CD, Deploy & Tools mở rộng) | Điều phối demo tổng thể & trình bày 4 công cụ nhóm | `main`, `develop` | [01_TRINH_BAY_NHOM_TRUONG.md](./01_TRINH_BAY_NHOM_TRUONG.md) |
| 1 | `2410060219` | **Bùi Thành Đạt** | Quản lý mã nguồn & Triển khai | **2.3** Quản lý mã nguồn (chủ trì)<br>**2.7** Triển khai hệ thống & Tool mở rộng<br>**Phần III** Kết luận, tổng hợp & rà soát báo cáo | **Cổng Quản trị:** Dashboard, Quản lý bác sĩ & lịch trực, Điều phối lịch hẹn, Báo cáo doanh thu | `feature/admin-deploy`<br>`hotfix/home-csrf-session` | [02_HUONG_DAN_CA_NHAN_BUI_THANH_DAT.md](./02_HUONG_DAN_CA_NHAN_BUI_THANH_DAT.md) |
| 2 | `2410060248` | **Châu Trung Tín** | Phụ trách UX/UI (Figma) & AI Agent | **2.1** Thiết kế UX/UI (Figma, Design System, Wireframe, Prototype)<br>**2.2** Phát triển hệ thống với AI Agent (IDE, rules, prompt, tổng hợp lịch sử chat) | **Khu vực công khai:** Trang chủ, Dịch vụ Khám & Spa, Đăng nhập, Đăng ký, giao diện mobile | `feature/public-ui` | [03_HUONG_DAN_CA_NHAN_CHAU_TRUNG_TIN.md](./03_HUONG_DAN_CA_NHAN_CHAU_TRUNG_TIN.md) |
| 3 | `2410060290` | **Đỗ Tấn Phúc** | Quản lý dự án (Trello) – Đặt lịch khám | **2.4** Quản lý dự án (Trello: Backlog, To-Do, In Progress, Done, Sprint/Timeline, phân việc, báo cáo tiến độ) | **Đặt lịch khám:** Khách vãng lai đặt lịch, Đặt lịch 4 bước cho khách hàng, Lịch hẹn của tôi (hủy lịch) | `feature/booking` | [04_HUONG_DAN_CA_NHAN_DO_TAN_PHUC.md](./04_HUONG_DAN_CA_NHAN_DO_TAN_PHUC.md) |
| 4 | `2410060278` | **Võ Nguyễn Cẩm Ty** | Container Docker & Docker Hub – Cổng khách hàng | **2.5** Container với Docker (Dockerfile, docker-compose, Docker Desktop, Docker Hub tags) | **Cổng khách hàng:** Thú cưng của tôi, Hồ sơ bệnh án, Hồ sơ cá nhân & OTP, Cửa hàng sản phẩm | `feature/customer-docker` | [05_HUONG_DAN_CA_NHAN_VO_NGUYEN_CAM_TY.md](./05_HUONG_DAN_CA_NHAN_VO_NGUYEN_CAM_TY.md) |
| 5 | `2410060302` | **Nguyễn Thị Ngọc Anh** | CI/CD GitHub Actions – Cổng bác sĩ | **2.6** CI/CD (workflow GitHub Actions Build/Test/Docker/Deploy, lịch sử pipeline)<br>**Phần I** Giới thiệu đề tài & công nghệ | **Cổng bác sĩ:** Dashboard trong ngày, Ca trực & nghỉ phép, Quản lý lịch khám, Lịch sử bệnh án | `feature/doctor-ci` | [06_HUONG_DAN_CA_NHAN_NGUYEN_THI_NGOC_ANH.md](./06_HUONG_DAN_CA_NHAN_NGUYEN_THI_NGOC_ANH.md) |

---

## 2. CÁC KHOẢNG TRỐNG CẦN BỔ SUNG NGAY TRONG DỰ ÁN (GAP ANALYSIS)

Qua rà soát thực tế mã nguồn hiện tại trong thư mục `cun-cung`, nhóm đã có nền tảng **rất mạnh** (source Spring Boot + 99 tests PASS, `Dockerfile` multi-stage chuẩn, `docker-compose.yml`, Figma 56 màn hình + Prototype, `tools/browser-check`, `axe-core`, `Spotless`, `ArchUnit`). Tuy nhiên, để đạt **10/10** theo đúng Đề cương CMP186, nhóm **BẮT BUỘC** phải bổ sung ngay **5 điểm còn thiếu** sau:

1. **Git Branches & PR (Đạt chủ trì, cả 5 bạn cùng làm):** Hiện repo mới chỉ có nhánh `main`. Cần tạo nhánh `develop` + 5 nhánh `feature/*` + 1 nhánh `hotfix/home-csrf-session`, mỗi bạn commit & push thật trên nhánh của mình, tạo Pull Request có review chéo, merge vào `develop` → `main`, và có ít nhất 1 thao tác nâng cao (`cherry-pick` hoặc `rebase`).
2. **GitHub Actions CI/CD (Ngọc Anh chủ trì):** Hiện repo chưa có thư mục `.github/workflows/`. Cần tạo `.github/workflows/ci-cd.yml` (Build → Test 99 tests → Build/Push Docker Hub → Deploy), chạy thật để lấy **lịch sử có cả Failed ❌ và Passed ✅** (tối thiểu 3 ảnh chụp trạng thái khác nhau).
3. **Docker Hub Public + Tags (Cẩm Ty chủ trì):** Cần build thật bằng Docker Desktop, chạy `docker compose up --build`, chụp ảnh Images/Containers trạng thái Healthy và đẩy image lên **Docker Hub Public** kèm nhiều tag (`v1.0.0`, `latest`, `sha-...`).
4. **Trello Board thật (Tấn Phúc chủ trì):** Đảm bảo bảng Trello có đủ 4 cột List (`Backlog`, `To-Do`, `In Progress`, `Done`), gán đủ 5 thành viên (`Members`), gắn nhãn (`Labels`) & hạn chót (`Due Date`) theo từng Sprint/tuần, có Checklist trong Card, bật quyền Public và chụp **≥ 5 ảnh nền trắng/sáng** có chú thích.
5. **Deploy Live + Slide Mở đầu (Đạt & Nhóm trưởng):** Deploy Docker image lên 1 nền tảng (Render / Railway / VPS) để lấy **Link dự án thật** cho mục 2.7, đồng thời làm **2–3 slide mở đầu** (nhóm, thành viên, đề tài, công nghệ & tools) để quay video 10–15 phút.

---

## 3. CHECKLIST CHI TIẾT CHO TỪNG THÀNH VIÊN

### 3.1. BÙI THÀNH ĐẠT (`2410060219`) — Git, Deploy, Kết luận & Cổng Quản trị

**A. Kỹ thuật & Công cụ (làm trước khi viết báo cáo):**
- [ ] Tạo nhánh `develop` từ `main`; tạo nhánh `feature/admin-deploy` và `hotfix/home-csrf-session` đẩy lên GitHub.
- [ ] Thực hiện ít nhất 1 PR có review chéo từ thành viên khác, merge vào `develop` → `main`.
- [ ] Thực hiện 1 kỹ thuật Git nâng cao (**`git cherry-pick`** bản vá từ `hotfix/home-csrf-session` sang `main`/`develop`, hoặc `rebase`) và chụp lại lịch sử graph.
- [ ] Triển khai hệ thống (Deploy Docker image lên Render / Railway / VPS) và kiểm tra link live + `/actuator/health` trả `{"status":"UP"}`.

**B. Viết Báo cáo Word/PDF:**
- [ ] **Mục 2.3 Quản lý mã nguồn (1.0 điểm — Chủ trì):**
  - [ ] Ghi rõ Tên Tool (Git, GitHub, GitHub Desktop/SourceTree) & **Link Repository bắt buộc**.
  - [ ] Vẽ/trình bày chiến lược nhánh (`main`, `develop`, `feature/*`, `hotfix/*`), quy trình Pull Request & Code Review.
  - [ ] Đưa bảng phân công 5 người – 5 nhánh – chức năng.
  - [ ] Thu thập đủ **5 ảnh chụp màn hình Git của 5 thành viên** (mỗi người ≥ 1 ảnh, **không trùng nội dung**: vd người chụp Commit, người chụp Branch Graph, người chụp PR/Review, người chụp Merge/Conflict, người chụp Cherry-pick/Rebase).
- [ ] **Mục 2.7 Triển khai hệ thống & Tool mở rộng (1.0 điểm — Chủ trì):**
  - [ ] Ghi rõ Tên Nền tảng deploy & **Link dự án live (bắt buộc)**.
  - [ ] Vẽ **Sơ đồ kiến trúc Deploy** (User → HTTPS/Proxy → Docker Container Spring Boot → SQL Server/H2 + Flyway + Actuator) và giải thích chi tiết.
  - [ ] Trình bày chi tiết các Tool mở rộng: **Spotless**, **ArchUnit**, **Browser Automation (`tools/browser-check`)**, **Security (`Spring Security 6`, `41 SecurityAccessTest`, `axe-core` WCAG 2.1 AA, `xss-check.cjs`)** và tác động tối ưu chất lượng.
- [ ] **Đóng góp ảnh cá nhân cho mục 2.2 (AI Agent):** Gửi Châu Trung Tín ≥ 1 ảnh chụp màn hình IDE **nền trắng** (Plan + Preview Code + Chat AI Agent cho Cổng Quản trị) kèm chú thích.
- [ ] **Phần III Kết luận & Tổng hợp rà soát toàn bộ báo cáo:**
  - [ ] Viết 3.1 Kết quả đạt được, 3.2 Hạn chế, 3.3 Hướng phát triển.
  - [ ] Rà soát mục lục, số trang, định dạng, chú thích ảnh, kiểm tra tất cả link bắt buộc đều bấm mở được ở chế độ Public.

**C. Video Demo cá nhân (~2 phút – 2 phút 15 giây):**
- [ ] Chuẩn bị 4 tab sẵn theo file `02_HUONG_DAN_CA_NHAN_BUI_THANH_DAT.md` (Figma Admin → Localhost `/admin/dashboard` → IDE + Lịch sử chat AI Agent → GitHub Desktop/PR).
- [ ] Bật camera xuyên suốt, trình bày trọn gói 4 ý trong 1 lượt.

---

### 3.2. CHÂU TRUNG TÍN (`2410060248`) — UX/UI Figma, AI Agent & Khu vực công khai

**A. Kỹ thuật & Công cụ:**
- [ ] Kiểm tra quyền truy cập **Public (Anyone with the link can view)** cho file Figma và 2 link Prototype (Desktop & Mobile).
- [ ] Tạo nhánh `feature/public-ui` từ `develop`, commit & push thay đổi cho Khu vực công khai (Trang chủ, Dịch vụ Khám & Spa, Đăng nhập, Đăng ký, responsive mobile), tạo PR & merge vào `develop`.
- [ ] Xuất/chụp các màn hình Figma (Wireframe, High-fidelity UI, Prototype Flow, Design System) rõ nét.

**B. Viết Báo cáo Word/PDF:**
- [ ] **Mục 2.1 Thiết kế UX/UI (0.5 điểm — Chủ trì):**
  - [ ] Ghi rõ Tên Tool (**Figma**) & **Link dự án Figma + Link Prototype (bắt buộc)**.
  - [ ] Trình bày đủ 4 mục: **Wireframe**, **UI Design High-fidelity**, **Prototype Flow**, **Design System** (Font Be Vietnam Pro, 12 CSS tokens, 183 components).
  - [ ] Đảm bảo **≥ 10 màn hình có chú thích rõ ràng** (trải đều Public, Booking, Customer, Doctor, Admin & Mobile) và **đối chiếu giống với code thực tế**.
- [ ] **Mục 2.2 Phát triển hệ thống với AI Agent (1.0 điểm — Chủ trì):**
  - [ ] Liệt kê đầy đủ Tên IDE & các Model AI nhóm đã sử dụng (bắt buộc).
  - [ ] Trình bày **Kiến trúc hệ thống** (Modular Monolith — 10 modules, 4 tầng `presentation/application/domain/infrastructure`), **Folder structure**, mô tả module **Frontend / Backend / Database**.
  - [ ] Thể hiện rõ các tác vụ bắt buộc: **Lên kế hoạch (Plan)**, **Preview Code**, tính năng hỗ trợ của IDE (**MCP, Test/Debug**), liên kết đồng bộ từ Figma (2.1) → Code.
  - [ ] Tổng hợp đủ **≥ 5 ảnh chụp màn hình (mỗi bạn ít nhất 1 ảnh, NỀN TRẮNG)** có chú thích rõ Tool & kịch bản sử dụng.
- [ ] **Đóng góp ảnh cá nhân cho mục 2.3 (Git):** Gửi Bùi Thành Đạt ≥ 1 ảnh chụp màn hình Git (`feature/public-ui`: Commit / PR) không trùng với các bạn khác.

**C. Video Demo cá nhân (~1 phút 45 giây – 2 phút):**
- [ ] Mở sẵn: Figma (Trang chủ, Dịch vụ, Đăng nhập/Đăng ký, Mobile) → Web Public → IDE + Lịch sử chat AI Agent → Git Tool (`feature/public-ui`).
- [ ] Bật camera xuyên suốt, trình bày liền mạch 4 nội dung trong 1 lượt.

---

### 3.3. ĐỖ TẤN PHÚC (`2410060290`) — Quản lý dự án Trello & Đặt lịch khám

**A. Kỹ thuật & Công cụ:**
- [ ] Hoàn thiện **Trello Board** (chọn nền sáng/trắng để chụp báo cáo rõ nét) có cấu trúc tối thiểu 4 List: `Backlog`, `To-Do`, `In Progress / Doing`, `Done`.
- [ ] Tạo đủ Card công việc chi tiết cho cả 5 thành viên, **gán rõ `Member`, `Label` (theo phân hệ + Sprint 1–4), `Due Date` (deadline từng tuần) và `Checklist` tiêu chí nghiệm thu**, cập nhật tiến độ thực tế.
- [ ] Bật chế độ **Public (Anyone on the internet can see this board)** để giảng viên bấm vào link xem được; kích hoạt thêm **Calendar Power-Up** (miễn phí) hoặc bảng tổng hợp Sprint/Timeline theo tuần.
- [ ] Tạo nhánh `feature/booking` từ `develop`, commit & push phần Đặt lịch khám (khách vãng lai đặt lịch, đặt lịch 4 bước cho khách hàng, Lịch hẹn của tôi / hủy lịch), tạo PR & merge vào `develop`.

**B. Viết Báo cáo Word/PDF:**
- [ ] **Mục 2.4 Quản lý dự án (1.0 điểm — Chủ trì):**
  - [ ] Ghi rõ Tên Tool (**Trello**) & **Link Trello Board (bắt buộc — đã bật Public)**.
  - [ ] Trình bày cấu trúc Board (`Backlog`, `To-Do`, `In Progress / Doing`, `Done`), cách phân chia công việc chi tiết + gán `Member`/`Label`/`Checklist`, và **Sprint/Timeline theo tuần** kèm `Due Date`.
  - [ ] Đưa vào báo cáo **≥ 5 ảnh chụp màn hình Trello (NỀN TRẮNG/SÁNG)** có chú thích minh họa rõ ràng: (1) Tổng quan Board 4 cột, (2) Chi tiết 1 Card có Member + Label + Due Date + Checklist + Link PR, (3) Bộ lọc (Filter) theo thành viên hoặc theo Sprint, (4) Calendar/Timeline kế hoạch theo tuần, (5) Tình trạng hoàn thành các Card ở cột `Done` / Activity log.
- [ ] **Đóng góp ảnh cá nhân:**
  - [ ] Gửi Châu Trung Tín ≥ 1 ảnh chụp IDE AI Agent (**nền trắng**, phần Đặt lịch khám 4 bước / Guest booking) cho mục 2.2.
  - [ ] Gửi Bùi Thành Đạt ≥ 1 ảnh chụp Git Tool (`feature/booking`) không trùng lặp cho mục 2.3.

**C. Video Demo cá nhân (~1 phút 45 giây – 2 phút):**
- [ ] Mở sẵn: Figma (luồng Đặt lịch 4 bước & Lịch hẹn của tôi) → Web (`/booking`) → IDE + Lịch sử chat AI Agent → Git Tool (`feature/booking`).
- [ ] Bật camera xuyên suốt, trình bày liền mạch 4 nội dung trong 1 lượt.
- [ ] *(Nếu được chọn làm Nhóm trưởng, phối hợp chuẩn bị thêm phần trình bày nhóm theo `01_TRINH_BAY_NHOM_TRUONG.md`.)*

---

### 3.4. VÕ NGUYỄN CẨM TY (`2410060278`) — Docker, Docker Hub & Cổng Khách hàng

**A. Kỹ thuật & Công cụ:**
- [ ] Chạy kiểm tra build & khởi chạy thực tế bằng Docker Desktop:
  ```bash
  docker compose up --build
  ```
- [ ] Xác nhận container `clinic` chạy ở trạng thái **Healthy**, truy cập `http://localhost:8080` hoạt động bình thường.
- [ ] Tạo repository **Public** trên **Docker Hub** (`<username>/cun-cung`), gắn **ít nhất 2–3 tags** (`v1.0.0`, `latest`, `sha-...`) và `docker push` thành công.
- [ ] Tạo nhánh `feature/customer-docker` từ `develop`, commit & push phần Cổng Khách hàng (Thú cưng của tôi, Hồ sơ bệnh án, Hồ sơ cá nhân & OTP, Cửa hàng sản phẩm) + cấu hình Docker, tạo PR & merge vào `develop`.

**B. Viết Báo cáo Word/PDF:**
- [ ] **Mục 2.5 Container với Docker (1.0 điểm — Chủ trì):**
  - [ ] Ghi rõ Tên Tool (**Docker, Docker Compose, Docker Desktop, Docker Hub**) & **Link Docker Hub Public Repository (bắt buộc)**.
  - [ ] Dán và **giải thích chi tiết từng dòng "công thức" `Dockerfile`** (Multi-stage build: Stage 1 Maven + `spotless:check verify`, Stage 2 JRE Alpine + non-root user `clinic` + `HEALTHCHECK` `/actuator/health`).
  - [ ] Dán và **giải thích chi tiết `docker-compose.yml`** (service `clinic`, port mapping, environment, named volume `clinic-uploads`).
  - [ ] Chụp **≥ 3 ảnh màn hình Docker Desktop & Docker Hub** có chú thích minh họa: (1) Tab *Images*, (2) Tab *Containers* đang chạy Healthy, (3) Trang *Docker Hub Public* hiển thị rõ danh sách **Tags** (`v1.0.0`, `latest`...).
- [ ] **Đóng góp ảnh cá nhân:**
  - [ ] Gửi Châu Trung Tín ≥ 1 ảnh chụp IDE AI Agent (**nền trắng**, phần Cổng Khách hàng) cho mục 2.2.
  - [ ] Gửi Bùi Thành Đạt ≥ 1 ảnh chụp Git Tool (`feature/customer-docker`) không trùng lặp cho mục 2.3.

**C. Video Demo cá nhân (~1 phút 45 giây – 2 phút):**
- [ ] Mở sẵn: Figma (Cổng Khách hàng: Thú cưng, Bệnh án, Hồ sơ & Cửa hàng) → Web đăng nhập `khach1@cuncung.vn` → IDE + Lịch sử chat AI Agent → Git Tool (`feature/customer-docker`).
- [ ] Bật camera xuyên suốt, trình bày liền mạch 4 nội dung trong 1 lượt.

---

### 3.5. NGUYỄN THỊ NGỌC ANH (`2410060302`) — CI/CD GitHub Actions, Phần I & Cổng Bác sĩ

**A. Kỹ thuật & Công cụ:**
- [ ] Tạo file `.github/workflows/ci-cd.yml` trong repo (theo mẫu chuẩn ở file `01_TRINH_BAY_NHOM_TRUONG.md`).
- [ ] Thêm `DOCKERHUB_USERNAME` và `DOCKERHUB_TOKEN` vào **GitHub Repository Settings → Secrets and variables → Actions**.
- [ ] Tạo nhánh `feature/doctor-ci` từ `develop`, push code phần Cổng Bác sĩ (Dashboard trong ngày, Ca trực & nghỉ phép, Quản lý lịch khám, Lịch sử bệnh án) + workflow CI/CD.
- [ ] **Tạo lịch sử CI/CD có cả trạng thái Failed ❌ và Passed ✅:**
  - Push 1 commit cố ý vi phạm format Spotless hoặc fail 1 test → chụp ảnh pipeline **Failed ❌** kèm log lỗi.
  - Sửa lỗi & push lại → chụp ảnh pipeline **Passed ✅** (99 tests PASS) + job Build & Push Docker Hub thành công khi merge vào `main`.

**B. Viết Báo cáo Word/PDF:**
- [ ] **Phần I — Giới thiệu đề tài / Cơ sở lý thuyết (Chủ trì — viết gọn đẹp trong 3 – 5 trang):**
  - [ ] **1.1 Tên đề tài:** Tên hệ thống (*Cún Cưng — Website Đặt lịch khám bệnh Thú y*), tổng quan lĩnh vực chăm sóc thú cưng & y tế thú y số hóa.
  - [ ] **1.2 Mô tả hệ thống:** Mục tiêu chính, định hướng hệ thống cụ thể, các nhóm chức năng chính theo 3 vai trò (Khách hàng, Bác sĩ, Quản trị) + Khách vãng lai.
  - [ ] **1.3 Công nghệ sử dụng:** Frontend (Thymeleaf, Bootstrap, CSS/JS), Backend (Java 21, Spring Boot 3.5.16, Spring Security 6, JPA, Flyway), Database (SQL Server & H2), và bảng tổng hợp toàn bộ Tools sử dụng trong đề tài.
- [ ] **Mục 2.6 CI/CD (0.5 điểm — Chủ trì):**
  - [ ] Ghi rõ Tên Tool (**GitHub Actions**) & Link tab Actions của repo.
  - [ ] Giải thích chi tiết luồng Pipeline 3 bước: **Build → Test (99 tests) → Docker Push & Deploy**.
  - [ ] Dán file cấu hình `.github/workflows/ci-cd.yml`, giải thích từng block YAML và liệt kê các Action thư viện có sẵn kèm phiên bản (`actions/checkout@v4`, `actions/setup-java@v4`, `docker/setup-buildx-action@v3`, `docker/login-action@v3`, `docker/build-push-action@v6`).
  - [ ] Chụp **≥ 3 ảnh màn hình** thể hiện lịch sử CI/CD và **các trạng thái khác nhau (Thành công ✅ / Thất bại ❌ / Chi tiết log Build-Test-Push)**.
- [ ] **Đóng góp ảnh cá nhân:**
  - [ ] Gửi Châu Trung Tín ≥ 1 ảnh chụp IDE AI Agent (**nền trắng**, phần Cổng Bác sĩ) cho mục 2.2.
  - [ ] Gửi Bùi Thành Đạt ≥ 1 ảnh chụp Git Tool (`feature/doctor-ci`) không trùng lặp cho mục 2.3.

**C. Video Demo cá nhân (~1 phút 45 giây – 2 phút):**
- [ ] Mở sẵn: Figma (Cổng Bác sĩ: Điều phối khám, Ca trực, Lưu nháp/Chốt bệnh án) → Web đăng nhập `bs.minh@cuncung.vn` → IDE + Lịch sử chat AI Agent → Git Tool (`feature/doctor-ci`).
- [ ] Bật camera xuyên suốt, trình bày liền mạch 4 nội dung trong 1 lượt.

---

## 4. KỊCH BẢN PHÂN BỔ THỜI LƯỢNG VIDEO DEMO (MỤC TIÊU 13 – 14 PHÚT)

*Khung quy định: **10 – 15 phút**. Không để dưới 10 phút và tuyệt đối không vượt quá 15 phút.*

| Thứ tự | Phần trình bày | Người thực hiện | Thời lượng |
|---:|---|---|---:|
| 1 | **Phần 1: Mở đầu** (2–3 slide: STT nhóm, 5 thành viên, Đề tài, Công nghệ BE/FE & Tools) | `[Tên Nhóm Trưởng]` | **~1 phút 00 giây** |
| 2 | **Cá nhân 1:** Khu vực công khai (Figma + AI Agent + Git `feature/public-ui`) | Châu Trung Tín | **~1 phút 45 giây** |
| 3 | **Cá nhân 2:** Đặt lịch khám 4 bước (Figma + AI Agent + Git `feature/booking`) | Đỗ Tấn Phúc | **~1 phút 45 giây** |
| 4 | **Cá nhân 3:** Cổng khách hàng (Figma + AI Agent + Git `feature/customer-docker`) | Võ Nguyễn Cẩm Ty | **~1 phút 45 giây** |
| 5 | **Cá nhân 4:** Cổng bác sĩ (Figma + AI Agent + Git `feature/doctor-ci`) | Nguyễn Thị Ngọc Anh | **~1 phút 45 giây** |
| 6 | **Cá nhân 5:** Cổng quản trị (Figma + AI Agent + Git `feature/admin-deploy`, `hotfix/*`) | Bùi Thành Đạt | **~2 phút 00 giây** |
| 7 | **Trình bày nhóm (Nhóm trưởng):** Trello (50s) + Docker/Docker Hub (55s) + CI/CD GitHub Actions (55s) + Deploy/Automation/Security (55s) | `[Tên Nhóm Trưởng]` | **~3 phút 35 giây** |
| | **TỔNG THỜI LƯỢNG DỰ KIẾN** | **5/5 thành viên bật camera** | **~13 phút 35 giây** |

---

## 5. BẢNG TỰ CHẤM ĐIỂM TRƯỚC KHI NỘP (RUBRIC 10/10)

Trước khi xuất PDF báo cáo và nộp video, **Bùi Thành Đạt** và **Nhóm trưởng** rà soát lần cuối toàn bộ bảng này:

| Hạng mục theo Đề cương | Yêu cầu bắt buộc để đạt tối đa | Người chịu trách nhiệm | Trạng thái |
|---|---|---|:---:|
| **Phần I: Giới thiệu (3–5 trang)** | Đủ 1.1, 1.2, 1.3; viết rõ ràng, định hướng cụ thể | Nguyễn Thị Ngọc Anh | [ ] |
| **2.1 Thiết kế UX/UI (0.5đ)** | Link Figma bắt buộc; ≥ 10 ảnh có chú thích; Wireframe + UI + Prototype + Design System; giống code thật | Châu Trung Tín | [ ] |
| **2.2 AI Agent (1.0đ)** | Tên IDE + Model; kiến trúc + folder + module; Plan + Preview + MCP/Test Debug; **5/5 bạn mỗi bạn ≥ 1 ảnh nền trắng** | Châu Trung Tín (+ 4 bạn) | [ ] |
| **2.3 Quản lý mã nguồn (1.0đ)** | Link Repo bắt buộc; `main`/`develop`/`feature/*`; PR + Review; kỹ thuật nâng cao (Rebase/Cherry-pick); **5/5 bạn mỗi bạn ≥ 1 ảnh không trùng lặp** | Bùi Thành Đạt (+ 4 bạn) | [ ] |
| **2.4 Quản lý dự án (1.0đ)** | Link Trello Public bắt buộc; đủ 4 List Backlog/To-Do/In Progress/Done; phân việc + Member/Label/Checklist + Due Date/Sprint theo tuần; **≥ 5 ảnh nền trắng/sáng** | Đỗ Tấn Phúc | [ ] |
| **2.5 Docker (1.0đ)** | Link Docker Hub Public bắt buộc + **Tags**; giải thích chi tiết `Dockerfile` & `docker-compose.yml`; **≥ 3 ảnh Docker Desktop/Hub** | Võ Nguyễn Cẩm Ty | [ ] |
| **2.6 CI/CD (0.5đ)** | Tên Tool + giải thích YAML & phiên bản action; Build/Test/Deploy; **≥ 3 ảnh có cả trạng thái Thành công & Thất bại** + Lịch sử CI/CD | Nguyễn Thị Ngọc Anh | [ ] |
| **2.7 Deploy & Tools mở rộng (1.0đ)** | Tên nền tảng + Link dự án; Sơ đồ Deploy; giải thích Automation/Security Tools (Spotless, ArchUnit, Browser Check, axe, XSS, Spring Security) | Bùi Thành Đạt | [ ] |
| **Phần III: Kết luận** | Đủ 3.1 Kết quả, 3.2 Hạn chế, 3.3 Hướng phát triển | Bùi Thành Đạt | [ ] |
| **Video Demo (10–15 phút)** | Quay màn hình Meeting; **5/5 bật camera suốt video**; Mở đầu 2–3 slide (~1p); 5 cá nhân nói đủ 3–4 ý liền mạch; Nhóm trưởng demo đủ 4 tool | Cả nhóm | [ ] |
