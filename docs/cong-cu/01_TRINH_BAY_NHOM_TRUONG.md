# KỊCH BẢN & TÀI LIỆU TRÌNH BÀY NHÓM TRƯỞNG (MỤC TIÊU 10/10)

> **Học phần:** Công cụ và môi trường phát triển phần mềm (CMP186)  
> **Đề tài:** Xây dựng Website Đặt lịch khám bệnh Thú y — **Cún Cưng**  
> **Người trình bày (Nhóm trưởng):** `[Tên Nhóm Trưởng]` *(cập nhật khi chốt phân công)*  
> **Repository:** https://github.com/Tino1505/dat-lich-thu-y.git  
> **Thời lượng mục tiêu của Nhóm trưởng:** **~4 – 5 phút** (Phần 1 Mở đầu: ~1 phút + Phần 2 Trình bày nhóm: ~3.5 – 4 phút; tổng video cả nhóm: **10 – 15 phút**)

---

## 0. Lưu ý bắt buộc để đạt 10 điểm (theo Đề cương CMP186)

- **Hình thức quay:** Quay màn hình họp nhóm (Google Meet / Zoom / MS Teams).
- **Camera:** **100% thành viên (5/5) tham gia và BẬT CAMERA** xuyên suốt toàn bộ video (từ lúc mở đầu đến lúc kết thúc).
- **Slide mở đầu:** Chỉ dùng **2 – 3 slide**, nói ngắn gọn trong **~1 phút**, không đọc chữ lan man.
- **Trình bày đúng trọng tâm 4 trụ cột nhóm:** (1) Plan Manager Tools (Trello), (2) Docker & Docker Hub, (3) CI/CD (GitHub Actions), (4) Nội dung nâng cao / Tools ngoài (Deploy, Automation, Security).
- **Minh chứng thực tế:** Mọi công cụ khi trình bày đều phải **mở màn hình thật** (Trello board, file `Dockerfile` & Docker Desktop/Docker Hub, tab GitHub Actions có lịch sử chạy, và màn hình hệ thống/tools vận hành).

---

## PHẦN 1: MỞ ĐẦU (~1 PHÚT | 2 – 3 SLIDE)

### Bố cục 3 Slide gợi ý

- **Slide 1 — Giới thiệu nhóm & Đề tài (20 giây):**
  - **Nhóm:** `[Số thứ tự nhóm]` — Học phần *Công cụ và môi trường phát triển phần mềm (CMP186)*
  - **Đề tài:** **Xây dựng Website Đặt lịch khám bệnh Thú y (Cún Cưng)**
  - **Danh sách thành viên (5 thành viên):**
    1. `2410060290` — Đỗ Tấn Phúc *(Quản lý dự án Trello – Đặt lịch khám)*
    2. `2410060248` — Châu Trung Tín *(UX/UI Figma & AI Agent – Khu vực công khai)*
    3. `2410060278` — Võ Nguyễn Cẩm Ty *(Docker & Docker Hub – Cổng khách hàng)*
    4. `2410060302` — Nguyễn Thị Ngọc Anh *(CI/CD GitHub Actions – Cổng bác sĩ)*
    5. `2410060219` — Bùi Thành Đạt *(Quản lý mã nguồn & Triển khai – Cổng Quản trị)*

- **Slide 2 — Kiến trúc & Công nghệ sử dụng (20 giây):**
  - **Kiến trúc:** Modular Monolith (10 module theo nghiệp vụ: `identity`, `customer`, `scheduling`, `clinical`, `commerce`, `billing`, `reporting`, `operations`, `site`, `platform`), tách 4 tầng `presentation → application → domain → infrastructure`.
  - **Backend:** Java 21, Spring Boot 3.5.16, Spring Security 6, Spring Data JPA, Flyway Migration, Spring Boot Actuator.
  - **Frontend:** Thymeleaf, Bootstrap, CSS Design Tokens (Be Vietnam Pro), Vanilla JavaScript theo trang.
  - **Database:** SQL Server (Dev/Prod qua Flyway V1–V3) & H2 Database (Demo/Test độc lập).

