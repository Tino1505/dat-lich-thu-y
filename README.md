# Website Đặt Lịch Khám Bệnh Thú Y

> **Học phần:** Công cụ và môi trường phát triển phần mềm (CMP186)  
> **Repository:** https://github.com/Tino1505/dat-lich-thu-y.git  
> **Figma Design & Prototype:** https://www.figma.com/design/LSBuSkJ7a9ZkEEZzNKD9hI?node-id=6-2

---

## 1. Giới thiệu dự án

**Website Đặt lịch khám bệnh Thú y** là hệ thống web quản lý toàn diện quy trình đặt lịch khám, chăm sóc Spa, hồ sơ thú cưng, bệnh án điện tử và cửa hàng sản phẩm thú cưng. Hệ thống phục vụ **4 nhóm đối tượng**:

- **Khách vãng lai:** Xem dịch vụ, cửa hàng và đặt lịch khám nhanh không cần đăng nhập.
- **Khách hàng:** Quản lý thú cưng, đặt/đổi/hủy lịch 4 bước theo khung giờ trống thực tế, xem hồ sơ bệnh án đã chốt, mua hàng & theo dõi đơn.
- **Bác sĩ:** Quản lý ca trực/nghỉ phép, tiếp nhận & bắt đầu khám, lưu bản nháp / chốt / điều chỉnh bệnh án có lưu phiên bản.
- **Quản trị viên (Admin):** Dashboard tổng quan, quản lý bác sĩ & lịch trực, bàn điều phối & thu tiền tại quầy, báo cáo doanh thu – chi phí và nhật ký hoạt động.

### Công nghệ sử dụng
- **Backend:** Java 21, Spring Boot 3.5.16, Spring Security 6, Spring Data JPA, Flyway Migration, Spring Boot Actuator.
- **Frontend:** Thymeleaf (SSR), Bootstrap, CSS Design Tokens (Be Vietnam Pro), Vanilla JavaScript (AJAX/REST API cho luồng đặt lịch).
- **Database:** Microsoft SQL Server (Dev/Prod) & H2 Database chế độ `MODE=MSSQLServer` (Demo/Test).

### Thành viên nhóm

| STT | MSSV | Họ và tên | Vai trò chính | Nhánh Git |
|---:|---|---|---|---|
| 1 | `2410060219` | **Bùi Thành Đạt** | Quản lý mã nguồn, Triển khai & Cổng Quản trị | `feature/admin-deploy`, `hotfix/home-csrf-session` |
| 2 | `2410060248` | **Châu Trung Tín** | UX/UI (Figma), AI Agent & Khu vực công khai | `feature/public-ui` |
| 3 | `2410060290` | **Đỗ Tấn Phúc** | Quản lý dự án (Trello) & Đặt lịch khám | `feature/booking` |
| 4 | `2410060278` | **Võ Nguyễn Cẩm Ty** | Docker / Docker Hub & Cổng Khách hàng | `feature/customer-docker` |
| 5 | `2410060302` | **Nguyễn Thị Ngọc Anh** | CI/CD (GitHub Actions) & Cổng Bác sĩ | `feature/doctor-ci` |

---

## 2. Cấu trúc dự án

Hệ thống tổ chức theo kiến trúc **Modular Monolith** (chia theo nghiệp vụ, mỗi module tách 4 tầng `presentation → application → domain → infrastructure`):

```text
dat-lich-thu-y/
├── .github/workflows/           # Kịch bản CI/CD GitHub Actions (ci-cd.yml)
├── database/                    # Script khởi tạo & kiểm tra SQL Server / H2
├── src/
│   ├── main/
│   │   ├── java/com/cuncung/
│   │   │   ├── identity/        # Tài khoản, phân quyền (RBAC), bảo mật & OTP
│   │   │   ├── customer/        # Hồ sơ chủ nuôi & quản lý thú cưng
│   │   │   ├── scheduling/      # Bác sĩ, ca trực, dịch vụ, lịch hẹn & REST API đặt lịch
│   │   │   ├── clinical/        # Khám lâm sàng & bệnh án (nháp / chốt / phiên bản)
│   │   │   ├── commerce/        # Danh mục, sản phẩm, giỏ hàng, đơn hàng, khuyến mãi
│   │   │   ├── billing/         # Phiếu thu dịch vụ & quản lý chi phí
│   │   │   ├── reporting/       # Tổng hợp báo cáo doanh thu – thu chi
│   │   │   ├── operations/      # Bàn điều phối & nhật ký hoạt động (Audit Log)
│   │   │   ├── site/            # Trang chủ & khu vực công khai
│   │   │   └── platform/        # Cấu hình chung, xử lý lỗi, dữ liệu mẫu
│   │   └── resources/
│   │       ├── db/migration/sqlserver/  # Flyway Migrations (V1 → V3)
│   │       ├── static/          # CSS Design Tokens, JS (AJAX booking), Fonts, Images
│   │       ├── templates/       # Giao diện Thymeleaf (public, auth, customer, doctor, admin, layout)
│   │       └── application*.properties  # Cấu hình profile (demo / local / dev / prod)
│   └── test/                    # 99 bài kiểm thử tự động (JUnit 5, ArchUnit, Security, Concurrency)
├── Dockerfile                   # Công thức đóng gói Multi-stage build
├── docker-compose.yml           # Khởi chạy container kèm volume lưu trữ
├── pom.xml                      # Quản lý thư viện & plugin Maven (Spotless, ArchUnit...)
└── mvnw / mvnw.cmd              # Maven Wrapper (cố định Maven 3.9.12)
```

