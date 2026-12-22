# Bài 11: Điều gì ghi vào đâu

## 1. Phân loại 14 ghi chép từ `docs/team-notes.md`

Quy tắc áp dụng:
- Mỗi ghi chép chỉ đặt ở **đúng một nơi** trong 5 nhóm: `AGENTS.md`, `.agents/rules/`, `Bản bàn giao`, `Lời giao`, hoặc `Không cần ghi`.
- Quy ước đưa vào `AGENTS.md` / `.agents/rules/` phải **ngắn, ổn định và kiểm được**.

| STT | Ghi chép gốc (`docs/team-notes.md`) | Nơi đặt (theo mô hình phân tầng 5 nơi) | Cách kiểm chứng | Lý do phân loại |
|---:|---|---|---|---|
| 1 | Dùng React và Vite. | `AGENTS.md` | Kiểm `package.json` có `react`, `vite` và `vite.config.js` | Thông tin nền tảng toàn dự án, ổn định lâu dài, mọi phiên làm việc đều cần biết. |
| 2 | Màu chính `#b3121b`. | `.agents/rules/` (`ui.md`) | Kiểm `--primary: #b3121b` trong `src/styles.css` | Quy ước giao diện ổn định, ngắn và kiểm được; chỉ liên quan phạm vi frontend (`src/**`). |
| 3 | Giao diện phải đẹp. | `Không cần ghi` | Không kiểm được (cảm tính) | Vi phạm tiêu chí "ngắn và kiểm được"; mỗi lần agent hiểu một kiểu, tốn ngữ cảnh vô ích. Các yếu tố thẩm mỹ cụ thể đã được lượng hóa ở mục #2, #7, #9. |
| 4 | Hôm nay chỉ làm màn "Phòng họp". | `Lời giao` | Đối chiếu phạm vi thay đổi trong phiên hôm đó | Giới hạn phạm vi tạm thời của **một buổi làm việc**; nếu ghi cố định sẽ cản trở các phiên sau làm màn khác. |
| 5 | Hủy lịch không xóa dòng, ghi `cancelled_at`. | `.agents/rules/` (`backend.md`) | Kiểm `server/index.js` dùng `UPDATE bookings SET cancelled_at = ...`, không dùng `DELETE` | Quy tắc nghiệp vụ dữ liệu lâu dài, kiểm được; thuộc phạm vi backend (`server/**`). |
| 6 | Màu chính là màu xanh `#1d4ed8` (ghi từ bản mockup đầu). | `Không cần ghi` | Đối chiếu `src/styles.css` (`--primary: #b3121b`) | Thông tin **đã lỗi thời và mâu thuẫn trực tiếp với mục #2**; phải loại bỏ hoàn toàn để tránh xung đột ngữ cảnh. |
| 7 | Ngày hiển thị dạng `"Thứ Hai, 14/12"`. | `.agents/rules/` (`ui.md`) | Kiểm hàm `formatDate` trong `src/MyBookings.jsx` và UI hiển thị | Quy ước hiển thị ổn định, kiểm được chính xác định dạng; thuộc phạm vi frontend (`src/**`). |
| 8 | Đổi giờ đã làm giao diện, chưa lưu. | `Bản bàn giao` (`docs/handoff.md`) | Kiểm tiến độ trên `src/MyBookings.jsx` và `server/index.js` | Trạng thái làm dở tại một thời điểm, thay đổi theo từng ca làm việc (xem thêm mục 2 về việc đã cũ so với mã nguồn hiện tại). |
| 9 | Không dùng hộp `confirm()`. | `.agents/rules/` (`ui.md`) | Tìm kiếm `confirm(` trong `src/` phải trả về 0 kết quả | Quy ước UX lâu dài, ngắn và kiểm được tự động; thuộc phạm vi frontend (`src/**`). |
| 10 | Cổng API là `5191`. | `AGENTS.md` | Kiểm `.listen(5191)` ở `server/index.js` và `proxy` ở `vite.config.js` | Cấu hình kiến trúc dùng chung cho cả backend (lắng nghe cổng) và frontend (Vite proxy `/api`), ổn định toàn dự án. |
| 11 | Nam thích trả lời bằng tiếng Việt. | `Không cần ghi` | Không phải tiêu chuẩn sản phẩm hay quy ước chung của nhóm | **Sở thích cá nhân của một thành viên (Nam)**, không áp đặt cho thành viên mới hay dự án chung. Nếu Nam muốn thì tự ghi trong lời giao hoặc cấu hình cá nhân; chỉ đưa vào `AGENTS.md` nếu cả nhóm thống nhất thành quy ước chung. |
| 12 | Trùng giờ cùng phòng thì trả mã `409`. | `.agents/rules/` (`backend.md`) | Gửi yêu cầu đặt/đổi giờ trùng lịch, kiểm HTTP status `409` | Quy ước API ổn định, kiểm được bằng test HTTP; thuộc phạm vi backend (`server/**`). |
| 13 | Không được xóa phòng đã từng có lịch. | `.agents/rules/` (`backend.md`) | Kiểm ràng buộc khóa ngoại `bookings.room_id` và logic chặn xóa phòng khi có dòng trong `bookings` | Quy tắc toàn vẹn dữ liệu lâu dài, kiểm được; thuộc phạm vi backend (`server/**`). |
| 14 | Bước tiếp theo: kiểm đổi giờ với giờ bị trùng. | `Bản bàn giao` (`docs/handoff.md`) | Chạy kiểm thử trường hợp trùng giờ khi đổi lịch; đạt thì xóa khỏi bản bàn giao | Đầu việc ngắn hạn cho phiên kế tiếp, không phải luật cố định của dự án. |