- **Slide 3 — Hệ sinh thái Công cụ (Tools) áp dụng (20 giây):**
  - **UX/UI:** Figma (56 màn hình, 183 component, Prototype Desktop & Mobile).
  - **AI Agent IDE:** `[Tên IDE nhóm dùng, vd: Cursor / Antigravity / VS Code Copilot]` + Model `[Claude / Gemini / GPT]`.
  - **Quản lý mã nguồn:** Git, GitHub, GitHub Desktop / SourceTree (GitFlow: `main`, `develop`, `feature/*`, `hotfix/*`).
  - **Quản lý dự án:** Trello (Board, Lists: Backlog/To-Do/In Progress/Done, Labels, Due Date, Checklist, Timeline/Calendar).
  - **Container & Registry:** Docker, Docker Compose, Docker Desktop, Docker Hub (Public Registry + Tags).
  - **CI/CD & Quality/Security:** GitHub Actions, Maven Wrapper, Spotless, ArchUnit, JUnit 5 (99 tests), Playwright/Chrome Browser Check & `axe-core` (WCAG 2.1 AA), XSS Check.

> **Lời thoại mẫu (Mở đầu — ~50 giây):**  
> *"Em chào thầy/cô, em là `[Tên Nhóm Trưởng]`, đại diện Nhóm `[STT]` gồm 5 thành viên là Phúc, Tín, Ty, Ngọc Anh và Đạt. Hôm nay nhóm em xin báo cáo đồ án cuối kỳ môn Công cụ và môi trường phát triển phần mềm với đề tài **Xây dựng Website Đặt lịch khám bệnh Thú y — Cún Cưng**. Về công nghệ, hệ thống sử dụng **Java 21, Spring Boot 3.5, Thymeleaf, SQL Server/H2** theo kiến trúc Modular Monolith. Trong quá trình phát triển, nhóm áp dụng đồng bộ quy trình chuẩn với **Figma, AI Agent IDE, Git/GitHub, Trello, Docker/Docker Hub, GitHub Actions** cùng các công cụ kiểm thử tự động và bảo mật. Sau đây là phần trình bày chi tiết của từng thành viên và phần tổng kết công cụ quản lý vận hành của nhóm."*

---

## PHẦN 2: TRÌNH BÀY NHÓM — NHÓM TRƯỞNG (~3.5 – 4 PHÚT)

*(Thực hiện ngay sau khi 5 thành viên hoàn tất phần trình bày cá nhân)*

---

### 2.1. Plan Manager Tools — Quản lý dự án bằng Trello (~50 giây)

**Màn hình cần mở khi demo:** Tab trình duyệt mở **Trello Board** (hiển thị đủ 4 cột List, mở nhanh 1 Card có Checklist + Member + Due Date + Label, và chuyển sang view **Calendar / Timeline** hoặc List theo Sprint/tuần).

#### Nội dung trọng tâm cần trình bày:
1. **Công cụ sử dụng:** **Trello** — Link dự án (Board Public): `[Dán link Trello Board của nhóm]`.
2. **Cấu trúc bảng quản lý (4 List chuẩn theo Đề cương):**
   - `Backlog`: Kho chứa toàn bộ thẻ (Card) công việc đã phân rã theo từng phân hệ nghiệp vụ.
   - `To-Do`: Các Card được đưa vào tuần/Sprint hiện tại, đã gán **Member** (người thực hiện), **Label** (phân hệ/mức ưu tiên) và **Due date** (deadline cụ thể).
   - `In Progress / Doing`: Các Card đang được thành viên phát triển trên nhánh `feature/*` tương ứng, có **Checklist** theo dõi các bước con.
   - `Done`: Các Card đã hoàn thành 100% checklist, pass `verify.sh`, được review PR và merge vào `develop`/`main`.
3. **Cách phân chia công việc & áp dụng thực tế trong Trello:**
   - Gắn **5 màu Label** tương ứng **5 phân hệ chức năng** khớp với 5 nhánh Git của 5 thành viên:
     - **Label 1 — Public UI & Figma:** Châu Trung Tín (`feature/public-ui`)
     - **Label 2 — Đặt lịch khám 4 bước & Guest Booking:** Đỗ Tấn Phúc (`feature/booking`)
     - **Label 3 — Cổng Khách hàng & Docker:** Võ Nguyễn Cẩm Ty (`feature/customer-docker`)
     - **Label 4 — Cổng Bác sĩ & CI/CD:** Nguyễn Thị Ngọc Anh (`feature/doctor-ci`)
     - **Label 5 — Cổng Quản trị, Git & Deploy:** Bùi Thành Đạt (`feature/admin-deploy`, `hotfix/home-csrf-session`)
   - **Sprint / Timeline theo tuần:** Gắn nhãn Sprint (`Sprint 1` → `Sprint 4`) và **Due Date** rõ ràng cho từng Card (Sprint 1: Phân tích & Figma → Sprint 2: Core Backend & Public/Booking → Sprint 3: Cổng Bác sĩ/Khách/Admin → Sprint 4: Docker, CI/CD, Testing & Deploy), xem trực quan bằng **Calendar / Timeline** trên Trello.
   - Mỗi Card đính kèm **Description + Checklist tiêu chí nghiệm thu + Link PR/Branch GitHub** để cả nhóm theo dõi tiến độ minh bạch.

