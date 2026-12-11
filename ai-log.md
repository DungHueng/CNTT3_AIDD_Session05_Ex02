# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `bạn là senior developer js. ...` (giao phân tích lỗi mất dữ liệu khi hủy, đánh giá và viết lại `AGENTS.md`, mở hội thoại mới giao sửa và kiểm đủ 3 quy tắc) | Hủy thử lịch `id = 2` bằng `DELETE /api/bookings/2` và chạy `npm run show:bookings` thấy mất dòng; phân tích các dòng không kiểm được/còn thiếu trong `AGENTS.md` và viết lại `AGENTS.md` với quy tắc cụ thể, kiểm chứng được. | Chạy `npm run show:bookings` xác nhận dữ liệu cũ bị xóa cứng; đọc lại toàn bộ `ex02/app/AGENTS.md` đối chiếu đủ 3 quy tắc nghiệp vụ và tiêu chí kiểm tra. |
| 2 (hội thoại mới `9eb23863-67a3-419b-ab35-23caf98c5c79`) | `Hãy đọc AGENTS.md trong thư mục ex02/app và sửa lại chức năng hủy lịch đặt phòng của dự án ex02/app theo đúng quy ước dự án.` | Agent đọc `AGENTS.md` và cập nhật `server/db.js` (thêm cột `cancelled_at` + migration `PRAGMA table_info`), `server/index.js` (`PATCH /api/bookings/:id/cancel`, lọc `cancelled_at IS NULL` ở `GET` và kiểm tra trùng giờ `POST`), và `src/MyBookings.jsx` (gọi `PATCH /api/bookings/${id}/cancel`). | Đọc lại `server/db.js`, `server/index.js`, `src/MyBookings.jsx`; chạy `npm run build` thành công; kiểm tra API `PATCH /api/bookings/4/cancel` (200 và gọi lại lần 2 trả 409), `GET /api/bookings` và `?owner=Nam` (ẩn lịch đã hủy), `POST /api/bookings` đặt lại đúng khung giờ đã hủy (201), và `npm run show:bookings` (dòng cũ vẫn còn nguyên với `cancelled_at`). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không có chỗ lệch so với 3 quy tắc nghiệp vụ sau khi viết lại `AGENTS.md` và giao ở hội thoại mới (`9eb23863-67a3-419b-ab35-23caf98c5c79`). (Trước đó ở `AGENTS.md` gốc, các quy tắc quá mơ hồ như *"Dữ liệu phải an toàn"*, *"API viết theo chuẩn REST"* khiến agent cũ chọn `DELETE /api/bookings/:id` và xóa cứng dòng dữ liệu.)
- Phát hiện bằng cách nào: Kiểm tra trực tiếp bằng `DELETE /api/bookings/2` + `npm run show:bookings` trước khi sửa; sau khi hội thoại mới hoàn tất, kiểm tra lại mã nguồn (`server/db.js`, `server/index.js`, `src/MyBookings.jsx`), chạy `npm run build`, test API các trường hợp hủy/hủy lại/lấy danh sách/đặt lại khung giờ, và chạy `npm run show:bookings`.
- Đã xử lý và kiểm lại ra sao: Viết lại `AGENTS.md` theo hướng cụ thể, đo kiểm được; chạy hội thoại mới không nhắc lại quy tắc trong lời giao; kết quả kiểm tra đạt đủ cả 3 quy tắc nghiệp vụ (`id = 1`, `id = 4` giữ nguyên với `cancelled_at`, không hiện ở `GET /api/bookings`, khung giờ `2026-12-14 09:00–10:00` đặt lại được thành `id = 5`).
