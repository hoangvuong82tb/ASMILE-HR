# Hướng dẫn cài đặt ASMILE Chấm công v1.1.0-beta.1

Tài liệu này dành cho **cài mới trên một máy Windows x64**: máy đã có SQL Server, chưa có chứng chỉ HTTPS và trước mắt chỉ dùng ASMILE trên chính máy đó. Đây là bản beta. Hãy đọc hết các bước chuẩn bị trước khi tạo cơ sở dữ liệu.

## 1. Hiểu thư mục đã giải nén

Nếu bạn đang thấy các thư mục `Admin`, `Api`, `DatabaseSetup`, `PowerShell`, `Prerequisites`, `Wpf` và các tệp `Customer...` như trong ảnh, **bạn đã cài xong phần tệp ứng dụng**. Không cần giải nén tiếp, và đừng mở ngẫu nhiên các tệp trong từng thư mục.

Chỉ thực hiện theo thứ tự: tạo chứng chỉ cho `localhost` → thiết lập cơ sở dữ liệu → tạo quản trị viên → khởi động API → mở ứng dụng. Tất cả các lệnh bên dưới chạy từ **thư mục cài đặt**, ví dụ `D:\CHAMCONG`. Nếu cài ở thư mục khác, thay đường dẫn tương ứng.

> Bộ cài EXE chứa các thành phần ASMILE, PowerShell và WebView2 ngoại tuyến. **Nó không cài SQL Server và không tự tạo chứng chỉ HTTPS.** Không dùng `CustomerUpgrade.ps1`, `CustomerReconfigure.ps1` hoặc `ASMILE-Updater.exe` cho lần cài mới.

## 2. Kiểm tra trước khi bắt đầu

1. Đăng nhập Windows bằng tài khoản sẽ dùng để chạy ASMILE. Cấu hình kết nối được bảo vệ theo **tài khoản Windows hiện tại**; các bước thiết lập và khởi chạy phải dùng cùng tài khoản.
2. Xác nhận SQL Server đang chạy. Mở **Services** (`services.msc`), tìm `SQL Server (MSSQLSERVER)` hoặc `SQL Server (TÊN_INSTANCE)` và ghi lại tên instance. Ví dụ: instance mặc định dùng `localhost`; SQL Express thường dùng `.\SQLEXPRESS`.
3. Tài khoản kết nối SQL cần quyền tạo cơ sở dữ liệu mới. Cơ sở dữ liệu tên `ASMILE_ATTENDANCE` **chưa được tồn tại** trên instance đó. Nếu đã tồn tại, dừng tại đây; quy trình cài mới sẽ không dùng lại hoặc ghi đè dữ liệu cũ.
4. Chọn cổng HTTPS chưa sử dụng, ví dụ `7187`. Trong PowerShell có thể kiểm tra bằng `Get-NetTCPConnection -State Listen -LocalPort 7187 -ErrorAction SilentlyContinue`. Nếu có kết quả, chọn cổng khác và dùng cùng cổng ở mọi bước sau.
5. SQL Server phải cho phép kết nối mã hóa với **chứng chỉ SQL được Windows tin cậy**. Script cài đặt dùng `Encrypt=True` và `TrustServerCertificate=False`; chứng chỉ HTTPS tạo ở bước 3 chỉ phục vụ API, không tự sửa chứng chỉ của SQL Server. Nếu SQL báo lỗi “certificate chain was issued by an authority that is not trusted”, xem mục xử lý lỗi bên dưới trước khi thử lại.

### Chuẩn bị đường dẫn sao lưu

Script sẽ hỏi một **đường dẫn tệp sao lưu đầy đủ** (ví dụ `C:\...\Backup\ASMILE_ATTENDANCE_Install_20261226.bak`), không chỉ hỏi tên thư mục. Tệp này phải nằm ở nơi **dịch vụ SQL Server có quyền ghi**. Nếu có SQL Server Management Studio, kết nối đúng instance rồi chạy câu lệnh sau để xem thư mục sao lưu mặc định:

```sql
SELECT CONVERT(nvarchar(4000), SERVERPROPERTY('InstanceDefaultBackupPath')) AS BackupFolder;
SELECT name FROM sys.databases WHERE name = N'ASMILE_ATTENDANCE';
```

Thêm một tên tệp `.bak` mới vào cuối đường dẫn `BackupFolder` trả về. Nếu câu lệnh thứ hai có kết quả, dừng cài mới. Không xóa cơ sở dữ liệu đang có.

## 3. Tạo chứng chỉ HTTPS cho một máy

