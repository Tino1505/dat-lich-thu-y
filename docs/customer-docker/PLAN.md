# Kế hoạch phần Cổng Khách hàng & Container Docker

Võ Nguyễn Cẩm Ty — 2410060278, thực hiện cho học phần CMP186.

## Phạm vi

Phát triển **Cổng Khách hàng** (`customer/`, `commerce/` trừ admin, `PhoneVerificationController`, giao diện Thú cưng / Bệnh án / Hồ sơ / Giỏ hàng / Thanh toán / Đơn hàng) và chủ trì **Container hóa bằng Docker & Docker Hub** (`Dockerfile` Multi-stage, `docker-compose.yml`, `.dockerignore`, đẩy Registry Public kèm Tags `v1.0.0`, `latest`).

Nhánh Git: `feature/customer-docker` (tách từ `develop`, thực hành kỹ thuật `git rebase origin/develop`).

## Các bước

1. Đưa đúng 68 file thuộc Cổng Khách hàng, Thương mại và cấu hình Docker vào nhánh `feature/customer-docker`.
2. Chạy kiểm thử thương mại, chống trừ kho âm, hoàn kho đồng thời và OTP (`17/17 tests PASS`).
3. Build & chạy kiểm tra `docker compose up --build` (Container Healthy), gắn tag và push lên Docker Hub Public.
4. Thực hiện `git rebase origin/develop` sạch trước khi đẩy và merge PR #3 vào `develop`.

## Tiêu chí kiểm tra

- Tài khoản `khach1@cuncung.vn` thao tác mượt Thú cưng, Bệnh án đã chốt, Hồ sơ & luồng Mua hàng → Thanh toán → Đơn hàng.
- `Dockerfile` Multi-stage chạy non-root user `clinic` và có `HEALTHCHECK` `/actuator/health`.
- 17/17 tests (`OrderServiceTest`, `PromotionServiceTest`, `StockConcurrencyTest`, `OrderCancellationConcurrencyTest`, `ProductionOtpTest`) PASS.
