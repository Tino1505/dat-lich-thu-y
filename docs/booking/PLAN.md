# Kế hoạch phần Đặt lịch khám (Booking) & Quản lý dự án Trello

Đỗ Tấn Phúc — 2410060290, thực hiện cho học phần CMP186.

## Phạm vi

Phát triển phân hệ **Đặt lịch khám**: Khách vãng lai đặt lịch (`/booking`), Đặt lịch 4 bước cho khách hàng (`/customer/booking`), REST API khung giờ trống AJAX (`/api/v1/availability/**`), Lịch hẹn của tôi (`/customer/appointments`) và khóa chống trùng lịch (`AppointmentService`, `ResourceCapacityPolicy`).

Nhánh Git: `feature/booking` (tách từ `develop`). Chủ trì quản lý dự án trên Trello (Mục 2.4).

## Các bước

1. Thiết kế bảng Trello đủ 4 cột (`Backlog`, `To-Do`, `In Progress`, `Done`), gán Member, Label, Due Date và Checklist.
2. Tách nhánh `feature/booking` từ `develop`, đưa đúng 50 file phân hệ `scheduling` + template + JS đặt lịch.
3. Chạy toàn bộ 30 bài kiểm thử tự động `com.cuncung.scheduling.**` (gồm chống đặt trùng đồng thời & rollback đổi lịch).
4. Push lên GitHub, mở Pull Request (`feature/booking` → `develop`), nhận Code Review & Merge.

## Tiêu chí kiểm tra

- Chọn bác sĩ và ngày tải khung giờ trống mượt qua AJAX; khung giờ đã đặt bị gạch đỏ vô hiệu hóa.
- 30/30 test phân hệ `scheduling` PASS (`ConcurrentBookingTest`, `RescheduleRollbackTest`, `BookingFlowIntegrationTest`...).
- Không chỉnh sửa module của thành viên khác.