Chứng chỉ tự ký dưới đây chỉ dành cho **`https://localhost` trên cùng máy**. Không dùng nó để công bố ASMILE lên mạng nội bộ hoặc Internet. Khi cần truy cập từ máy khác, phải cấu hình tên máy, chứng chỉ và kết nối riêng.

1. Mở thư mục cài đặt trong File Explorer, ví dụ `D:\CHAMCONG`.
2. Nhấp thanh địa chỉ, gõ `powershell` rồi nhấn **Enter**. Một cửa sổ **Windows PowerShell** sẽ mở tại đúng thư mục. Không nhấp đúp tệp `.ps1`.
3. Sao chép nguyên khối lệnh sau vào cửa sổ đó và nhấn **Enter**. Khi được hỏi, nhập **mật khẩu mới cho tệp PFX** và ghi nhớ mật khẩu này. Ký tự mật khẩu sẽ không hiện ra.

```powershell
$certFolder = Join-Path $env:LOCALAPPDATA 'ASMILE\Attendance\Certificates'
New-Item -ItemType Directory -Path $certFolder -Force | Out-Null
$pfxPath = Join-Path $certFolder 'localhost.pfx'
$cerPath = Join-Path $certFolder 'localhost.cer'
if ((Test-Path $pfxPath) -or (Test-Path $cerPath)) { throw 'Đã có chứng chỉ localhost; không ghi đè. Kiểm tra tệp hiện có trước.' }
$cert = New-SelfSignedCertificate -DnsName 'localhost' -CertStoreLocation 'Cert:\CurrentUser\My' -KeyAlgorithm RSA -KeyLength 2048 -HashAlgorithm SHA256 -KeyExportPolicy Exportable -Type SSLServerAuthentication -NotAfter (Get-Date).AddYears(1)
$pfxPassword = Read-Host 'Đặt mật khẩu cho tệp localhost.pfx' -AsSecureString
Export-PfxCertificate -Cert $cert -FilePath $pfxPath -Password $pfxPassword | Out-Null
Export-Certificate -Cert $cert -FilePath $cerPath | Out-Null
Import-Certificate -FilePath $cerPath -CertStoreLocation 'Cert:\CurrentUser\Root' | Out-Null
Write-Host ('Đường dẫn PFX: ' + $pfxPath)
```

4. Ghi lại **đường dẫn PFX** vừa in ra. Ví dụ: `C:\Users\<tên Windows>\AppData\Local\ASMILE\Attendance\Certificates\localhost.pfx`. Khi script cài đặt hỏi đường dẫn PFX, nhập đường dẫn này. Khi hỏi mật khẩu PFX, nhập mật khẩu vừa đặt.
5. Giữ riêng tệp `.pfx` và mật khẩu; không đăng chúng lên GitHub hoặc gửi trong ảnh chụp màn hình.

## 4. Thiết lập cơ sở dữ liệu ASMILE

Giữ cửa sổ PowerShell ở thư mục cài đặt rồi chạy:

```powershell
.\PowerShell\pwsh.exe -NoProfile -File .\CustomerInstall.ps1
```

Nhập lần lượt theo lời nhắc:

| Lời nhắc | Cần nhập |
| --- | --- |
| `SQL Server name or instance` | Tên instance đã ghi ở bước 2, ví dụ `.\SQLEXPRESS` hoặc `localhost`. |
| `Authentication [1]` | Nhấn **Enter** để dùng tài khoản Windows; gõ `2` nếu dùng tài khoản SQL rồi nhập tên/mật khẩu SQL. |
| `Fresh full backup file path` | Đường dẫn **tuyệt đối** đến tệp `.bak` mới trong thư mục SQL Server có quyền ghi. |
| `Backend HTTPS origin` | `https://localhost:7187` nếu dùng cổng 7187; không thêm đường dẫn phía sau. |
| `PFX certificate path` | Đường dẫn `localhost.pfx` tạo ở bước 3. |
| `PFX password` | Mật khẩu PFX vừa đặt. |
| `Type CREATE ASMILE_ATTENDANCE ON ...` | Gõ **chính xác chuỗi được in trên màn hình** sau khi đã kiểm tra đúng instance SQL. |

Script chỉ cài cơ sở dữ liệu mới sau xác nhận cuối. Chờ đến khi kết quả hiển thị `installed-and-runtime-configured`. Lưu đường dẫn nhật ký được in trong kết quả để xử lý nếu có lỗi. Đừng đóng cửa sổ giữa quá trình cài.

## 5. Tạo tài khoản quản trị đầu tiên

Chỉ chạy khi bước 4 thành công. Trong cùng cửa sổ:

