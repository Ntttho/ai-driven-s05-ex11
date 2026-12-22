# Bản bàn giao

## Trạng thái hiện tại
- Ghi chép cũ của nhóm (mục #8): *"Đổi giờ đã làm giao diện, chưa lưu."*
- **Cập nhật sau khi đối chiếu mã nguồn `starter-booking-app`**: Chức năng lưu đổi giờ đã được cài đặt ở cả frontend (`src/MyBookings.jsx` -> `saveTimeChange`) và backend (`server/index.js` -> `PATCH /api/bookings/:id/reschedule`, thực hiện ghi `cancelled_at` cho dòng cũ + chèn dòng mới trong transaction và trả mã `409` khi trùng giờ).

## Bước tiếp theo
- Kiểm thử đổi giờ với trường hợp giờ bị trùng cùng phòng (mục #14): xác nhận API trả mã `409`, giao diện hiển thị thông báo lỗi và giữ nguyên lịch cũ.
- Sau khi kiểm thử đạt, xóa mục này khỏi bản bàn giao.
