# Báo cáo dự án TrọManager

> **Bản bổ sung hình ảnh thiết kế:** Các sơ đồ kiến trúc, ERD, API, nghiệp vụ và điều hướng được đối chiếu với mã nguồn TrọManager v3 trong gói dự án. Các hình UI là mô phỏng tĩnh dùng CSS gốc và dữ liệu mẫu, không phải ảnh chụp website đang kết nối API/MySQL. Nội dung kiểm thử vẫn giữ nguyên phạm vi đã ghi nhận.

## 1. Tổng quan dự án

TrọManager v3 là ứng dụng web giúp chủ nhà trọ quản lý khu trọ, phòng, khách thuê, hợp đồng, điện nước, hóa đơn, thanh toán, tiền cọc và chi phí trên một hệ thống thay cho sổ sách và Excel.

**Nhóm thực hiện:** Bùi Đăng Khoa (2613042003), Nguyễn Đức Thống (2606042059), Ngô Quốc Đại (2613042002).

**Bài toán.** Chủ nhà thường tính tiền điện nước bằng tay, dễ sai, khó theo dõi ai đã đóng bao nhiêu, và khó chứng minh khi có tranh chấp tiền cọc. Mục tiêu đề ra trong tài liệu phân tích: giảm khoảng 90% thời gian lập hóa đơn hàng tháng và tính đúng 100% tiền điện nước.

**Ba nhóm người dùng.**

| Vai trò | Làm được gì |
| --- | --- |
| Chủ nhà (LANDLORD) | Toàn quyền với dữ liệu của mình: khu trọ, phòng, hợp đồng, hóa đơn, thu tiền, cọc, chi phí, nhân viên, nhật ký |
| Nhân viên (STAFF) | Xem dữ liệu của chủ nhà, quản lý hồ sơ khách, nhập chỉ số điện nước, xử lý sửa chữa. Không được thao tác tài chính, tạo khu trọ hay hợp đồng |
| Khách thuê (TENANT) | Cổng riêng: chỉ xem hợp đồng, hóa đơn, thanh toán, tiền cọc của chính mình và gửi yêu cầu sửa chữa |

**Công nghệ sử dụng.**

| Tầng | Công nghệ |
| --- | --- |
| Frontend | React 19, Vite, React Router 7, Lucide icons (axios và recharts có trong package.json nhưng mã hiện tại không dùng) |
| Backend | Node.js 22, Express 4, TypeScript, Zod (kiểm tra dữ liệu), JWT, bcryptjs, Helmet, CORS, express-rate-limit |
| Database | MySQL 8.4 (driver mysql2) |
| Triển khai | Docker Compose cho MySQL và API; frontend chạy bằng Vite hoặc build tĩnh lên Vercel |

**Quy mô mã nguồn:** 18 bảng dữ liệu, khoảng 70 endpoint API trong một file `index.ts` (139 dòng, viết rất dày), 3 file giao diện chính, kèm 15 User Story, 8 tài liệu thiết kế API, đặc tả, ERD và script kiểm thử tích hợp.

## 2. Phân tích yêu cầu

Yêu cầu được viết theo quy trình Agile: 15 User Story, mỗi story có quy tắc nghiệp vụ và tiêu chí chấp nhận (Given/When/Then), cộng 13 yêu cầu phi chức năng. Các file nằm trong thư mục `UserStory.md` và `CacYeuCauPhiChucNang.md`.

**Yêu cầu chức năng theo 15 User Story**

| Nhóm | US | Nội dung | Trạng thái trong mã |
| --- | --- | --- | --- |
| Nhà và phòng | US01–03 | Quản lý khu trọ, phòng, tìm kiếm và lọc | Đã làm |
| Khách và hợp đồng | US04–06 | Hồ sơ khách, lập hợp đồng, gia hạn, kết thúc | Đã làm; chưa có ký điện tử |
| Điện nước | US07–08 | Cấu hình đơn giá, nhập chỉ số, tự tính tiền | Đã làm; đơn giá cố định, chưa có bậc thang/OCR |
| Hóa đơn và thu tiền | US09–12 | Lập hóa đơn đơn lẻ/hàng loạt, xem hóa đơn, ghi nhận thanh toán | Đã làm; US12 thanh toán online **chưa làm** |
| Vận hành | US13–14 | Sửa chữa, thông báo, dashboard, báo cáo | Đã làm; chưa gửi email/SMS |
| Tài khoản | US15 | Đăng ký, đăng nhập, phân quyền, khóa tài khoản, nhật ký | Đã làm 3 vai trò, chưa có RBAC tuỳ biến |

**Quy tắc nghiệp vụ cốt lõi** (có trong code):

