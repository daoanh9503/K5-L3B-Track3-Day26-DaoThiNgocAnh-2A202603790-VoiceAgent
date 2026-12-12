# Voice Agent Architecture Record

Team cập nhật tài liệu này cùng source. Ghi quyết định kiểm chứng được (số liệu, file, lệnh),
không ghi API key. `voice-agent submission-check` fail nếu còn chữ `TODO`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`ARCHITECTURE.example.md`](docs/examples/ARCHITECTURE.example.md)

## 1. System overview

Mô tả luồng từ âm thanh người dùng đến âm thanh trả lời, gồm transport, VAD, STT, LLM, tool,
TTS và nơi ghi transcript. Sửa sơ đồ nếu bạn thay đổi pipeline.

```text
Mic ─► WebRTC ─► VAD ─► STT ─► LLM ◄──► search_knowledge
                                │
Loa ◄── WebRTC ◄──────── TTS ◄──┘
```

TODO: domain đã chọn, người dùng mục tiêu, phạm vi câu hỏi agent được trả lời.

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT | TODO | TODO | TODO |
| LLM | TODO | TODO | TODO |
| TTS | TODO | TODO | TODO |
| VAD / turn-taking | TODO | TODO | TODO |
| Knowledge base | TODO (số mục, nguồn) | `KB_TOP_K`, `KB_MIN_SCORE` | TODO |

## 3. Grounding và an toàn

TODO: system prompt bắt buộc điều gì; khi nào gọi tool; xử lý `found=false`; cách tránh
LLM trả lời ngoài tài liệu; thông tin nào không ghi vào log.

## 4. Thí nghiệm tuning

Đo latency = từ lúc ngừng nói đến lúc nghe tiếng đầu tiên của bot (bấm giờ hoặc đọc TTFB
trong log). Mỗi cấu hình hỏi cùng ≥ 5 câu.

| # | Thay đổi so với baseline | Latency TB (s) | Số lần bị cắt lời | Đúng / tổng | Nhận xét |
| --- | --- | ---: | ---: | ---: | --- |
| 0 | Baseline (`.env.example`): `VAD_STOP_SECS=0.2`, `gpt-4.1-mini`, `LLM_MAX_TOKENS=300` | 4.04 | 1 | 5/5 | Latency TB tính trên 4 lượt sạch (Q2–Q5); Q1 bị tiếng "Không." ngắt ngay trước khi bot nói. Lượt có tool: STT 0.85–1.61s, LLM 2 vòng (gọi tool + trả lời) ≈ 1.4–2.0s, TTS 0.50–0.83s. Q4 ngập ngừng bị chốt lượt sớm sau "Bị mất điện thoại." nhưng bot chưa kịp nói nên ghép lại được. STT ra chữ Nhật/Trung/Lào khi gặp tiếng ồn và từ đệm "à, ừm" |
| 1 | `VAD_STOP_SECS=0.6` | 4.44 | 1 | 3/5 | Không nhanh hơn và không bớt cắt lời. Q1: smart-turn đánh giá câu "…có mất phí không?" là INCOMPLETE nên chờ hết 3 s, latency 6.75 s. Q4: khoảng ngừng ~1 s vẫn dài hơn 0.6 s, bot đã bắt đầu nói "Nếu bị mất điện thoại…" và bị người dùng nói chen. Q3, Q4 LLM **không gọi tool**, trả lời chung chung "gọi tổng đài" (do persona có câu nhắc gọi tổng đài), nên tính sai. Tiếng ồn "Тоді." làm bot từ chối thừa một lượt |
| 2 | `VAD_STOP_SECS=0.2` + bỏ câu "nhắc gọi tổng đài" khỏi `AGENT_PERSONA` | 3.81 | 0 | 4/5 | Cả 5 câu đều gọi `search_knowledge`, trả lời bám tài liệu. Q4 lượt bị chốt sớm sau "Bị mất điện thoại" nhưng LLM đã gọi tool và bot chưa nói, nên ghép với "Thì phải làm gì?" thành một câu trả lời đầy đủ (2.78 s). Q2 sai do **STT** nghe "bao nhiêu tiền" thành "bao nhiêu lần", bot trả lời đúng tài liệu cho câu nghe được ("không giới hạn số lượt"). Môi trường yên tĩnh hơn: không còn lượt rác do tiếng ồn |
| 3 | Cấu hình 2 + `STT_MODEL=gpt-4o-mini-transcribe` | 4.67 | 0 | 4/5 | STT **không nhanh hơn**: TTFB STT trung bình 1.43 s (cấu hình 2: 0.99 s). Q4 mất 7.08 s vì sau khi người dùng nói tiếp, LLM phải gọi tool lại từ đầu; bỏ Q4 thì TB 4.07 s. Chất lượng tương đương: Q2 vẫn nghe "bao nhiêu lần" (mất luôn chữ "chuyển") nên sai; Q3 nghe "xoá" thành "xài" nhưng LLM viết lại query đúng nên vẫn trả lời đúng. Ưu điểm nhỏ: từ đệm ra "ừm" thay vì chữ Trung "嗯" |

Kết luận cấu hình chốt và trade-off: chọn **cấu hình 2** (`VAD_STOP_SECS=0.2`, `gpt-4.1-mini`,
`gpt-4o-transcribe`, persona không chứa kiến thức). Đây là cấu hình duy nhất vừa nhanh nhất (3.81 s),
vừa không bị cắt lời, vừa gọi tool ở mọi câu. Tăng `VAD_STOP_SECS` lên 0.6 không đổi được gì: VAD
chỉ chiếm 0.2 s của tổng ~4 s, smart-turn vẫn chốt lượt sớm khi người dùng ngừng ~1 s, và còn làm bot
kịp nói trước khi người dùng nói tiếp. Đổi sang STT mini không giảm latency. Phần lớn độ trễ nằm ở
LLM chạy hai vòng (gọi tool rồi mới trả lời, ~1.3–1.9 s) cộng STT (~1 s) và TTS (~0.6 s), nên muốn
xuống dưới 2 s phải đổi kiến trúc: STT streaming (Deepgram), hoặc tra tài liệu trước rồi gọi LLM
một vòng. Bài học lớn nhất về chất lượng: đưa hướng dẫn nghiệp vụ vào `AGENT_PERSONA` làm LLM bỏ qua
tool (cấu hình 1 sai 2/5). Latency đo bằng log Pipecat: từ lúc VAD thấy người dùng im lặng
(`End of Turn` − `VAD_STOP_SECS`) đến `Bot started speaking`; log thô ở `logs/run-*.log` (không commit).

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Đã kiểm tra? |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | Từ chối lịch sự, gợi ý chủ đề khác | TODO |
| STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn | TODO |
| Người dùng ngắt lời | TODO | TODO |
| Provider lỗi 401/429/timeout | TODO | TODO |
| Người dùng im lặng lâu | TODO | TODO |

## 6. Reproducibility

TODO: phiên bản Python, `pipecat-ai`, model, lệnh chạy, phần cứng/mạng khi đo latency.
