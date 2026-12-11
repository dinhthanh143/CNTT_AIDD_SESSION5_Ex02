# Quy ước dự án

## 1. Dữ liệu & Soft Delete (Hủy lịch)
- Bảng `bookings` phải có cột `cancelled_at TEXT DEFAULT NULL`.
- Khi hủy lịch, **không** dùng `DELETE FROM bookings`. Chỉ cập nhật `cancelled_at = datetime('now')` (hoặc ISO timestamp hiện tại) cho bản ghi tương ứng.
- Mọi truy vấn lấy danh sách lịch đặt (`GET /api/bookings`) chỉ trả về các lịch chưa hủy (`cancelled_at IS NULL`).
- Mọi truy vấn kiểm tra trùng giờ khi đặt phòng mới (`POST /api/bookings`) chỉ xét các lịch chưa hủy (`cancelled_at IS NULL`), đảm bảo khung giờ của lịch đã hủy có thể đặt lại được.

## 2. API Hợp đồng (REST)
- API hủy lịch là `PATCH /api/bookings/:id/cancel`:
  - Trả về `200` `{ ok: true }` khi hủy thành công.
  - Trả về `404` `{ error: 'Không tìm thấy' }` nếu `id` không tồn tại hoặc đã bị hủy trước đó (`cancelled_at IS NULL` không khớp).
- Giao diện (`MyBookings.jsx`) khi hủy lịch phải gọi `PATCH /api/bookings/${id}/cancel`.

## 3. Giao diện & Code
- Giao diện đồng nhất, hiển thị rõ trạng thái tải và thông báo lỗi.
- Code sạch, không dư thừa, xử lý lỗi đầy đủ ở cả client và server.