- Tiền điện/nước = (chỉ số mới − chỉ số cũ) × đơn giá; chỉ số mới không được nhỏ hơn chỉ số cũ.
- Mỗi hợp đồng chỉ có một hóa đơn cho mỗi kỳ tháng; kỳ đã lập hóa đơn thì không sửa được chỉ số.
- Hóa đơn = tiền thuê + điện + nước + các dịch vụ được chọn; giá được lưu lại (snapshot) trong `invoice_items`, đổi giá sau này không làm đổi hóa đơn cũ.
- Thanh toán một phần được phép; không được thu vượt công nợ.
- Phòng chỉ cho thuê khi trống; tạo hợp đồng thì phòng chuyển “đang thuê”, kết thúc hợp đồng thì trả về “trống”.
- Tiền cọc là sổ riêng (thu, hoàn, khấu trừ); không được hoàn hay khấu trừ quá số dư.
- Mỗi chủ nhà chỉ thấy dữ liệu của chính mình.

**Yêu cầu phi chức năng** gồm 13 nhóm (hiệu năng, sẵn sàng, bảo mật, toàn vẹn dữ liệu, dễ dùng, mở rộng…). Các con số như “95% yêu cầu dưới 2 giây” là mục tiêu đề xuất, **chưa được đo thực tế** (xem phần 7).

### 2.1. Sơ đồ Use Case tổng quan


![Hình 01. Use Case theo ba vai trò](docs/report-images/05-use-case.png)

*Hình 01. Use Case theo ba vai trò.* Sơ đồ nhóm chức năng theo LANDLORD, STAFF và TENANT; các quyền chi tiết được kiểm tra tại API.

## 3. Kiến trúc hệ thống

Hệ thống chia 3 tầng độc lập: giao diện React, API Express và cơ sở dữ liệu MySQL; chỉ API được phép nói chuyện với database.

```mermaid
flowchart LR
    A["React SPA (Vite)<br/>Dashboard, 16 mục quản lý<br/>Cổng khách thuê<br/>JWT trong localStorage"]
    subgraph D["Docker Compose"]
        B["Express API :3000<br/>1. helmet, CORS<br/>2. Giới hạn tần suất đăng nhập<br/>3. Xác thực JWT<br/>4. Phân quyền<br/>5. Zod kiểm tra dữ liệu<br/>6. Nghiệp vụ + transaction<br/>7. Audit log"]
        C[("MySQL 8.4<br/>18 bảng")]
    end
    A -- "JSON + Bearer JWT" --> B
    B -- "SQL (mysql2 pool)" --> C
```



![Hình 02. Kiến trúc ba tầng TrọManager v3](docs/report-images/01-kien-truc.png)

*Hình 02. Kiến trúc ba tầng TrọManager v3.* Frontend chỉ gọi REST API; MySQL được truy cập thông qua backend.

Trình duyệt gửi JSON kèm `Authorization: Bearer <JWT>` tới `/api/v1`. API đi qua 7 bước kiểm soát rồi mới truy vấn MySQL bằng pool tối đa 10 kết nối.

**Vì sao tách như vậy**

1. Frontend và backend đổi, deploy và test độc lập nhau (frontend lên Vercel, backend chạy Docker).
2. Mọi luật nghiệp vụ và phân quyền nằm ở API, nên dù ai gọi API trực tiếp cũng không vượt được.
3. Docker Compose dựng sẵn MySQL (có healthcheck) rồi mới khởi động API; dữ liệu nằm ngoài container trong volume `mysql_data` nên không mất khi dựng lại.

**Ví dụ một luồng đi qua cả 3 tầng: chủ nhà thu tiền một hóa đơn**

1. Chủ nhà nhập số tiền và bấm “Thu tiền”; frontend gửi `POST /payments` kèm token.
2. API kiểm tra token, vai trò chủ nhà, kiểm tra dữ liệu đầu vào và hóa đơn có thuộc chủ nhà này không.
3. API mở transaction, khóa dòng hóa đơn, kiểm tra số tiền không vượt công nợ.
4. Ghi dòng `payments`, cập nhật `invoices` sang PARTIAL hoặc PAID, commit.
5. Middleware ghi `audit_logs`; API trả `{success:true}`; frontend tải lại dữ liệu và Dashboard cập nhật.

## 4. Thiết kế database

Cơ sở dữ liệu MySQL 8.4 có 18 bảng: 13 bảng từ `init.sql` (v2) và 5 bảng bổ sung từ `upgrade-v3.sql`. Hầu hết bảng dùng khóa chính `BIGINT UNSIGNED AUTO_INCREMENT`, tiền dùng `DECIMAL(14,2)` (không dùng số thực để tránh sai số làm tròn), trạng thái dùng `ENUM`.

**Nhóm bảng và vai trò**

