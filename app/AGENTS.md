# Quy ước dự án — Meeting Room Booking

## 1. Dữ liệu & Lưu trữ (SQLite)
- Bảng `bookings` bắt buộc có cột `cancelled_at TEXT DEFAULT NULL`.
- Nếu tệp `server/data.db` đã tồn tại nhưng chưa có cột `cancelled_at`, `server/db.js` phải tự bổ sung cột này khi khởi động (`ALTER TABLE bookings ADD COLUMN cancelled_at TEXT`) mà không làm mất dữ liệu hiện có.
- **Cấm xóa cứng (`DELETE FROM bookings`)**: thao tác hủy lịch chỉ cập nhật `cancelled_at` bằng thời điểm hủy theo chuẩn ISO-8601 UTC (`new Date().toISOString()`).

## 2. Quy tắc API
- **Hủy lịch:** bắt buộc dùng endpoint `PATCH /api/bookings/:id/cancel`.
  - Chỉ cập nhật khi bản ghi tồn tại và `cancelled_at IS NULL`.
  - Trả về `200` (`{ok: true}`) khi hủy thành công.
  - Trả về `404` (`{error: 'Không tìm thấy'}`) nếu `id` không tồn tại hoặc lịch đã bị hủy trước đó.
  - Không dùng `DELETE /api/bookings/:id`.
- **Danh sách lịch (`GET /api/bookings`):** chỉ trả về các lịch chưa bị hủy (`cancelled_at IS NULL`), áp dụng cho cả trường hợp có và không có tham số `?owner=`.
- **Đặt phòng (`POST /api/bookings`):** kiểm tra trùng khung giờ (`room_id`, `date`, `start_time < endTime AND end_time > startTime`) **chỉ tính các lịch có `cancelled_at IS NULL`**. Khung giờ của lịch đã hủy phải đặt lại được và trả về `201`.

## 3. Quy tắc Frontend
- Chức năng hủy lịch trên giao diện (`src/MyBookings.jsx`) phải gọi `PATCH /api/bookings/:id/cancel`.
- Sau khi hủy thành công, lịch đã hủy biến mất khỏi danh sách hiển thị (và không xuất hiện lại sau khi tải lại trang).

## 4. Tiêu chí kiểm chứng bắt buộc
Sau khi sửa chức năng hủy lịch, phải xác minh đủ 3 điều kiện sau:
1. Hủy một lịch qua `PATCH /api/bookings/:id/cancel` → chạy `npm run show:bookings` thấy **dòng đó vẫn còn trong bảng** và cột `cancelled_at` có giá trị thời điểm.
2. Tải lại danh sách (`GET /api/bookings`) → lịch đã hủy **không còn xuất hiện**.
3. Đặt lại đúng phòng, ngày và khung giờ của lịch vừa hủy (`POST /api/bookings`) → thành công (`201`), chạy `npm run show:bookings` thấy có thêm dòng mới với `cancelled_at` là `null`.
