# Quy ước dự án `ex02/app`

## 1. Tổng quan & cấu trúc
- Frontend: React + Vite trong `src/` (`src/MyBookings.jsx`, `src/BookingForm.jsx`, `src/Rooms.jsx`, `src/styles.css`). Vite proxy `/api` tới `http://localhost:5191`.
- Backend: Node HTTP server trong `server/index.js` (cổng `5191`), SQLite (`node:sqlite`) trong `server/db.js`, lưu tại `server/data.db`.
- Lệnh kiểm tra dữ liệu: `npm run show:bookings` (`server/show-bookings.js`).
- Lệnh kiểm tra build frontend: `npm run build`.

## 2. Quy tắc nghiệp vụ đặt và hủy lịch (bắt buộc)

### 2.1. Hủy lịch theo kiểu soft-delete (`cancelled_at`)
- **Không xóa dòng dữ liệu** (`DELETE FROM bookings` bị cấm đối với nghiệp vụ hủy lịch).
- Bảng `bookings` trong `server/db.js` phải có cột `cancelled_at TEXT` (mặc định `NULL`).
- Khi khởi tạo `server/db.js`, ngoài `CREATE TABLE IF NOT EXISTS`, phải kiểm tra `PRAGMA table_info(bookings)` và chạy `ALTER TABLE bookings ADD COLUMN cancelled_at TEXT` nếu cột `cancelled_at` chưa tồn tại để tương thích với file `server/data.db` đã tạo trước đó.
- Khi hủy lịch, chỉ cập nhật `cancelled_at` bằng thời điểm hiện tại theo chuẩn ISO-8601 (`new Date().toISOString()`), giữ nguyên toàn bộ thông tin còn lại (`id`, `room_id`, `owner`, `title`, `date`, `start_time`, `end_time`) để kế toán tra cứu lại qua `npm run show:bookings`.

### 2.2. API hủy lịch (`PATCH /api/bookings/:id/cancel`)
- Endpoint hủy lịch bắt buộc là `PATCH /api/bookings/:id/cancel` (không sử dụng `DELETE /api/bookings/:id` cho chức năng hủy).
- Xử lý lỗi đầy đủ trên endpoint này:
  - `:id` không phải số nguyên dương -> trả về `400` với `{error: 'ID không hợp lệ'}`.
  - Không tìm thấy bản ghi theo `id` -> trả về `404` với `{error: 'Không tìm thấy'}`.
  - Bản ghi đã có `cancelled_at IS NOT NULL` -> không ghi đè thời gian cũ, trả về `409` với `{error: 'Lịch này đã được hủy trước đó'}`.
  - Hủy thành công -> cập nhật `cancelled_at` và trả về `200` với `{ok: true, cancelledAt}`.
- Frontend `src/MyBookings.jsx` phải gọi `fetch(\`/api/bookings/\${id}/cancel\`, {method: 'PATCH'})` khi người dùng xác nhận hủy.

### 2.3. Ẩn lịch đã hủy & cho phép đặt lại khung giờ
- `GET /api/bookings` (cả khi có và không có query `owner`) chỉ trả về các lịch chưa hủy (`WHERE b.cancelled_at IS NULL`, kết hợp `AND b.owner = ?` nếu lọc theo `owner`). Lịch đã hủy không được hiện lại trên danh sách (kể cả sau khi tải lại trang).
- `POST /api/bookings` khi kiểm tra trùng giờ (`clash`) chỉ xét các lịch chưa hủy (`AND cancelled_at IS NULL`), đảm bảo khung giờ của lịch đã hủy có thể đặt lại được.

## 3. Quy ước giao diện, API & chất lượng code
- **Giao diện (`src/MyBookings.jsx`)**: giữ cơ chế xác nhận 2 bước trên thẻ (`Hủy lịch` -> `Chắc chắn hủy` / `Giữ lại`), dùng các class CSS hiện có trong `src/styles.css` (`booking-card`, `btn-primary`, `btn-secondary`, `error-text`, `empty-state`). Khi gọi API thất bại (`!response.ok`), hiển thị thông báo lỗi từ `result.error` qua `.error-text`.
- **API & bảo mật SQL**: mọi response dùng `content-type: application/json; charset=utf-8` và mã HTTP chuẩn (`200`, `201`, `400`, `404`, `409`). Mọi câu lệnh SQL dùng `db.prepare(...)` với tham số `?`, tuyệt đối không nối chuỗi dữ liệu đầu vào.
- **Tổ chức code**: giữ handler và component gọn, tách helper nhỏ nếu lặp logic; không thay đổi ngoài phạm vi `ex02/app`.

## 4. Kiểm chứng bắt buộc sau khi chỉnh sửa
1. Chạy `npm run build` trong `ex02/app` và xác nhận thoát mã `0`.
2. Kiểm tra đủ 3 quy tắc qua server + `npm run show:bookings`:
   - Hủy một lịch bằng `PATCH /api/bookings/:id/cancel` -> trả về `200`, chạy `npm run show:bookings` thấy dòng dữ liệu vẫn còn nguyên và cột `cancelled_at` có timestamp.
   - Gọi `GET /api/bookings` (và mở UI `Lịch của tôi`) -> lịch đã hủy không còn trong danh sách.
   - Gọi `POST /api/bookings` đặt lại đúng `roomId`, `date`, `startTime`, `endTime` của lịch vừa hủy -> trả về `201` (đặt lại được).
