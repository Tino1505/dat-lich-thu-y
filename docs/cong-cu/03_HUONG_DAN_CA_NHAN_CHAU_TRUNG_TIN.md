# HƯỚNG DẪN TRÌNH BÀY CÁ NHÂN ĐẠT 10 ĐIỂM — CHÂU TRUNG TÍN

> **Thành viên:** Châu Trung Tín — **MSSV:** `2410060248`  
> **Vai trò trong nhóm:** Phụ trách UX/UI (Figma) & AI Agent  
> **Phân hệ phụ trách:** **Khu vực công khai (Public & Auth)** — Trang chủ, Dịch vụ Khám & Spa, Đăng nhập, Đăng ký, Giao diện Mobile  
> **Hạng mục Báo cáo chủ trì:** **2.1 Thiết kế UX/UI (0.5đ)** & **2.2 Phát triển hệ thống với AI Agent (1.0đ)**  
> **Nhánh Git phụ trách:** `feature/public-ui`  
> **Thời lượng cá nhân lý tưởng:** **1 phút 45 giây – 2 phút** *(trình bày liền mạch 4 ý trong 1 lượt, bật camera xuyên suốt)*

---

## 1. Yêu cầu bắt buộc từ Đề cương (tránh bị trừ điểm oan)

Theo `ĐỀ CƯƠNG BÁO CÁO ĐỒ ÁN CUỐI KỲ.pdf` (Trang 1–2):
1. **Trình bày liền mạch trong 1 lượt** đầy đủ 4 phần:
   - **(1) Nội dung phân công** (chức năng phụ trách trong đề tài)
   - **(2) UX/UI Tools** (các màn hình được phân công thiết kế, giải thích Wireframe, Design System & Flow chuyển màn hình)
   - **(3) IDE AI AGENT** (tên IDE + Model chính, chuyển hóa Giao diện → Mã nguồn, **bắt buộc demo lịch sử chat với AI Agent** và tính năng tích hợp IDE như Plan / Preview / MCP / Test Debug)
   - **(4) Git Tools** (tên Tool sử dụng như GitHub Desktop / SourceTree, giải thích nhánh `feature/public-ui` + lịch sử Commit, Push, PR, Merge)
2. **Bật camera xuyên suốt** trong suốt quá trình trình bày (và cả khi các thành viên khác báo cáo).
3. **UI Figma phải giống code thực tế** — vì bạn là người chủ trì UX/UI, hãy đối chiếu nhanh cả giao diện **Desktop** và **Mobile (390px)** để ghi điểm tuyệt đối!

---

## 2. Chuẩn bị 4 cửa sổ sẵn trước khi đến lượt (mở theo đúng thứ tự)

1. **Tab 1 — Figma (UX/UI & Design System):**
   - File thiết kế: https://www.figma.com/design/LSBuSkJ7a9ZkEEZzNKD9hI?node-id=6-2
   - Prototype Desktop: https://www.figma.com/proto/LSBuSkJ7a9ZkEEZzNKD9hI?node-id=6-2&starting-point-node-id=6%3A2
   - Prototype Mobile: https://www.figma.com/proto/LSBuSkJ7a9ZkEEZzNKD9hI?node-id=8-2245&starting-point-node-id=8%3A2245
   - Mở sẵn 3 trang trong file: **Components & Tokens**, **Desktop & Luồng nghiệp vụ** (khu vực Trang chủ, Dịch vụ, Đăng nhập/Đăng ký), và **Mobile**.
2. **Tab 2 — Ứng dụng Web đang chạy (`http://localhost:8080/`):**
   - Chạy sẵn bằng `./mvnw spring-boot:run` hoặc `start.bat`.
   - Mở sẵn Trang chủ (`/`), chuẩn bị bấm nhanh qua `/services` và `/login`, bật sẵn **Chrome DevTools chế độ Mobile (390px)** ở 1 tab phụ hoặc bấm `F12` để show responsive.
3. **Tab 3 — IDE AI Agent (`Antigravity` / `Cursor` / `VS Code + Copilot`):**
   - Mở sẵn các file tiêu biểu bạn phụ trách:
     - `src/main/java/com/cuncung/site/presentation/publicsite/HomeController.java`
     - `src/main/java/com/cuncung/site/presentation/publicsite/PublicCatalogController.java`
     - `src/main/java/com/cuncung/identity/presentation/publicsite/AuthController.java`
     - `src/main/resources/templates/public/home.html` & `src/main/resources/static/css/style.css`
   - **Mở sẵn panel Lịch sử Chat với AI Agent** (hiển thị rõ đoạn prompt chuyển đổi từ Figma Design Tokens sang Thymeleaf + CSS, chế độ **Plan**, **Preview Code**, và kiểm tra giao diện/test).
   - *(Lưu ý khi chụp ảnh cho Báo cáo mục 2.2: chuyển IDE sang **Light Theme / nền trắng** theo đúng yêu cầu đề cương!)*
