# FIFA Street 3D Native App

Ứng dụng desktop chạy game web ngoại tuyến trên Windows thông qua cửa sổ riêng biệt, loại bỏ thanh địa chỉ và tab của trình duyệt thông thường.

## Công nghệ sử dụng
- **Nền tảng:** .NET 11.0 WinForms
- **Trình hiển thị:** Microsoft Edge WebView2

## Cấu trúc thư mục
- `FIFA3D_NativeApp.csproj`: Tệp cấu hình dự án
- `Form1.cs`: Mã nguồn giao diện và logic nạp game
- `publish/`: Thư mục chứa tệp thực thi sau khi đóng gói
- Tệp trò chơi đặt tại thư mục `Downloads` của người dùng (`index.html`)

## Điều kiện tiên quyết
1. Cài đặt sẵn **Microsoft Edge WebView2 Runtime** và bộ công cụ **.NET 11.0 SDK**.
2. Kết nối Internet ở lần đầu tiên để tải các gói phụ thuộc từ NuGet.
3. Thêm thư mục mã nguồn và thư mục chứa tệp game vào danh sách loại trừ của phần mềm diệt virus (như Bitdefender) để tránh bị xóa nhầm tệp chạy.

## Hướng dẫn cài đặt và đóng gói

### 1. Thêm gói thư viện (nếu thiếu nguồn NuGet)
Mở PowerShell tại thư mục dự án và chạy lệnh thêm nguồn tải chính thức của NuGet rồi cài đặt gói `Microsoft.Web.WebView2` vào tệp `.csproj`.

### 2. Cơ chế hoạt động chính
Khi cửa sổ mở lên, ứng dụng tự tạo hồ sơ dữ liệu tạm trong thư mục `%TEMP%` để tránh lỗi phân quyền ghi. Đồng thời, thư mục `Downloads` được ánh xạ thành tên miền ảo cục bộ (`game.local`) giúp tải trang `index.html` mượt mà thay vì dùng giao thức tệp tin trực tiếp.

### 3. Đóng gói ứng dụng
- **Bản tiêu chuẩn:** Chạy `dotnet publish` cấu hình `Release` cho `win-x64` xuất ra thư mục `publish`. Lưu ý giữ nguyên các tệp `.dll` đi kèm cùng tệp `.exe`.
- **Bản tệp đơn:** Thêm tham số `-p:PublishSingleFile=true` khi publish để gom gọn toàn bộ vào một thư mục riêng.

## Khắc phục lỗi thường gặp
- **Không tìm thấy tệp khi chạy lệnh:** Khai báo lại biến đường dẫn thư mục dự án nếu bạn vừa mở cửa sổ PowerShell mới.
- **Lỗi thiếu trình biên dịch C++:** Dự án được thiết kế chạy thuần trên .NET WinForms nên không cần cài đặt MSVC (`cl.exe`).
- **Tệp `.exe` tự biến mất:** Kiểm tra mục cách ly (Quarantine) trên trình diệt virus và khôi phục lại.
