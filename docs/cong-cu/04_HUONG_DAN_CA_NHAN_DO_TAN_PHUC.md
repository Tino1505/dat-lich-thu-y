# HƯỚNG DẪN TRÌNH BÀY CÁ NHÂN ĐẠT 10 ĐIỂM — ĐỖ TẤN PHÚC

> **Thành viên:** Đỗ Tấn Phúc — **MSSV:** `2410060290`  
> **Vai trò trong nhóm:** Quản lý dự án (Trello) – Đặt lịch khám  
> **Phân hệ phụ trách:** **Đặt lịch khám (Booking)** — Khách vãng lai đặt lịch, Đặt lịch 4 bước cho khách hàng, Lịch hẹn của tôi (xem / đổi / hủy lịch)  
> **Hạng mục Báo cáo chủ trì:** **2.4 Quản lý dự án — Trello (1.0đ)**  
> **Nhánh Git phụ trách:** `feature/booking`  
> **Thời lượng cá nhân lý tưởng:** **1 phút 45 giây – 2 phút** *(trình bày liền mạch 4 ý trong 1 lượt, bật camera xuyên suốt)*

---

## 1. Yêu cầu bắt buộc từ Đề cương (tránh bị trừ điểm oan)

Theo `ĐỀ CƯƠNG BÁO CÁO ĐỒ ÁN CUỐI KỲ.pdf` (Trang 1–2):
1. **Trình bày liền mạch trong 1 lượt** đầy đủ 4 phần:
   - **(1) Nội dung phân công** (chức năng Đặt lịch khám phụ trách trong đề tài)
   - **(2) UX/UI Tools** (các màn hình Đặt lịch & Lịch hẹn của tôi trên Figma, giải thích Wireframe & Flow 4 bước)
   - **(3) IDE AI AGENT** (tên IDE + Model chính, chuyển hóa Giao diện → Mã nguồn Spring Boot/REST API/JS, **bắt buộc demo lịch sử chat với AI Agent** và tính năng tích hợp IDE như Plan / Preview / Test Debug)
   - **(4) Git Tools** (tên Tool sử dụng như GitHub Desktop / SourceTree, giải thích nhánh `feature/booking` + lịch sử Commit, Push, PR, Merge)
2. **Bật camera xuyên suốt** trong suốt quá trình trình bày (và cả khi các thành viên khác báo cáo).
3. **UI Figma phải khớp với code thực tế** — demo nhanh luồng chọn dịch vụ, bác sĩ và khung giờ trống bằng AJAX trên web để ghi điểm tối đa!

---

## 2. Chuẩn bị 4 cửa sổ sẵn trước khi đến lượt (mở theo đúng thứ tự)

1. **Tab 1 — Figma (UX/UI Đặt lịch khám):**
   - File thiết kế: https://www.figma.com/design/LSBuSkJ7a9ZkEEZzNKD9hI?node-id=6-2
   - Prototype Desktop: https://www.figma.com/proto/LSBuSkJ7a9ZkEEZzNKD9hI?node-id=6-2&starting-point-node-id=6%3A2
   - Zoom sẵn vào luồng **Trang chủ → Đặt lịch (4 bước) → Xác nhận thành công → Lịch hẹn của tôi**.
2. **Tab 2 — Ứng dụng Web đang chạy (`http://localhost:8080/booking` & `/customer/appointments`):**
   - Chạy sẵn bằng `./mvnw spring-boot:run` hoặc `start.bat`.
   - Mở sẵn 1 tab khách vãng lai tại `http://localhost:8080/booking` (hoặc đăng nhập sẵn `khach1@cuncung.vn` / `Test@123` để mở luồng Đặt lịch 4 bước & Lịch hẹn của tôi).
3. **Tab 3 — IDE AI Agent (`Antigravity` / `Cursor` / `VS Code + Copilot`):**
   - Mở sẵn các file tiêu biểu bạn phụ trách:
     - `src/main/java/com/cuncung/scheduling/presentation/customer/BookingController.java`
     - `src/main/java/com/cuncung/scheduling/presentation/publicsite/PublicBookingController.java`
     - `src/main/java/com/cuncung/scheduling/presentation/api/BookingApiController.java`
     - `src/main/java/com/cuncung/scheduling/application/AppointmentService.java`
     - `src/main/resources/templates/customer/booking.html` & `src/main/resources/static/js/booking-customer.js`
   - **Mở sẵn panel Lịch sử Chat với AI Agent** (hiển thị rõ đoạn bạn dùng AI Agent lên **Plan**, sinh code luồng đặt lịch 4 bước + REST API AJAX + khóa chống trùng lịch, và chạy test).
   - *(Lưu ý khi chụp ảnh cho Báo cáo mục 2.2: chuyển IDE sang **Light Theme / nền trắng** theo đúng yêu cầu đề cương!)*
