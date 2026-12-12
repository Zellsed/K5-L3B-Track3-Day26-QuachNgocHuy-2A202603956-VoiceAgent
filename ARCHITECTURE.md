# Voice Agent Architecture Record

Team cập nhật tài liệu này cùng source. Ghi quyết định kiểm chứng được (số liệu, file, lệnh),
không ghi API key. `voice-agent submission-check` fail nếu tài liệu còn placeholder chưa điền.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`ARCHITECTURE.example.md`](docs/examples/ARCHITECTURE.example.md)

## 1. System overview

Mô tả luồng từ âm thanh người dùng đến âm thanh trả lời, gồm transport, VAD, STT, LLM, tool,
TTS và nơi ghi transcript. Sửa sơ đồ nếu bạn thay đổi pipeline.

```text
Mic ─► WebRTC ─► VAD ─► STT ─► LLM ◄──► search_knowledge
                                │
Loa ◄── WebRTC ◄──────── TTS ◄──┘
```

**Domain:** kiến thức nền tảng về Voice Agent và pipeline Pipecat.
**Người dùng:** học viên cần tra cứu nhanh bằng tiếng Việt khi học hoặc demo bài lab.
**Phạm vi:** khái niệm voice agent, STT, LLM, TTS, VAD, WebRTC, Pipecat, grounding,
latency, barge-in và các biến cấu hình có trong knowledge base. Câu hỏi thời tiết, giá cả,
đặt vé hoặc kiến thức không có trong tài liệu nằm ngoài phạm vi.

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT | OpenAI `gpt-4o-transcribe` | `AGENT_LANGUAGE=vi` | Một API key, phù hợp demo tiếng Việt và cấu hình sẵn trong starter |
| LLM | OpenAI `gpt-4.1-mini` | `temperature=0.3`, `max_tokens=300` | Đủ nhanh cho hội thoại, hỗ trợ function calling và dễ grounding |
| TTS | OpenAI `gpt-realtime-2.1-mini` | `voice=marin`, `speed=1.0` | Có sẵn trong starter, hỗ trợ hướng dẫn đọc tiếng Việt |
| VAD / turn-taking | Silero VAD | `stop_secs=0.2`, `confidence=0.7`, interruptions bật | Giá trị mặc định của starter, ưu tiên phản hồi nhanh; cần đo thêm khi demo |
| Knowledge base | 16 mục trong `knowledge/faq.md` | `KB_TOP_K=3`, `KB_MIN_SCORE=0.2` | Tài liệu tự viết cho domain Voice Agent, đủ bao phủ bộ eval và có ngưỡng từ chối |

## 3. Grounding và an toàn

System prompt bắt agent trả lời bằng tiếng Việt, tối đa ba câu ngắn, không dùng markdown
khi nói, và phải gọi `search_knowledge` cho mọi câu hỏi kiến thức. Câu chào, cảm ơn và tạm
biệt có thể trả lời tự nhiên không cần tool. Khi tool trả về `found=false`, agent nói chưa
có thông tin trong tài liệu và gợi ý chủ đề thuộc phạm vi. Kết quả tool là nguồn sự thật;
LLM không được bổ sung kiến thức ngoài kết quả đó. Transcript chỉ ghi vai trò, câu chữ,
thời điểm và metadata cần cho đánh giá; không ghi API key, audio hay dữ liệu nhạy cảm.

## 4. Thí nghiệm tuning

Đo latency = từ lúc ngừng nói đến lúc nghe tiếng đầu tiên của bot (bấm giờ hoặc đọc TTFB
trong log). Mỗi cấu hình hỏi cùng ≥ 5 câu.

