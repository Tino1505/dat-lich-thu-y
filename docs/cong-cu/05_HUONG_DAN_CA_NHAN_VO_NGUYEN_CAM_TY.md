# HƯỚNG DẪN TRÌNH BÀY CÁ NHÂN ĐẠT 10 ĐIỂM — VÕ NGUYỄN CẨM TY

> **Thành viên:** Võ Nguyễn Cẩm Ty — **MSSV:** `2410060278`  
> **Vai trò trong nhóm:** Container Docker & Docker Hub – Cổng khách hàng  
> **Phân hệ phụ trách:** **Cổng khách hàng (Customer Portal)** — Thú cưng của tôi, Hồ sơ bệnh án, Hồ sơ cá nhân & OTP, Cửa hàng sản phẩm (Giỏ hàng / Thanh toán / Đơn hàng)  
> **Hạng mục Báo cáo chủ trì:** **2.5 Container với Docker & Docker Hub (1.0đ)**  
> **Nhánh Git phụ trách:** `feature/customer-docker`  
> **Thời lượng cá nhân lý tưởng:** **1 phút 45 giây – 2 phút** *(trình bày liền mạch 4 ý trong 1 lượt, bật camera xuyên suốt)*

---

## 1. Yêu cầu bắt buộc từ Đề cương (tránh bị trừ điểm oan)

Theo `ĐỀ CƯƠNG BÁO CÁO ĐỒ ÁN CUỐI KỲ.pdf` (Trang 1–2):
1. **Trình bày liền mạch trong 1 lượt** đầy đủ 4 phần:
   - **(1) Nội dung phân công** (chức năng Cổng khách hàng phụ trách trong đề tài)
   - **(2) UX/UI Tools** (các màn hình Cổng khách hàng & Cửa hàng trên Figma, giải thích Wireframe & Flow mua hàng/xem hồ sơ)
   - **(3) IDE AI AGENT** (tên IDE + Model chính, chuyển hóa Giao diện → Mã nguồn Spring Boot/Thymeleaf, **bắt buộc demo lịch sử chat với AI Agent** và tính năng tích hợp IDE như Plan / Preview / Test Debug)
   - **(4) Git Tools** (tên Tool sử dụng như GitHub Desktop / SourceTree, giải thích nhánh `feature/customer-docker` + lịch sử Commit, Push, PR, Merge)
2. **Bật camera xuyên suốt** trong suốt quá trình trình bày (và cả khi các thành viên khác báo cáo).
3. **UI Figma phải khớp với code thực tế** — đăng nhập sẵn tài khoản khách hàng (`khach1@cuncung.vn`) để đối chiếu mượt giữa Figma và web đang chạy!

---

## 2. Chuẩn bị 4 cửa sổ sẵn trước khi đến lượt (mở theo đúng thứ tự)

1. **Tab 1 — Figma (UX/UI Cổng Khách hàng & Cửa hàng):**
   - File thiết kế: https://www.figma.com/design/LSBuSkJ7a9ZkEEZzNKD9hI?node-id=6-2
   - Prototype Desktop: https://www.figma.com/proto/LSBuSkJ7a9ZkEEZzNKD9hI?node-id=6-2&starting-point-node-id=6%3A2
   - Zoom sẵn vào các màn hình: **Thú cưng của tôi**, **Hồ sơ bệnh án**, **Hồ sơ cá nhân**, và luồng **Sản phẩm → Giỏ hàng → Thanh toán → Nhận tại cửa hàng → Xác nhận đơn**.
2. **Tab 2 — Ứng dụng Web đang chạy (`http://localhost:8080`):**
   - Chạy sẵn bằng `./mvnw spring-boot:run` hoặc `docker compose up --build`.
   - Đăng nhập sẵn tài khoản Khách hàng: `khach1@cuncung.vn` / `Test@123`.
   - Mở sẵn trang **Thú cưng của tôi** hoặc **Cửa hàng sản phẩm** (`/products`, `/customer/pets`, `/customer/medical-records`, `/customer/profile`).
3. **Tab 3 — IDE AI Agent (`Antigravity` / `Cursor` / `VS Code + Copilot`):**
   - Mở sẵn các file tiêu biểu bạn phụ trách:
     - `src/main/java/com/cuncung/customer/presentation/customer/MyPetController.java`
     - `src/main/java/com/cuncung/customer/presentation/customer/ProfileController.java`
     - `src/main/java/com/cuncung/identity/presentation/customer/PhoneVerificationController.java`
     - `src/main/java/com/cuncung/commerce/presentation/customer/CartController.java` & `CheckoutController.java`
     - `src/main/java/com/cuncung/commerce/application/OrderService.java`
     - `src/main/resources/templates/customer/pets.html` & `cart.html`
   - **Mở sẵn panel Lịch sử Chat với AI Agent** (hiển thị rõ đoạn bạn dùng AI Agent lên **Plan**, sinh code Cổng khách hàng / Giỏ hàng / Hoàn kho an toàn, và chạy test).
   - *(Lưu ý khi chụp ảnh cho Báo cáo mục 2.2: chuyển IDE sang **Light Theme / nền trắng** theo đúng yêu cầu đề cương!)*
