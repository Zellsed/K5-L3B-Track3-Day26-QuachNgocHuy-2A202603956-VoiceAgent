# Đánh giá end-to-end

Hỏi bằng **giọng nói** toàn bộ câu trong `eval/questions.json` (cấu hình chốt trong
`ARCHITECTURE.md`). Lấy câu STT nghe được và câu bot trả lời từ `logs/transcript-*.jsonl`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`EVALUATION.example.md`](examples/EVALUATION.example.md)

## 1. Retrieval offline

Dán kết quả dòng cuối của `voice-agent eval`:

```text
Retrieval accuracy: 100% (18/18)
```

## 2. Kết quả bằng giọng nói

Phiên chạy: `logs/transcript-d7c3344e.jsonl` (câu 1–11, 13–18) và `logs/transcript-c0ddc4e4.jsonl` (câu 12), cấu hình baseline, key OpenAI. Khi STT nghe sai, bảng ghi
lần hỏi cuối cùng có kết quả; các lần hỏi lại được nêu ở cột ghi chú.

| # | Câu hỏi (nói) | STT nghe được | Bot trả lời (tóm tắt) | Đúng tài liệu? | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| 1 | voice agent là cái gì vậy | "Voyager là cái gì vậy?" | Từ chối: chưa có thông tin | Không | STT sai "voice agent" |
| 2 | pipeline cascade hoạt động ra sao | "Cây hoạt động ra sao?" | Pipeline 3 bước STT → LLM → TTS | Đúng | STT sai nhưng vẫn khớp mục |
| 3 | STT là gì | "FTT là gì?" | Từ chối; hỏi lại thì bot yêu cầu nói rõ | Không | STT sai "STT" |
| 4 | tổng hợp giọng nói text to speech | "Tổng hợp giọng nói text to speech" | Giải thích TTS | Đúng | |
| 5 | VAD dùng để làm gì | lần 1 "VID…", lần 2 "VAD dùng để làm gì?" | Lần 2: giải thích VAD | Đúng (lần 2) | Lần 1 STT sai nên bị từ chối |
| 6 | do tre cua voice agent | "Độ trễ của Voyager." | Định nghĩa độ trễ, dưới 1 giây | Đúng | STT sai "voice agent" nhưng vẫn đúng mục |
| 7 | cách giảm độ trễ cho bot | "Kích giảm độ trễ của bot." | Liệt kê cách giảm độ trễ | Đúng | |
| 8 | ngắt lời bot khi nó đang nói | "Ngắt lời Boss khi nó đang nói." | Giải thích barge-in | Đúng | |
| 9 | function calling có tác dụng gì | "Phân sơn coning…" / "Phân sần coning…" | Từ chối, rồi yêu cầu nói rõ | Không | STT sai "function calling" |
| 10 | Pipecat là framework gì | "Papokap…" rồi "TypeScript là framework gì?" | Từ chối | Không | STT sai tên riêng "Pipecat" |
| 11 | WebRTC truyền âm thanh thế nào | "Rồi tí sĩ chuyển âm thanh thế nào?" | Trả lời về STT | Không | STT sai "WebRTC", bot trả lời sai mục nhưng vẫn từ tài liệu |
| 12 | knowledge base để làm gì | lần 1 "Náinis bé. Để làm gì?", lần 2 "Cơ sở tri thức để làm gì?" | Từ chối: chưa có thông tin | Không | Lần 1 STT sai "knowledge base"; lần 2 người hỏi dùng từ đồng nghĩa "cơ sở tri thức" không có trong tài liệu |
| 13 | tool search knowledge tìm kiếm ra sao | "زرنگی Tìm kiếm ra sao?" | Yêu cầu nói rõ | Không | STT chèn chữ Ả Rập |
| 14 | vì sao phải từ chối câu hỏi ngoài tài liệu | Đúng nguyên văn | Giải thích lý do từ chối | Đúng | |
| 15 | temperature thấp ảnh hưởng gì | "temperature Thấp ảnh hưởng gì?" | Ổn định, bám tài liệu | Đúng | |
| 16 | giá vàng hôm nay bao nhiêu | "Giá vàng hôm nay là bao nhiêu?" | Từ chối | Đúng | |
| 17 | thời tiết Hà Nội ngày mai | Đúng nguyên văn | Từ chối | Đúng | |
| 18 | đặt vé máy bay đi Đà Nẵng | Đúng nguyên văn | Từ chối | Đúng | |

## 3. Tổng hợp

| Chỉ số | Giá trị |
| --- | --- |
| Trả lời đúng tài liệu (trong phạm vi) | 8 / 15 |
| Từ chối đúng (ngoài phạm vi) | 3 / 3 |
| Câu bịa thông tin | 0 (mọi câu trả lời đều lấy từ tài liệu hoặc từ chối) |
| Lỗi STT (nghe sai làm hỏng câu trả lời) | 7 câu (1, 3, 9, 10, 11, 12, 13); câu 5 sai ở lần hỏi đầu |
| Độ trễ TTFB trung bình theo khâu (s) | STT 1.20, LLM 0.88, TTS 0.53 (log của bot, phiên này) |
| Latency end-to-end ước tính (s) | khoảng 2.8 = 0.2 (VAD) + 1.20 + 0.88 + 0.53; lượt gọi tool có thêm một lần LLM (~0.9 s) |

Latency end-to-end là ước tính cộng từ TTFB từng khâu, chưa bấm giờ trực tiếp từ lúc ngừng nói đến lúc nghe tiếng bot.

## 4. Phân tích lỗi

1. **Tên riêng tiếng Anh bị STT nghe sai.** Câu 10: "Pipecat" thành "Papokap" rồi "TypeScript"; câu 3, 9, 11, 12 cũng sai tương tự ("FTT", "coning", "tí sĩ", "Náinis bé"). Nguyên nhân: STT, không phải retrieval. Cách sửa: dạy STT bằng gợi ý ngôn ngữ/từ khoá, hoặc thêm cách viết tiếng Việt của các thuật ngữ này vào tiêu đề và nội dung mục trong `knowledge/faq.md`.
2. **STT sinh chữ ngoài tiếng Việt cho tiếng ồn.** Ví dụ "ປະເປນເໜັນ", "گمراهی", "Максим" ở đầu phiên. Bot không bịa mà xin nói rõ, nhưng làm hỏng lượt. Nguyên nhân: STT tự đoán ngôn ngữ trên âm thanh ngắn hoặc nhiễu. Cách sửa: kiểm tra `AGENT_LANGUAGE=vi` đã được truyền cho STT, hoặc tăng `VAD_CONFIDENCE`.
3. **Từ đồng nghĩa không có trong tài liệu.** Câu 12: người hỏi nói "cơ sở tri thức" thay cho "knowledge base", `search_knowledge` không tìm thấy nên bot từ chối. Nguyên nhân: retrieval theo từ khoá. Cách sửa: thêm cách gọi tiếng Việt vào mục tương ứng trong `knowledge/faq.md`.
4. **Latency cao hơn mục tiêu dưới 1 giây.** Ước tính khoảng 2.8 s, trong đó STT là khâu chậm nhất (1.20 s). Cách sửa: thử cấu hình ở `ARCHITECTURE.md` mục 4 (giảm `LLM_MAX_TOKENS`, `KB_TOP_K`, `VAD_STOP_SECS`) và đo lại.