```powershell
.\PowerShell\pwsh.exe -NoProfile -File .\CustomerBootstrapAdmin.ps1
```

Nhập tên đăng nhập quản trị và mật khẩu mới. Bước này chỉ dùng **một lần**; nếu đã có tài khoản, đừng chạy lại để thử đặt lại mật khẩu. Kết quả thành công hiển thị `first-administrator-created`.

## 6. Khởi động và kiểm tra

Khởi động API:

```powershell
.\PowerShell\pwsh.exe -NoProfile -File .\CustomerStartBackend.ps1
```

Đợi kết quả có `Status: ready`. Trình duyệt trên **cùng máy** mở `https://localhost:7187/health/ready`; phải thấy trạng thái sẵn sàng. Sau đó mở `https://localhost:7187/` để đăng nhập giao diện web. Nếu đã chọn cổng khác, thay `7187` trong hai địa chỉ.

Mở ứng dụng Windows:

```powershell
.\PowerShell\pwsh.exe -NoProfile -File .\CustomerStartWpf.ps1
```

Đăng nhập bằng tài khoản quản trị vừa tạo. Khi sử dụng ở lần sau, chạy `CustomerStartBackend.ps1` trước, rồi chạy `CustomerStartWpf.ps1`; có thể mở giao diện web bằng địa chỉ HTTPS đã cấu hình.

## 7. Nếu gặp lỗi

| Biểu hiện | Kiểm tra |
| --- | --- |
| Nhấp đúp `.ps1` không chạy | Mở PowerShell tại thư mục cài đặt rồi dùng lệnh `PowerShell\pwsh.exe -NoProfile -File ...` như trên. Script yêu cầu PowerShell 7.4 trở lên; bản đi kèm đã đáp ứng. |
| Không tìm thấy `D:\CHAMCONG` | Dùng **đường dẫn cài đặt thật** trên máy của bạn. Thư mục trong ảnh chỉ là ví dụ. |
| `certificate chain ... not trusted` khi kết nối SQL | Đây là **chứng chỉ của SQL Server**, khác với `localhost.pfx` của API. SQL Server cần chứng chỉ phù hợp và được Windows tin cậy; xem hướng dẫn Microsoft ở cuối trang. Không tắt xác minh chứng chỉ để bỏ qua lỗi. |
| Không ghi được tệp sao lưu | Dùng thư mục sao lưu mặc định của đúng SQL instance, đường dẫn `.bak` mới và xác nhận tài khoản dịch vụ SQL có quyền ghi. |
| Cổng HTTPS đang được sử dụng | Chọn cổng trống khác trước bước 4; dùng cùng cổng trong cấu hình và địa chỉ truy cập. |
| Trình duyệt báo chứng chỉ không tin cậy | Kiểm tra bạn đang mở `https://localhost:<cổng>`, dùng cùng tài khoản Windows đã nhập chứng chỉ ở bước 3 và tệp PFX được tạo cho `localhost`. Không bỏ qua cảnh báo để dùng trên mạng. |
| Cơ sở dữ liệu `ASMILE_ATTENDANCE` đã tồn tại | Dừng cài mới. Không xóa hoặc ghi đè cơ sở dữ liệu đó; cần đánh giá quy trình nâng cấp riêng. |
| API không sẵn sàng | Giữ nguyên nhật ký cài đặt và thông báo lỗi; kiểm tra kết nối SQL, chứng chỉ PFX, cổng và tiến trình API. Không chạy lặp lại bước tạo cơ sở dữ liệu. |

**Tài liệu Microsoft:** [Tạo chứng chỉ tự ký](https://learn.microsoft.com/powershell/module/pki/new-selfsignedcertificate), [xuất PFX](https://learn.microsoft.com/en-us/powershell/module/pki/export-pfxcertificate), [nhập chứng chỉ vào kho tin cậy của tài khoản](https://learn.microsoft.com/en-us/powershell/module/pki/import-certificate), [xử lý lỗi chứng chỉ SQL Server không được tin cậy](https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/connect/certificate-chain-not-trusted).

## 8. Phạm vi của bản beta

Quy trình trên dành cho một máy dùng thử/cài mới. Bộ cài không tự nâng cấp ứng dụng hoặc dữ liệu đang vận hành. Không chuyển chứng chỉ tự ký `localhost` sang cấu hình phục vụ máy khác hoặc Internet. Các tệp phát hành và mã SHA-256 ở [Release v1.1.0-beta.1](https://github.com/hoangvuong82tb/ASMILE-HR/releases/tag/v1.1.0-beta.1). Mã nguồn ASMILE được giữ trong repository riêng tư.