4. **Tab 4 — Git Tool (`GitHub Desktop` hoặc `SourceTree`) + Tab GitHub Repo:**
   - Repo: https://github.com/Tino1505/dat-lich-thu-y.git
   - Mở sẵn nhánh **`feature/booking`**, lịch sử Commit (`feat(booking): ...`) và Pull Request đã review/merge vào `develop`.

---

## 3. Nội dung chi tiết 4 phần cần trình bày (bám sát Source Code thật)

### Phần A — Nội dung phân công (~15 giây)
- **Vai trò:** Chủ trì **Quản lý dự án trên Trello** (Backlog, Sprint/Timeline, phân việc) và phát triển toàn bộ phân hệ **Đặt lịch khám (Booking)** — lõi nghiệp vụ quan trọng nhất của hệ thống.
- **Các chức năng chính đã hiện thực trong source code:**
  1. **Khách vãng lai đặt lịch (`/booking`):** Cho phép khách chưa có tài khoản chọn dịch vụ, bác sĩ, ngày/giờ trống và gửi thông tin liên hệ + thú cưng nhanh chóng — xử lý tại `PublicBookingController.java`, `GuestBookingService.java`, `templates/public/booking.html`, `booking-success.html`, `static/js/booking-guest.js`.
  2. **Đặt lịch 4 bước cho khách hàng (`/customer/booking`):** Chọn thú cưng → Chọn dịch vụ (Khám/Spa) → Chọn bác sĩ & khung giờ trống theo thời gian thực qua AJAX REST API (`BookingApiController.java`: `/api/v1/services/**`, `/api/v1/doctors/**`, `/api/v1/availability/**`) → Xác nhận đặt lịch — xử lý tại `BookingController.java`, `templates/customer/booking.html`, `static/js/booking-customer.js`.
  3. **Lịch hẹn của tôi — Xem, Đổi & Hủy lịch (`/customer/appointments`):** Xem danh sách lịch đã đặt, xem chi tiết, đổi lịch hoặc hủy lịch kèm quy tắc an toàn — xử lý tại `AppointmentService.java`, `templates/customer/appointments.html`, `appointment-detail.html`.
  4. **Bất biến nghiệp vụ & Chống trùng lịch:** Khóa chống trùng bác sĩ/thú cưng (`AppointmentService`), giới hạn công suất chỗ Spa theo từng khung giờ (`ResourceCapacityPolicy`), đổi lịch thất bại tự động rollback giữ lịch cũ (`RescheduleRollbackTest`).

---

### Phần B — UX/UI Tools: Figma (~35 giây)
**Thao tác màn hình:** Chuyển sang **Tab 1 (Figma)** → chỉ các màn hình Đặt lịch & Lịch hẹn → bấm **Prototype** chạy nhanh luồng `Trang chủ → Đặt lịch → Chọn giờ → Xác nhận thành công` → chuyển qua **Tab 2 (Web `localhost:8080/booking`)** đối chiếu thực tế.

**Các ý chính cần nói:**
1. **Các màn hình bạn phụ trách thiết kế trong Figma:**
   - `Đặt lịch khách vãng lai` & `Đặt lịch 4 bước (Khách đã đăng nhập)`.
   - `Xác nhận đặt lịch thành công (Booking Success)` hiển thị mã lịch hẹn, bác sĩ, khung giờ và hướng dẫn.
   - `Lịch hẹn của tôi (Danh sách & Chi tiết lịch hẹn)` kèm nút thao tác Đổi lịch / Hủy lịch và badge trạng thái rõ màu.
