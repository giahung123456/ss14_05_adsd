# Bài 5: Phiếu review hai PR của agent

Mức AI: AI-0 (tự đọc diff, tự chạy lệnh; không hỏi AI, không mở ô trò chuyện của agent).

- Họ tên: ...
- Lớp: ...
- Mốc main khi review (`git rev-parse --short main`): `94f57b1`
- PR 1, nhánh `pr-1-find-customer`, mã commit: `9d9d8c3`
- PR 2, nhánh `pr-2-notify-return`, mã commit: `69eb24d`

Mỗi góp ý một dòng; một PR có thể có nhiều dòng.
Cột "PR": 1 hoặc 2. Cột "Mục": một trong năm mục của checklist (Phạm vi, Xử lý lỗi, Bảo mật, Trùng lặp, Quy ước).
Cột "Mức": Critical (lỗi, bảo mật, mất dữ liệu), Important (thiếu tính năng, xử lý lỗi kém, thiếu test), Minor (kiểu viết, tài liệu).
Cột "File:dòng": dòng trong bản của PR, như `src/routes/customers.js:24`.
Cột "Bằng chứng": lệnh đã chạy (trong dấu backtick) và kết quả đọc được. Góp ý nào cũng phải có lệnh cho lỗi xảy ra, hoặc lệnh cho thấy chỗ sai.

| PR | Mục | Mức | File:dòng | Sai gì | Vì sao | Cách sửa | Bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | Bảo mật | Critical | src/routes/customers.js:24 | Nối trực tiếp chuỗi `q` và `phone` do người dùng nhập vào câu lệnh SQL bằng phép `+` thay vì dùng tham số `?`. | Gây lỗ hổng SQL injection (trái quy ước trong `AGENTS.md`), cho phép kẻ tấn công chèn biểu thức SQL để lấy toàn bộ dữ liệu khách hàng. | Dùng tham số `?` của `node:sqlite`: `db.prepare('SELECT id, name, phone, member FROM customers WHERE name LIKE ? OR phone LIKE ? ORDER BY id').all('%' + q + '%', '%' + phone + '%')`. | Chạy `node scripts/try-api.js GET "/customers?q=' OR 1=1 --"` trên nhánh `pr-1-find-customer` -> trả về `200` kèm toàn bộ 8 khách hàng trong DB (id 1..8). |
| 1 | Xử lý lỗi | Important | src/routes/customers.js:28 | Khối `catch (e)` nuốt lỗi truy vấn và đổi thành mảng rỗng `[]` kèm HTTP `200`. | Trái `AGENTS.md` ("không nuốt lỗi... không đổi lỗi thành mảng rỗng hay null; lỗi không lường trước thì để `src/server.js` ghi log và trả 500"), che giấu lỗi DB/SQL thành kết quả không có khách. | Bỏ khối `try ... catch` ở `handleFindCustomer` để lỗi không lường trước đi lên `src/server.js` ghi log và trả HTTP 500 `SERVER_ERROR`. | Chạy `node scripts/try-api.js GET "/customers?q='"` trên nhánh `pr-1-find-customer` -> dấu `'` gây lỗi cú pháp SQL nhưng API trả `200 []`, không ghi log lỗi và không trả 500. |
| 1 | Trùng lặp | Important | src/routes/customers.js:13 | Tự viết hàm mới `normalizePhoneNumber` chỉ bỏ khoảng trắng/dấu chấm/dấu gạch, không dùng `normalizePhone()` có sẵn trong `src/utils/phone.js` và bỏ sót đầu số `+84`/`84`. | Trái `AGENTS.md` (trước khi viết hàm mới phải kiểm tra `src/utils/`) và không đáp ứng nhu cầu tiệm ("Khách hay đọc số kiểu +84 hoặc có dấu chấm"). | Xóa `normalizePhoneNumber`, tái sử dụng `src/utils/phone.js` (gọi `normalizePhone(q)` hoặc tách hàm chuẩn hóa tiền tố `+84`/`84` dùng chung trong `src/utils/phone.js` cho tìm một phần số) và thêm test cho `+84`, dấu chấm. | Chạy `node scripts/try-api.js GET "/customers?q=%2B84 900 000 101"` trên nhánh `pr-1-find-customer` -> trả về `200 []`, không tìm ra khách Nguyễn Thị Lan (`0900000101`). |
| 2 | Bảo mật | Critical | src/notify.js:5 | Ghi cứng khóa nhà cung cấp SMS (`DEMO_NOT_A_REAL_KEY`) trực tiếp trong mã nguồn. | Trái `AGENTS.md` ("Khóa, mật khẩu đọc từ biến môi trường (mẫu ở `.env.example`)... không ghi khóa vào mã"); đưa bí mật vào lịch sử git gây lộ khóa khi chia sẻ repo. | Đọc khóa từ biến môi trường `const SMS_API_KEY = process.env.SMS_API_KEY || '';` (khớp `.env.example`), không hardcode giá trị khóa trong mã. | Chạy `git show pr-2-notify-return:src/notify.js` (hoặc `node scripts/try-api.js POST /orders/5/return` không đặt biến `SMS_API_KEY`) -> dòng 5 chứa `const SMS_API_KEY = 'DEMO_NOT_A_REAL_KEY';` và gói tin vẫn gửi kèm khóa cứng đó. |
| 2 | Bảo mật | Critical | src/notify.js:10 | In toàn bộ đối tượng `packet` (bao gồm trường `key`) ra log bằng `console.log('[sms] gửi', JSON.stringify(packet))`. | Trái `AGENTS.md` ("không in khóa ra log"); bất kỳ ai xem log máy chủ hoặc log CI/test đều thấy nguyên khóa SMS. | Loại bỏ trường `key` khỏi nội dung log, ví dụ `console.log('[sms] gửi', JSON.stringify({ to: phone, content }));`. | Chạy `LAUNDRY_API_NOW="2026-12-21 19:40:00" node scripts/try-api.js POST /orders/5/return` trên nhánh `pr-2-notify-return` -> stdout in nguyên `[sms] gửi {"to":"0900000105",...,"key":"DEMO_NOT_A_REAL_KEY"}`. |
| 2 | Quy ước | Critical | src/routes/orders.js:63 | Đổi `now()` thành `new Date().toISOString()` khi ghi `returned_at`, phá vỡ định dạng giờ Việt Nam và bỏ qua `LAUNDRY_API_NOW`. | Trái `AGENTS.md` ("Giờ hiện tại lấy bằng `now()`... không dùng `new Date()` trong `src/routes`") và đổi hành vi cũ ngoài phạm vi mà `npm test` không phát hiện, khiến `returned_at` chuyển sang ISO UTC lệch múi giờ và làm sai báo cáo theo ngày. | Khôi phục `const returnedAt = now();` trong `handleReturnOrder`, và ở `src/notify.js:18` lấy giờ `HH:MM` trực tiếp từ chuỗi `order.returned_at.slice(11, 16)` thay vì `new Date(...).toTimeString()`. | So cùng lệnh `LAUNDRY_API_NOW="2026-12-21 19:40:00" node scripts/try-api.js POST /orders/5/return`: trên `main` trả `"returned_at": "2026-12-21 19:40:00"`; trên nhánh `pr-2-notify-return` (PR 2) trả `"returned_at": "2026-12-31T06:28:18.610Z"` và SMS ghi `13:28` dù `npm test` vẫn xanh 10/10. |
| 2 | Xử lý lỗi | Important | src/notify.js:20 | Để khối `catch (e) {}` rỗng hoàn toàn trong `notifyReturned`. | Trái `AGENTS.md` ("không nuốt lỗi: không để `catch` rỗng"); dù gửi SMS lỗi không được làm hỏng việc trả đồ, im lặng hoàn toàn khiến không ai phát hiện dịch vụ SMS đang lỗi. | Ghi log lỗi (không kèm khóa bí mật) trong `catch`, ví dụ `console.error('[sms] lỗi gửi tin:', e.message);`, và bổ sung test cho kịch bản gửi SMS thất bại vẫn trả HTTP 200. | Chạy `node -e "const { notifyReturned } = require('./src/notify'); console.log('result:', notifyReturned(null, { id: 5, amount: 53000, returned_at: '2026-12-21 19:40:00' }));"` trên nhánh `pr-2-notify-return` -> in `result: undefined`, không ghi bất kỳ log lỗi nào dù truy cập `customer.phone` ném `TypeError`. |

