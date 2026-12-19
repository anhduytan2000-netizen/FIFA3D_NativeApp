FIFA Street 3D Native App (WebView2)

Ứng dụng cửa sổ độc lập trên Windows (.NET 11.0 WinForms + Microsoft.Web.WebView2) dùng để chạy file game C:\Users\Test\Downloads\index.html trong một cửa sổ riêng, không mở qua thanh tab hay thanh địa chỉ của trình duyệt.

Cấu trúc dự án

C:\Users\Test\Desktop\FIFA3D_NativeApp\

FIFA3D_NativeApp.csproj

Form1.cs

publish\ (thư mục đầu ra khi publish)

Nguồn game: C:\Users\Test\Downloads\index.html

Yêu cầu môi trường

.NET 11.0 SDK (dotnet --version)

Microsoft Edge WebView2 Runtime (để hiển thị nội dung WebView2)

Kết nối mạng để tải gói NuGet lần đầu (nếu chưa có cache cục bộ)

Bitdefender: Thêm thư mục dự án (C:\Users\Test\Desktop\FIFA3D_NativeApp) và thư mục đích (C:\Users\Test\Downloads) vào Exclusions trước khi build/chạy để tránh bị xóa nhầm.

Thiết lập & cài gói NuGet

Nếu gặp lỗi There are no versions available for the package 'Microsoft.Web.WebView2' hoặc No sources found.:

$dir    = "$env:USERPROFILE\Desktop\FIFA3D_NativeApp"
$csproj = "$dir\FIFA3D_NativeApp.csproj"

dotnet nuget add source https://api.nuget.org/v3/index.json -n nuget.org
dotnet nuget enable source nuget.org
dotnet add $csproj package Microsoft.Web.WebView2 --source https://api.nuget.org/v3/index.json


Cấu hình Form1.cs

Sử dụng sự kiện Shown, tách userDataFolder sang %TEMP%\FIFA3D_WebView2_Profile và ánh xạ thư mục Downloads qua virtual host game.local (https://game.local/index.html) để tránh lỗi khi chạy từ file:// hoặc thiếu quyền ghi cạnh file .exe:

using System;
using System.IO;
using System.Threading.Tasks;
using System.Windows.Forms;
using Microsoft.Web.WebView2.Core;
using Microsoft.Web.WebView2.WinForms;

namespace FIFA3D_NativeApp;

public partial class Form1 : Form
{
    private readonly WebView2 _webView = new();

    public Form1()
    {
        Text = "FIFA Street 3D";
        Width = 1280;
        Height = 760;
        StartPosition = FormStartPosition.CenterScreen;

        _webView.Dock = DockStyle.Fill;
        Controls.Add(_webView);

        Shown += async (_, _) => await InitGameAsync();
    }

    private async Task InitGameAsync()
    {
        try
        {
            string folder = @"C:\Users\Test\Downloads";
            string htmlPath = Path.Combine(folder, "index.html");
            if (!File.Exists(htmlPath))
            {
                MessageBox.Show("Không tìm thấy index.html trong Downloads.");
                return;
            }

            string userData = Path.Combine(Path.GetTempPath(), "FIFA3D_WebView2_Profile");
            var env = await CoreWebView2Environment.CreateAsync(userDataFolder: userData);
            await _webView.EnsureCoreWebView2Async(env);

            _webView.CoreWebView2.SetVirtualHostNameToFolderMapping(
                "game.local",
                folder,
                CoreWebView2HostResourceAccessKind.Allow
            );
            _webView.Source = new Uri("https://game.local/index.html");
        }
        catch (Exception ex)
        {
            MessageBox.Show(ex.ToString(), "Lỗi khởi tạo WebView2");
        }
    }
}


Build & chạy

1. Publish bản tiêu chuẩn (giữ các .dll đi kèm trong publish)

$dir = "$env:USERPROFILE\Desktop\FIFA3D_NativeApp"
dotnet publish "$dir\FIFA3D_NativeApp.csproj" -c Release -r win-x64 --self-contained false -o "$dir\publish"
Start-Process "$dir\publish\FIFA3D_NativeApp.exe"


2. Publish single-file ra thư mục riêng trong Downloads

$dir = "$env:USERPROFILE\Desktop\FIFA3D_NativeApp"
dotnet publish "$dir\FIFA3D_NativeApp.csproj" -c Release -r win-x64 --self-contained false -p:PublishSingleFile=true -o "C:\Users\Test\Downloads\FIFA3D_App"


Lưu ý: Không copy lẻ mỗi file .exe từ bản --self-contained false sang thư mục khác vì dễ thiếu .dll phụ thuộc khiến app không mở lên.

Xử lý sự cố nhanh

Chạy Start-Process "$dir\publish\FIFA3D_NativeApp.exe" báo không thấy file: Gán lại $dir = "$env:USERPROFILE\Desktop\FIFA3D_NativeApp" trong phiên PowerShell mới trước khi chạy.

Không build được bản C++ (cl.exe): Máy hiện chưa có MSVC cl.exe, nên ưu tiên giữ luồng .NET 11.0 WinForms + WebView2.

App biến mất sau khi xuất: Kiểm tra Bitdefender Quarantine và bổ sung thư mục vào danh sách loại trừ.