4. **Tab 4 — Git Tool (`GitHub Desktop` hoặc `SourceTree`) + Tab GitHub Repo:**
   - Repo: https://github.com/Tino1505/dat-lich-thu-y.git
   - Mở sẵn nhánh **`feature/public-ui`**, lịch sử Commit (`feat(ui): ...`) và Pull Request đã review/merge vào `develop`.

---

## 3. Nội dung chi tiết 4 phần cần trình bày (bám sát Source Code thật)

### Phần A — Nội dung phân công (~15 giây)
- **Vai trò:** Chủ trì **Thiết kế UX/UI (Figma)**, thiết lập **Design System**, chuẩn hóa quy trình làm việc với **AI Agent** cho nhóm, và phát triển toàn bộ **Khu vực công khai & Xác thực (Public & Auth)**.
- **Các chức năng chính đã hiện thực trong source code:**
  1. **Trang chủ (`/`):** Hero banner, danh mục nổi bật, dịch vụ khám & Spa tiêu biểu, lời kêu gọi đặt lịch nhanh — xử lý tại `HomeController.java` + `templates/public/home.html`.
  2. **Trang Dịch vụ Khám & Spa (`/services`):** Hiển thị danh mục dịch vụ, giá, thời lượng khám/Spa, nút đặt lịch trực tiếp — xử lý tại `PublicCatalogController.java` + `templates/public/services.html` + fragment `service-card.html`.
  3. **Đăng nhập & Đăng ký (`/login`, `/register`):** Form xác thực tích hợp Spring Security + CSRF token, thông báo lỗi rõ ràng, chuyển hướng theo vai trò (`RoleBasedSuccessHandler`) — xử lý tại `AuthController.java` + `templates/auth/login.html`, `register.html`.
  4. **Layout công khai & Giao diện Mobile Responsive:** Xây dựng layout chung `templates/layout/public.html` và bộ CSS Design Tokens (`static/css/style.css`, `experience.css`, `fonts.css`), tương thích mượt trên 390px / 768px / 1440px (đạt **0 vi phạm axe-core WCAG 2.1 AA** và không tràn ngang).

---

### Phần B — UX/UI Tools: Figma (~40 giây)
**Thao tác màn hình:** Chuyển sang **Tab 1 (Figma)** → lướt nhanh trang **Components & Tokens** → chỉ khu vực **Trang chủ / Dịch vụ / Đăng nhập / Mobile** → bấm **Prototype** chạy nhanh 1 luồng → chuyển qua **Tab 2 (Web `localhost:8080`)** đối chiếu thực tế.

**Các ý chính cần nói (vì bạn là người chủ trì UX/UI nên cần nêu rõ số liệu chuẩn):**
1. **Tổng quan File Figma & Design System:**
   - File Figma tổ chức khoa học thành **3 trang**: *Desktop & Luồng nghiệp vụ*, *Mobile*, và *Components & Tokens*.
   - Quy mô: **56 màn hình/trạng thái** (48 Desktop + 8 Mobile), **183 component**, **407 instance**, **12 biến màu/khoảng cách (CSS Tokens)**, sử dụng đồng nhất bộ chữ **Be Vietnam Pro**.
2. **Các màn hình bạn trực tiếp phụ trách thiết kế:**
   - `Trang chủ (Desktop & Mobile)`, `Dịch vụ Khám & Spa`, `Đăng nhập`, `Đăng ký`, và `Menu điều hướng Mobile (trạng thái mở/đóng)`.
3. **Giải thích Wireframe & Flow chuyển màn hình:**
   - **Wireframe:** Thiết kế phân cấp thị giác rõ (Header điều hướng cố định → Hero CTA đặt lịch ngay → Khối thẻ dịch vụ dạng Grid 3 cột trên Desktop, tự động gộp 1 cột trên Mobile).
   - **Flow Prototype Desktop:** `Trang chủ` → bấm `Dịch vụ Khám & Spa` hoặc nút `Đặt lịch ngay` (có trạng thái hover/press với *Smart Animate*) → chuyển sang `Đặt lịch` / `Đăng nhập` / `Đăng ký` (hiệu ứng *Dissolve*).
   - **Flow Prototype Mobile:** `Trang chủ Mobile (390px)` → mở `Hamburger Menu` → chọn `Đặt lịch` → hoàn tất luồng trên màn hình nhỏ.