| Nhóm | Bảng | Mục đích | Ghi chú thiết kế |
| --- | --- | --- | --- |
| Tài khoản | `users` | Chủ nhà, nhân viên, khách thuê | Cột `role` (3 giá trị) và `owner_user_id` trỏ về chủ nhà; email unique |
| Tài khoản | `tenant_accounts` | Nối `tenants` với `users` | Khách thuê có thể chưa có tài khoản đăng nhập |
| Tài sản | `properties` | Khu trọ | Thuộc một chủ nhà |
| Tài sản | `rooms` | Phòng | Unique (`property_id`, `room_name`); trạng thái VACANT/OCCUPIED/MAINTENANCE |
| Khách | `tenants` | Hồ sơ khách thuê | Xóa mềm: đổi `status` sang INACTIVE, giữ lịch sử |
| Hợp đồng | `contracts` | Phòng – khách – thời hạn – giá – cọc | ACTIVE/ENDED/CANCELLED |
| Hợp đồng | `deposit_transactions` | Sổ tiền cọc | RECEIVE/REFUND/DEDUCT, số dư tính từ sổ |
| Điện nước | `utility_rates` | Đơn giá điện/nước theo khu | Khóa chính kép (`property_id`, `type`) |
| Điện nước | `meter_readings` | Chỉ số theo kỳ | Unique (`contract_id`, `type`, `period`) |
| Điện nước | `services` | Dịch vụ (internet, rác…) | Thuộc khu trọ |
| Tiền | `invoices` | Hóa đơn tháng | Unique (`contract_id`, `billing_period`) chống lập trùng |
| Tiền | `invoice_items` | Từng khoản trên hóa đơn | Lưu snapshot tên, số lượng, đơn giá |
| Tiền | `payments` | Lần thanh toán | CASH/BANK\_TRANSFER, có mã tham chiếu |
| Tiền | `expenses` | Chi phí của chủ nhà | 4 loại: sửa chữa, điện nước, vận hành, khác |
| Vận hành | `maintenance_requests` | Yêu cầu sửa chữa | NEW → IN\_PROGRESS → COMPLETED/CANCELLED |
| Vận hành | `tenant_maintenance` | Ghi khách nào gửi yêu cầu | Giữ bảng cũ nguyên vẹn khi nâng cấp |
| Vận hành | `notifications` | Thông báo nội bộ theo người dùng | Cột `is_read` |
| Vận hành | `audit_logs` | Nhật ký thay đổi dữ liệu | Ghi người dùng, hành động, bảng, id |

**Chuỗi quan hệ chính:** `users` 1–N `properties` 1–N `rooms` 1–N `contracts` 1–N `invoices` 1–N `invoice_items` / `payments`. Một `tenants` có nhiều `contracts`; một `contracts` có nhiều `meter_readings` và `deposit_transactions`.

### 4.1. ERD triển khai thực tế

Sơ đồ bên dưới được dựng từ `database/init.sql` và `database/upgrade-v3.sql`: 18 bảng, 23 ràng buộc khóa ngoại. PK = khóa chính; FK = khóa ngoại; UQ = cột unique riêng lẻ. Các khóa UNIQUE ghép của `rooms`, `meter_readings`, `invoices` và khóa chính ghép của `utility_rates` cần đọc cùng bảng mô tả ở trên. Ký hiệu 1–N/1–1 biểu thị số lượng tối đa của quan hệ, không có nghĩa mọi bản ghi cha bắt buộc có bản ghi con.


![Hình 03. ERD tổng thể 18 bảng](docs/report-images/02-erd-18-bang.png)

*Hình 03. ERD tổng thể 18 bảng.* Hiển thị các khóa và cột nghiệp vụ tiêu biểu; sơ đồ cũ trong thư mục backend được giữ lại để tham khảo thiết kế ban đầu.



![Hình 04. ERD nhóm tài khoản, tài sản và vận hành](docs/report-images/03-erd-tai-san.png)

*Hình 04. ERD nhóm tài khoản, tài sản và vận hành.* Phóng to các bảng liên quan đến người dùng, khách thuê, phòng, hợp đồng, sửa chữa, thông báo và nhật ký.



![Hình 05. ERD nhóm điện nước, hóa đơn và tài chính](docs/report-images/04-erd-tai-chinh.png)

*Hình 05. ERD nhóm điện nước, hóa đơn và tài chính.* Các khóa và cột tiêu biểu về dịch vụ, chỉ số, hóa đơn, thanh toán, tiền cọc và chi phí.

### 4.2. Quyết định thiết kế

**Những quyết định thiết kế đáng nói khi trình bày**

1. **Cách ly dữ liệu bằng `owner_user_id`.** Nhân viên và khách thuê cũng nằm trong `users` và trỏ về chủ nhà, nên một hệ thống phục vụ nhiều chủ nhà mà dữ liệu không lẫn.
2. **Ràng buộc UNIQUE để database tự chống lỗi.** Trùng hóa đơn kỳ, trùng chỉ số, trùng tên phòng đều bị chặn ở tầng database, không chỉ ở code.
3. **Snapshot giá.** `invoice_items` chép giá tại thời điểm lập, nên hóa đơn cũ không bị ảnh hưởng khi đổi đơn giá.
4. **Xóa mềm và khóa ngoại.** Dữ liệu đã có liên kết không xóa được (lỗi `ER_ROW_IS_REFERENCED_2` được dịch thành 409), khách thuê chỉ chuyển INACTIVE.
5. **Migration an toàn.** `upgrade-v3.sql` dùng `CREATE TABLE IF NOT EXISTS` và `ALTER ... MODIFY`, chạy lại nhiều lần không mất dữ liệu v2.