| # | Thay đổi so với baseline | Latency TB (s) | Số lần bị cắt lời | Đúng / tổng | Nhận xét |
| --- | --- | ---: | ---: | ---: | --- |
| 0 | Baseline (`.env.example`) | ≈ 2.8 (ước tính từ TTFB: STT 1.20 + LLM 0.88 + TTS 0.53 + VAD 0.2) | 4 (bot bị cắt giữa chừng do tiếng ồn hoặc nói chen, tính trên 2 phiên) | 11 / 18 (8/15 trong phạm vi, 3/3 ngoài phạm vi) | `logs/transcript-d7c3344e.jsonl`, `transcript-c0ddc4e4.jsonl`; lỗi chủ yếu do STT, xem `docs/EVALUATION.md` |
| 1 | `VAD_STOP_SECS=0.6` | ≈ 3.7 (VAD 0.6 + STT 1.77 + LLM 0.89 + TTS 0.46) | 2 | 5 / 5 (2 câu phải hỏi lại do STT) | `logs/transcript-f9dad8cd.jsonl`; chờ lâu hơn baseline, không giảm lỗi STT; 8 lần đo STT nên dao động lớn |
| 2 | `LLM_MAX_TOKENS=150` | ≈ 3.3 (VAD 0.2 + STT 1.53 + LLM 0.88 + TTS 0.65) | 2 | 5 / 5 (câu 12 phải hỏi 4 lần do STT) | `logs/transcript-62ff875a.jsonl`; câu trả lời ngắn hơn (≤ 217 ký tự), LLM TTFB gần như không đổi nên giảm token ít ảnh hưởng độ trễ; dao động do STT |
| 3 | `KB_TOP_K=1` | ≈ 3.0 (VAD 0.2 + STT 1.26 + LLM 0.92 + TTS 0.57) | 2 | 3 / 5 (câu 12 sai sau 5 lần hỏi; câu 16 không bị từ chối) | `logs/transcript-9aabedc0.jsonl`; ở câu "giá vàng" bot hỏi lại khu vực thay vì từ chối, tức là không bám tài liệu |

**Kết luận: giữ baseline** (`VAD_STOP_SECS=0.2`, `LLM_MAX_TOKENS=300`, `KB_TOP_K=3`).
- Cấu hình 1 (`VAD_STOP_SECS=0.6`) chậm hơn baseline khoảng 0.9 s (≈ 3.7 so với ≈ 2.8 s) và không giảm lỗi STT, nên bị loại.
- Cấu hình 2 (`LLM_MAX_TOKENS=150`) làm câu trả lời ngắn hơn nhưng LLM TTFB gần như không đổi (0.88 s so với 0.88 s), nên không đáng đổi.
- Cấu hình 3 (`KB_TOP_K=1`) có ước tính latency thấp hơn không đáng kể (≈ 3.0 s) và để lọt một câu ngoài phạm vi ("giá vàng" không bị từ chối), nên bị loại. Chưa xác định được `KB_TOP_K=1` là nguyên nhân hay do LLM không gọi tool ở lượt đó.
- Khâu chậm và hay lỗi nhất là STT (TTFB 1.2–1.8 s, nhiều lần nghe sai), lớn hơn mọi khác biệt do ba tham số trên. Mỗi cấu hình chỉ có 9–13 lần đo STT và các số ước tính chênh nhau trong phạm vi dao động của STT, nên chỉ kết luận được cấu hình 1 là chậm hơn rõ ràng.

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Đã kiểm tra? |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | Từ chối lịch sự, gợi ý chủ đề khác | Đã kiểm tra offline (3 câu) và bằng giọng nói: baseline từ chối đúng 3/3; ở cấu hình `KB_TOP_K=1` một lần "giá vàng" không bị từ chối |
| STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn | Đã kiểm tra bằng giọng nói: khi STT ra chữ lạ, bot xin nói rõ hơn |
| Người dùng ngắt lời | Dừng TTS và nhận lượt nói mới khi `ALLOW_INTERRUPTIONS=true` | Transcript ghi `interrupted: true` ở nhiều lượt khi nói chen, nhưng chưa có lần thử cố ý để quay demo |
| Provider lỗi 401/429/timeout | Báo lỗi rõ ràng, dừng phiên an toàn và yêu cầu kiểm tra key/quota/kết nối | Chưa kiểm tra live |
| Người dùng im lặng lâu | Không tự bịa câu hỏi; giữ phiên chờ hoặc để người dùng nói tiếp | Chưa kiểm tra live |

## 6. Reproducibility

Python yêu cầu `>=3.11,<3.15`; dependency Pipecat là `>=1.18,<2` theo `pyproject.toml`.
Cấu hình chốt đọc từ `.env.example`: OpenAI cho STT/LLM/TTS, Silero VAD, WebRTC runner.
Lệnh kiểm tra offline: `voice-agent eval`, `pytest -q`; lệnh chạy: `voice-agent run`.
Baseline đã đo thật từ hai phiên `logs/transcript-d7c3344e.jsonl`, `logs/transcript-c0ddc4e4.jsonl` và log TTFB của bot. Các hàng 1–3
của mục 4 vẫn cần chạy lại cùng 5 câu để điền số đo.
