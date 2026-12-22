# Kế hoạch phần giao diện công khai

Châu Trung Tín — 2410060248, thực hiện ngày 16/12/2026.

## Phạm vi

Đưa giao diện sẵn có của Cún Cưng vào repository CMP186 theo bảng phân chia tệp của nhóm. Nhánh `feature/public-ui` tách từ `develop`. Bao gồm `site/`, `AuthController`, layout, public (trừ booking), login/register, error, CSS, font, ảnh, vendor và `js/app.js`. Không bổ sung nghiệp vụ thuộc thành viên khác.

## Các bước

1. Đọc đề cương gốc, đối chiếu phân công và mã nguồn.
2. Kiểm kê Figma, thêm wireframe công khai; giữ các màn hình và liên kết prototype hiện có.
3. Đưa đúng tệp được phân công vào nhánh; đối chiếu Figma với HTML/CSS, xem diff trước commit.
4. Chạy kiểm thử trên bản đầy đủ tại máy; ghi rõ bản feature độc lập còn phụ thuộc các module của nhóm.
5. Commit, push, mở PR vào develop cho nhóm review. Chuẩn bị báo cáo 2.1–2.2, ảnh và kịch bản cá nhân.

## Tiêu chí kiểm tra

- Trang chủ, dịch vụ, đăng nhập và đăng ký giữ layout chung, phông Be Vietnam Pro, token màu trong experience.css.
- Form có nhãn và CSRF; menu mobile có nhãn truy cập.
- Các tệp phải khớp bản nguồn đã kiểm tra, không chép database runtime, secret, JAR hay cấu hình IDE.
- Không suy ra rằng prototype thực thi đăng nhập/ghi dữ liệu; không ghi PASS cho kiểm thử chưa chạy.

## Công cụ

Codex desktop (GPT-6) hỗ trợ khảo sát, lập kế hoạch và kiểm tra mã. VS Code dùng để xem mã và nhật ký. Figma MCP hỗ trợ kiểm kê và dựng wireframe. Các liên kết prototype được chỉnh trực tiếp trong Figma và thử trên Safari. Qwen3 8B qua Ollama hỗ trợ phản biện kết quả.
