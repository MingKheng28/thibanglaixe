# Thông tin kỹ thuật

Tài liệu này bổ sung cho [README](README.md): danh sách API, cơ sở dữ liệu và cấu hình.

## API

API có 107 endpoint, tiền tố `/api/v1`. Khi API đang chạy, xem đầy đủ tham số và thử trực tiếp bằng Swagger tại <http://localhost:5017>.

| Nhóm | Đường dẫn | Số endpoint | Chức năng |
|---|---|:---:|---|
| Tài khoản | `/auth` | 10 | Đăng ký, đăng nhập, hồ sơ, đổi và đặt lại mật khẩu |
| Khóa học | `/courses`, `/course-registrations`, `/my/course-registrations` | 6 | Xem khóa học, lớp học, đăng ký học |
| Thi thử | `/mock-exams` | 9 | Bắt đầu, lưu đáp án, nộp bài, kết quả, xem lại |
| Câu hỏi | `/questions` | 8 | Tra cứu và quản lý ngân hàng câu hỏi |
| Câu sai | `/wrong-questions` | 6 | Thống kê và luyện lại câu làm sai |
| Thanh toán | `/payments/zalopay` | 3 | Tạo đơn, kiểm tra trạng thái, nhận callback |
| Quản trị | `/admin`, `/admin/v2` | 65 | Người dùng, đào tạo, thi cử, phiếu thu, thông báo |

Kiểm tra API còn hoạt động: `GET /api/v1/health`.

Các endpoint cần đăng nhập nhận token qua header:

```http
Authorization: Bearer <token>
```

## Cấu trúc đề thi thử

Mỗi đề gồm 25 câu, làm trong 19 phút. Đạt khi đúng từ 21 câu và không sai câu điểm liệt.

| Phần | Số câu |
|---|:---:|
| Quy định chung và quy tắc giao thông đường bộ | 8 |
| Tình huống mất an toàn giao thông nghiêm trọng (điểm liệt) | 1 |
| Văn hóa giao thông, đạo đức người lái xe | 1 |
| Kỹ thuật lái xe, cấu tạo và sửa chữa | 1 |
| Báo hiệu đường bộ | 8 |
| Sa hình và xử lý tình huống | 6 |

## Cơ sở dữ liệu

Bản sao lưu và script nằm trong [`db/`](ThiBangLaiXeAPI/HeThongThiBangLai.Api/db). Mô tả từng bảng có trong [script.md](ThiBangLaiXeAPI/HeThongThiBangLai.Api/db/script.md).

| File | Mục đích |
|---|---|
| `he_thong_thi_bang_lai.bak` | Bản sao lưu đầy đủ, dùng để khôi phục |
| `10_insert_250_questions_and_answers.sql` | Nạp 250 câu hỏi và đáp án |
| `11_generate_mock_exams_a1_a.sql` | Tạo 10 đề thi thử A1/A |
| `12_seed_courses_classes_schedules.sql` | Dữ liệu mẫu khóa học, lớp học, lịch học |
| `13_approve_all_student_registrations.sql` | Duyệt toàn bộ đăng ký học viên |
| `14_seed_tuition_fee_type.sql` | Thêm loại khoản thu học phí |
| `15_add_teacher_notifications_schedule_type.sql` | Thêm giáo viên, thông báo, loại buổi học |
| `16_add_curriculum_question_exam_payment_permissions.sql` | Thêm giáo trình, thông tin đề thi, quyền hạn |

> [!WARNING]
> Script `10` và `12` xóa dữ liệu liên quan trước khi nạp lại. Hãy sao lưu nếu database đang có dữ liệu cần giữ.

## Cấu hình

**API** đọc biến từ file `.env`, mẫu có trong [.env.example](ThiBangLaiXeAPI/HeThongThiBangLai.Api/.env.example).

| Biến | Ý nghĩa |
|---|---|
| `ConnectionStrings__DefaultConnection` | Chuỗi kết nối SQL Server |
| `Jwt__SecretKey` | Khóa ký token, bắt buộc phải có |
| `Jwt__ExpirationMinutes` | Thời hạn token, tính bằng phút |
| `ResetPassword__FrontendResetUrl` | Trang đặt lại mật khẩu |
| `ZaloPay__CallbackUrl`, `ZaloPay__RedirectUrl` | Địa chỉ nhận kết quả thanh toán |

**Website** đọc từ `webthibanglai/appsettings.json` hoặc biến môi trường.

| Biến | Ý nghĩa |
|---|---|
| `ApiSettings__BaseUrl` | Địa chỉ API, mặc định `http://localhost:5017` |
| `Gemini__ApiKey` | API key cho chatbot, có thể để trống |

Không đưa file `.env` hoặc khóa thật lên Git.

## Cổng mặc định

| Ứng dụng | HTTP | HTTPS |
|---|---|---|
| API | `5017` | `7256` |
| Website | `5135` | `7242` |
