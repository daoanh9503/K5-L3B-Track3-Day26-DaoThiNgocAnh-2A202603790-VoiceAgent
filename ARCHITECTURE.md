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

Transport là SmallWebRTC (P2P, trình duyệt tại `localhost:7860/client`). Silero VAD phát hiện lúc
người dùng ngừng nói, mô hình Smart Turn v3 (chạy local) quyết định lượt đã xong chưa. Đoạn âm thanh
được gửi sang STT, câu chữ vào LLM. LLM gọi tool `search_knowledge` (tìm từ khoá trong
`knowledge/faq.md`), rồi trả lời và TTS đọc lại. Mỗi lượt user/assistant được ghi vào
`logs/transcript-<session>.jsonl` (`src/voice_agent/transcript.py`), kèm cờ `interrupted`.

**Domain:** câu hỏi thường gặp về Ví MoMo, lấy từ trung tâm trợ giúp công khai
(momo.vn/hoi-dap và trang liên hệ). **Người dùng mục tiêu:** người đang dùng hoặc mới dùng ví MoMo,
hỏi nhanh bằng giọng nói. **Phạm vi:** phí và hạn mức, tài khoản (đăng nhập, đổi số, khoá, huỷ),
xác thực và OTP, liên kết ngân hàng, nạp tiền, bảo mật và lừa đảo, mất điện thoại, giao dịch lạ,
vé xem phim, tổng đài, voucher. Ngoài phạm vi (giá vàng, thời tiết, lãi suất vay, ngày giờ, so sánh
với ví khác…) thì từ chối. Agent là bài lab, không phải kênh hỗ trợ chính thức của MoMo.

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT | OpenAI `gpt-4o-transcribe` | `AGENT_LANGUAGE=vi` | Cấu hình 3 cho thấy `gpt-4o-mini-transcribe` không nhanh hơn (TTFB 1.43 s so với 0.99 s) và cũng nghe sai Q2 |
| LLM | OpenAI `gpt-4.1-mini` | `LLM_TEMPERATURE=0.3`, `LLM_MAX_TOKENS=300` | Có function calling, TTFB 0.55–1.2 s mỗi vòng; nhiệt độ thấp để bám tài liệu. Prompt giới hạn tối đa 3 câu nên 300 token là đủ |
| TTS | OpenAI `gpt-realtime-2.1-mini`, giọng `marin` | `TTS_SPEED=1.0`, `TTS_INSTRUCTIONS` đọc tiếng Việt giọng ấm | Streaming, TTFB 0.3–0.9 s, đọc rõ số tiền và số tổng đài |
| VAD / turn-taking | Silero VAD + Smart Turn v3 | `VAD_STOP_SECS=0.2`, `VAD_CONFIDENCE=0.7`, `ALLOW_INTERRUPTIONS=true` | 0.6 s không giảm cắt lời mà còn chậm hơn (mục 4). Giữ barge-in để người dùng hỏi tiếp ngay |
| Knowledge base | 26 mục, trích từ trung tâm trợ giúp công khai của MoMo | `KB_TOP_K=3`, `KB_MIN_SCORE=0.2` | Retrieval offline 92% (22/24) với ngưỡng mặc định. Heading có thêm từ đồng nghĩa người dùng hay nói (card, hotline, định danh, gắn thẻ) |

## 3. Grounding và an toàn

- **System prompt** (`src/voice_agent/prompts.py`): kết quả `search_knowledge` là nguồn sự thật duy
  nhất. Mọi câu hỏi cần thông tin (kể cả ngày giờ, giá cả, thời tiết) phải gọi tool trước. Cấm dùng
  kiến thức riêng của model và cấm đoán. Chỉ nói phần có trong kết quả. Tối đa 3 câu, không markdown.