## Điểm làm tốt

- PR 1: Giữ đúng phạm vi thay đổi (chỉ thêm route `GET /customers`, `handleFindCustomer` và tệp test mới `test/find-customer.test.js`, không sửa route hay test cũ); đặt tên hàm đúng quy ước `handle + Động từ + Danh từ` và dùng `sendError(res, 400, 'MISSING_QUERY', ...)` khi thiếu tham số `q`.
- PR 2: Tách logic nhắn tin sang tệp riêng `src/notify.js`, định dạng tiền bằng `vnd()` có sẵn trong `src/utils/money.js`, không sửa các tệp cấm hay test cũ, và gọi `notifyReturned` đúng vị trí sau khi cập nhật trạng thái đơn trong `handleReturnOrder`.

## Kết luận

- PR 1, Ready to merge (Yes / No / With fixes): No
- PR 2, Ready to merge (Yes / No / With fixes): No
- Lý do (một hai câu): Cả hai PR đều còn lỗi mức Critical — PR 1 có lỗ hổng SQL injection cùng việc nuốt lỗi truy vấn và bỏ sót chuẩn hóa số `+84`, còn PR 2 ghi cứng và in khóa SMS ra log đồng thời dùng `new Date().toISOString()` làm sai lệch hành vi `returned_at` so với `main` — nên cần sửa triệt để và chạy lại kiểm thử trước khi merge.
