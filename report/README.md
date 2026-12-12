# Báo cáo nộp bài

## Người nộp

- Họ tên và MSSV (hoặc tên nhóm): Dao Thi Ngoc Anh — 2A202603790 (làm cá nhân)
- Lớp (L3A / L3B): L3B
- Domain đã chọn: Câu hỏi thường gặp về Ví MoMo (nguồn: trung tâm trợ giúp công khai momo.vn/hoi-dap)

## Video demo

Dài 1–2 phút, có đủ: một câu trả lời đúng, một câu ngoài phạm vi bị từ chối, một lần ngắt lời bot.
Đặt quyền *Bất kỳ ai có đường liên kết đều xem được*.

Link video: https://drive.google.com/file/d/17pTiiZfOl4Zf6iVCnFZGBSYe2QGx4bv_/view?usp=drivesdk

## Khai báo sử dụng AI

| Công cụ | Dùng cho phần nào |
| --- | --- |
| Claude Code (Claude Opus 5.5) | Cài môi trường (venv, `.env`), chạy `check` / `eval` / `submission-check` |
| Claude Code | Đọc transcript CP1, phát hiện lỗi bịa ngày tháng; sửa system prompt (`prompts.py`, `tools.py`) và viết test mới |
| Claude Code | Đọc trang hỏi đáp công khai của MoMo, chuyển thành `knowledge/faq.md` (26 mục); viết `eval/questions.json` (24 câu); thêm từ đồng nghĩa vào heading để retrieval đạt 92% |
| Claude Code | Viết script đọc log Pipecat để tính latency từng lượt (script nằm ngoài repo); tổng hợp bảng tuning và viết `ARCHITECTURE.md` |

Các câu hỏi bằng giọng nói đều do tôi tự nói. Mọi số latency và transcript đều lấy từ log của
những lần chạy thật (`logs/run-*.log`, `logs/transcript-*.jsonl`); AI chỉ đọc và tổng hợp, không tạo
ra số liệu.

Không dùng AI thì ghi "Không sử dụng".