**Lưu ý quan trọng về ảnh ERD.** File `ERD_Database.png` / `ERD_Database.md` là thiết kế logic *đề xuất* (có `roles`, `permissions`, `user_roles`, `role_permissions`, `service_prices`, `electric_readings`, `water_readings`, `notification_reads`). Schema thực tế trong `init.sql` + `upgrade-v3.sql` **không có** các bảng đó (điện nước gộp chung `meter_readings`, vai trò là cột ENUM). Bản báo cáo này đã bổ sung ERD theo 18 bảng thật tại mục 4.1; ảnh cũ trong backend vẫn được giữ nguyên và chỉ dùng tham khảo thiết kế ban đầu.

## 5. Thiết kế backend

Backend là một REST API Express + TypeScript, toàn bộ nằm trong `backend/src/index.ts`, chạy cổng 3000, tiền tố `/api/v1`. Mọi phản hồi có dạng thống nhất `{ success, message, data, meta }`; lỗi trả `{ success:false, message, errors? }`.

**Luồng xử lý một request** (thứ tự middleware trong code):

1. `helmet`, `cors` (chỉ origin trong `CORS_ORIGIN`), `express.json` giới hạn 100 KB.
2. `/auth/register`, `/auth/login`: giới hạn tần suất (10 và 20 lần mỗi 15 phút).
3. `requireAuth`: lấy JWT từ header `Authorization: Bearer`, xác thực, rồi **đọc lại user từ database** mỗi request để biết tài khoản còn ACTIVE (khóa tài khoản có hiệu lực ngay).
4. Chặn khách thuê khỏi mọi đường dẫn trừ `/portal/*` và vài đường dẫn tài khoản.
5. Ghi `audit_logs` sau khi request thay đổi dữ liệu thành công (POST/PUT/PATCH/DELETE).
6. Middleware `landlord` trên từng route nhạy cảm; Zod kiểm tra body; hàm `check()` xác nhận bản ghi thuộc chủ nhà hiện tại (JOIN ngược lên `owner_user_id`), sai thì trả 404.
7. Error handler tập trung: Zod → 400, trùng khóa → 409, vi phạm khóa ngoại → 409/400, còn lại → 500 không lộ chi tiết.

### 5.1. Sơ đồ xử lý yêu cầu API


![Hình 06. Luồng xử lý request đã xác thực](docs/report-images/07-api-request.png)

*Hình 06. Luồng xử lý request đã xác thực.* Đăng ký và đăng nhập là route công khai có giới hạn tần suất; sơ đồ tập trung vào các request cần JWT.

**Bảo mật đã làm**

| Biện pháp | Cách thực hiện |
| --- | --- |
| Mật khẩu | bcrypt cost 12, tối thiểu 8 ký tự, tối đa 72 byte (giới hạn của bcrypt) |
| Phiên đăng nhập | JWT hết hạn 8 giờ; `JWT_SECRET` bắt buộc ≥ 32 ký tự, thiếu là server không khởi động |
| Phân quyền | 3 vai trò, kiểm tra ở backend (frontend ẩn menu chỉ là phụ) |
| Cách ly dữ liệu | Mọi truy vấn kèm `owner_user_id`; khách thuê luôn bị ràng buộc theo `tenant_id` của chính họ |
| SQL injection | Toàn bộ truy vấn dùng tham số `?` (prepared statement) |
| Kiểm tra đầu vào | Zod: kiểu, độ dài, ngày hợp lệ, tiền ≥ 0 và tối đa 2 số thập phân |
| Docker | Container API chạy user `node`, không phải root; MySQL chỉ mở cổng ra `127.0.0.1` |

**Toàn vẹn dữ liệu bằng transaction.** Các thao tác nhiều bước đều chạy trong `BEGIN … COMMIT` và khóa dòng `SELECT … FOR UPDATE`: tạo hợp đồng (khóa phòng và khách, đổi phòng sang OCCUPIED), kết thúc hợp đồng, lập hóa đơn (hóa đơn + các dòng), ghi thanh toán (kiểm tra nợ còn lại rồi cập nhật UNPAID/PARTIAL/PAID), thu–hoàn–khấu trừ cọc, tạo tài khoản khách. Hai người thao tác cùng lúc không thể cùng thuê một phòng hay cùng thu quá nợ.

**Các module API**

| Module | Ví dụ endpoint | Ai được dùng |
| --- | --- | --- |
| Xác thực | `POST /auth/register`, `/auth/login`, `GET /auth/me` | Mọi người |
| Khu trọ, phòng | `/properties`, `/rooms`, `PATCH /rooms/:id/status` | Xem: chủ, NV; sửa: chủ |
| Khách thuê | `/tenants`, `/tenant-accounts` | Chủ, NV (tài khoản: chủ) |
| Hợp đồng | `/contracts`, `/contracts/:id/end`, `PATCH /contracts/:id/renew` | Chủ |
| Điện nước, dịch vụ | `/utility-rates`, `/meter-readings`, `/services` | Chủ, NV (nhập chỉ số) |
| Hóa đơn, thanh toán | `POST /invoices/generate`, `/invoices/batch`, `/payments` | Chủ |
| Cọc, chi phí | `/deposits`, `/expenses` | Chủ |
| Vận hành | `/maintenance`, `/notifications`, `/alerts`, `/audit-logs` | Tùy route |
| Báo cáo | `/reports/overview`, `/reports/monthly` | Chủ, NV |
| Cổng khách thuê | `/portal/overview`, `/portal/invoices/:id`, `/portal/maintenance` | Khách thuê |