4. **Tab 4 — Git Tool (`GitHub Desktop` hoặc `SourceTree`) + Tab GitHub Repo:**
   - Repo: https://github.com/Tino1505/dat-lich-thu-y.git
   - Mở sẵn nhánh **`feature/customer-docker`**, lịch sử Commit và Pull Request đã review/merge vào `develop`.

---

## 3. Nội dung chi tiết 4 phần cần trình bày (bám sát Source Code thật)

### Phần A — Nội dung phân công (~15 giây)
- **Vai trò:** Chủ trì **Container hóa bằng Docker & Docker Hub** (`Dockerfile`, `docker-compose.yml`, quản lý Tags trên Registry Public) và phát triển toàn bộ **Cổng khách hàng (Customer Portal)**.
- **4 nhóm chức năng chính đã hiện thực trong source code:**
  1. **Thú cưng của tôi (`/customer/pets`):** Thêm, sửa, xem chi tiết hồ sơ thú cưng kèm ảnh đại diện và kiểm tra quyền sở hữu chặt chẽ — xử lý tại `MyPetController.java`, `PetService.java`, `templates/customer/pets.html`, `pet-detail.html`.
  2. **Hồ sơ bệnh án (`/customer/medical-records`):** Khách hàng chỉ xem được các bệnh án đã chốt (không lộ bản nháp của bác sĩ), xem lịch sử khám và đơn thuốc — xử lý tại `templates/customer/medical-records.html`, `medical-record-detail.html`.
  3. **Hồ sơ cá nhân & Xác thực OTP/SĐT (`/customer/profile`, `/verify-phone`):** Cập nhật thông tin chủ nuôi, đổi mật khẩu (thu hồi phiên cũ) và xác nhận số điện thoại — xử lý tại `ProfileController.java`, `ProfileService.java`, `PhoneVerificationController.java`, `templates/customer/profile.html`, `templates/auth/verify-phone.html`.
  4. **Cửa hàng sản phẩm, Giỏ hàng & Đơn mua (`/products`, `/customer/cart`, `/customer/checkout`, `/customer/orders`):** Xem danh mục/chi tiết sản phẩm, thêm vào giỏ, chọn giao hàng hoặc nhận tại quầy, đặt đơn và hủy đơn an toàn (chống trừ kho âm & chỉ hoàn kho đúng một lần) — xử lý tại `ProductController.java`, `CartController.java`, `CheckoutController.java`, `MyOrderController.java`, `CartService.java`, `OrderService.java`.

---

### Phần B — UX/UI Tools: Figma (~35 giây)
**Thao tác màn hình:** Chuyển sang **Tab 1 (Figma)** → chỉ khu vực màn hình Cổng Khách hàng & Cửa hàng → bấm **Prototype** chạy nhanh luồng `Sản phẩm (Đã đăng nhập) → Chi tiết → Giỏ hàng → Thanh toán → Nhận tại cửa hàng → Xác nhận đơn` → chuyển qua **Tab 2 (Web `localhost:8080`)** đối chiếu thực tế.

**Các ý chính cần nói:**
1. **Các màn hình bạn phụ trách thiết kế trong Figma:**
   - `Thú cưng của tôi` (dạng thẻ Pet Card có ảnh, giống loài, cân nặng và nút xem chi tiết/chỉnh sửa).
   - `Hồ sơ bệnh án` (danh sách lần khám đã chốt & màn hình chi tiết chẩn đoán/điều trị).
   - `Hồ sơ cá nhân & Xác thực SĐT/OTP`.
   - `Cửa hàng sản phẩm → Giỏ hàng → Thanh toán (Giao hàng / Nhận tại cửa hàng) → Đơn hàng của tôi`.
