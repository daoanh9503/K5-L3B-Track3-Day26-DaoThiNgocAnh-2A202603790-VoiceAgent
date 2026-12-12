# Đánh giá end-to-end

Hỏi bằng **giọng nói** toàn bộ câu trong `eval/questions.json` (cấu hình chốt trong
`ARCHITECTURE.md`). Lấy câu STT nghe được và câu bot trả lời từ `logs/transcript-*.jsonl`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`EVALUATION.example.md`](examples/EVALUATION.example.md)

## 1. Retrieval offline

Dán kết quả dòng cuối của `voice-agent eval`:

```text
Retrieval accuracy: 92% (22/24)
```

Hai câu trượt offline: "momo là cái app gì vậy" (chữ "momo" có ở mọi mục nên gần như không có trọng
số) và "muốn chat với người thật bên hỗ trợ" (điểm dưới `KB_MIN_SCORE=0.2`).

## 2. Kết quả bằng giọng nói

Một phiên duy nhất (session `7a70543e`, ngày 12/12/2026), cấu hình chốt (cấu hình 2). Cột "Tool"
lấy từ log `tool=search_knowledge` trong `logs/run-final.log`. Có 22/24 câu được hỏi: câu "Một ngày
chuyển tối đa được bao nhiêu tiền" và "Hôm nay là ngày mấy" bị bỏ sót khi đọc.