### 5.2. API Design — các nhóm endpoint


![Hình 07. Thiết kế REST API theo nhóm chức năng](docs/report-images/06-api-design.png)

*Hình 07. Thiết kế REST API theo nhóm chức năng.* Đây là cách phân nhóm logic để trình bày, không phải các module code đã tách riêng. Tất cả endpoint trên đều có tiền tố `/api/v1`.

Danh sách đầy đủ \~70 endpoint ở phụ lục. Điểm đáng nhấn khi trình bày: **lập hóa đơn hàng loạt** (`/invoices/batch`) trả kết quả riêng cho từng hợp đồng, một hợp đồng lỗi không làm hỏng cả lô.

### 5.3. Sơ đồ hoạt động lập hóa đơn


![Hình 08. Activity Diagram — lập hóa đơn theo kỳ](docs/report-images/08-luong-lap-hoa-don.png)

*Hình 08. Activity Diagram — lập hóa đơn theo kỳ.* Luồng `POST /invoices/generate` kiểm tra quyền, kỳ và chỉ số, sau đó ghi dữ liệu trong transaction; nếu lỗi thì rollback.

## 6. Thiết kế frontend

Frontend là SPA (single-page application) React 19 dựng bằng Vite, gọi API qua `fetch`. Giao diện tiếng Việt, có menu bên trái, thanh trên cùng, responsive cho điện thoại.

**Cấu trúc mã nguồn** (`Phong-tro-nha-cho-thue-frontend/src`)

| File | Vai trò |
| --- | --- |
| `main.jsx` | Điểm vào, bọc `BrowserRouter` |
| `api.js` | Hàm `apiRequest` dùng chung: gắn token vào header, đọc phản hồi `{success,data}`, gần lỗi thành thông báo tiếng Việt; gặp 401 thì xóa token và đăng xuất |
| `App.jsx` | Màn đăng nhập/đăng ký, khung giao diện, menu, Dashboard, tải dữ liệu |
| `ManagementPages.jsx` | Các trang quản lý (khu trọ, phòng, khách, hợp đồng, hóa đơn…), bảng dữ liệu, modal, xuất CSV, in hóa đơn |
| `TenantPortal.jsx` | Cổng riêng cho khách thuê |
| `App.css`, `index.css` | Giao diện thuần CSS, không dùng thư viện UI |

**Cách hoạt động**

1. Khi mở trang, nếu có token trong `localStorage` thì gọi `/auth/me` để khôi phục phiên.
2. Sau đăng nhập, `App` tải song song 16–19 endpoint bằng `Promise.allSettled` (khu trọ, phòng, khách, hợp đồng, hóa đơn…) và giữ trong một state; endpoint nào lỗi thì hiển thị cảnh báo và nút “Thử lại”, các phần còn lại vẫn dùng được.
3. React Router cho mỗi trang một URL riêng (`/rooms`, `/invoices`…), F5 không mất trang; `vercel.json` có rewrite để F5 cũng hoạt động khi deploy.
4. Vai trò quyết định giao diện: chủ nhà thấy đủ 16 mục menu, nhân viên chỉ thấy mục được phép (không có Nhân viên, Nhật ký), khách thuê được chuyển sang `TenantPortal`.
5. Trong development, Vite proxy chuyển `/api` sang `localhost:3000` nên không cần cấu hình CORS; khi deploy riêng thì đặt `VITE_API_BASE`.

**Tính năng giao diện đáng quay**

- Dashboard: 4 thẻ số liệu (tổng phòng, đã lập hóa đơn, đã thu, công nợ), biểu đồ cột thu–chi 6 tháng (vẽ bằng CSS), vòng tròn tỷ lệ lấp đầy, cảnh báo hợp đồng sắp hết hạn (30 ngày) và hóa đơn quá hạn.
- Tìm kiếm không dấu (chuẩn hóa Unicode NFD), lọc trạng thái, phân trang phía client.
- Xuất CSV; in hóa đơn / lưu PDF bằng hộp thoại in của trình duyệt (`window.print`).
- Form có modal, thông báo thành công tự tắt sau 4,5 giây, chuông thông báo hiển thị số chưa đọc.

### 6.1. UI Design — sơ đồ điều hướng


![Hình 09. Điều hướng theo vai trò](docs/report-images/09-ui-navigation.png)

*Hình 09. Điều hướng theo vai trò.* Chủ nhà và nhân viên dùng layout quản trị; khách thuê dùng các tab trong TenantPortal, không phải các URL quản trị riêng.