> **Lời thoại mẫu (Trello — ~45 giây):**  
> *"Đầu tiên về công cụ quản lý dự án, nhóm em sử dụng **Trello**. Bảng công việc được tổ chức theo 4 cột List chuẩn: **Backlog, To-Do, In Progress và Done**. Nhóm chia công việc bằng các **Label màu** tương ứng 5 phân hệ của 5 thành viên; khi mở một Card cụ thể, thầy/cô có thể thấy đầy đủ người phụ trách (Member), deadline (Due date), Checklist tiêu chí nghiệm thu và link nhánh GitHub. Nhờ gắn Due date và nhãn Sprint theo từng tuần, nhóm dễ dàng theo dõi tiến độ từ thiết kế Figma, lập trình module đến Docker/CI/CD — hiện toàn bộ các task cốt lõi đã hoàn tất ở cột Done."*

---

### 2.2. Docker & Docker Hub — Đóng gói và Quản lý Image (~1 phút)

**Màn hình cần mở khi demo:**
1. File `Dockerfile` và `docker-compose.yml` trong IDE.
2. Ứng dụng **Docker Desktop** (tab *Images* và *Containers* đang chạy).
3. Trình duyệt mở **Docker Hub Public Repository** (hiển thị các `Tags` đã push).

#### A. Giải thích chi tiết "Công thức `Dockerfile`" thực tế của dự án (Multi-stage Build)

```dockerfile
# --- GIAI ĐOẠN 1: BUILD & VERIFY (Kiểm tra chất lượng & đóng gói JAR) ---
FROM maven:3.9.12-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml ./
COPY src ./src
RUN mvn -B -ntp spotless:check verify

# --- GIAI ĐOẠN 2: RUNTIME (Ảnh chạy gọn nhẹ & bảo mật) ---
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

**5 điểm ăn điểm tuyệt đối khi giải thích `Dockerfile`:**
1. **Multi-stage build (2 giai đoạn):**
   - *Stage 1 (`build`):* Dùng `maven:3.9.12-eclipse-temurin-21` để biên dịch và chạy luôn `mvn -B -ntp spotless:check verify` (kiểm tra chuẩn format code Spotless + chạy toàn bộ 99 unit/integration/security/architecture tests). Nếu code sai format hoặc fail test thì **không thể build ra image**.
   - *Stage 2 (`runtime`):* Chỉ dùng `eclipse-temurin:21-jre-alpine` (nhẹ, không chứa Maven, không chứa source code), chỉ copy đúng file `app.jar` sang — giúp giảm mạnh dung lượng image và giảm bề mặt tấn công.
2. **Bảo mật Non-root User:** Tạo group/user riêng `clinic:clinic`, cấp quyền thư mục `uploads` và chuyển sang `USER clinic:clinic` (không chạy container dưới quyền `root`).
3. **Biến môi trường linh hoạt (`ENV`):** Cho phép cấu hình `SPRING_PROFILES_ACTIVE` (`demo` / `dev` / `prod`) và `SERVER_ADDRESS=0.0.0.0` khi triển khai.
4. **Giám sát sức khỏe (`HEALTHCHECK`):** Cứ mỗi 30 giây tự kiểm tra endpoint `/actuator/health` trả về `"status":"UP"`, giúp Docker/orchestrator phát hiện container bị treo.
5. **Tối ưu build với `.dockerignore`:** Loại bỏ `target/`, `.git/`, `docs/`, `database/local/` để tăng tốc build context.

#### B. Giải thích `docker-compose.yml` thực tế:
```yaml
services:
  clinic:
    build: .
    ports:
      - "127.0.0.1:8080:8080"
    environment:
      SPRING_PROFILES_ACTIVE: demo
      SERVER_ADDRESS: 0.0.0.0
    volumes:
      - clinic-uploads:/app/uploads