---

## 3. Hướng dẫn cài đặt & Quy trình làm việc (Workflow)

### 3.1. Cài đặt & Chạy dự án cục bộ

**Yêu cầu môi trường:** Cài đặt **JDK 21** (hoặc **Docker Desktop** nếu chạy bằng container).

- **Cách 1 — Chạy trực tiếp từ source (Maven Wrapper):**
  ```powershell
  git clone https://github.com/Tino1505/dat-lich-thu-y.git
  cd dat-lich-thu-y
  .\mvnw.cmd spring-boot:run
  ```
  *(Trên macOS/Linux dùng `./mvnw spring-boot:run`.)*

- **Cách 2 — Chạy bằng Docker Compose:**
  ```powershell
  docker compose up --build
  ```

- **Chạy kiểm chuẩn code & toàn bộ 99 bài test tự động:**
  ```powershell
  .\mvnw.cmd -B -ntp spotless:check verify
  ```

Truy cập ứng dụng tại **http://localhost:8080**. Tài khoản mẫu (chỉ kích hoạt ở chế độ `demo`):

| Vai trò | Email | Mật khẩu |
|---|---|---|
| Quản trị (Admin) | `admin@cuncung.vn` | `Test@123` |
| Bác sĩ (Doctor) | `bs.minh@cuncung.vn` | `Test@123` |
| Khách hàng (Customer) | `khach1@cuncung.vn` | `Test@123` |

### 3.2. Quy trình làm việc nhóm (GitFlow)
1. **Nhánh gốc:** `main` (bản phát hành ổn định, không push trực tiếp) và `develop` (nhánh tích hợp chung).
2. **Tách nhánh tính năng:** Mỗi thành viên tách nhánh `feature/<tên-chức-năng>` từ `develop` mới nhất (`git checkout -b feature/...`).
3. **Commit & Push:** Commit theo chuẩn Conventional Commits (`feat(...)`, `fix(...)`, `ci(...)`, `docs(...)`) rồi push lên GitHub.
4. **Pull Request & Code Review:** Mở Pull Request từ `feature/*` → `develop`; tối thiểu 1 thành viên khác kiểm tra tại tab **Files changed** (*Code Review*), để lại nhận xét và bấm **Approve** trước khi **Merge**.
5. **Phát hành & Hotfix:** Sau khi hợp nhất đủ tính năng vào `develop` và pass CI/CD, tạo PR gộp `develop` → `main` và gắn tag `v1.0.0`. Các bản vá khẩn cấp đi từ nhánh `hotfix/*` → `main` rồi dùng `git cherry-pick` đồng bộ về `develop`.

---

## 4. Hướng dẫn kết nối Database

Dự án truy cập dữ liệu qua **Spring Data JPA** và hỗ trợ **2 hệ quản trị CSDL** thông qua Spring Profile:

### Chế độ 1: H2 Database (`demo` / `local`) — Mặc định, không cần cài đặt
- File `application.properties` đặt mặc định `spring.profiles.default=demo`.
- Kết nối H2 trong RAM ở chế độ tương thích SQL Server (`jdbc:h2:mem:cuncung;MODE=MSSQLServer`), tự tạo bảng và nạp sẵn dữ liệu mẫu mỗi khi khởi động — phù hợp cho demo, Docker và chạy test CI/CD.