### 6.2. UI Design — các màn hình chính

Các hình dưới đây được dựng lại từ bố cục, nhãn và CSS trong `App.jsx`, `ManagementPages.jsx`, `TenantPortal.jsx`, `App.css` và `index.css`. Dữ liệu và một số biểu tượng được minh họa; các ảnh không chứng minh kết nối backend hay kiểm thử chức năng.


![Hình 10. Giao diện đăng nhập](docs/report-images/11-ui-dang-nhap.png)

*Hình 10. Giao diện đăng nhập.* Form email, mật khẩu, hiện mật khẩu và chuyển sang đăng ký chủ nhà.



![Hình 11. Giao diện Dashboard](docs/report-images/12-ui-dashboard.png)

*Hình 11. Giao diện Dashboard.* Thống kê phòng, lập hóa đơn, thu tiền, công nợ, biểu đồ thu chi và cảnh báo.



![Hình 12. Giao diện quản lý phòng](docs/report-images/13-ui-phong.png)

*Hình 12. Giao diện quản lý phòng.* Danh sách phòng có tìm kiếm, lọc trạng thái, xuất CSV và thao tác theo quyền.



![Hình 13. Giao diện quản lý hóa đơn](docs/report-images/14-ui-hoa-don.png)

*Hình 13. Giao diện quản lý hóa đơn.* Lập hóa đơn, lập hàng loạt, xem chi tiết/in, thu tiền và thông báo.



![Hình 14. Giao diện cổng khách thuê](docs/report-images/15-ui-khach-thue.png)

*Hình 14. Giao diện cổng khách thuê.* Khách thuê xem dữ liệu cá nhân và chuyển tab sang hợp đồng, thanh toán, cọc, sửa chữa, thông báo hoặc tài khoản.

**Nhận xét:** kiến trúc đơn giản, dễ hiểu cho đồ án. Nhược điểm là `ManagementPages.jsx` (\~36 KB) gộp hầu hết trang vào một file và code viết dồn dòng, khó đọc; xem mục 8.

## 7. Kiểm thử và triển khai

**Trạng thái kiểm thử (nói thật khi trình bày).** Theo `KIEM_THU_VA_PHAM_VI.md`, nhóm mới kiểm tra cú pháp TypeScript/JSX; chưa chạy `npm ci`, build Vite, Docker hay MySQL trong môi trường tạo gói. Tôi cũng chưa chạy hệ thống khi viết báo cáo này: mọi nhận định ở đây dựa trên đọc mã nguồn. Trước khi quay video, hãy chạy `node tests/smoke.mjs` và ghi lại kết quả PASS.

**Script `tests/smoke.mjs`** là bài kiểm thử tích hợp gọi API thật, tạo dữ liệu theo timestamp nên chạy lại nhiều lần được. Nó kiểm tra 17 nhóm hành vi:

- API yêu cầu JWT (401); chủ nhà khác không đọc được dữ liệu (404).
- Tạo hợp đồng chuyển phòng sang OCCUPIED; kết thúc hợp đồng trả phòng về VACANT.
- Từ chối hóa đơn thiếu chỉ số, từ chối chỉ số giảm; điện 50 kWh × 3.500 = 175.000; nước 10 m³ × 20.000 = 200.000; tổng 3.475.000.
- Không lập trùng hóa đơn; không sửa chỉ số sau khi đã lập hóa đơn.
- Thanh toán một phần → PARTIAL, thu đủ → PAID, thu vượt nợ bị từ chối.
- Cọc không hoàn/khấu trừ quá số dư; chi phí xuất hiện trong báo cáo tháng.
- Nhân viên bị cấm tạo khu trọ (403); khách thuê không vào được `/rooms`, chỉ thấy hóa đơn của mình, gửi sửa chữa và nhận thông báo.

Hạn chế: không phải unit test, không có CI, không đo hiệu năng/tải, không test giao diện. Do đó các yêu cầu như “100 người dùng đồng thời” hay “uptime 24/7” chưa được xác nhận.

**Chạy dự án (Windows + Docker Desktop + Node 22)**

1. `cd Phong-tro-nha-cho-thue-backend`, sao chép `.env.example` thành `.env`, đổi mật khẩu và `JWT_SECRET` (≥ 32 ký tự).
2. `docker compose up -d --build` dựng MySQL và API; `init.sql` và `upgrade-v3.sql` tự chạy khi volume mới.
3. Mở `http://localhost:3000/health` để kiểm tra API nối được database.
4. `cd Phong-tro-nha-cho-thue-frontend`, `npm ci`, `npm run dev`, mở `http://localhost:5173`.
5. Đăng ký tài khoản chủ nhà, rồi (tuỳ chọn) nạp dữ liệu mẫu bằng `database/seed-demo.sql`.
6. Không dùng `docker compose down -v` nếu muốn giữ dữ liệu.

