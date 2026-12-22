# Hướng dẫn đóng góp

> [!NOTE]
> Dự án đã ngừng phát triển nên issue và pull request có thể không được phản hồi. Bạn vẫn có thể fork và phát triển tiếp theo giấy phép MIT.

Tài liệu này ghi lại quy ước làm việc của dự án.

## Báo lỗi và đề xuất

Tìm trong [danh sách issue](https://github.com/MingKheng28/thibanglaixe/issues) trước để tránh trùng, sau đó mở issue mới theo mẫu có sẵn. Lỗi bảo mật cần gửi riêng theo [SECURITY.md](SECURITY.md).

## Gửi pull request

1. Fork dự án và cài đặt theo [README](README.md#cài-đặt).
2. Tạo nhánh mới từ `main`, ví dụ `feature/on-tap-bien-bao` hoặc `fix/luu-dap-an`.
3. Thực hiện thay đổi. Khi sửa lỗi, có thể tham khảo [quy trình của dự án](PROJECT_FIX_FLOW.md).
4. Build cả hai phần:

   ```bash
   dotnet build ThiBangLaiXeAPI/HeThongThiBangLai.Api/HeThongThiBangLai.Api.csproj
   dotnet build webthibanglai/webthibanglai.csproj
   ```

5. Mở pull request vào `main`, mô tả thay đổi và cách kiểm tra. Đính kèm ảnh nếu có thay đổi giao diện.

## Quy ước

- Mỗi pull request tập trung vào một việc.
- Commit ngắn gọn, nói rõ đã làm gì, ví dụ `Sửa lỗi không lưu đáp án khi chuyển câu`.
- Không commit `.env`, khóa bí mật, dữ liệu cá nhân hoặc thư mục build như `bin/` và `obj/`.
- Trả dữ liệu API bằng DTO, không trả thẳng entity của EF Core.

Khi tham gia, bạn đồng ý tuân theo [quy tắc ứng xử](CODE_OF_CONDUCT.md) và phát hành phần đóng góp theo [giấy phép MIT](LICENSE).
