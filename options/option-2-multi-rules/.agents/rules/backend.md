---
trigger: glob
globs:
  - "server/**"
description: Quy ước API và toàn vẹn dữ liệu cho backend
---

# Quy ước backend và dữ liệu

- Hủy lịch không xóa dòng trong `bookings`, chỉ ghi thời điểm vào cột `cancelled_at`.
- Đặt hoặc đổi giờ bị trùng khung giờ cùng phòng thì trả mã HTTP `409`.
- Không được xóa phòng đã từng có lịch trong `bookings` (kể cả lịch đã hủy).
