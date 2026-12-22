# Quy ước dự án đặt phòng họp

## Chung
- Dùng React và Vite (frontend chạy cổng `5190`, proxy `/api` sang API).
- Cổng API là `5191`.

## Giao diện (`src/`)
- Màu chính là `#b3121b`.
- Ngày hiển thị theo dạng `"Thứ Hai, 14/12"`.
- Không dùng hộp `confirm()` của trình duyệt.

## Backend và dữ liệu (`server/`)
- Hủy lịch không xóa dòng trong `bookings`, chỉ ghi thời điểm vào cột `cancelled_at`.
- Đặt hoặc đổi giờ bị trùng khung giờ cùng phòng thì trả mã HTTP `409`.
- Không được xóa phòng đã từng có lịch trong `bookings` (kể cả lịch đã hủy).
