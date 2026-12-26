# Pink Cinema — ASP.NET Core MVC
Trần Thị Kim Thanh · 87252020207 · 26C3INF50902701

Website cửa hàng phim thực hành, .NET 10 MVC, EF Core SQL Server, Identity, Session, SMTP Gmail. Giao diện hồng pastel responsive; Bootstrap 5.1.1 và jQuery cục bộ, JavaScript riêng và kiểm tra HTML5. Quản lý phim/thể loại, tìm kiếm, upload ảnh, giỏ hàng, checkout và lưu đơn. Không tích hợp thanh toán thật. Mã nguồn được chuẩn bị sẵn, chưa được build hoặc chạy thử trong môi trường tạo file do không có SDK .NET. Cần kiểm thử trên máy sinh viên.

## 1. Cài đặt
- VS Code + C# Dev Kit, .NET 10 SDK, SSMS hoặc extension SQL Server.
- Mở terminal: `dotnet --version` và `dotnet --list-sdks`. Chụp hình 1.1.
- Nếu mặc định SDK 11, chạy trong thư mục dự án: `dotnet new globaljson --sdk-version 10.0.100 --roll-forward latestFeature`.

## 2. Mở dự án
Giải nén ZIP. Trong VS Code chọn File > Open Folder > ASP-CORE/SourceCode/87252020207_TranThiKimThanh. Terminal phải ở thư mục có file .csproj.

```powershell
dotnet restore
dotnet dev-certs https --trust
dotnet tool install --global dotnet-ef --version "10.0.*"
dotnet build
```
Nếu tool đã cài, dùng `dotnet tool update --global dotnet-ef --version "10.0.*"`. Không chạy `dotnet new mvc` đè lên mã nguồn. Controller/View đã được viết sẵn thay cho scaffolding. Nếu thầy yêu cầu ảnh lệnh tạo template/scaffold, thực hiện ở dự án thử riêng theo đúng trình tự tài liệu; không giả ảnh hay ghi rằng đã thực hiện nếu chưa làm.

## 3. Somee + SQL Server
Vào https://somee.com, đăng ký, xác minh email, Dashboard > Managed products > MS SQL > Databases > CREATE. Đặt tên PTUDW_87252020207, chọn login và SQL Server khả dụng, CREATE EMPTY DATABASE. Copy Connection string ở General > Connection details. Thêm `;TrustServerCertificate=True` nếu chưa có. Không gửi mật khẩu vào chat, không đưa lên GitHub.

```powershell
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "DAN_CHUOI_KET_NOI_THAT_VAO_DAY;TrustServerCertificate=True"
```
Chọn MỘT trong hai cách bên dưới, chỉ dành cho database mới/rỗng. Không trộn với migrations cũ đã áp dụng.

**Cách A – chạy nhanh:**
```powershell
dotnet ef migrations add InitialCreate
dotnet ef database update
dotnet run --launch-profile https
```
**Cách B – bốn migration sát đề:** xem `HUONG_DAN_MIGRATION.md` và làm từng lệnh. Cách này có cơ chế giới hạn model theo từng giai đoạn, không cần xóa code. Chưa kiểm thử EF thực tế ở môi trường tạo file. Nếu lỗi, dừng và gửi lỗi đã che mật khẩu. Không xóa database có dữ liệu.

