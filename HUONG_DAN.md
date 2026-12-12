# Hướng dẫn demo TrọManager v3

## 1. Luồng trình bày cho giảng viên

1. Đăng ký chủ nhà rồi đăng nhập. Dashboard bắt đầu bằng 0 vì không giả lập số liệu.
2. Khu trọ → Thêm khu trọ (ví dụ Khu A). Phòng cho thuê → thêm A101 giá 3.000.000đ, A102 giá 2.500.000đ. Thử sửa, tìm kiếm không dấu, lọc trạng thái, xuất CSV.
3. Khách thuê → thêm Nguyễn Văn An. Tạo hợp đồng phòng A101, từ ngày đầu tháng hiện tại đến năm sau, giá thuê 3.000.000đ, cọc 1.000.000đ. Phòng tự chuyển sang đang thuê.
4. Điện nước & dịch vụ → Đơn giá: điện 3.500đ/kWh, nước 20.000đ/m³. Dịch vụ: Internet 100.000đ/tháng. Chỉ số: điện 100 → 150, nước 20 → 30, cùng kỳ hóa đơn. Hệ thống tính 175.000đ và 200.000đ.
5. Hóa đơn → Lập hóa đơn cho hợp đồng, chọn Internet. Tổng 3.475.000đ. Mở chi tiết, in/lưu PDF từ hộp thoại trình duyệt. Thử lập lại cùng kỳ để thấy lỗi chống trùng. Lập hàng loạt cũng có kết quả riêng từng hợp đồng; không tạo lại hóa đơn đã tồn tại.
6. Thu tiền 2.000.000đ: trạng thái thanh toán một phần, còn 1.475.000đ. Thu nốt: trạng thái đã thanh toán. Thử số tiền vượt nợ để kiểm tra validation.
7. Tiền cọc → ghi nhận thu 1.000.000đ, khấu trừ 100.000đ (có lý do), còn giữ 900.000đ. Tiền cọc không tính vào doanh thu thuê; khấu trừ chỉ giảm số dư cọc, không tự chuyển thành thanh toán hóa đơn.
8. Chi phí → thêm sửa đèn 50.000đ. Xem báo cáo dòng tiền, công nợ và dashboard. Thu theo ngày thực nhận tiền; chi theo ngày chi. Báo cáo không phải báo cáo lợi nhuận kế toán đầy đủ.
9. Khách thuê → Cấp tài khoản cho An bằng email khác với chủ nhà. Hóa đơn → Thông báo. Đăng xuất, đăng nhập tài khoản An: chỉ thấy hóa đơn/hợp đồng/cọc/thanh toán của mình, gửi yêu cầu sửa chữa; không truy cập quản trị. Đăng nhập lại chủ nhà, cập nhật yêu cầu sửa chữa.
10. Nhân viên → tạo tài khoản, đăng nhập thử; nhân viên không thể tạo khu trọ, lập hóa đơn, thu tiền, quản lý nhân viên. Khóa/mở tài khoản từ chủ nhà. Xem nhật ký hoạt động.
11. Hợp đồng → gia hạn hoặc kết thúc; khi kết thúc, phòng trống, tiền cọc và hóa đơn vẫn giữ nguyên. Cảnh báo sắp hết hạn (30 ngày) và hóa đơn quá hạn ở Thông báo.

## 2. Phân quyền

- LANDLORD: toàn bộ chức năng quản trị dữ liệu thuộc chủ nhà; không được xem chủ nhà khác.
- STAFF: xem dữ liệu của chủ nhà, quản lý hồ sơ khách, nhập chỉ số, xử lý sửa chữa, thông báo cá nhân, đổi mật khẩu. Các thao tác tài chính, quản lý khu/phòng, đơn giá, hợp đồng và tài khoản do chủ nhà thực hiện.
- TENANT: cổng riêng; chỉ dữ liệu cá nhân, yêu cầu sửa chữa phòng đang thuê, thông báo của mình, đổi mật khẩu. Chủ nhà cấp/khóa tài khoản.

## 3. Xử lý lỗi thường gặp

- API không kết nối: `docker compose ps` và `docker compose logs api --tail=100`, kiểm tra `/health`.
- Database báo thiếu bảng: chạy `database/upgrade-v3.sql` như README. Init SQL chỉ chạy khi volume MySQL mới được tạo. Sao lưu dữ liệu trước migration (ví dụ `mysqldump` trong container). Không xóa volume để sửa lỗi.
- Port 3000 đã dùng: đổi API_PORT và target Vite proxy; frontend mặc định 5173.
- F5 khi deploy Vercel: cần rewrite SPA và VITE_API_BASE là backend công khai, CORS đúng origin. Nếu chỉ chạy Vite local, proxy tự hoạt động.
- `npm ci` cần kết nối npm registry; Docker cần kết nối tải image.
- Nếu frontend chạy `npm run build`, tệp `dist` là output frontend, backend chạy độc lập bằng Docker.
