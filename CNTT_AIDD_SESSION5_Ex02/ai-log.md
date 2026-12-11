# Nhật ký giao việc — S05 Bài 02: Quy ước chung chung làm mất dữ liệu

## 0. Bảng rà soát `AGENTS.md`

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Hủy lịch | Dòng biến mất khỏi bảng (`DELETE FROM bookings`), không có cột `cancelled_at` | Còn dòng trong bảng, ghi thời điểm hủy vào `cancelled_at` | `npm run show:bookings` |
| 2 | API hủy lịch | `DELETE /api/bookings/:id` | `PATCH /api/bookings/:id/cancel` | `server/index.js`, `src/MyBookings.jsx` |
| 3 | Lịch đã hủy & đặt lại | Không có `cancelled_at` nên không lọc được lịch đã hủy; nếu giữ dòng thì bị kẹt kiểm tra trùng giờ | `GET /api/bookings` chỉ trả về `cancelled_at IS NULL`; `POST /api/bookings` chỉ kiểm tra trùng giờ với `cancelled_at IS NULL` | `GET /api/bookings`, `POST /api/bookings` |

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Cùng agent rà soát và viết lại `AGENTS.md` để các quy ước hủy lịch có thể kiểm chứng được. | Đã cập nhật `AGENTS.md` với quy ước cụ thể về cột `cancelled_at`, soft delete, API `PATCH /api/bookings/:id/cancel`, lọc `GET` và kiểm tra trùng giờ `POST`. | Đọc lại `AGENTS.md` đối chiếu đủ 3 quy tắc nghiệp vụ. |
| 2 | Sửa chức năng hủy lịch theo đúng quy ước trong `AGENTS.md`. | Đã cập nhật `server/db.js`, `server/index.js`, và `src/MyBookings.jsx`. | Chạy `PATCH /api/bookings/1/cancel`, `GET /api/bookings`, `POST /api/bookings` đặt lại khung giờ cũ, và `npm run show:bookings`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không có chỗ lệch sau khi `AGENTS.md` được viết lại rõ ràng.
- Phát hiện bằng cách nào: Đã kiểm đủ 3 quy tắc nghiệp vụ:
  1. `PATCH /api/bookings/1/cancel` trả về `{"ok":true}`; `npm run show:bookings` vẫn còn dòng `id = 1` với `cancelled_at = '2026-12-11 02:03:31'`.
  2. `GET /api/bookings` trả về danh sách không còn `id = 1` (`LIST_IDS: 3,2`).
  3. `POST /api/bookings` đặt lại đúng khung giờ `roomId: 1`, `2026-12-14 09:00-10:00` thành công (`{"ok":true}`).
- Đã xử lý và kiểm lại ra sao: Toàn bộ 3 quy tắc đạt yêu cầu.