volumes:
  clinic-uploads:
```
- Định nghĩa service `clinic` ánh xạ cổng `8080` về localhost (`127.0.0.1:8080:8080`).
- Gắn named volume `clinic-uploads:/app/uploads` để **lưu trữ bền vững** ảnh tải lên khi container restart/rebuild.
- Khi cần chạy với SQL Server thực tế, có thể mở rộng thêm service `mssql` hoặc truyền biến môi trường kết nối từ `.env.example`.

#### C. Quản lý và đưa Image lên Docker Hub Public (kỹ thuật Tags):
- Link Docker Hub Public: `https://hub.docker.com/r/<dockerhub-username>/cun-cung` *(điền link thật của nhóm)*
- **Chiến lược gắn Tag rõ ràng** (không chỉ dùng mỗi `latest`):
  - `latest`: phiên bản ổn định mới nhất từ nhánh `main`.
  - `v1.0.0`, `v1.1.0` (Semantic Versioning): đánh dấu từng đợt release để dễ rollback khi cần.
  - `sha-<commit>`: gắn theo mã commit Git trong CI/CD để truy vết chính xác phiên bản code.
- **Lệnh thực thi minh họa:**
  ```bash
  docker build -t <dockerhub-user>/cun-cung:v1.0.0 -t <dockerhub-user>/cun-cung:latest .
  docker login
  docker push <dockerhub-user>/cun-cung:v1.0.0
  docker push <dockerhub-user>/cun-cung:latest
  ```

> **Lời thoại mẫu (Docker — ~55 giây):**  
> *"Tiếp theo là phần đóng gói bằng **Docker**. Nhóm em thiết kế **Dockerfile dạng Multi-stage build**: ở stage 1 dùng image Maven 3.9.12 + JDK 21 chạy lệnh `mvn spotless:check verify` để đảm bảo vượt qua toàn bộ 99 bài kiểm thử rồi mới đóng gói JAR; sang stage 2 dùng `eclipse-temurin:21-jre-alpine` siêu nhẹ, tạo user non-root `clinic` để tăng bảo mật và cấu hình `HEALTHCHECK` gọi `/actuator/health`. File `docker-compose.yml` cấu hình ánh xạ cổng 8080 và gắn volume `clinic-uploads` để giữ dữ liệu upload. Trên Docker Desktop, container đang ở trạng thái **Healthy**, và image đã được đẩy lên **Docker Hub Public** với chiến lược gắn tag rõ ràng gồm `v1.0.0`, `latest` và tag theo commit SHA để thuận tiện triển khai và rollback."*

---

### 2.3. CI/CD — Tích hợp & Triển khai liên tục với GitHub Actions (~1 phút)

**Màn hình cần mở khi demo:**
1. File `.github/workflows/ci-cd.yml` trên GitHub / IDE.
2. Tab **Actions** trên GitHub Repository (`https://github.com/Tino1505/dat-lich-thu-y/actions`) hiển thị **lịch sử các lần chạy** (bao gồm cả trạng thái **Failed ❌** khi test/format lỗi và **Passed ✅** sau khi sửa).

> [!IMPORTANT]
> **Lưu ý kiểm tra trước khi quay:** Hiện tại trong thư mục source cục bộ chưa có thư mục `.github/workflows/`. Thành viên phụ trách CI/CD (Nguyễn Thị Ngọc Anh) cần tạo file `.github/workflows/ci-cd.yml` theo mẫu chuẩn bên dưới, cấu hình GitHub Secrets (`DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`), rồi push 1 commit cố ý lỗi format/test để lấy lịch sử **Failed ❌**, sau đó fix để có lịch sử **Passed ✅** (đáp ứng yêu cầu rubric *"≥ 3 màn hình có pipeline với các trạng thái khác nhau thành công/thất bại"*).

#### Kịch bản Pipeline chuẩn `.github/workflows/ci-cd.yml` (3 giai đoạn: Build → Test → Docker & Deploy):

