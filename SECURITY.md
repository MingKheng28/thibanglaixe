# Chính sách bảo mật

Bản mới nhất trên nhánh `main` là bản duy nhất được cập nhật bảo mật.

## Báo cáo lỗ hổng

Vui lòng **không mở issue công khai** cho lỗ hổng bảo mật. Hãy liên hệ riêng với người quản lý qua trang [@MingKheng28](https://github.com/MingKheng28) và gửi kèm:

- Mô tả lỗ hổng và mức độ ảnh hưởng.
- Các bước tái hiện.
- File hoặc endpoint liên quan, nếu biết.

Xin chờ lỗi được khắc phục trước khi công bố chi tiết.

## Khi tự triển khai

- Thay toàn bộ khóa và mật khẩu mẫu, đặc biệt là `Jwt__SecretKey` và chuỗi kết nối SQL Server.
- Dùng tài khoản SQL riêng với quyền tối thiểu, không dùng `sa`.
- Giới hạn CORS theo tên miền của bạn và bật HTTPS.
- ZaloPay đang dùng môi trường sandbox, cần khóa riêng khi chạy thật.
