# Chính sách bảo mật

Dự án đã ngừng phát triển và không còn nhận bản vá bảo mật. Mã nguồn chỉ dùng để tham khảo, không nên đưa vào môi trường thật khi chưa tự rà soát.

## Báo cáo lỗ hổng

Vui lòng **không mở issue công khai** cho lỗ hổng bảo mật. Hãy liên hệ riêng với người quản lý qua trang [@MingKheng28](https://github.com/MingKheng28) và gửi kèm:

- Mô tả lỗ hổng và mức độ ảnh hưởng.
- Các bước tái hiện.
- File hoặc endpoint liên quan, nếu biết.

Vì dự án không còn được duy trì, báo cáo có thể không được phản hồi.

## Khi tự triển khai

- Thay toàn bộ khóa và mật khẩu mẫu, đặc biệt là `Jwt__SecretKey` và chuỗi kết nối SQL Server.
- Dùng tài khoản SQL riêng với quyền tối thiểu, không dùng `sa`.
- Giới hạn CORS theo tên miền của bạn và bật HTTPS.
- ZaloPay đang dùng môi trường sandbox, cần khóa riêng khi chạy thật.
