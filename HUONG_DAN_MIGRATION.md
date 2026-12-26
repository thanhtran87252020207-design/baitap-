# Tạo bốn migration (PowerShell)

Chỉ sử dụng với database SQL Server mới/rỗng và dự án chưa có migrations. Đây là quy trình hỗ trợ tái hiện từng giai đoạn theo PDF, không phải bốn file migration đã được sinh và kiểm thử. Các controller và view đã chuẩn bị từ trước.

Mở đúng thư mục có .csproj, restore, build, thiết lập user secrets như README. Dừng website trước mỗi migration. Mỗi lệnh dotnet ef là tiến trình riêng. Đừng mở trang Movies trước khi tạo bảng Movie. Chụp kết quả thực tế sau mỗi lệnh.

## 4.3 InitialCreate (Identity)
```powershell
$env:PINKCINEMA_MIGRATION_STAGE = "1"
dotnet ef migrations add InitialCreate --output-dir Data/Migrations
dotnet ef database update
Remove-Item Env:PINKCINEMA_MIGRATION_STAGE
```
Kiểm tra AspNetUsers bằng SSMS. Có thể chạy website và đi thẳng `/Identity/Account/Register` để đăng ký, không vào trang chủ Movies lúc này.

## 5.4 Movie
```powershell
$env:PINKCINEMA_MIGRATION_STAGE = "2"
dotnet ef migrations add Movie --output-dir Data/Migrations
dotnet ef database update
Remove-Item Env:PINKCINEMA_MIGRATION_STAGE
```
Kiểm tra Movies, Genres trong SSMS; chạy web và nhập thể loại/phim, chưa dùng giỏ hàng/checkout.

## 8.3 HoaDon
```powershell
$env:PINKCINEMA_MIGRATION_STAGE = "3"
dotnet ef migrations add HoaDon --output-dir Data/Migrations
dotnet ef database update
Remove-Item Env:PINKCINEMA_MIGRATION_STAGE
```
Kiểm tra HoaDons, ChiTietHoaDons. Thử giỏ hàng.

## 9.3 Shipping
```powershell
dotnet ef migrations add Shipping --output-dir Data/Migrations
dotnet ef database update
dotnet ef migrations list
dotnet run --launch-profile https
```
Kiểm tra ShippingDetails, thử Checkout. Nếu biến môi trường còn tồn tại, xóa trước khi chạy bản hoàn chỉnh: `Remove-Item Env:PINKCINEMA_MIGRATION_STAGE -ErrorAction SilentlyContinue`.

Nếu lệnh lỗi, dừng, không chạy tiếp. Nếu đã tạo migration thành công nhưng database update lỗi, sửa kết nối và chạy lại database update với đúng stage. Không chạy lại migrations add cùng tên. Sau khi kết thúc, lưu các file migration thực tế vào GitHub. Nếu không cần ảnh theo từng giai đoạn, chọn cách A trong README.