**Triển khai lên Internet:** frontend build tĩnh (`npm run build`) đặt ở Vercel với biến `VITE_API_BASE`; backend và MySQL phải đặt ở nơi khác (VPS, Railway, Render…) có HTTPS, và `CORS_ORIGIN` phải khớp đúng địa chỉ frontend.

### 7.1. Sơ đồ triển khai


![Hình 15. Deployment Diagram](docs/report-images/10-deployment.png)

*Hình 15. Deployment Diagram.* Frontend chạy trên Vite hoặc được build tĩnh; API và MySQL chạy trong Docker Compose. Mô hình triển khai, không phải bằng chứng môi trường đã được vận hành.

## 8. Đánh giá, thiếu sót và hướng phát triển

Dự án đạt mức MVP đầy đủ cho đồ án: phủ hầu hết 15 User Story, nghiệp vụ tiền bạc đúng và an toàn. Phần này liệt kê điểm mạnh để nhấn mạnh, và các thiếu sót bạn nên tự nêu trước khi giảng viên hỏi (đều được rút ra từ việc đọc mã nguồn).

**Điểm mạnh**

- Nghiệp vụ tiền an toàn: transaction + khóa dòng + UNIQUE; không lập trùng hóa đơn, không thu vượt nợ, dùng DECIMAL.
- Phân quyền kiểm tra ở backend, cách ly dữ liệu theo chủ nhà, có kiểm thử cho cả hai điều này.
- Tài liệu phong phú (User Story, đặc tả, API, NFR, hướng dẫn demo) và thừa nhận trung thực phạm vi.
- Dễ chạy lại: Docker Compose, migration chạy lại được, có dữ liệu demo và script smoke test.

**Thiếu sót cần biết và cách xử lý**

| # | Thiếu sót | Mức | Gợi ý khắc phục / cách nói khi bảo vệ |
| --- | --- | --- | --- |
| 1 | Tiêu đề tài liệu v2 nói “hỗ trợ bởi AI” nhưng mã nguồn **không có tính năng AI** nào | Cao | Đừng nói có AI trong video; sửa tiêu đề hoặc ghi AI là hướng phát triển (OCR đọc đồng hồ điện) |
| 2 | Chưa chạy build, Docker, smoke test thực tế; chưa có unit test hay CI | Cao | Chạy `npm run build` và `node tests/smoke.mjs`, chụp kết quả đưa vào báo cáo; thêm GitHub Actions nếu còn thời gian |
| 3 | ERD ban đầu trong backend khác schema thực tế; báo cáo đã có ERD 18 bảng tại mục 4.1 | Đã cập nhật báo cáo | Giữ ảnh cũ làm tham khảo; đồng bộ tài liệu thiết kế backend ở lần cập nhật tiếp theo |
| 4 | Chức năng chưa làm: thanh toán online/QR (US12), điện bậc thang, OCR, email/SMS, ký hợp đồng điện tử | Trung bình | Nêu rõ trong phạm vi (đã có ở `KIEM_THU_VA_PHAM_VI.md`) và đưa vào hướng phát triển |
| 5 | Hợp đồng quá hạn **không tự kết thúc**; phòng vẫn “đang thuê”, hệ thống chỉ cảnh báo trước 30 ngày (không có tác vụ chạy nền) | Trung bình | Thêm job định kỳ (node-cron) kết thúc hợp đồng hết hạn và gửi nhắc nợ |
| 6 | Database không đảm bảo “một phòng chỉ có một hợp đồng ACTIVE”; quy tắc này chỉ nằm ở code (khóa dòng) | Trung bình | Thêm cột sinh để làm UNIQUE trên (`room_id` khi ACTIVE) |
| 7 | Đăng ký công khai tạo chủ nhà mới; không xác minh email, quên mật khẩu, refresh token; token lưu `localStorage` (rủi ro XSS) | Trung bình | Phù hợp bản demo; thực tế dùng cookie httpOnly + refresh token + gửi email xác minh |
| 8 | Giới hạn tần suất đăng nhập lưu trong bộ nhớ của tiến trình (mất khi khởi động lại, không dùng chung nhiều server) | Thấp | Dùng Redis store khi mở rộng |
| 9 | Xóa mềm khách thuê (INACTIVE) **không khóa tài khoản đăng nhập** của họ | Trung bình | Khi INACTIVE, đồng thời đặt `users.status = DISABLED` |
| 10 | Audit log chỉ ghi phương thức, bảng, id; ghi sau phản hồi nên có thể mất nếu lỗi; không lưu giá trị trước/sau | Thấp | Lưu JSON trước/sau; ghi trong cùng transaction |
| 11 | Frontend tải toàn bộ dữ liệu một lần và phân trang ở client; API danh sách không phân trang | Thấp (với dữ liệu nhỏ) | Thêm `limit/offset` và trả `meta` (khung `meta` đã có sẵn nhưng đang để null) |
| 12 | Mã nguồn: backend dồn vào một file, viết dính dòng; frontend một file \~36 KB; thư viện `axios`, `recharts` khai báo nhưng không dùng | Trung bình | Tách `routes/`, `services/`, `middleware/`; chạy Prettier; gỡ thư viện thừa hoặc dùng recharts cho biểu đồ |
| 13 | Tài liệu lệch nhau: `BACKEND_GUIDE.md` và README backend là bản v2 (nói chưa có nhân viên, cọc, test… trong khi v3 đã có); tên thư mục vẫn là v2; 8 tài liệu API mô tả nhiều endpoint chưa làm | Trung bình | Thống nhất thành một README v3; xuất Swagger/OpenAPI từ API thật |
| 14 | KPI trong mục tiêu (giảm 90% thời gian, 95% thu đúng hạn, giảm 80% tranh chấp) chưa đo được | Thấp | Gọi là mục tiêu; hoặc đo thử: thời gian lập hóa đơn tay và trên hệ thống |
| 15 | Docker: `npm install` thay vì `npm ci`, container API chưa có healthcheck, chưa có sao lưu database định kỳ | Thấp | Đổi sang `npm ci`; thêm healthcheck gọi `/health`; script `mysqldump` |