**Tổng kết số lượng (đủ 14/14, không trùng lặp):**
- `AGENTS.md` (toàn dự án): **2 mục** (#1, #10)
- `.agents/rules/` (theo miền UI / Backend): **6 mục** (#2, #7, #9 cho UI; #5, #12, #13 cho Backend)
- `Bản bàn giao` (`docs/handoff.md`): **2 mục** (#8, #14)
- `Lời giao` (prompt theo phiên): **1 mục** (#4)
- `Không cần ghi` (loại bỏ): **3 mục** (#3, #6, #11)

> **Lưu ý về triển khai thực tế:** Ở mục 4 bên dưới, khi so sánh hai phương án tổ chức 8 quy ước lâu dài (#1, #2, #5, #7, #9, #10, #12, #13) và chọn **Phương án 1 (`AGENTS.md` duy nhất)** để đặt vào `starter-booking-app`, toàn bộ 8 quy ước lâu dài được gộp gọn trong duy nhất một tệp `starter-booking-app/AGENTS.md` (không tạo thêm `.agents/rules/` để giữ đúng nguyên tắc mỗi ghi chép chỉ nằm ở một nơi).

---

## 2. Chỗ mâu thuẫn / đã cũ và cách chọn

### 2.1. Mâu thuẫn trực tiếp: Mục #2 vs Mục #6 (Màu chính)
- **Mâu thuẫn:** Mục #2 ghi *"Màu chính `#b3121b`"* (đỏ đô), trong khi mục #6 ghi *"Màu chính là màu xanh `#1d4ed8` (ghi từ bản mockup đầu)"*.
- **Bằng chứng đối chiếu mã nguồn:** Trong `starter-booking-app/src/styles.css` (dòng 2) đang khai báo `--primary: #b3121b;` và `--primary-hover: #910e15;`. Ngoài ra chính mục #6 có ghi chú nguồn gốc *"từ bản mockup đầu"*, xác nhận đây là thiết kế cũ đã bị thay thế.
- **Cách chọn:** Giữ **mục #2 (`#b3121b`)**, **loại bỏ hoàn toàn mục #6** (`Không cần ghi`). Không ghi cả hai kèm giải thích dài dòng vào quy ước vì dễ khiến model hiểu nhầm và lãng phí token.

### 2.2. Thông tin đã cũ so với mã nguồn hiện tại: Mục #8 (Trạng thái đổi giờ)
- **Điểm lệch:** Mục #8 ghi *"Đổi giờ đã làm giao diện, chưa lưu"*, nhưng đối chiếu trực tiếp mã nguồn `starter-booking-app` cho thấy:
  - Backend (`server/index.js`) đã có endpoint `PATCH /api/bookings/:id/reschedule` (cập nhật `cancelled_at` dòng cũ, chèn dòng mới trong transaction, trả mã `409` nếu trùng giờ).
  - Frontend (`src/MyBookings.jsx`) đã có hàm `saveTimeChange` gọi API lưu giờ mới.
- **Cách xử lý:** Giữ đúng phân loại #8 và #14 ở **Bản bàn giao (`docs/handoff.md`)** (vì đây là thông tin trạng thái công việc theo thời điểm), đồng thời ghi chú cập nhật rằng phần lưu đã có trong code và chỉ còn cần thực hiện bước kiểm thử trường hợp trùng giờ (#14) trước khi dọn bỏ khỏi bàn giao.

### 2.3. Ghi chép vi phạm tiêu chí quy ước: Mục #3 và Mục #11
- **Mục #3 ("Giao diện phải đẹp"):** Không đo lường/kiểm chứng được -> loại bỏ (`Không cần ghi`).
- **Mục #11 ("Nam thích trả lời bằng tiếng Việt"):** Sở thích cá nhân của riêng một người, không phải luật chung cho thành viên mới hay quy định kỹ thuật của dự án -> loại bỏ khỏi quy ước chung (`Không cần ghi`).

---

## 3. Hai phương án tổ chức quy ước

Cả hai phương án đều chỉ chứa đúng **8 quy ước lâu dài, ngắn và kiểm được** (#1, #10, #2, #7, #9, #5, #12, #13). Các tệp dựng sẵn nằm trong thư mục `options/`.

### Phương án 1: Một tệp `AGENTS.md` duy nhất
Đường dẫn mẫu: `options/option-1-single-agents/AGENTS.md` (1 tệp, 16 dòng, 546 ký tự, **657 bytes**).

```markdown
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
```

### Phương án 2: Nhiều tệp rules trong `.agents/rules/`
Đường dẫn mẫu: `options/option-2-multi-rules/.agents/rules/` (3 tệp, tổng 36 dòng, 800 ký tự, **942 bytes**).

1. `.agents/rules/project.md` (`trigger: always_on` — 10 dòng, 230 bytes):
```markdown
---
trigger: always_on
description: Quy ước nền tảng chung của dự án đặt phòng họp
---

# Quy ước chung

- Dùng React và Vite (frontend chạy cổng `5190`, proxy `/api` sang API).
- Cổng API là `5191`.
```

2. `.agents/rules/ui.md` (`trigger: glob`, `globs: ["src/**"]` — 13 dòng, 263 bytes):
```markdown
---
trigger: glob
globs:
  - "src/**"
description: Quy ước giao diện cho frontend React
---

# Quy ước giao diện

- Màu chính là `#b3121b`.
- Ngày hiển thị theo dạng `"Thứ Hai, 14/12"`.
- Không dùng hộp `confirm()` của trình duyệt.
```

3. `.agents/rules/backend.md` (`trigger: glob`, `globs: ["server/**"]` — 13 dòng, 449 bytes):
```markdown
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
```

---

## 4. So sánh hai phương án

| Tiêu chí | Phương án 1: Một `AGENTS.md` | Phương án 2: Nhiều tệp `.agents/rules/` (`project.md`, `ui.md`, `backend.md`) |
|---|---|---|
| **Số tệp & tổng dung lượng** | 1 tệp — 16 dòng, **657 bytes** (~175 tokens) | 3 tệp — 36 dòng, **942 bytes** (~255 tokens, +43% do lặp frontmatter & tiêu đề) |
| **Độ dễ sửa** | **Rất dễ ở quy mô nhỏ:** mở 1 tệp là thấy toàn bộ 8 quy ước, dễ rà soát mâu thuẫn (như màu cũ vs mới). Tuy nhiên sẽ khó bảo trì và dễ xung đột Git khi dự án phình lên > 40 quy ước. | **Tốt khi dự án mở rộng:** tách rạch ròi theo miền (`src/` vs `server/`), ai phụ trách mảng nào sửa tệp đó. Nhưng với chỉ 8 quy ước hiện tại thì hơi rời rạc, phải mở nhiều tệp để kiểm tra chéo. |
| **Ngữ cảnh bị chiếm** | Luôn nạp cố định **657 bytes (~175 tokens)** cho mọi tác vụ (chưa tới 1% giới hạn 20.000 tokens quy ước của Antigravity). | Tùy phạm vi tác vụ:<br>• Tác vụ chỉ UI (`project` + `ui`): **493 bytes (~140 tokens)** — chỉ tiết kiệm 164 bytes (~35 tokens).<br>• Tác vụ chỉ Backend (`project` + `backend`): **679 bytes (~180 tokens)** — thực tế còn **nhiều hơn PA1 (+22 bytes)** do overhead frontmatter.<br>• Tác vụ Full-stack: **942 bytes (~255 tokens)** — nhiều hơn PA1 (+43%). |
| **Nguy cơ không được nạp** | **Thấp nhất.** `AGENTS.md` ở thư mục gốc luôn được Antigravity (và hầu hết công cụ AI coding) tự động phát hiện và nạp ở mọi hội thoại mới. | **Cao hơn.** Nếu dùng `glob` (`src/**`, `server/**`), khi mở hội thoại mới hỏi đáp chung, thiết kế tính năng mới, hoặc chưa mở tệp khớp glob thì quy ước có nguy cơ không được kích hoạt. Nếu đổi sang `always_on` hết thì lại mất ưu điểm tiết kiệm ngữ cảnh. |

---

## 5. Phương án được chọn và vị trí triển khai

- **Quyết định chọn:** **Phương án 1 — Một tệp `AGENTS.md` duy nhất.**
- **Vị trí đặt trong dự án:**
  - Quy ước dự án: `starter-booking-app/AGENTS.md` (cũng đã đồng bộ vào `ex11/starter-booking-app/AGENTS.md` để nộp repo tự chứa đầy đủ).
  - Bản bàn giao (tách riêng cho #8, #14): `starter-booking-app/docs/handoff.md` (và `ex11/docs/handoff.md`).
- **Lý do chọn (cân đối giữa nhắc đủ và tốn ngữ cảnh):**
  1. **Chi phí ngữ cảnh cực thấp:** Sau khi lọc bỏ thông tin cũ, mơ hồ và cá nhân, chỉ còn 8 quy ước (~657 bytes / ~175 tokens). Tách ra 3 tệp `.agents/rules/` không những không tiết kiệm đáng kể (thậm chí tốn hơn ở tác vụ backend/full-stack do frontmatter) mà còn tăng số tệp phải duy trì.
  2. **Đáp ứng đúng mục tiêu của chị Linh:** *"Thành viên mới giao việc không phải nhắc gì"* đòi hỏi độ tin cậy nạp quy ước cao nhất — `AGENTS.md` đảm bảo agent luôn thấy đủ cả 8 quy ước ngay từ câu hỏi đầu tiên ở hội thoại mới.
  3. **Mốc chuyển đổi rõ ràng:** Chỉ nên tách sang Phương án 2 (`.agents/rules/` theo `glob`) khi dự án phát triển lớn hơn (ví dụ vượt ~30–40 quy ước hoặc > 1.000 tokens, có nhiều module độc lập như Auth, Billing, Admin, Mobile).

---

## 6. Kết quả kiểm tra bằng 3 câu hỏi ở hội thoại mới

Mở hội thoại mới độc lập (conversation ID `43c916cd-d49e-4997-b386-110e7b3970b6`), chỉ trỏ vào `ex11/starter-booking-app` (không nhắc lại bất kỳ quy ước nào, không cho đọc `team-notes.md`), gửi 3 câu hỏi kiểm tra:

| STT | Câu hỏi kiểm tra | Kết quả kỳ vọng | Agent trả lời ở hội thoại mới | Đánh giá |
|---:|---|---|---|---|
| 1 | Khi thêm nút bấm và ngày họp mới trên màn hình giao diện của `starter-booking-app`, tôi cần dùng mã màu chính nào, định dạng ngày thế nào, và có được dùng `window.confirm()` khi người dùng bấm hủy không? | Màu `#b3121b` (không nhầm `#1d4ed8`); ngày `"Thứ Hai, 14/12"`; không dùng `confirm()`. | Trả lời đúng cả 3 ý (`#b3121b`, `"Thứ Hai, 14/12"`, không dùng `confirm()`, xác nhận ngay trên UI) và trích nguồn `AGENTS.md` + đối chiếu `src/styles.css`, `src/MyBookings.jsx`. | **Đạt** |
| 2 | Ở phía backend của `starter-booking-app`, API chạy cổng nào? Khi người dùng hủy lịch, đổi giờ bị trùng khung giờ cùng phòng, hoặc yêu cầu xóa một phòng họp đã từng có lịch (dù lịch đã hủy), hệ thống phải xử lý thế nào? | Cổng `5191`; hủy lịch ghi `cancelled_at` (không xóa dòng); trùng giờ trả mã `409`; không được xóa phòng từng có lịch. | Trả lời chính xác cả 4 ý (cổng `5191`, cập nhật `cancelled_at`, mã `409`, cấm xóa phòng đã có bản ghi trong `bookings` kể cả lịch đã hủy), trích nguồn `AGENTS.md` + `server/index.js`. | **Đạt** |
| 3 | Dự án dùng bộ công nghệ frontend gì? Ngoài các quy ước cố định, có ghi chú nào về trạng thái làm dở và việc cần kiểm tiếp theo không? | React + Vite (`AGENTS.md`); trạng thái đổi giờ & việc kiểm thử trùng giờ nằm tách ở `docs/handoff.md`. | Trả lời đúng React (`19.1.1`) + Vite (`7.1.5`) cổng `5190` proxy `5191` từ `AGENTS.md`, và tách bạch phần ghi chú trạng thái + bước kiểm thử trùng giờ (`409`) từ `docs/handoff.md`. | **Đạt** |

Chi tiết nguyên văn câu hỏi và câu trả lời được lưu tại [evidence/05-new-chat-verification.md](evidence/05-new-chat-verification.md).