2. **Giải thích Wireframe & Flow chuyển màn hình:**
   - **Wireframe:** Sử dụng thanh điều hướng đồng bộ theo `layout/customer.html`, danh sách sản phẩm và thú cưng trình bày theo lưới Card trực quan; trang Giỏ hàng & Thanh toán chia 2 cột (Danh sách sản phẩm bên trái + Tóm tắt đơn hàng & nút thanh toán bên phải).
   - **Flow Prototype chính:** `Sản phẩm (Đã đăng nhập)` → `Chi tiết sản phẩm` → `Thêm vào giỏ hàng` → `Giỏ hàng` → `Thanh toán` → chọn `Nhận tại cửa hàng` → `Xác nhận đơn thành công`.
3. **Đối chiếu code thực tế:** Chuyển qua `localhost:8080` (đã đăng nhập `khach1@cuncung.vn`) lướt nhanh qua Thú cưng của tôi và Cửa hàng để chứng minh giao diện thực tế khớp 100% với Figma.

---

### Phần C — IDE AI AGENT (~40 giây)
**Thao tác màn hình:** Chuyển sang **Tab 3 (IDE)** → chỉ tên IDE & Model → cuộn **Lịch sử chat với AI Agent** → chỉ phần **Plan**, **Preview Code**, và **Test Debug** (chạy các bài test thương mại & đồng thời).

**Các ý chính cần nói:**
1. **Tên IDE & Model chính:**
   - **IDE:** `[Ghi đúng IDE bạn dùng, vd: Antigravity / Cursor / VS Code + GitHub Copilot]`
   - **Model sử dụng chính:** `[Ghi đúng Model bạn dùng, vd: Gemini / Claude Sonnet / GPT-4o]`
2. **Quy trình thực hiện hóa Giao diện (Figma) → Mã nguồn (Spring Boot + Thymeleaf):**
   - **Bước 1 — Lên kế hoạch (Plan):** Từ thiết kế Figma Cổng Khách hàng & Cửa hàng, yêu cầu AI Agent lập kế hoạch phân tách rõ module `customer` (`MyPetController`, `ProfileController`) và module `commerce` (`CartController`, `CheckoutController`, `OrderService`) kèm kiểm tra quyền sở hữu dữ liệu.
   - **Bước 2 — Preview Code:** Kiểm tra diff trước khi áp dụng cho các template `customer/pets.html`, `medical-records.html`, `cart.html`, `checkout.html`, `orders.html` và đảm bảo tái sử dụng `pet-card.html`.
   - **Bước 3 — Tính năng tích hợp IDE (Test & Debug):** Dùng Terminal/AI Agent kiểm thử và debug các bài toán khó về đồng thời & bảo mật:
     - `OrderServiceTest` (5 tests), `PromotionServiceTest` (6 tests), `ProductionOtpTest` (1 test), `AccountAccessIntegrationTest` (4 tests).
     - `StockConcurrencyTest` (1 test — chống bán vượt tồn kho đồng thời) & `OrderCancellationConcurrencyTest` (1 test — đảm bảo hủy đơn chỉ hoàn kho đúng 1 lần).
     - Kiểm thử end-to-end luồng mua hàng bằng `tools/browser-check/shop-flow.cjs` — tất cả đều **PASS**.
3. **Demo lịch sử chat (BẮT BUỘC):** Cuộn chậm 1–2 đoạn hội thoại thật với AI Agent (thấy rõ prompt bạn yêu cầu sinh code Cổng khách hàng / xử lý hoàn kho an toàn, bản Plan và kết quả test xanh).

---

### Phần D — Git Tools (~25 giây)
**Thao tác màn hình:** Chuyển sang **Tab 4 (GitHub Desktop / SourceTree)** → chọn nhánh **`feature/customer-docker`** → lướt **Commit History** → chuyển sang **GitHub Web (Pull Request)** đã merge.

**Các ý chính cần nói:**
1. **Công cụ sử dụng:** **GitHub Desktop** *(hoặc SourceTree)* kết hợp GitHub.
2. **Nhánh chính thực hiện:** Nhánh **`feature/customer-docker`** được tách từ nhánh `develop`.
3. **Lịch sử thao tác Git:**
   - Commit rõ ràng theo chuẩn Conventional Commits cho cả chức năng Cổng khách hàng lẫn cấu hình đóng gói Docker (`feat(customer): ...`, `chore(docker): ...`).
   - Sau khi chạy kiểm thử `./mvnw spotless:check verify` và test build Docker thành công, thực hiện **Push** lên remote, mở **Pull Request** vào `develop`, chờ thành viên khác **Code Review** rồi **Merge**.

---

## 4. Kịch bản lời thoại mẫu hoàn chỉnh (1 phút 55 giây — đọc tự nhiên)

