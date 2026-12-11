# S05 Bài 02 — Quy ước chung chung làm mất dữ liệu

## 1. Phân tích nguyên nhân
Trong mã nguồn ban đầu của `ex02/app`, tệp `AGENTS.md` chỉ ghi các câu mô tả cảm tính, không có tiêu chí kiểm chứng được (ví dụ: *"Dữ liệu phải an toàn, không làm mất thông tin quan trọng"*, *"API viết theo chuẩn REST"*). Vì không có quy ước cụ thể về **soft-delete**, endpoint hủy hay lọc dữ liệu đã hủy, agent trước đó đã triển khai `DELETE /api/bookings/:id` chạy `DELETE FROM bookings WHERE id = ?`, làm dòng dữ liệu biến mất hoàn toàn khỏi bảng `bookings` khiến kế toán không thể tra cứu lại lịch đã đặt rồi hủy.

## 2. Bảng rà soát `AGENTS.md` cũ và yêu cầu cần kiểm

| STT | Điều cần kiểm | Đang thấy (trước khi sửa) | Phải là (sau khi sửa) | Bằng chứng |
|---|---|---|---|---|
| 1 | Hủy lịch (Soft-delete) | `AGENTS.md` ghi chung chung *"Dữ liệu phải an toàn..."*; code chạy `DELETE FROM bookings` làm dòng biến mất khỏi bảng | Không xóa dòng dữ liệu; thêm cột `cancelled_at TEXT DEFAULT NULL` và ghi timestamp ISO-8601 vào `cancelled_at` khi hủy | `evidence/01-before-fix-show-bookings.txt` & `evidence/02-after-fix-verification.txt` (`npm run show:bookings`) |
| 2 | API hủy lịch | `AGENTS.md` chỉ ghi *"API viết theo chuẩn REST"*; backend & frontend dùng `DELETE /api/bookings/:id` | Dùng `PATCH /api/bookings/:id/cancel` (trả `200` khi hủy thành công, `404` nếu không tồn tại hoặc đã hủy); bỏ `DELETE /api/bookings/:id` | `app/server/index.js`, `app/src/MyBookings.jsx` & `evidence/02-after-fix-verification.txt` |
| 3 | Hiển thị danh sách lịch | `AGENTS.md` không quy định lọc lịch đã hủy; `GET /api/bookings` trả về toàn bộ bảng | `GET /api/bookings` (có hoặc không có `?owner=`) chỉ trả về các dòng có `cancelled_at IS NULL` | `evidence/02-after-fix-verification.txt` (mục 5, 6, 9) |
| 4 | Đặt lại khung giờ đã hủy | `AGENTS.md` không quy định kiểm tra trùng đối với lịch đã hủy; `POST /api/bookings` kiểm tra trùng trên toàn bộ bảng | Truy vấn kiểm tra trùng giờ (`clash`) chỉ xét các dòng có `cancelled_at IS NULL`, cho phép đặt lại đúng phòng + khung giờ đã hủy (`201`) | `evidence/02-after-fix-verification.txt` (mục 7, 8) |
| 5 | Tương thích `data.db` đã có sẵn | `AGENTS.md` không quy định migrate bảng cũ chưa có cột `cancelled_at` | `server/db.js` tự kiểm tra `PRAGMA table_info(bookings)` và chạy `ALTER TABLE bookings ADD COLUMN cancelled_at TEXT` nếu thiếu | `evidence/02-after-fix-verification.txt` (mục 2) |

## 3. Các thay đổi đã thực hiện
- **[`app/AGENTS.md`](./app/AGENTS.md):** Viết lại thành quy ước ngắn gọn, cụ thể và kiểm chứng được bằng lệnh/API cho cả SQLite, API, Frontend và 3 tiêu chí nghiệm thu.
- **[`app/server/db.js`](./app/server/db.js):** Bổ sung cột `cancelled_at TEXT DEFAULT NULL` vào schema bảng `bookings` và tự động chạy `ALTER TABLE` với tệp `server/data.db` cũ.
- **[`app/server/index.js`](./app/server/index.js):**
  - Xóa nhánh `DELETE /api/bookings/:id`, thay bằng `PATCH /api/bookings/:id/cancel` cập nhật `cancelled_at = new Date().toISOString()` với điều kiện `cancelled_at IS NULL` (trả `404` nếu không tồn tại hoặc đã hủy).
  - Lọc `WHERE b.cancelled_at IS NULL` ở `GET /api/bookings` (cả khi có và không có `?owner=`).
  - Lọc `cancelled_at IS NULL` trong câu kiểm tra trùng giờ ở `POST /api/bookings`.
- **[`app/src/MyBookings.jsx`](./app/src/MyBookings.jsx):** Cập nhật hàm `cancelBooking` gọi `PATCH /api/bookings/${id}/cancel`.

## 4. Kết quả kiểm chứng đủ 3 quy tắc
Chi tiết toàn bộ log chạy thực tế được lưu trong:
- [`evidence/01-before-fix-show-bookings.txt`](./evidence/01-before-fix-show-bookings.txt) — Trước khi sửa: `DELETE /api/bookings/1` xóa mất dòng `id = 1`.
- [`evidence/02-after-fix-verification.txt`](./evidence/02-after-fix-verification.txt) — Sau khi sửa:
  1. **Không mất dữ liệu:** `PATCH /api/bookings/2/cancel` trả `200`; `npm run show:bookings` vẫn còn dòng `id = 2` với `cancelled_at = '2026-12-11T08:50:34.822Z'`; gọi hủy lại lần 2 hoặc gọi `DELETE /api/bookings/2` đều trả `404`.
  2. **Ẩn lịch đã hủy:** `GET /api/bookings?owner=Nam` và `GET /api/bookings` không còn trả về `id = 2`.
  3. **Đặt lại khung giờ đã hủy:** `POST /api/bookings` đặt lại đúng Phòng Mai (`roomId = 3`), ngày `2026-12-15`, `14:00–15:30` trả `201` và tạo dòng mới `id = 4` (`cancelled_at = null`); thử đặt trùng lại lần nữa trả `409`.
  4. **Frontend build:** `npm run build` hoàn tất không lỗi.
- [`ai-log.md`](./ai-log.md) — Nhật ký giao việc và cách xử lý sai lệch.

## 5. Hướng dẫn chạy và kiểm tra lại
```powershell
cd app
npm install
npm run server
# Mở cửa sổ terminal thứ 2 tại thư mục app:
npm run dev
# Xem dữ liệu SQLite:
npm run show:bookings
```
Web chạy tại `http://localhost:5190`, API chạy tại `http://localhost:5191`.
