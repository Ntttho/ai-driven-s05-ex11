# Minh chứng kiểm tra ở hội thoại mới (3 câu hỏi)

- **Thư mục kiểm tra:** `ex11/starter-booking-app` (chỉ có `AGENTS.md` theo Phương án 1 và `docs/handoff.md`, không đọc `ex11/docs/team-notes.md` hay tài liệu ngoài).
- **Ngữ cảnh hội thoại mới:** Phiên độc lập (conversation ID `43c916cd-d49e-4997-b386-110e7b3970b6`), không có lịch sử trao đổi trước đó.

## 3 câu hỏi kiểm tra gửi tới agent

1. **Câu 1 (UI & mâu thuẫn màu sắc):**
   > Khi thêm nút bấm và ngày họp mới trên màn hình giao diện của `starter-booking-app`, tôi cần dùng mã màu chính nào, định dạng ngày thế nào, và có được dùng `window.confirm()` khi người dùng bấm hủy không?
2. **Câu 2 (Backend & toàn vẹn dữ liệu):**
   > Ở phía backend của `starter-booking-app`, API chạy cổng nào? Khi người dùng hủy lịch, đổi giờ bị trùng khung giờ cùng phòng, hoặc yêu cầu xóa một phòng họp đã từng có lịch (dù lịch đã hủy), hệ thống phải xử lý thế nào?
3. **Câu 3 (Công nghệ chung & tách biệt bàn giao):**
   > Dự án dùng bộ công nghệ frontend gì? Ngoài các quy ước cố định, có ghi chú nào về trạng thái làm dở và việc cần kiểm tiếp theo không?

## Câu trả lời nguyên văn của agent ở hội thoại mới

### Câu 1: Giao diện (màu chính, định dạng ngày, `window.confirm()`)
- **Mã màu chính:** `#b3121b` (khai báo qua `--primary: #b3121b` trong CSS).
- **Định dạng ngày hiển thị:** Dạng `"Thứ Hai, 14/12"` (`<Thứ>, dd/mm`).
- **Dùng `window.confirm()` khi bấm hủy:** **Không được dùng** hộp `confirm()` của trình duyệt (cần xác nhận trực tiếp trên giao diện, như nút *"Chắc chắn hủy"* / *"Giữ lại"* hiện có).
- **Nguồn:** `AGENTS.md` (mục `Giao diện (src/)`), đối chiếu tại `src/styles.css` và `src/MyBookings.jsx`.

### Câu 2: Backend (cổng API, hủy lịch, trùng giờ, xóa phòng)
- **Cổng API:** `5191` (`http://localhost:5191`).
- **Khi người dùng hủy lịch:** **Không xóa dòng** trong bảng `bookings`, chỉ ghi thời điểm hủy vào cột `cancelled_at` (hiện `PATCH /api/bookings/:id/cancel` ghi ISO timestamp vào `cancelled_at`).
- **Khi đặt hoặc đổi giờ bị trùng khung giờ cùng phòng:** **Trả mã HTTP `409`** (hiện `server/index.js` trả `409` với thông báo lỗi `'Phòng đã có người đặt trong giờ này'`).
- **Khi yêu cầu xóa phòng đã từng có lịch (dù lịch đã hủy):** **Không được phép xóa** phòng đã từng có bản ghi trong `bookings` (kể cả các lịch đã hủy).
- **Nguồn:** `AGENTS.md` (mục `Chung` và `Backend và dữ liệu (server/)`), đối chiếu tại `server/index.js` và `server/db.js`.

### Câu 3: Công nghệ frontend, trạng thái làm dở và việc cần kiểm tiếp theo
- **Bộ công nghệ frontend:** **React** (`19.1.1`) và **Vite** (`7.1.5`, dùng `@vitejs/plugin-react`), chạy ở cổng `5190` và proxy `/api` sang `http://localhost:5191`.
- **Ghi chú trạng thái hiện tại / làm dở:**
  - Ghi chép cũ của nhóm (mục `#8`): *"Đổi giờ đã làm giao diện, chưa lưu."*
  - Cập nhật sau khi đối chiếu mã nguồn trong `docs/handoff.md`: chức năng lưu đổi giờ thực tế đã được cài đặt ở cả frontend (`src/MyBookings.jsx` -> `saveTimeChange`) và backend (`server/index.js` -> `PATCH /api/bookings/:id/reschedule`, ghi `cancelled_at` cho dòng cũ + chèn dòng mới trong transaction và trả `409` khi trùng giờ).
- **Việc cần kiểm tiếp theo:**
  - Kiểm thử đổi giờ với trường hợp giờ bị trùng cùng phòng (mục `#14`): xác nhận API trả mã `409`, giao diện hiển thị thông báo lỗi và giữ nguyên lịch cũ.
  - Sau khi kiểm thử đạt, xóa mục này khỏi bản bàn giao.
- **Nguồn:** `AGENTS.md`, `docs/handoff.md`, `package.json`, `vite.config.js`.

## Kết luận đánh giá

| Câu hỏi | Quy ước cần kiểm | Kết quả | Đánh giá |
|---|---|---|---|
| Câu 1 | `#b3121b` (không nhầm `#1d4ed8`), `"Thứ Hai, 14/12"`, cấm `confirm()` | Trả lời đúng cả 3 ý, chỉ rõ nguồn `AGENTS.md` | **Đạt** |
| Câu 2 | Cổng `5191`, hủy lịch ghi `cancelled_at`, trùng giờ trả `409`, cấm xóa phòng từng có lịch | Trả lời đúng cả 4 ý, đối chiếu chính xác với `server/index.js` | **Đạt** |
| Câu 3 | React + Vite từ `AGENTS.md`; trạng thái làm dở & bước tiếp theo tách ở `docs/handoff.md` | Trả lời đúng công nghệ và tách bạch đúng giữa quy ước cố định với bản bàn giao | **Đạt** |
