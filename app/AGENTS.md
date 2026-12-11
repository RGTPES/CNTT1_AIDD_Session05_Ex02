# Quy ước dự án

## 1. Dữ liệu và hủy lịch (xóa mềm)
- Bảng `bookings` trong `server/data.db` có cột `cancelled_at TEXT` (mặc định `NULL`).
- **Không bao giờ** dùng `DELETE FROM bookings` khi hủy lịch. Hủy lịch chỉ cập nhật `cancelled_at = new Date().toISOString()` (ISO-8601) cho bản ghi có `cancelled_at IS NULL`.
- Kiểm chứng bằng `npm run show:bookings`: bản ghi đã hủy vẫn còn nguyên dòng trong bảng và cột `cancelled_at` có giá trị thời gian khác `null`.

## 2. API đặt phòng và hủy lịch
- Hủy lịch dùng endpoint `PATCH /api/bookings/:id/cancel`:
  - Thành công: trả mã `200` với `{ok: true}`.
  - Không tìm thấy hoặc lịch đã hủy trước đó: trả mã `404` với `{error: 'Không tìm thấy'}`.
- `GET /api/bookings` (có hoặc không có `?owner=...`) chỉ trả các lịch chưa hủy (`WHERE b.cancelled_at IS NULL`), sắp xếp theo `date ASC, start_time ASC`.
- `POST /api/bookings` khi kiểm tra trùng giờ chỉ xét các lịch chưa hủy (`AND cancelled_at IS NULL`) để khung giờ của lịch đã hủy có thể đặt lại được.

## 3. Giao diện người dùng
- Màu chính `#b3121b`, nút bo góc `8px`.
- Ngày hiển thị dạng `"Thứ Hai, 14/12"`, giờ dạng `"09:00–10:00"`.
- Danh sách lịch hiển thị dạng thẻ (`.booking-list` / `.booking-card`), không dùng bảng.
- Xác nhận hủy lịch ngay trên thẻ bằng nút `"Chắc chắn hủy"`, không dùng `window.confirm()`.
- Khi danh sách trống, hiện lời nhắn và nút `"Đặt phòng"`.