4. **Đối chiếu code thực tế:** Mở `localhost:8080/` và `localhost:8080/services` (kèm thu nhỏ về Mobile 390px) để chứng minh giao diện web giống hệt bản thiết kế Figma.

---

### Phần C — IDE AI AGENT (~40 giây)
**Thao tác màn hình:** Chuyển sang **Tab 3 (IDE)** → chỉ tên IDE & Model → cuộn **Lịch sử chat với AI Agent** → chỉ rõ bước **Plan**, **Preview Code**, và **kiểm tra giao diện/test**.

**Các ý chính cần nói:**
1. **Tên IDE & Model chính:**
   - **IDE:** `[Ghi đúng IDE bạn dùng, vd: Antigravity / Cursor / VS Code + GitHub Copilot]`
   - **Model sử dụng chính:** `[Ghi đúng Model bạn dùng, vd: Gemini / Claude Sonnet / GPT-4o]`
2. **Quy trình thực hiện hóa Giao diện (Figma) → Mã nguồn (Thymeleaf + CSS):**
   - **Thiết lập Rules & Mẫu Prompt chung cho nhóm:** Quy định rõ kiến trúc 4 tầng, sử dụng CSS Tokens đồng bộ từ Figma (`style.css`), chuẩn hóa Thymeleaf fragment (`templates/layout/fragments/`) để cả 5 thành viên sinh code nhất quán.
   - **Bước 1 — Lên kế hoạch (Plan):** Yêu cầu AI Agent phân tích layout Figma khu vực Public & Auth, lập kế hoạch chia nhỏ `layout/public.html`, `service-card.html`, `home.html`, `services.html`, `login.html`, `register.html`.
   - **Bước 2 — Preview Code & Tinh chỉnh:** Xem trước diff code HTML/CSS/Controller trước khi áp dụng, đảm bảo không nhúng JS dài vào template và tuân thủ chuẩn ngữ nghĩa HTML.
   - **Bước 3 — Tính năng tích hợp IDE (MCP / Browser Check / Test Debug):**
     - Kết nối **Figma MCP** (nếu bạn dùng trực tiếp để đọc token/layout từ Figma) hoặc đối chiếu trực tiếp từ Design System.
     - Dùng Terminal/AI Agent chạy kiểm tra tự động `tools/browser-check` (`check.cjs`) xác nhận **19 màn hình không lỗi JS, không tràn ngang ở 390/768/1440px và 0 lỗi axe WCAG 2.1 AA**.
3. **Demo lịch sử chat (BẮT BUỘC):** Cuộn chậm 1–2 đoạn hội thoại thật với AI Agent (thấy rõ prompt bạn yêu cầu chuyển thiết kế sang Thymeleaf/CSS, bản Plan và kết quả code).

---

### Phần D — Git Tools (~25 giây)
**Thao tác màn hình:** Chuyển sang **Tab 4 (GitHub Desktop / SourceTree)** → chọn nhánh **`feature/public-ui`** → lướt **Commit History** → chuyển sang **GitHub Web (Pull Request)** đã merge.

**Các ý chính cần nói:**
1. **Công cụ sử dụng:** **GitHub Desktop** *(hoặc SourceTree)* kết hợp GitHub.
2. **Nhánh chính thực hiện:** Nhánh **`feature/public-ui`** được tách từ nhánh `develop`.
3. **Lịch sử thao tác Git:**
   - Các commit chia nhỏ, đặt tên theo chuẩn Conventional Commits (ví dụ: `feat(ui): redesign services page and service cards with Modern Pet Care UI`, `feat(ui): update hero, category, and service cards`, `feat(ui): complete UI/UX tickets UI-01 to UI-17`).
   - Sau khi kiểm tra giao diện & chạy `./mvnw spotless:check verify`, thực hiện **Push** lên remote, tạo **Pull Request** từ `feature/public-ui` vào `develop`, chờ thành viên khác **Code Review** rồi mới **Merge**.

---

## 4. Kịch bản lời thoại mẫu hoàn chỉnh (1 phút 55 giây — đọc tự nhiên)

