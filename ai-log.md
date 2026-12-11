# Nhật ký giao việc — S05 Bài 02 (Quy ước chung chung làm mất dữ liệu)

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `S05 Bài 02 - Quy ước chung chung làm mất dữ liệu ...` (gửi nguyên đề bài yêu cầu kiểm tra `ex02/app`, rà soát `AGENTS.md` và viết lại quy ước) | Phân tích hiện trạng `ex02/app` ở chế độ Read-Only, chỉ ra 4 dòng mơ hồ trong `AGENTS.md` cũ và mã nguồn đang xóa cứng bằng `DELETE FROM bookings`, lập bảng rà soát 5 điểm thiếu và đề xuất bản viết lại `AGENTS.md` kiểm chứng được. | Đọc đối chiếu từng dòng với `ex02/app/AGENTS.md`, `server/db.js`, `server/index.js`, `src/MyBookings.jsx` và 3 quy tắc nghiệp vụ của đề; xác nhận đủ ý rồi ra lệnh `bắt đầu`. |
| 2 | `bắt đầu` | Tái hiện lỗi xóa cứng (`DELETE /api/bookings/1` làm mất dòng `id = 1` trong `npm run show:bookings`) và cập nhật `ex02/app/AGENTS.md` với quy ước kiểm chứng được (schema `cancelled_at`, `PATCH /api/bookings/:id/cancel`, lọc `cancelled_at IS NULL`, tiêu chí kiểm chứng). | Chạy và xem kết quả `npm run show:bookings` trước/sau khi gọi `DELETE`, đọc lại toàn bộ `ex02/app/AGENTS.md` để xác nhận đủ 3 quy tắc nghiệp vụ. |
| 3 | `https://github.com/nguyenbabie1/CNTT4_AIDD_Session05_Ex02.git đẩy cả ex02 lên git` -> `xác nhận push` | Khởi tạo Git trong `ex02/` và đẩy mốc mới chỉ cập nhật `AGENTS.md` (commit `0dbeda9`) lên GitHub. | Khi chấm lần 1 nhận phản hồi 20/100 do mới push bản cập nhật `AGENTS.md`, chưa sửa code chức năng hủy và chưa có `ai-log.md`, `evidence/`, `README.md`. |
| 4 | Gửi nhận xét chấm lần 1 -> `BẮT ĐẦU` | Sửa `server/db.js` (thêm cột `cancelled_at` + tự động `ALTER TABLE`), sửa `server/index.js` (đổi sang `PATCH /api/bookings/:id/cancel`, lọc `cancelled_at IS NULL` ở `GET` và `POST`, bỏ `DELETE`), sửa `src/MyBookings.jsx` gọi `PATCH /api/bookings/:id/cancel`; chạy `npm run build` và test đủ 10 kịch bản API + `npm run show:bookings`; bổ sung `evidence/`, `ai-log.md`, `README.md`. | Kiểm tra `npm run build` (pass), đọc output 10 kịch bản API trong `evidence/02-after-fix-verification.txt` và bảng `npm run show:bookings` xác nhận đủ 3 quy tắc: dòng `id = 2` còn nguyên kèm `cancelled_at`, `GET` không hiện lịch đã hủy, đặt lại khung giờ đó tạo thành công dòng `id = 4` (`201`). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch gì:** Ở lần nộp đầu tiên (commit `0dbeda9`), mã nguồn trong `ex02/app` vẫn chưa được sửa theo `AGENTS.md` mới (vẫn còn `DELETE /api/bookings/:id` xóa cứng, thiếu cột `cancelled_at`), đồng thời chưa có `ai-log.md`, thư mục `evidence/` và phần giải thích trong `README.md`, dẫn đến mâu thuẫn giữa quy ước mới và code thực tế. Ngoài ra khi kiểm thử API, cổng `5191` đang bị chiếm bởi một tiến trình `node server/index.js` cũ chạy nền.
- **Phát hiện bằng cách nào:** Phát hiện qua kết quả chấm lần 1 (20/100) chỉ rõ code vẫn giữ hành vi cũ và thiếu bộ hồ sơ bằng chứng; phát hiện xung đột cổng `5191` bằng lệnh `Get-NetTCPConnection -LocalPort 5191`.
- **Đã xử lý và kiểm lại ra sao:**
  1. Cập nhật đầy đủ `server/db.js`, `server/index.js`, `src/MyBookings.jsx` cho khớp 100% với `AGENTS.md` (hỗ trợ `process.env.PORT || 5191` để test độc lập an toàn mà vẫn giữ mặc định `5191`).
  2. Chạy `npm run build` (thành công trong 3.57s), test thực tế 10 kịch bản API (gồm `DELETE` trả `404`, `PATCH /cancel` trả `200`, hủy lại lần 2 trả `404`, `GET` ẩn lịch đã hủy, `POST` đặt lại khung giờ đã hủy trả `201`, trùng lịch đang hoạt động trả `409`) và kiểm tra bảng SQLite qua `npm run show:bookings`.
  3. Lưu toàn bộ bằng chứng trước/sau vào `evidence/`, hoàn thiện `ai-log.md` và `README.md`.