**Hướng phát triển theo thứ tự ưu tiên**

1. Sửa các mục Cao còn lại (bằng chứng kiểm thử, bỏ nội dung AI); đồng bộ tài liệu ERD backend với sơ đồ mới trong báo cáo.
2. Tác vụ nền: tự kết thúc hợp đồng, nhắc nợ bằng email/Zalo.
3. Thanh toán QR (VietQR, PayOS, VNPay…) với webhook xác nhận tự động.
4. Điện bậc thang; OCR/AI đọc chỉ số điện nước từ ảnh.
5. Tách mã nguồn theo module, thêm unit test và CI, ứng dụng di động cho khách thuê.

## Phụ lục: danh sách API

Tất cả có tiền tố `/api/v1`, trừ `/health`. “Chủ” = chỉ LANDLORD; “Chủ+NV” = chủ và nhân viên; “Khách” = TENANT. Liệt kê theo `backend/src/index.ts`.

| Nhóm | Phương thức và đường dẫn | Quyền |
| --- | --- | --- |
| Hệ thống | `GET /health` | Công khai |
| Xác thực | `POST /auth/register`, `POST /auth/login` | Công khai (có giới hạn tần suất) |
| Tài khoản | `GET /auth/me`, `POST /auth/change-password`, `PATCH /auth/profile` | Mọi vai trò |
| Khu trọ | `GET/POST /properties`, `GET/PUT/DELETE /properties/:id` | Xem: Chủ+NV; sửa/xóa: Chủ |
| Phòng | `GET/POST /rooms`, `GET/PUT/DELETE /rooms/:id`, `PATCH /rooms/:id/status` | Xem: Chủ+NV; sửa: Chủ |
| Khách thuê | `GET/POST /tenants`, `GET/PUT/DELETE /tenants/:id` (DELETE = ngừng hoạt động) | Chủ+NV |
| Tài khoản khách | `GET/POST /tenant-accounts`, `PATCH /tenant-accounts/:id/status` | Chủ |
| Hợp đồng | `GET /contracts`, `GET /contracts/:id`; `POST /contracts`, `POST /contracts/:id/end`, `PATCH /contracts/:id/renew` | Xem: Chủ+NV; sửa: Chủ |
| Dịch vụ | `GET/POST /services`, `PUT/DELETE /services/:id` | Xem: Chủ+NV; sửa: Chủ |
| Đơn giá điện nước | `GET/POST /utility-rates` | Xem: Chủ+NV; sửa: Chủ |
| Chỉ số | `POST/GET /meter-readings`, `GET /all-meter-readings` | Chủ+NV |
| Hóa đơn | `GET /invoices`, `GET /invoices/:id`; `POST /invoices/generate`, `POST /invoices/batch`, `POST /invoices/:id/notify` | Xem: Chủ+NV; lập/thông báo: Chủ |
| Thanh toán | `GET /payments`; `POST /payments` | Xem: Chủ+NV; ghi: Chủ |
| Tiền cọc | `GET /deposits`; `POST /deposits` | Xem: Chủ+NV; ghi: Chủ |
| Chi phí | `GET /expenses`; `POST /expenses`, `PUT/DELETE /expenses/:id` | Xem: Chủ+NV; sửa: Chủ |
| Sửa chữa | `GET/POST /maintenance`, `PATCH /maintenance/:id/status` | Chủ+NV |
| Báo cáo | `GET /reports/overview`, `GET /reports/monthly`, `GET /alerts` | Chủ+NV |
| Thông báo | `GET /notifications`, `PATCH /notifications/:id/read`, `POST /notifications/read-all`; `POST /notifications` (gửi cho nhân viên) | Đọc: mọi người; gửi: Chủ |
| Nhân viên | `GET/POST /staff`, `PATCH /staff/:id/status` | Chủ |
| Nhật ký | `GET /audit-logs` (100 dòng gần nhất) | Chủ |
| Cổng khách thuê | `GET /portal/overview`, `GET /portal/invoices/:id`, `POST /portal/maintenance`, `PATCH /portal/notifications/:id/read` | Khách |
