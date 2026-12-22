<div align="center">

<img src="docs/images/banner.png" alt="Thi Bằng Lái Xe Máy: ôn lý thuyết, thi thử và quản lý đào tạo hạng A1/A" width="100%">

<br><br>

[![Giấy phép MIT](https://img.shields.io/github/license/MingKheng28/thibanglaixe?label=Gi%E1%BA%A5y%20ph%C3%A9p&color=F3BD00)](LICENSE)
![.NET 8 và 9](https://img.shields.io/badge/.NET-8%20%7C%209-512BD4?logo=dotnet&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-Database-0B2A4A)
![Bootstrap 5](https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=white)
![Trạng thái: đã hoàn thành](https://img.shields.io/badge/Tr%E1%BA%A1ng%20th%C3%A1i-%C4%90%C3%A3%20ho%C3%A0n%20th%C3%A0nh-2E7D32)

**Hệ thống ôn tập, thi thử lý thuyết và quản lý đào tạo lái xe máy hạng A1/A.**

[Tính năng](#tính-năng) · [Giao diện](#giao-diện) · [Điểm kỹ thuật](#điểm-kỹ-thuật) · [Cài đặt](#cài-đặt) · [Nhóm thực hiện](#nhóm-thực-hiện)

</div>

> [!NOTE]
> Dự án nhóm thực hiện năm 2026, hiện đã ngừng phát triển. Mã nguồn được giữ lại để tham khảo và giới thiệu kinh nghiệm làm việc.

## Giới thiệu

Dự án gồm một website cho học viên, một trang quản trị cho trung tâm và một REST API dùng chung. Học viên ôn 250 câu hỏi theo chủ đề, làm đề thi thử có tính giờ và xem lại từng câu sau khi nộp. Trung tâm quản lý khóa học, lớp học, lịch học, câu hỏi, đề thi và học phí ở cùng một nơi.

| 250 | 10 | 25 câu / 19 phút | 21/25 |
|:---:|:---:|:---:|:---:|
| câu hỏi lý thuyết | đề thi thử A1/A | mỗi đề | câu đúng để đạt, không sai câu điểm liệt |

## Tính năng

**Học viên**

- **Ôn tập theo chủ đề:** quy tắc giao thông, biển báo, sa hình, kỹ thuật lái xe, văn hóa giao thông và câu điểm liệt.
- **Thi thử như thật:** làm bài toàn màn hình, đếm ngược thời gian, lưu đáp án ngay khi chọn và tự nộp khi hết giờ.
- **Kết quả rõ ràng:** số câu đúng, sai, bỏ trống, cảnh báo câu điểm liệt và phần xem lại bài.
- **Luyện lại câu sai:** gom các câu đã làm sai để ôn riêng.
- **Khóa học:** xem khóa học, đăng ký và theo dõi lịch học.
- **Chatbot hỗ trợ:** dùng Google Gemini, có sẵn câu trả lời dự phòng khi chưa cấu hình API key.

**Trung tâm đào tạo**

- Quản lý học viên, giáo viên, khóa học, lớp học và lịch học.
- Quản lý ngân hàng câu hỏi, giáo trình, đề thi và kết quả thi.
- Duyệt đăng ký học viên, theo dõi phiếu thu.
- Thanh toán học phí qua ZaloPay (môi trường sandbox).

## Giao diện

<table>
  <tr>
    <td width="50%"><img src="docs/images/trang-chu.png" alt="Trang chủ với lời giới thiệu luyện thi bằng lái xe máy"><br><p align="center"><b>Trang chủ</b></p></td>
    <td width="50%"><img src="docs/images/lam-bai-thi.png" alt="Màn hình làm bài thi: câu hỏi, danh sách 25 câu và đồng hồ đếm ngược"><br><p align="center"><b>Làm bài thi thử</b></p></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/thiet-lap-bai-thi.png" alt="Màn hình chọn hạng bằng trước khi bắt đầu thi"><br><p align="center"><b>Thiết lập bài thi</b></p></td>
    <td width="50%"><img src="docs/images/quan-tri.png" alt="Trang vào khu vực quản trị"><br><p align="center"><b>Khu vực quản trị</b></p></td>
  </tr>
</table>

<sub>Ảnh chụp từ bản giao diện mẫu (HTML tĩnh) trong <code>webthibanglai/wwwroot</code>. Số liệu trong ảnh là dữ liệu minh họa.</sub>

## Kiến trúc

```mermaid
flowchart LR
    U([Học viên / Quản trị viên]) --> W["Website<br/>ASP.NET Core MVC, .NET 9"]
    W -->|REST + JWT| A["REST API<br/>ASP.NET Core, .NET 8"]
    W -.-> G[Google Gemini]
    A -->|EF Core| D[(SQL Server)]
    A -.-> Z[ZaloPay Sandbox]
```

| Phần | Công nghệ |
|---|---|
| Website | ASP.NET Core MVC, Razor, Bootstrap 5, jQuery |
| API | ASP.NET Core Web API, Entity Framework Core 8, AutoMapper, FluentValidation, Swagger |
| Bảo mật | JWT Bearer, mật khẩu băm bằng ASP.NET Core `PasswordHasher` |
| Dữ liệu | SQL Server |

## Điểm kỹ thuật

- **Tách riêng website và API:** website MVC gọi REST API qua `HttpClient`, token được giữ trong session phía server.
- **API chia tầng:** controller, service và repository tách biệt. Dữ liệu vào được kiểm tra bằng FluentValidation, phản hồi thành công và thất bại dùng chung một cấu trúc.
- **Phiên thi có trạng thái:** đáp án lưu ngay bằng AJAX, thời gian còn lại do server tính, chấm điểm có xét câu điểm liệt.
- **Tích hợp thanh toán:** tạo đơn ZaloPay và xác thực callback bằng chữ ký HMAC-SHA256.
- **Đặt lại mật khẩu an toàn:** chỉ lưu mã băm của token và có thời hạn sử dụng.
- **Sinh đề bằng SQL:** script tạo 10 đề thi thử đúng cơ cấu 25 câu từ ngân hàng 250 câu hỏi.

## Cài đặt

### 1. Chuẩn bị

- [.NET SDK 9.0.313](https://dotnet.microsoft.com/download/dotnet/9.0). `global.json` đang khóa đúng phiên bản này.
- [ASP.NET Core Runtime 8.0](https://dotnet.microsoft.com/download/dotnet/8.0) để chạy API.
- SQL Server và SQL Server Management Studio (SSMS).

```bash
git clone https://github.com/MingKheng28/thibanglaixe.git
cd thibanglaixe
```

### 2. Khôi phục cơ sở dữ liệu

Trong SSMS, chọn **Restore Database** và dùng file `ThiBangLaiXeAPI/HeThongThiBangLai.Api/db/he_thong_thi_bang_lai.bak`. Đặt tên database là `he_thong_thi_bang_lai`.

### 3. Chạy API

```bash
cd ThiBangLaiXeAPI/HeThongThiBangLai.Api
cp .env.example .env
```

Mở `.env`, sửa `ConnectionStrings__DefaultConnection` và `Jwt__SecretKey` theo máy của bạn, rồi chạy:

```bash
dotnet run --launch-profile http
```

Swagger mở tại <http://localhost:5017>.

### 4. Chạy website

Mở một terminal khác ở thư mục gốc của dự án:

```bash
cd webthibanglai
dotnet run --launch-profile http
```

Truy cập <http://localhost:5135>.

Muốn chatbot trả lời bằng Gemini, đặt biến môi trường `Gemini__ApiKey` trước khi chạy website. Các cấu hình khác nằm trong [INFORMATION.md](INFORMATION.md#cấu-hình).

## Cấu trúc thư mục

```text
thibanglaixe/
├── ThiBangLaiXeAPI/
│   └── HeThongThiBangLai.Api/   # REST API
│       ├── Controllers/         # Endpoint
│       ├── Services/            # Nghiệp vụ
│       ├── Repositories/        # Truy xuất dữ liệu
│       ├── Models/  DTOs/       # Entity và dữ liệu vào/ra
│       └── db/                  # File .bak và script SQL
├── webthibanglai/               # Website MVC
│   ├── Controllers/  Views/     # Trang và giao diện Razor
│   ├── Services/                # Gọi API, chatbot
│   └── wwwroot/                 # CSS, JS, ảnh, giao diện mẫu
└── docs/images/                 # Ảnh dùng trong README
```

## Tài liệu

| Tài liệu | Nội dung |
|---|---|
| [INFORMATION.md](INFORMATION.md) | API, cơ sở dữ liệu, cấu hình |
| [webthibanglai/README.md](webthibanglai/README.md) | Chi tiết phần website |
| [CHATBOT_GUIDE.md](webthibanglai/CHATBOT_GUIDE.md) | Tùy chỉnh chatbot |
| [PROJECT_FIX_FLOW.md](PROJECT_FIX_FLOW.md) | Quy trình đọc mã nguồn và sửa lỗi |

## Nhóm thực hiện

[@MingKheng28](https://github.com/MingKheng28) · [@ChiBaoDev](https://github.com/ChiBaoDev) · [@PhucTai1234](https://github.com/PhucTai1234) · [@phucTai-24](https://github.com/phucTai-24)

## Giấy phép

Mã nguồn phát hành theo [giấy phép MIT](LICENSE).

Giao diện dựa trên mẫu [Drivin](https://htmlcodex.com/driving-school-website-template) của [HTML Codex](https://htmlcodex.com), có [giấy phép riêng](webthibanglai/wwwroot/LICENSE.txt) yêu cầu giữ ghi công tác giả.

<div align="center"><br>Cảm ơn bạn đã ghé xem. Nếu thấy hữu ích, hãy tặng dự án một ⭐ nhé!</div>