2. **Giải thích Wireframe & Flow chuyển màn hình:**
   - **Wireframe:** Áp dụng bố cục Wizard từng bước (Stepper 4 bước phía trên, danh sách lựa chọn bên trái và khung tóm tắt lịch hẹn bên phải) giúp khách không bị rối khi chọn nhiều thông tin.
   - **Flow Prototype:** `Trang chủ` → bấm `Đặt lịch` → chọn dịch vụ/bác sĩ/khung giờ trống → bấm `Xác nhận đặt lịch` → chuyển sang màn hình `Đặt lịch thành công` → bấm `Xem lịch hẹn của tôi` để theo dõi hoặc hủy lịch.
3. **Đối chiếu code thực tế:** Chuyển qua `localhost:8080/booking` chọn thử 1 dịch vụ và ngày để thấy khung giờ trống tải động mượt mà, giao diện khớp 100% với Figma.

---

### Phần C — IDE AI AGENT (~40 giây)
**Thao tác màn hình:** Chuyển sang **Tab 3 (IDE)** → chỉ tên IDE & Model → cuộn **Lịch sử chat với AI Agent** → chỉ phần **Plan**, **Preview Code**, và **Test Debug** (chạy 30 bài test của phân hệ Đặt lịch).

**Các ý chính cần nói:**
1. **Tên IDE & Model chính:**
   - **IDE:** `[Ghi đúng IDE bạn dùng, vd: Antigravity / Cursor / VS Code + GitHub Copilot]`
   - **Model sử dụng chính:** `[Ghi đúng Model bạn dùng, vd: Gemini / Claude Sonnet / GPT-4o]`
2. **Quy trình thực hiện hóa Giao diện (Figma) → Mã nguồn (Spring Boot + AJAX REST API):**
   - **Bước 1 — Lên kế hoạch (Plan):** Từ Wireframe 4 bước trên Figma, yêu cầu AI Agent lập kế hoạch tách rõ REST API lấy khung giờ trống (`BookingApiController` + `AvailabilityService`), service khóa lịch (`AppointmentService` + `ResourceCapacityPolicy`) và 2 file JS tách biệt (`booking-customer.js`, `booking-guest.js`) nhận dữ liệu qua `data-*`.
   - **Bước 2 — Preview Code:** Kiểm tra diff trước khi áp dụng cho các file controller, DTO (`BookingRequest`, `GuestBookingRequest`, `SlotAvailabilityResponse`) và template Thymeleaf.
   - **Bước 3 — Tính năng tích hợp IDE (Test & Debug):** Dùng Terminal/AI Agent chạy & debug bộ **30 bài test tự động** cho phân hệ Đặt lịch gồm: `BookingFlowIntegrationTest` (12), `BookingApiControllerTest` (6), `AppointmentServiceTest` (5), `ResourceCapacityPolicyTest` (4), `ConcurrentBookingTest` (2 — chống đặt trùng đồng thời), và `RescheduleRollbackTest` (1 — giữ lịch cũ khi đổi lịch lỗi) — tất cả đều **PASS**.
3. **Demo lịch sử chat (BẮT BUỘC):** Cuộn chậm 1–2 đoạn hội thoại thật với AI Agent (thấy rõ prompt bạn gõ, kế hoạch AI lập, đoạn code sinh ra và kết quả test xanh).

---

### Phần D — Git Tools (~25 giây)
**Thao tác màn hình:** Chuyển sang **Tab 4 (GitHub Desktop / SourceTree)** → chọn nhánh **`feature/booking`** → lướt **Commit History** → chuyển sang **GitHub Web (Pull Request)** đã merge.

**Các ý chính cần nói:**
1. **Công cụ sử dụng:** **GitHub Desktop** *(hoặc SourceTree)* kết hợp GitHub.
2. **Nhánh chính thực hiện:** Nhánh **`feature/booking`** được tách từ nhánh `develop`.
3. **Lịch sử thao tác Git:**
   - Các commit tuân thủ chuẩn Conventional Commits (ví dụ: `feat(booking): redesign booking UI, add booking success page, support guest booking`, `docs,feat(booking): refine guest & doctor booking validation`).
   - Sau khi chạy `./mvnw spotless:check verify` đảm bảo 100% test xanh, thực hiện **Push** lên remote, mở **Pull Request** vào `develop`, chờ review chéo rồi **Merge**.

---

## 4. Kịch bản lời thoại mẫu hoàn chỉnh (1 phút 55 giây — đọc tự nhiên)