```yaml
name: CI/CD Pipeline - Cun Cung

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main, develop ]

jobs:
  build-and-test:
    name: Build, Format Check & Test (99 Tests)
    runs-on: ubuntu-latest
    steps:
      - name: Checkout source code
        uses: actions/checkout@v4

      - name: Set up JDK 21 (Temurin)
        uses: actions/setup-java@v4
        with:
          java-version: '21'
          distribution: 'temurin'
          cache: 'maven'

      - name: Verify code format & run tests (Spotless + JUnit + ArchUnit)
        run: chmod +x mvnw && ./mvnw -B -ntp spotless:check verify

      - name: Upload test reports
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: surefire-reports
          path: target/surefire-reports/

  docker-publish-and-deploy:
    name: Build & Push Docker Image to Docker Hub
    needs: build-and-test
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - name: Checkout source code
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build and push image with tags
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: |
            ${{ secrets.DOCKERHUB_USERNAME }}/cun-cung:latest
            ${{ secrets.DOCKERHUB_USERNAME }}/cun-cung:v1.0.0
            ${{ secrets.DOCKERHUB_USERNAME }}/cun-cung:sha-${{ github.sha }}

      # (Tuỳ chọn nếu có webhook Render/VPS)
      # - name: Trigger Deploy Webhook
      #   run: curl -X POST "${{ secrets.DEPLOY_HOOK_URL }}"
```

#### Các điểm cần giải thích ngắn gọn khi demo:
- **Trigger (`on`):** Tự động kích hoạt mỗi khi có `push` hoặc `pull_request` vào `main` / `develop`.
- **Các Action thư viện chính & phiên bản:** `actions/checkout@v4`, `actions/setup-java@v4` (cache Maven tăng tốc build), `docker/setup-buildx-action@v3`, `docker/login-action@v3`, `docker/build-push-action@v6`.
- **Cổng kiểm soát chất lượng (Quality Gate):** Job `docker-publish-and-deploy` chỉ chạy khi `needs: build-and-test` thành công và đúng nhánh `main` — đảm bảo không bao giờ đẩy bản lỗi lên Docker Hub / Production.
- **Show lịch sử CI/CD:** Chỉ rõ 1 workflow từng **Failed** (vd: vi phạm Spotless / test fail) và workflow **Passed** xanh sau khi fix, mở log bước `verify` thấy `Tests run: 99, Failures: 0`.

> **Lời thoại mẫu (CI/CD — ~55 giây):**  
> *"Về quy trình **CI/CD**, nhóm sử dụng **GitHub Actions** với file cấu hình `.github/workflows/ci-cd.yml`. Mỗi khi có Pull Request hoặc push lên `develop` và `main`, job **build-and-test** sẽ tự động checkout mã nguồn bằng `actions/checkout@v4`, cài JDK 21 kèm Maven cache và chạy `./mvnw spotless:check verify` để kiểm tra chuẩn code cùng 99 test tự động. Chỉ khi vượt qua bước kiểm thử và được merge vào `main`, job thứ hai mới dùng `docker/build-push-action@v6` để tự động build và đẩy image gắn tag lên Docker Hub, sau đó kích hoạt deploy. Trên tab Actions, thầy/cô có thể thấy lịch sử pipeline gồm cả lần chạy lỗi đã được hệ thống chặn kịp thời và các lần chạy thành công màu xanh."*

---

### 2.4. Các nội dung nâng cao & Tools ngoài (Deploy, Automation, Security) (~1 phút)

**Màn hình cần mở khi demo:**
- Link website đã triển khai thực tế (hoặc sơ đồ kiến trúc Deploy + endpoint `/actuator/health`).
- Thư mục `tools/browser-check` & kết quả `docs/evidence/*.json` (hoặc chạy nhanh lệnh kiểm tra).

#### 3 nhóm công cụ nâng cao giúp dự án đạt trọn 1.0 điểm mục 2.7:

1. **Server Deploy & Database Migration:**
   - **Nền tảng triển khai:** `[Tên nền tảng nhóm deploy, vd: Render / Railway / VPS + Nginx HTTPS]` — Link live: `[Dán link deploy thực tế]`.
   - **Flyway Migration (`V1` → `V3`):** Quản lý phiên bản schema SQL Server tự động trong `src/main/resources/db/migration/sqlserver/`, không dùng script xóa/tạo lại bảng thủ công.
   - **Spring Boot Actuator (`/actuator/health`):** Theo dõi tình trạng sống/chết của ứng dụng mà không lộ thông tin kết nối nhạy cảm.
   - **Tách biến môi trường (`.env.example` & Profile `demo`/`dev`/`prod`):** Không hardcode mật khẩu DB hay tài khoản quản trị trong source code (`BootstrapAdmin` yêu cầu mật khẩu production ≥ 12 ký tự).