> **[0:00 – 0:15 | Giới thiệu & Phân công]**  
> *"Em chào thầy/cô, em là **Châu Trung Tín**, MSSV **2410060248**. Trong dự án Cún Cưng, em phụ trách **Thiết kế UX/UI trên Figma**, chuẩn hóa quy trình **AI Agent** cho nhóm và phát triển **Khu vực công khai** gồm: Trang chủ, Dịch vụ Khám & Spa, Đăng nhập, Đăng ký và giao diện Mobile."*
>
> **[0:15 – 0:55 | UX/UI Figma — Chuyển sang Tab Figma & Web]**  
> *"Đầu tiên về **UX/UI**, nhóm thiết kế toàn bộ trên **Figma** với 3 trang: Components & Tokens, Desktop và Mobile — tổng cộng **56 màn hình, 183 component và 12 CSS tokens** dùng font **Be Vietnam Pro**. Ở phần em phụ trách, Wireframe được chia bố cục rõ ràng với Header cố định, Hero đặt lịch nhanh và lưới thẻ dịch vụ tự động co giãn về 1 cột trên Mobile. Về Flow Prototype: từ **Trang chủ**, người dùng có thể bấm xem **Dịch vụ Khám & Spa**, bấm nút **Đặt lịch ngay** có hiệu ứng Smart Animate, hoặc chuyển sang **Đăng nhập/Đăng ký**; tương tự trên **Prototype Mobile 390px** với menu mở rộng. Chuyển sang web chạy thực tế trên localhost — cả giao diện Desktop lẫn Mobile đều khớp hoàn toàn với Figma."*
>
> **[0:55 – 1:35 | IDE AI Agent — Chuyển sang Tab IDE]**  
> *"Tiếp theo về **IDE AI Agent**, em sử dụng **[Tên IDE]** với model chính là **[Tên Model]**. Trên màn hình là lịch sử chat thật với AI Agent: em thiết lập bộ quy tắc để đồng bộ CSS Tokens từ Figma, sau đó dùng chế độ **Plan** để lên kế hoạch tách `layout/public.html`, các fragment thẻ dịch vụ và các controller `HomeController`, `PublicCatalogController`, `AuthController`. Em kiểm tra kỹ qua **Preview Code** trước khi áp dụng, đồng thời dùng Terminal trong IDE chạy bộ kiểm tra trình duyệt để xác nhận không lỗi JS, không tràn ngang trên Mobile và đạt 0 vi phạm trợ năng WCAG."*
>
> **[1:35 – 1:55 | Git Tools — Chuyển sang GitHub Desktop & GitHub PR]**  
> *"Cuối cùng về **Git Tools**, em sử dụng **GitHub Desktop**. Em làm việc trên nhánh **`feature/public-ui`** tách từ `develop`. Như lịch sử commit hiển thị, mỗi thay đổi giao diện đều được commit theo chuẩn `feat(ui): ...`, push lên GitHub, tạo **Pull Request** để các bạn trong nhóm review rồi mới merge vào `develop`. Em xin hết phần trình bày, mời bạn tiếp theo ạ!"*

---

## 5. Checklist tự kiểm tra của Châu Trung Tín (Video + Báo cáo mục 2.1 & 2.2)

- [ ] **Figma Public:** Đã bật quyền *Anyone with the link can view* cho file Figma và 2 Prototype (Desktop & Mobile).
- [ ] **Git thật:** Đã tạo nhánh `feature/public-ui` từ `develop`, push lên GitHub, tạo PR có review & merge; gửi **≥ 1 ảnh Git** cho Bùi Thành Đạt (mục 2.3).
- [ ] **Báo cáo Mục 2.1 (UX/UI — 0.5đ):** Có link Figma bắt buộc, đủ Wireframe + UI High-fidelity + Prototype Flow + Design System, và **≥ 10 ảnh màn hình có chú thích** khớp code thật.
- [ ] **Báo cáo Mục 2.2 (AI Agent — 1.0đ):** Có tên IDE & các Model, Kiến trúc Modular Monolith + Folder structure + mô tả FE/BE/DB, thể hiện Plan + Preview Code + MCP/Test Debug, và tổng hợp đủ **≥ 5 ảnh nền trắng** (mỗi thành viên ≥ 1 ảnh) có chú thích.
- [ ] **Video Demo:** Bật camera xuyên suốt, mở sẵn 4 tab (Figma → Localhost Desktop/Mobile → IDE & Lịch sử chat → GitHub Desktop), bấm giờ chạy thử gói gọn trong **1 phút 45 giây – 2 phút**.