- **Khi nào không gọi tool:** chỉ với câu thuần xã giao (chào, cảm ơn, tạm biệt, "vâng").
- **`found=false`** hoặc kết quả không thật sự trả lời câu hỏi: nói "Xin lỗi, mình chưa có thông tin
  này trong tài liệu." rồi gợi ý hỏi chủ đề khác. Ví dụ "Python là gì?" có `found=true` (vì mục
  Pipecat có chữ Python) nhưng bot vẫn từ chối đúng.
- **Lỗi đã gặp và sửa:** ở CP1, prompt gốc cho phép bỏ qua tool với câu "xã giao", và bot bịa "Hôm nay
  là ngày 26 tháng 4 năm 2024". Đã siết prompt và thêm test `test_system_prompt_forbids_own_knowledge`.
  Ở CP4, một câu hướng dẫn nghiệp vụ trong `AGENT_PERSONA` ("nhắc gọi tổng đài") làm LLM bỏ qua tool,
  nên persona giờ chỉ mô tả giọng điệu, không chứa kiến thức.
- **Mạo danh:** persona nói rõ agent là trợ lý học tập theo FAQ công khai, không phải nhân viên MoMo.
- **Log:** transcript chỉ ghi văn bản (role, text, thời điểm, cờ interrupted). Không ghi âm thanh và
  không ghi API key. `logs/` nằm trong `.gitignore`.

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
| Câu hỏi ngoài tài liệu | Từ chối lịch sự, gợi ý chủ đề khác | Có: "Giá vàng hôm nay" bị từ chối ở cả 4 cấu hình (`found=false`); "ZaloPay có tốt hơn không", "MoMo cho vay lãi suất" cũng bị từ chối khi thử với LLM thật |
| STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn | Có một phần: CP1 STT nghe "Paes lai…" thì bot hỏi lại "Bạn có thể nói rõ hơn không?"; baseline gặp câu rác do tiếng ồn thì bot nói chưa hiểu rõ. Nhưng khi STT nghe ra một câu hợp lệ nhưng sai ý ("bao nhiêu lần" thay vì "bao nhiêu tiền") thì bot không biết để hỏi lại |
| Người dùng ngắt lời | Bot dừng phát ngay, nghe câu mới (`ALLOW_INTERRUPTIONS=true`) | Có: transcript CP1 và cấu hình 1 có lượt `interrupted: true`, bot dừng và trả lời câu mới. Mặt trái: không đeo tai nghe hoặc có tiếng ồn thì tiếng lạ ("Không.", "Тоді.") cũng ngắt bot |
| Provider lỗi 401/429/timeout | Phát hiện key sai trước khi chạy; lúc chạy thì Pipecat ghi lỗi vào log | Một phần: `voice-agent check --online` đã xác nhận key hợp lệ trước khi chạy. Chưa thử lỗi 401/429/timeout trong lúc đang hội thoại |
| Người dùng im lặng lâu | Bot chờ, không tự nói | Chưa kiểm tra. Hiện chưa có xử lý riêng (bài nâng cao D) |

## 6. Reproducibility

- Python 3.12.16 (venv `.venv`), `pipecat-ai` 1.18.0, `openai` 3.68.0, `onnxruntime` 1.32.0.
- Model: STT `gpt-4o-transcribe`, LLM `gpt-4.1-mini`, TTS `gpt-realtime-2.1-mini` (giọng `marin`).
  Toàn bộ cấu hình chốt nằm trong `.env.example`.
- Cài đặt và chạy:
  `python -m pip install -e ".[dev]"`, `cp .env.example .env` (điền `OPENAI_API_KEY`),
  `voice-agent check --online`, `voice-agent eval`, `voice-agent run 2>&1 | tee logs/run-<tên>.log`.
- Máy đo: MacBook Air Apple M4, macOS 26.5.2, Pipecat Playground trên trình duyệt, micro tích hợp
  của MacBook. Từ cấu hình 2 đo ở chỗ yên tĩnh hơn. Gọi API OpenAI qua Internet, không đo băng thông.
- Đo ngày 12/12/2026, mỗi cấu hình một phiên, cùng 5 câu nói giống nhau.
