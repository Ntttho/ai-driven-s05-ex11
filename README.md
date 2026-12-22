# S05 Bài 11 — Điều gì ghi vào đâu

Bài nộp cho **Session 05 — Bài 11: [Phân tích] Điều gì ghi vào đâu**.

## Cấu trúc thư mục

- [`answers.md`](answers.md): Toàn bộ phân tích theo mục 4 của đề bài (bảng phân loại 14 ghi chép, chỉ ra chỗ mâu thuẫn/cũ & cách chọn, 2 phương án tổ chức quy ước, bảng so sánh định lượng, lý do chọn phương án và kết quả 3 câu kiểm tra ở hội thoại mới).
- [`ai-log.md`](ai-log.md): Nhật ký giao việc chép từ `templates/ai-log.md` và điền đầy đủ quá trình làm + kiểm chứng.
- [`docs/team-notes.md`](docs/team-notes.md): Tệp ghi chép đầu vào gốc của đề bài (14 ghi chép).
- [`docs/handoff.md`](docs/handoff.md): Bản bàn giao tách riêng cho mục #8 và #14.
- [`options/`](options/): Bản dựng đầy đủ của cả 2 phương án để so sánh:
  - `options/option-1-single-agents/AGENTS.md` (Phương án 1 — được chọn)
  - `options/option-2-multi-rules/.agents/rules/{project.md,ui.md,backend.md}` (Phương án 2)
- [`starter-booking-app/`](starter-booking-app/): Mã nguồn ứng dụng đặt phòng họp đã đặt phương án chọn (`AGENTS.md`) và bản bàn giao (`docs/handoff.md`).
- [`evidence/`](evidence/): Ảnh chụp màn hình web chạy thực tế tại `http://localhost:5190` và biên bản kiểm tra 3 câu hỏi ở hội thoại mới.

## Chạy ứng dụng

```bash
cd starter-booking-app
npm install
npm run server
npm run dev
```

Mở trình duyệt tại `http://localhost:5190` (API chạy ở cổng `5191`).