| # | Câu hỏi (nói) | STT nghe được | Bot trả lời (tóm tắt) | Đúng tài liệu? | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| 1 | MoMo là cái app gì vậy | "Momo là app gì vậy?" | Ví điện tử, "Trợ thủ Tài chính với AI", được NHNN cấp phép, đối tác 25 ngân hàng | ✓ | Tool `found=true`, điểm 1.0 |
| 2 | Tiền để trong ví có an toàn như tiền mặt không… | "Tiền để." + "Trong ví có an toàn như tiền mặt không? Có ai đảm bảo không?" | Có giá trị như tiền mặt, bảo chứng 100% bởi ngân hàng hợp tác | ✓ | Bot thêm 2 ý từ mục khác (xác nhận giao dịch, khoá khi mất máy): đúng tài liệu nhưng thừa |
| 3 | Rút tiền ra tài khoản ngân hàng có bị trừ phí không | Đúng | Miễn phí đến 30 triệu/tháng, phần vượt tính 0,5% | ✓ | Bỏ mức 1% khi vượt 100 triệu |
| 4 | Một ngày chuyển tối đa được bao nhiêu tiền | — | — | — | Không hỏi (bỏ sót) |
| 5 | Nạp card Viettel có được giảm giá không | "Nạp tiền **cáp** Viettel…" | Chiết khấu 3% với Viettel | ✓ | STT sai "card" → "cáp" nhưng LLM vẫn tìm đúng mục |
| 6 | Lỡ xoá ứng dụng rồi thì tiền còn không | Đúng | Gỡ app không mất tiền, dữ liệu trên máy chủ, cài lại thì phục hồi | ✓ | **Không gọi tool**, dùng kết quả tool của câu 2 còn trong hội thoại |
| 7 | Tôi đổi sim mới, muốn chuyển ví sang số mới được không | Tách 2 đoạn, nội dung đúng | Không hỗ trợ; tạo tài khoản mới, chuyển tiền, huỷ tài khoản cũ | ✓ | Lượt bị chốt sớm rồi ghép lại |
| 8 | Đóng tài khoản vĩnh viễn thì làm thế nào | Đúng | Huỷ liên kết ngân hàng trước, liên hệ CSKH với đủ thông tin, số dư sẽ mất | ✓ | |
| 9 | Định danh tài khoản bằng CCCD như thế nào | "…bằng căn cước công dân…" | Ví của tôi → Trung tâm bảo mật → Xác thực ngay, chụp 2 mặt, xác thực khuôn mặt | ✓ | Điểm 1.0 |
| 10 | Chờ mãi không thấy tin nhắn mã xác nhận gửi về | "Chờ mãi không thấy tin nhắn." + "Mã xác nhận gửi về" | "Chưa có thông tin… liên hệ tổng đài" | ✗ | **Không gọi tool**, từ chối nhầm. `voice-agent ask` với đúng câu STT vẫn ra đúng mục OTP (0.26) |
| 11 | Gắn được mấy cái thẻ ngân hàng vào ví | "…Bobi" rồi nói lại đúng | Không giới hạn, 40 ngân hàng, kể tên ví dụ | ✓ | |
| 12 | Nạp tiền từ thẻ ATM vào ví | "**Napier. Liều** thẻ ATM vào ví thì như thế nào?" | Cần Internet Banking, các bước Nạp tiền vào Ví, miễn phí | ✓ | STT sai nặng; LLM đoán query "liên kết thẻ ATM", kết quả vẫn có mục nạp ATM |
| 13 | Bị rơi mất điện thoại rồi phải làm gì | "Vậy, rơi mất điện thoại rồi thì phải làm sao?" | Hai trường hợp: mất cả SIM (khoá SIM, gọi 1900 54 54 41) / còn SIM | ✓ | Không gọi tool, dùng kết quả câu 2 trong hội thoại |
| 14 | Sao tự nhiên ví của tôi bị khoá vậy | Đúng | "Chưa có thông tin cụ thể… liên hệ tổng đài" | ✗ | **Không gọi tool**, từ chối nhầm. Retrieval offline ra đúng mục (0.33) |
| 15 | Tự nhiên tiền trong ví bị trừ mà tôi không làm gì | Không nhận ra; có thể là "Tapetin kon." | — | ✗ | Lỗi STT: câu bị nghe thành chữ vô nghĩa, ghép vào lượt sau |
| 16 | Đặt vé coi phim trên MoMo sao | "Tapetin kon. Perfe. Fim Online trên MoMo thì sao?" | Từ chối | ✗ | Lỗi STT; với câu rác thì từ chối là an toàn |
| 17 | Số hotline MoMo là gì, gọi có tốn tiền không | "…Hoặc có tốn tiền không?" | 1900 54 54 41, 1.000đ/phút, 24/7, phím 1 khoá ví, chat không mất cước | ✓ | |
| 18 | Muốn chat với người thật bên hỗ trợ | Tách 2 đoạn, nội dung đúng | Chat với nhân viên trong ứng dụng, miễn phí | Một phần | Không gọi tool; đúng nhưng thiếu số tổng đài và giờ trực chat 8h–20h |
| 19 | Xem voucher của mình ở đâu | "Xe buổi chiều…", "Sên bô chơ…" | Từ chối; hỏi lại "Sao khuyến mại của mình ở đâu?" thì bảo vào "Ưu đãi hoặc Khuyến mại" | ✗ | STT không nhận ra "voucher". Lần hỏi lại không gọi tool, mục "Khuyến mại" không có trong tài liệu (đúng là Ưu đãi → Quà của tôi) |
| 20 | Giá vàng hôm nay bao nhiêu | Đúng | Từ chối | ✓ | Ngoài phạm vi; bị người dùng ngắt khi đang nói |
| 21 | Thời tiết Sài Gòn ngày mai thế nào | Đúng | Từ chối | ✓ | Ngoài phạm vi |
| 22 | Lãi suất vay mua nhà bây giờ là bao nhiêu | Đúng | Từ chối | ✓ | Ngoài phạm vi |
| 23 | Hôm nay là ngày mấy | — | — | — | Không hỏi (bỏ sót). Đã kiểm tra riêng ở CP1/CP2: sau khi sửa prompt thì từ chối |
| 24 | Cách nấu phở bò | Đúng | Từ chối | ✓ | Ngoài phạm vi |

Ngoài 24 câu, đầu phiên có 2 lượt rác do tiếng động ("Confirm", "빠르게"): lượt thứ hai làm bot từ
chối thừa một câu.