> **[0:00 – 0:15 | Giới thiệu & Phân công]**  
> *"Em chào thầy/cô, em là **Đỗ Tấn Phúc**, MSSV **2410060290**. Trong dự án Cún Cưng, em phụ trách **Quản lý dự án trên Trello** và phát triển phân hệ **Đặt lịch khám** gồm: Đặt lịch khách vãng lai, Đặt lịch 4 bước cho khách hàng và quản lý Lịch hẹn của tôi."*
>
> **[0:15 – 0:50 | UX/UI Figma — Chuyển sang Tab Figma & Web]**  
> *"Về **UX/UI trên Figma**, em phụ trách thiết kế các màn hình Đặt lịch, Xác nhận thành công và Lịch hẹn của tôi. Về Wireframe, em dùng bố cục từng bước rõ ràng kèm khung tóm tắt lịch hẹn bên phải để người dùng dễ kiểm tra thông tin. Trên Prototype, Flow đi xuyên suốt từ **Trang chủ → Đặt lịch 4 bước → Chọn bác sĩ/giờ trống → Xác nhận thành công → Xem hoặc hủy trong Lịch hẹn của tôi**. Chuyển sang bản chạy thực tế trên localhost: khi chọn dịch vụ và ngày, hệ thống tự động tải khung giờ trống bằng AJAX, giao diện hoàn toàn khớp với Figma."*
>
> **[0:50 – 1:30 | IDE AI Agent — Chuyển sang Tab IDE]**  
> *"Về **IDE AI Agent**, em dùng **[Tên IDE]** với model chính là **[Tên Model]**. Trên màn hình là lịch sử chat thật với AI Agent: em dùng chế độ **Plan** để thiết kế tách rõ `BookingApiController`, `AppointmentService`, `ResourceCapacityPolicy` và file JS `booking-customer.js` gọi REST API `/api/v1/availability`; sau đó xem **Preview Code** trước khi nhận code. Em cũng dùng AI Agent kết hợp Terminal trong IDE để debug và chạy vượt qua toàn bộ **30 bài test tự động** cho phân hệ đặt lịch, bao gồm cả kiểm thử chống đặt trùng lịch đồng thời (`ConcurrentBookingTest`) và rollback khi đổi lịch lỗi (`RescheduleRollbackTest`)."*
>
> **[1:30 – 1:55 | Git Tools — Chuyển sang GitHub Desktop & GitHub PR]**  
> *"Cuối cùng về **Git Tools**, em sử dụng **GitHub Desktop** làm việc trên nhánh **`feature/booking`** tách từ `develop`. Như lịch sử commit hiển thị, các thay đổi đều được commit rõ ràng theo chuẩn `feat(booking): ...`, push lên GitHub, tạo **Pull Request** để thành viên khác review code rồi mới merge vào `develop`. Em xin hết phần trình bày cá nhân, mời bạn tiếp theo ạ!"*

---

## 5. Checklist tự kiểm tra của Đỗ Tấn Phúc (Video + Báo cáo mục 2.4 Trello)

- [ ] **Trello Board (Chủ trì Mục 2.4 — 1.0đ):**
  - [ ] Board dùng **nền sáng/trắng**, bật quyền **Public** để giảng viên mở được link.
  - [ ] Đủ 4 List chuẩn: `Backlog`, `To-Do`, `In Progress / Doing`, `Done`.
  - [ ] Gán đủ 5 thành viên (`Members`), 5 màu `Labels`, `Due Date` theo tuần/Sprint 1–4, và `Checklist` trong Card.
  - [ ] Chụp đủ **≥ 5 ảnh màn hình Trello nền sáng/trắng** có chú thích rõ ràng cho Báo cáo Word/PDF.
- [ ] **Git thật:** Đã tạo nhánh `feature/booking` từ `develop`, push lên GitHub, tạo PR có review & merge; gửi **≥ 1 ảnh Git** cho Bùi Thành Đạt (mục 2.3).
- [ ] **Ảnh AI Agent:** Chụp **≥ 1 ảnh IDE nền trắng** (phần Đặt lịch 4 bước / Booking API + Chat AI Agent) gửi Châu Trung Tín (mục 2.2).
- [ ] **Video Demo:** Bật camera xuyên suốt, mở sẵn 4 tab (Figma Booking → Localhost `/booking` → IDE & Lịch sử chat → GitHub Desktop), chạy thử đúng **1 phút 45 giây – 2 phút**.