### Chế độ 2: Microsoft SQL Server (`dev` / `prod`) — Triển khai thực tế
1. Tạo database trống trên SQL Server (ví dụ: `CunCungDB`).
2. Cấu hình biến môi trường (tham khảo `.env.example`, không lưu mật khẩu thật vào source):
   ```powershell
   $env:SPRING_PROFILES_ACTIVE = "dev"
   $env:DB_HOST = "localhost"
   $env:DB_PORT = "1433"
   $env:DB_NAME = "CunCungDB"
   $env:DB_USERNAME = "sa"
   $env:DB_PASSWORD = "<mat-khau-sql-server>"
   ```
3. Khởi động ứng dụng (`.\mvnw.cmd spring-boot:run`): **Flyway** tự động chạy các script migration `V1 → V3` trong `src/main/resources/db/migration/sqlserver/` để tạo schema chuẩn và xác thực bằng `spring.jpa.hibernate.ddl-auto=validate`.

---

## 5. Các công cụ (Tools) áp dụng trong dự án

### 5.1. Plan Manager Tools — Quản lý dự án với Trello
- **Công cụ:** **Trello** — Link Board Public: `[Dán link Trello Board của nhóm]`
- **Cấu trúc bảng 4 List chuẩn:**
  - `Backlog`: Tổng hợp toàn bộ yêu cầu nghiệp vụ đã phân rã thành các Card.
  - `To-Do`: Các Card được đưa vào tuần/Sprint hiện tại, đã gán người thực hiện (`Member`) và hạn chót (`Due Date`).
  - `In Progress / Doing`: Các Card đang được lập trình trên nhánh `feature/*` tương ứng, theo dõi tiến độ chi tiết qua `Checklist`.
  - `Done`: Các Card đã hoàn thành 100% checklist, vượt qua kiểm thử và đã Merge PR vào `develop`.
- **Cách phân chia & áp dụng thực tế:**
  - Dùng **5 màu `Label`** ứng với 5 phân hệ & 5 nhánh Git của 5 thành viên.
  - Phân kỳ theo **Sprint 1 → Sprint 4** kèm `Due Date` từng tuần và xem trực quan trên **Calendar / Timeline**.
  - Mỗi Card gắn mô tả tiêu chí nghiệm thu, `Checklist` đầu việc con và liên kết trực tiếp tới nhánh/PR trên GitHub.

---

### 5.2. Docker & Docker Hub — Đóng gói và Quản lý Image

#### Công thức `Dockerfile` (Multi-stage Build)
```dockerfile
# Giai đoạn 1: Build & Kiểm thử chất lượng
FROM maven:3.9.12-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml ./
COPY src ./src
RUN mvn -B -ntp spotless:check verify

# Giai đoạn 2: Runtime gọn nhẹ & bảo mật
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
RUN addgroup -S clinic && adduser -S clinic -G clinic && mkdir uploads && chown clinic:clinic uploads
COPY --from=build --chown=clinic:clinic /app/target/cun-cung-0.0.1-SNAPSHOT.jar app.jar
USER clinic:clinic
ENV SPRING_PROFILES_ACTIVE=demo SERVER_ADDRESS=0.0.0.0
EXPOSE 8080
HEALTHCHECK --interval=30s --start-period=30s CMD wget -qO- http://127.0.0.1:8080/actuator/health | grep -q '"status":"UP"'
ENTRYPOINT ["java","-jar","app.jar"]
```

- **Giải thích chi tiết công thức:**
  1. **Multi-stage Build:** Stage 1 (`maven:3.9.12-eclipse-temurin-21`) biên dịch và chạy `mvn spotless:check verify` (chỉ đóng gói JAR khi vượt qua chuẩn format + 99 bài test). Stage 2 (`eclipse-temurin:21-jre-alpine`) chỉ copy file `app.jar`, bỏ toàn bộ Maven và mã nguồn giúp giảm mạnh dung lượng image.
  2. **Bảo mật Non-root User:** Tạo user riêng `clinic:clinic` để chạy ứng dụng thay vì quyền `root`.
  3. **Giám sát sức khỏe (`HEALTHCHECK`):** Tự động kiểm tra endpoint `/actuator/health` mỗi 30 giây để xác nhận trạng thái `"status":"UP"`.
  4. **`docker-compose.yml`:** Ánh xạ cổng `127.0.0.1:8080:8080` và gắn named volume `clinic-uploads:/app/uploads` để giữ dữ liệu ảnh tải lên bền vững khi khởi động lại container.

#### Quản lý Image trên Docker Hub Public (kỹ thuật Tags)
- **Link Docker Hub Public:** `https://hub.docker.com/r/<dockerhub-username>/dat-lich-thu-y` *(cập nhật link nhóm)*
- **Chiến lược gắn Tag:**
  - `v1.0.0`, `v1.1.0` (Semantic Versioning): đánh dấu bản phát hành chính thức, hỗ trợ rollback nhanh.
  - `latest`: trỏ tới bản ổn định mới nhất từ nhánh `main`.
  - `sha-<commit>`: gắn theo mã commit Git tự động từ CI/CD để truy vết chính xác phiên bản mã nguồn.
