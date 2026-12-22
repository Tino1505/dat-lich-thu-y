# Thiết kế khu vực công khai

- File: https://www.figma.com/design/LSBuSkJ7a9ZkEEZzNKD9hI?node-id=6-2
- Wireframe: https://www.figma.com/design/LSBuSkJ7a9ZkEEZzNKD9hI?node-id=42-929
- Prototype desktop: https://www.figma.com/proto/LSBuSkJ7a9ZkEEZzNKD9hI?node-id=6-2&starting-point-node-id=6%3A2
- Prototype mobile: https://www.figma.com/proto/LSBuSkJ7a9ZkEEZzNKD9hI?node-id=8-2245&starting-point-node-id=8%3A2245

File gồm Desktop & Luồng nghiệp vụ, Mobile, Components & Tokens. Wireframe công khai bổ sung nằm ở khung 04 Wireframe công khai — CMP186 trên trang Components & Tokens, gồm trang chủ, dịch vụ, đăng nhập, đăng ký và mobile.

| Màn hình | Figma node | Tệp |
|---|---|---|
| Trang chủ | 6:2 | templates/public/home.html |
| Dịch vụ | 6:429 | templates/public/services.html |
| Đăng nhập | 6:1453 | templates/auth/login.html |
| Đăng ký | 6:1576 | templates/auth/register.html |
| Đăng ký mobile | 52:1059 | templates/auth/register.html |
| Thú cưng mobile | 66:136 | templates/public/pets.html |
| Trang chủ mobile | 8:2245 | layout/public.html, static/css/experience.css |

Các giá trị giao diện cuối được định nghĩa trong experience.css và ghi đè một số giá trị của style.css. Phông cuối là Be Vietnam Pro; không dùng thông số Segoe UI của bản báo cáo cũ để mô tả thiết kế hiện tại. Prototype dùng trạng thái mẫu, không kết nối backend.

Hai nút giới thiệu ở 6:2 và 12:909 dùng lại Button / Đặt lịch. Khung ngoài giữ On click. Bên trong, Hover và Press chuyển biến thể, Mouse up mở 6:1707. Khi thử lại, kiểm tra riêng phần chữ và mũi tên. Sau khi xác nhận, đích là 6:2529.

Trên điện thoại, mở menu 12:1846 rồi chọn Thú cưng. Khung 66:136 cho cuộn dọc từ Corgi đến Poodle. Logo trở về 8:2245. Hai nút giỏ hàng mở 8:3258 khi khách chưa đăng nhập.
