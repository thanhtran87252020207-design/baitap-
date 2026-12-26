# Đối chiếu đề PDF 41 trang – PinkCinema V2

| Mục đề | Mã nguồn / việc phải làm | Trạng thái |
|---|---|---|
| 1–2 Môi trường, template, package | global.json, csproj, Program.cs; cài SDK, restore, build | Chưa chạy trên máy sinh viên |
| 3–4 Somee, Identity, SQL | README, User Secrets, quy trình migration; đăng ký, kiểm tra SSMS | Cần DB và tài khoản thật |
| 5–6 Movie/Genre CRUD | Models, Validation, Controllers, Views | Có code; cần test |
| 7 Upload | SaveImageAsync, _Fields, xem trước, ảnh mặc định | Có code; cần test |
| 8 Giỏ hàng | HoaDon, ChiTietHoaDon, SessionExtensions, AddToCart, UpdateCart, RemoveFromCart, Summary | Có code; cần test |
| 9 Checkout/email | ShippingDetail, Checkout, EmailServiceNew, footer | Có code; cần test, SMTP riêng |
| 10–11 Hosting/lỗi | README, publish, troubleshooting | Chưa triển khai |
| 12 Nội dung | 6 poster minh họa, 3 thể loại và 6 phim mẫu trong README | Sinh viên tự nhập >=5 phim, >=3 thể loại |
| 13 GitHub | ASP-CORE, README, cấu hình mẫu, gitignore | Sinh viên upload repo hiện có |
| 14–16 Báo cáo/nộp/rubric | Report/BaiTap_CaNhan_ASP_CORE_LMS.docx | Khung Word, chưa có ảnh thật |

## Kiểm thử bắt buộc
- [ ] Build không lỗi; chạy HTTPS; Register/Login; kiểm tra AspNetUsers.
- [ ] Tạo 3 thể loại, 5 phim; tìm kiếm, xem chi tiết, sửa, xóa phim chưa bán.
- [ ] Thử tiêu đề ngắn, giá <5000, ngày quá khứ, rating ngoài 1–5, genre sai.
- [ ] Upload JPG/PNG hợp lệ; từ chối file sai loại/quá 5 MB; sửa không upload giữ ảnh cũ; thay ảnh mới.
- [ ] Thêm cùng phim hai lần; thêm phim khác; cập nhật số lượng; xóa; kiểm tra tổng và menu.
- [ ] Checkout rỗng không lưu; email sai không lưu; đặt hợp lệ lưu 3 bảng và xóa session; xác minh email nếu SMTP được cấu hình.
- [ ] Thử mobile, footer MSSV/họ tên; publish nếu hosting hỗ trợ; GitHub Public, không chứa secrets.
- [ ] Chèn ảnh thật theo khung Word, không dùng ảnh minh họa thay kết quả.

Ảnh tạo template và scaffolding phải là thao tác thật nếu cần; bản code chuẩn bị trước không chứng minh đã chạy các lệnh này. Không có SDK ở môi trường tạo ZIP nên không tuyên bố đạt điểm hoặc chạy thành công.