> **[0:00 – 0:15 | Giới thiệu & Phân công]**  
> *"Em chào thầy/cô, em là **Võ Nguyễn Cẩm Ty**, MSSV **2410060278**. Trong dự án Cún Cưng, em phụ trách **Đóng gói Container Docker & Docker Hub** và phát triển toàn bộ **Cổng khách hàng** gồm: Thú cưng của tôi, Hồ sơ bệnh án, Hồ sơ cá nhân & OTP, cùng Cửa hàng sản phẩm."*
>
> **[0:15 – 0:50 | UX/UI Figma — Chuyển sang Tab Figma & Web]**  
> *"Về **UX/UI trên Figma**, em phụ trách thiết kế các màn hình Thú cưng của tôi, Hồ sơ bệnh án, Hồ sơ cá nhân và luồng mua sắm Cửa hàng. Về Wireframe, danh sách thú cưng và sản phẩm dùng lưới Card đồng bộ, còn Giỏ hàng và Thanh toán chia 2 cột rõ ràng giữa danh sách món và tóm tắt đơn hàng. Trên Prototype, Flow mua hàng đi từ **Sản phẩm (đã đăng nhập) → Chi tiết → Giỏ hàng → Thanh toán → chọn Nhận tại cửa hàng → Xác nhận đơn**. Chuyển sang giao diện chạy thực tế với tài khoản `khach1@cuncung.vn` — bố cục và màu sắc khớp hoàn toàn với bản thiết kế Figma."*
>
> **[0:50 – 1:30 | IDE AI Agent — Chuyển sang Tab IDE]**  
> *"Về **IDE AI Agent**, em sử dụng **[Tên IDE]** với model chính là **[Tên Model]**. Trên màn hình là lịch sử chat thật với AI Agent: em dùng chế độ **Plan** để chia rõ `MyPetController`, `ProfileController`, `PhoneVerificationController` và luồng `CartController`/`CheckoutController`/`OrderService`, sau đó kiểm tra qua **Preview Code** trước khi nhận code. Em cũng dùng Terminal tích hợp trong IDE để AI hỗ trợ debug và chạy vượt qua các bài kiểm thử quan trọng như `OrderServiceTest`, `StockConcurrencyTest` chống trừ kho âm và `OrderCancellationConcurrencyTest` đảm bảo hủy đơn chỉ hoàn kho đúng một lần."*
>
> **[1:30 – 1:55 | Git Tools — Chuyển sang GitHub Desktop & GitHub PR]**  
> *"Cuối cùng về **Git Tools**, em sử dụng **GitHub Desktop** làm việc trên nhánh **`feature/customer-docker`** tách từ `develop`. Mọi cập nhật chức năng khách hàng và file Docker đều được commit chuẩn Conventional Commits, push lên GitHub, tạo **Pull Request** để các bạn trong nhóm review rồi mới merge vào `develop`. Em xin hết phần trình bày cá nhân, mời bạn tiếp theo ạ!"*

---

## 5. Checklist tự kiểm tra của Võ Nguyễn Cẩm Ty (Video + Báo cáo mục 2.5 Docker)

- [ ] **Docker & Docker Hub (Chủ trì Mục 2.5 — 1.0đ):**
  - [ ] Chạy thật `docker compose up --build`, kiểm tra container ở trạng thái **Healthy** trên Docker Desktop và mở được `http://localhost:8080`.
  - [ ] Tạo repo **Public** trên **Docker Hub** (`<username>/cun-cung`), push image với **kỹ thuật Tags** (`v1.0.0`, `latest`, `sha-...`).
  - [ ] Viết giải thích chi tiết từng dòng "công thức" `Dockerfile` (Multi-stage build, `spotless:check verify`, non-root user `clinic`, `HEALTHCHECK`) và `docker-compose.yml` (port, env, volume `clinic-uploads`).
  - [ ] Chụp **≥ 3 ảnh Docker Desktop & Docker Hub** (Tab Images, Tab Containers Healthy, Trang Docker Hub Public hiển thị Tags) có chú thích rõ ràng.
- [ ] **Git thật:** Đã tạo nhánh `feature/customer-docker` từ `develop`, push lên GitHub, tạo PR có review & merge; gửi **≥ 1 ảnh Git** cho Bùi Thành Đạt (mục 2.3).
- [ ] **Ảnh AI Agent:** Chụp **≥ 1 ảnh IDE nền trắng** (phần Cổng Khách hàng / Giỏ hàng + Chat AI Agent) gửi Châu Trung Tín (mục 2.2).
- [ ] **Video Demo:** Bật camera xuyên suốt, mở sẵn 4 tab (Figma Customer/Shop → Localhost `khach1@cuncung.vn` → IDE & Lịch sử chat → GitHub Desktop), chạy thử đúng **1 phút 45 giây – 2 phút**.
