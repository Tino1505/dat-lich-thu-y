# Bàn giao phần giao diện công khai

Châu Trung Tín, 2410060248. Ngày 16/12/2026.

- Commit mã nguồn: 0220975, 576874a và 8a710d4.
- Nhánh: feature/public-ui, tách từ develop.
- PR: https://github.com/Tino1505/dat-lich-thu-y/pull/1 (Draft, chưa review/merge).
- Kiểm tra bản đầy đủ local: 117 tests, 0 lỗi, 0 bỏ qua; Spotless pass. Lệnh và phạm vi tại kiem-thu.json, log tại maven-verify.log.
- Nhánh riêng còn thiếu các module nghiệp vụ của nhóm; kết quả trên không phải CI của riêng PR.
- Đã mở trang chủ, dịch vụ, đăng nhập và đăng ký trên Safari tại localhost:8080.
- Đã kiểm tra năm wireframe và quyền xem thiết kế. Nút Đặt lịch cho bé ở cả hai trang chủ mở biểu mẫu 6:1707 khi bấm chữ hoặc mũi tên. Xác nhận chuyển đến 6:2529.
- Trên điện thoại, Đăng nhập mở Đăng ký (52:1059). Hoàn tất và Đăng nhập tại đây cùng trở về 8:3258. Thú cưng mở khung 66:136 trong cùng prototype. Cả hai nút giỏ hàng của khách mở Đăng nhập.
- Phạm vi kiểm tra gồm 24 thao tác desktop và 27 thao tác mobile trong Safari. Các biểu mẫu dùng dữ liệu mẫu. Chưa kiểm tra trên thiết bị thật.

Xem Luong.tsv để đối chiếu điểm đi và điểm đến. Lần chạy lại sau khi chỉnh giao diện đạt 117/117 trên bản đầy đủ tại máy. Nhật ký verify-mobile.log nằm trong gói minh chứng.