2. **Automation Quality Workflow (Tự động hóa kiểm tra chất lượng):**
   - **Spotless (`googleJavaFormat` 1.24.0):** Tự động kiểm chuẩn format mã nguồn Java đồng nhất cho cả 5 thành viên.
   - **ArchUnit 1.4.0 (`ArchitectureTest`):** Tự động kiểm tra 3 ranh giới kiến trúc (tầng `domain` không phụ thuộc tầng ngoài, `application` không phụ thuộc `presentation`, `presentation` không chứa transaction/JPA trực tiếp).
   - **Browser Automation Suite (`tools/browser-check`):** Tự động kiểm thử end-to-end bằng Node.js + Chrome trên 19 màn hình ở 3 kích thước (390px / 768px / 1440px), kiểm tra tràn ngang, lỗi JS, hành trình đặt khám (`flow.cjs`), mua hàng (`shop-flow.cjs`), cấp lại tài khoản (`account-flow.cjs`).

3. **Security Tools & Cơ chế bảo mật:**
   - **`axe-core` Accessibility Audit:** Quét tự động chuẩn WCAG 2.0 A/AA & WCAG 2.1 AA — đạt **0 vi phạm** trên 19 màn hình.
   - **XSS Verification (`xss-check.cjs`):** Tự động kiểm thử nhập payload HTML/JS vào tên khách hàng và xác nhận hệ thống escape an toàn.
   - **Spring Security 6 + 41 Security Tests (`SecurityAccessTest`):** Bảo vệ CSRF, phân quyền chặt 3 vai trò (`ADMIN`, `DOCTOR`, `CUSTOMER`), mã hóa mật khẩu `BCryptPasswordEncoder(10)`, bộ lọc `RequestThrottle` chống spam/brute-force, và khóa chống đặt trùng lịch / hoàn kho đồng thời (`ConcurrentBookingTest`, `StockConcurrencyTest`).

> **Lời thoại mẫu (Tools mở rộng & Kết thúc — ~55 giây):**  
> *"Cuối cùng là các công cụ nâng cao giúp vận hành hệ thống an toàn và chuyên nghiệp. Về **Deploy**, ứng dụng được triển khai từ Docker image lên `[Render/Railway/VPS]` kết hợp **Flyway** quản lý phiên bản database và **Spring Boot Actuator** giám sát sức khỏe tại `/actuator/health`. Về **Automation Workflow**, nhóm tích hợp **Spotless** chuẩn hóa code, **ArchUnit** tự động kiểm tra ranh giới kiến trúc, và bộ **Browser Automation** (`tools/browser-check`) kiểm tra tự động 19 màn hình responsive. Về **Security**, hệ thống áp dụng **Spring Security 6** (CSRF, RBAC, BCrypt, RequestThrottle) với 41 test bảo mật, kết hợp quét **XSS tự động** và **axe-core** đạt 0 lỗi trợ năng. Phần trình bày của nhóm em xin kết thúc tại đây, cảm ơn thầy/cô đã lắng nghe!"*

---

## PHỤ LỤC: CHECKLIST MỞ SẴN TAB TRƯỚC KHI BẤM QUAY (NHÓM TRƯỞNG)

- [ ] Slide mở đầu (đúng 2–3 slide, cỡ chữ to rõ).
- [ ] Tab 1: **Trello** (Board 4 cột + Card mẫu có Checklist/Member/Due Date + Calendar/Timeline, đã đăng nhập sẵn).
- [ ] Tab 2: **IDE** mở sẵn `Dockerfile`, `docker-compose.yml`, `.github/workflows/ci-cd.yml`.
- [ ] App **Docker Desktop** đang mở sẵn (Container `cun-cung` trạng thái `Running / Healthy`).
- [ ] Tab 3: **Docker Hub** hiển thị repo public và các `Tags` (`v1.0.0`, `latest`, `sha-...`).
- [ ] Tab 4: **GitHub Actions** hiển thị lịch sử workflow (có cả `Failed` và `Passed`).
- [ ] Tab 5: **Website đã Deploy** + endpoint `/actuator/health` trả về `{"status":"UP"}`.
- [ ] Kiểm tra mic rõ, 5/5 thành viên đã bật camera, đồng hồ bấm giờ mục tiêu tổng video **12 – 14 phút** (an toàn trong khung 10 – 15 phút).