Mở URL Terminal in ra (mặc định https://localhost:7158). Commit migration thực sự được sinh ra. Không chạy lại migrations add InitialCreate nếu đã có.
SSMS: Server = địa chỉ trong Somee, SQL Server Authentication, login/password riêng, Trust server certificate. Mở Tables và Select Top 1000 Rows. Register trên web, xác nhận qua link thử nghiệm của Identity (nếu hiển thị), kiểm tra AspNetUsers.

## 4. Nhập dữ liệu (tự nhập để đúng yêu cầu thầy)
Vào Thể loại, tạo Lãng mạn, Phiêu lưu, Hoạt hình. Vào Thêm phim, chọn thể loại; ID tự cập nhật. Nhập ít nhất 5 phim; dưới đây là 6 phim giả định do nhóm tự đặt tên, không phải phim có thật. Ngày phát hành chọn trong tương lai so với ngày làm bài. Có 6 poster đồ họa mẫu trong DuLieuMau, chọn đúng tên ảnh khi upload.

| Tiêu đề | Thể loại | Giá | Sao | Tóm tắt |
|---|---|---:|---:|---|
| Mùa hồng năm ấy | Lãng mạn | 59000 | 4.8 | Hai người bạn gặp lại nhau vào mùa xuân. |
| Hẹn nhau ở ga cuối | Lãng mạn | 69000 | 4.5 | Một chuyến tàu đưa hai người đến lựa chọn mới. |
| Đảo mây | Phiêu lưu | 79000 | 4.7 | Hành trình khám phá hòn đảo giữa bầu trời. |
| Bí mật rừng sao | Phiêu lưu | 89000 | 4.9 | Hai nhà thám hiểm tìm dấu vết trong khu rừng. |
| Mèo và mặt trăng | Hoạt hình | 49000 | 4.6 | Chú mèo nhỏ đi tìm ánh trăng thất lạc. |
| Vương quốc kẹo | Hoạt hình | 55000 | 4.4 | Những người bạn bảo vệ vương quốc ngọt ngào. |

## 5. Kiểm thử
Thêm, xem, sửa, xóa phim thử; thử giá dưới 5000, ngày quá khứ, rating ngoài 1–5; sửa không upload ảnh mới để kiểm tra giữ ảnh cũ. Thêm 2 phim vào giỏ, thay số lượng, xóa, đối chiếu tổng. Checkout bằng dữ liệu thử của chính mình; kiểm tra HoaDons, ChiTietHoaDons, ShippingDetails và giỏ rỗng. Không dùng thông tin của người khác. Không có phân quyền quản trị riêng trong bài thực hành này; không dùng như cửa hàng sản xuất thực tế.

## 6. Gmail (tùy cấu hình thực tế)
Bật xác minh 2 bước tại https://myaccount.google.com/security rồi tạo App Password tại https://myaccount.google.com/apppasswords nếu tài khoản hỗ trợ. Chỉ nhập trên máy mình:
```powershell
dotnet user-secrets set "Email:Address" "EMAIL_CUA_BAN"
dotnet user-secrets set "Email:AppPassword" "APP_PASSWORD_CUA_BAN"
```
Chạy lại và checkout. Nếu SMTP thất bại, đơn vẫn lưu và thông báo email chưa gửi được. Chụp inbox nếu nhận được. Che bí mật.

## 7. Publish
`dotnet publish -c Release -o ./publish`.
User secrets chỉ dùng local, không tự đi theo publish. Trên bản publish riêng (không commit), mở appsettings.json điền chuỗi kết nối thật và email nếu muốn, hoặc cấu hình biến môi trường ConnectionStrings__DefaultConnection, Email__Address, Email__AppPassword nếu hosting cho phép. Nén nội dung bên trong publish sao cho web.config ở gốc ZIP. Somee > Websites > CREATE > tạo subdomain > File manager > xóa default.asp > Upload and Unzip archives. Nếu runtime .NET 10 không hỗ trợ, thử self-contained `dotnet publish -c Release -r win-x64 --self-contained true -o ./publish` nếu đủ dung lượng; ghi lỗi thực tế nếu chưa triển khai được. Upload lại poster đã nhập local vào wwwroot/images nếu cần, vì database chỉ lưu đường dẫn. Không công khai ZIP publish chứa secrets.

## 8. Nộp bài
Chép thư mục ASP-CORE vào repository GitHub hiện có, không xóa lab cũ. Public repo, commit source, README, migrations, báo cáo và ảnh minh chứng đã che secrets. Không commit bin/obj/publish hoặc cấu hình thật. File Word trong Report là mẫu chưa hoàn tất, cần điền kết quả thật, URL hosting nếu có, ảnh minh chứng và chú thích. Xem các hình 1.1–10.7 trong đề; ảnh của các bước chưa thực hiện phải ghi rõ chưa thực hiện, không thay bằng ảnh giả. Nếu muốn ảnh sản phẩm tồn tại khi người khác clone, dùng các poster mẫu và nhập lại hoặc commit riêng ảnh không nhạy cảm với đường dẫn phù hợp.

## 9. Thư viện và kiểm tra bản V2
Bootstrap và jQuery đã được đóng gói; validation.js dùng HTML5 và data-val, DataAnnotations máy chủ vẫn bắt buộc. Nếu muốn đúng thư viện jQuery Validation/Unobtrusive theo template, cài thêm bằng Terminal (cần Internet):
```powershell
dotnet tool install --global Microsoft.Web.LibraryManager.Cli
libman restore
```
Hai thư viện này chưa có sẵn trong ZIP; partial tự dùng nếu restore thành công. Không cần LibMan để chạy validation cơ bản. Có thể chạy `dotnet format` sau restore nếu muốn chuẩn hóa tiếp C#.
Xem `CHECKLIST_DOI_CHIEU.md` để kiểm thử. Phiên bản này chỉ qua kiểm tra mã tĩnh, chưa build/chạy .NET hay kết nối SQL/SMTP/hosting. Chưa nên nộp khi chưa kiểm thử và chụp minh chứng thật.