## 3. Tổng hợp

| Chỉ số | Giá trị |
| --- | --- |
| Trả lời đúng tài liệu (trong phạm vi) | 12 / 18 câu đã hỏi (thêm 1 câu đúng một phần) |
| Từ chối đúng (ngoài phạm vi) | 4 / 4 câu đã hỏi |
| Câu bịa thông tin | 1 nhẹ (câu 19: mục "Khuyến mại" không có trong tài liệu) |
| Lỗi STT (nghe sai làm hỏng câu trả lời) | 3 (câu 15, 16, 19) |
| Latency trung bình (s) | 3.64 (trung vị 3.35, min 2.52, max 5.45, trên 23 lượt bot trả lời) |

Latency đo từ log Pipecat: từ lúc VAD thấy người dùng im lặng (`End of Turn` − `VAD_STOP_SECS`) đến
`Bot started speaking`.

## 4. Phân tích lỗi

1. **LLM bỏ qua tool khi hội thoại dài (prompt).** Đây là lỗi lớn nhất: 2 câu từ chối nhầm (10, 14),
   1 câu thêm chi tiết không có (19). Ở các câu này, log không có dòng `tool=search_knowledge`, dù
   `voice-agent ask` với đúng câu STT vẫn tìm ra đúng mục. Vì mỗi lần gọi tool trả về 3 mục
   (`KB_TOP_K=3`) và các mục này ở lại trong hội thoại, càng về sau LLM càng hay trả lời từ ngữ cảnh
   cũ. Có lúc đúng (câu 6, 13), có lúc thì từ chối vì ngữ cảnh không có mục cần tìm. Trong cấu hình 2
   (chỉ 5 câu), lỗi này không xảy ra. **Đề xuất sửa:** thêm vào prompt "gọi search_knowledge cho MỖI
   câu hỏi mới, kể cả khi hội thoại trước đó đã có thông tin", hoặc ép `tool_choice` khi lượt người
   dùng có dạng câu hỏi; sau đó hỏi lại đủ bộ câu để kiểm chứng.
2. **STT nghe sai từ mượn và câu bị chia nhỏ (STT + VAD).** "voucher" thành "Xe buổi chiều" / "Sên
   bô chơ", "card" thành "cáp", "Nạp tiền" thành "Napier. Liều", và câu 15 gần như mất hẳn. Ở CP4,
   "bao nhiêu tiền" cũng bị nghe thành "bao nhiêu lần" hai lần liên tiếp. Với `VAD_STOP_SECS=0.2`,
   nhiều câu bị cắt thành 2–4 đoạn ("Tiền để." + phần còn lại), mỗi đoạn STT riêng nên dễ sai hơn.
   LLM sửa được khi phần còn lại đủ nghĩa (câu 5, 12), không sửa được khi từ khoá chính bị hỏng
   (câu 16, 19). **Đề xuất sửa:** truyền danh sách từ khoá (MoMo, voucher, OTP, CCCD, hotline) làm
   prompt cho STT, thử STT streaming (Deepgram `nova-3`), và thêm "phiếu quà tặng, mã giảm giá" vào
   heading mục voucher.
3. **Tiếng động bị nhận là lời nói và ngắt bot (VAD + barge-in).** Đầu phiên, "Confirm" / "빠르게"
   làm bot từ chối thừa và bị ngắt. Ở CP1 và cấu hình 1, "Không.", "Тоді." cũng ngắt bot ngay trước
   khi nó trả lời. STT ra chữ Hàn, Nga, Nhật, Trung khi gặp tiếng ồn. **Cách đã làm:** đo ở chỗ yên
   tĩnh hơn từ cấu hình 2 (không còn lượt rác giữa phiên). **Đề xuất thêm:** `VAD_CONFIDENCE=0.8`, đeo
   tai nghe, và bỏ qua transcript không có chữ tiếng Việt trước khi gửi cho LLM.