- **Lệnh build & push:**
  ```powershell
  docker build -t <dockerhub-user>/dat-lich-thu-y:v1.0.0 -t <dockerhub-user>/dat-lich-thu-y:latest .
  docker login
  docker push <dockerhub-user>/dat-lich-thu-y:v1.0.0
  docker push <dockerhub-user>/dat-lich-thu-y:latest
  ```

---

### 5.3. CI/CD — Tích hợp & Triển khai liên tục với GitHub Actions

- **Công cụ:** **GitHub Actions** — File kịch bản: `.github/workflows/ci-cd.yml`
- **Luồng Pipeline 3 giai đoạn:**
  1. **Build & Format Check:** Kích hoạt tự động khi có `push` hoặc `pull_request` vào `main`/`develop`. Sử dụng `actions/checkout@v4` và `actions/setup-java@v4` (JDK 21 + Maven cache) để kiểm tra chuẩn định dạng Java bằng `spotless:check`.
  2. **Test (Quality Gate):** Chạy `./mvnw -B -ntp verify` thực thi toàn bộ **99 bài test tự động** (Unit, Integration, ArchUnit, Security, Concurrency) và xuất báo cáo `surefire-reports` qua `actions/upload-artifact@v4`.
  3. **Docker Publish & Deploy:** Chỉ chạy khi bước Test **Passed** và code được merge vào `main` (`needs: build-and-test`). Sử dụng `docker/setup-buildx-action@v3`, `docker/login-action@v3`, `docker/build-push-action@v6` để tự động build & đẩy image gắn tag (`latest`, `v1.0.0`, `sha-...`) lên Docker Hub và kích hoạt deploy.
- **Lịch sử CI/CD:** Xem trực tiếp toàn bộ lịch sử chạy (bao gồm các lần chạy **Failed ❌** bị chặn lỗi sớm và **Passed ✅** màu xanh) tại tab **Actions**:  
  https://github.com/Tino1505/dat-lich-thu-y/actions

---

### 5.4. Các nội dung nâng cao & Tools ngoài (Deploy, Automation, Security)

1. **Server Deploy & Vận hành:**
   - **Triển khai Container:** Deploy Docker image lên nền tảng Cloud/VPS (`[Render / Railway / VPS]`) — Link live: `[Dán link deploy thực tế]`.
   - **Flyway Migration (`V1 → V3`):** Quản lý nâng cấp schema SQL Server có kiểm soát, không xóa bảng thủ công.
   - **Spring Boot Actuator (`/actuator/health`):** Theo dõi tình trạng hệ thống theo thời gian thực mà không lộ thông tin cấu hình nhạy cảm.
2. **Automation Quality Workflow:**
   - **Spotless (`googleJavaFormat` 1.24.0):** Tự động đảm bảo 100% mã nguồn Java đồng nhất phong cách giữa 5 thành viên.
   - **ArchUnit 1.4.0 (`ArchitectureTest`):** Kiểm tra tự động ranh giới kiến trúc 4 tầng (tầng `domain` không phụ thuộc tầng ngoài, `presentation` không giữ transaction/JPA trực tiếp).
   - **Browser Automation (`tools/browser-check`):** Tự động kiểm thử end-to-end trên Chrome cho 19 màn hình ở 3 độ phân giải (`390px / 768px / 1440px`), kiểm tra lỗi JS, tràn ngang và các luồng khám bệnh / mua hàng.
3. **Security Tools & Cơ chế bảo mật:**
   - **Spring Security 6:** Phân quyền chặt 3 vai trò (`ADMIN`, `DOCTOR`, `CUSTOMER`), bảo vệ CSRF, mã hóa mật khẩu `BCryptPasswordEncoder(10)`, bộ lọc `RequestThrottle` chống spam/brute-force, được xác minh bởi **41 test bảo mật** (`SecurityAccessTest`).
   - **Kiểm thử chống XSS (`xss-check.cjs`) & Trợ năng `axe-core`:** Xác nhận escape an toàn dữ liệu HTML/JS đầu vào và đạt **0 vi phạm WCAG 2.1 AA** trên 19 màn hình.
   - **Bảo mật Container:** Chạy ứng dụng dưới quyền non-root user `clinic` và tách hoàn toàn biến nhạy cảm khỏi mã nguồn (`.env.example`).
