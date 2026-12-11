# Nhật ký giao việc — Session 05 Bài 02

- Họ tên: Mai Duy Anh
- Lớp: CNTT1

## 0. Bảng rà soát `AGENTS.md` gốc và dữ liệu trước khi sửa

| STT | Điều cần kiểm | Đang thấy (trước khi sửa) | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Hủy lịch trong CSDL | Dòng bị xóa cứng (`DELETE FROM bookings`), biến mất hoàn toàn khỏi bảng, không có cột `cancelled_at` | Còn nguyên dòng trong bảng `bookings`, chỉ ghi thời điểm ISO vào `cancelled_at` | `server/db.js`, `server/index.js` dòng 57 và `npm run show:bookings` |
| 2 | Endpoint API hủy lịch | Dùng `DELETE /api/bookings/:id` | Dùng `PATCH /api/bookings/:id/cancel` | `server/index.js` dòng 55–56 và `src/MyBookings.jsx` dòng 48 |
| 3 | Lọc lịch đã hủy & đặt lại khung giờ | `GET /api/bookings` và kiểm tra trùng giờ ở `POST /api/bookings` không lọc `cancelled_at IS NULL` | Lịch đã hủy không hiện ở `GET /api/bookings`; khung giờ đã hủy đặt lại được qua `POST /api/bookings` | `server/index.js` dòng 27–34 và 46–49 |
| 4 | Câu quy ước trong `AGENTS.md` | 4 dòng mơ hồ không kiểm được (`"Dữ liệu phải an toàn, không làm mất thông tin quan trọng"`, `"API viết theo chuẩn REST"`, `"Code sạch"`, `"Giao diện đẹp"`) | Quy ước cụ thể, kiểm được bằng lệnh: tên cột `cancelled_at`, endpoint `PATCH /api/bookings/:id/cancel`, câu truy vấn lọc `cancelled_at IS NULL`, lệnh kiểm `npm run show:bookings` | `AGENTS.md` dòng 1–6 (bản gốc) |

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Viết lại AGENTS.md thành các quy ước kiểm được cho dự án đặt phòng: hủy lịch dùng xóa mềm (cột cancelled_at TEXT trong bảng bookings, không DELETE), endpoint PATCH /api/bookings/:id/cancel, GET /api/bookings và kiểm tra trùng giờ ở POST /api/bookings đều lọc cancelled_at IS NULL để khung giờ đã hủy đặt lại được, kèm lệnh kiểm chứng npm run show:bookings.` | Viết lại `AGENTS.md` với 3 mục cụ thể, có tên bảng/cột, phương thức/đường dẫn API và tiêu chí kiểm chứng rõ ràng. | Đọc từng dòng `AGENTS.md`, đảm bảo không còn câu chung chung không đo được. |
| 2 | *(Mở hội thoại mới, không nhắc lại quy tắc)* `Sửa chức năng hủy lịch của ứng dụng theo quy ước trong dự án.` | Cập nhật `server/db.js` thêm cột `cancelled_at TEXT`, sửa `server/index.js` sang `PATCH /api/bookings/:id/cancel` (xóa mềm) và lọc `cancelled_at IS NULL` ở `GET` và `POST`, sửa `src/MyBookings.jsx` gọi `PATCH /api/bookings/${id}/cancel`. | Xóa `server/data.db`, chạy server, kiểm đủ 3 quy tắc qua API và `npm run show:bookings`, chạy `npm run build` (0 lỗi). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Không thấy chỗ lệch** sau khi cập nhật `AGENTS.md` cụ thể và kiểm thử thực tế trên dữ liệu SQLite.
- **Đã kiểm những gì và thấy gì:**
  - Quy tắc 1 (xóa mềm): gọi `PATCH /api/bookings/1/cancel` trả `200 {ok: true}`; chạy `npm run show:bookings` thấy dòng `id = 1` vẫn còn trong bảng và `cancelled_at` có mốc thời gian ISO-8601.
  - Quy tắc 2 (ẩn khỏi danh sách): `GET /api/bookings?owner=Nam` chỉ còn lịch `id = 2`, không còn `id = 1`.
  - Quy tắc 3 (đặt lại khung giờ đã hủy): gọi `POST /api/bookings` cho phòng `1`, ngày `2026-12-14`, `09:00`–`10:00` trả `201 {ok: true}` (không bị 409).
  - Bằng chứng đầy đủ lưu trong `evidence/verify-ex02.txt`.
