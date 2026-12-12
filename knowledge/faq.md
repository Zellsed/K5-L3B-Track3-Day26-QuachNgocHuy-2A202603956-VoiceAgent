# Knowledge base — Trợ lý học Voice Agent

Mỗi mục bắt đầu bằng "## Câu hỏi". Phần bên dưới là câu trả lời mà agent được phép dùng.
Tài liệu nguồn cho trợ lý hỏi đáp về các khái niệm và pipeline Voice Agent.

## Voice agent là gì?
Voice agent là hệ thống trò chuyện bằng giọng nói: nghe người dùng nói, hiểu ý định, có thể gọi công cụ để lấy thông tin, rồi trả lời lại bằng giọng nói theo thời gian thực.

## Pipeline cascade STT LLM TTS hoạt động như thế nào?
Pipeline cascade gồm ba bước nối tiếp. Speech-to-Text chuyển giọng nói thành văn bản, mô hình ngôn ngữ LLM đọc văn bản và tạo câu trả lời, sau đó Text-to-Speech đọc câu trả lời thành giọng nói. Ưu điểm là dễ thay từng thành phần và dễ debug.

## Speech-to-Text STT là gì?
Speech-to-Text, hay nhận dạng giọng nói, là mô hình chuyển âm thanh thành văn bản. Ví dụ Whisper, GPT-4o Transcribe hoặc Deepgram Nova. Chất lượng STT ảnh hưởng trực tiếp tới việc agent hiểu đúng câu hỏi.

## Text-to-Speech TTS là gì?
Text-to-Speech là mô hình tổng hợp giọng nói từ văn bản. Có thể chỉnh giọng đọc, tốc độ và phong cách. TTS dạng streaming giúp phát âm thanh ngay khi có câu đầu tiên, giảm thời gian chờ.

## VAD phát hiện giọng nói là gì?
VAD, viết tắt của Voice Activity Detection, xác định lúc nào người dùng đang nói và lúc nào im lặng. Dự án này dùng Silero VAD. Tham số stop secs quyết định im lặng bao lâu thì coi là người dùng đã nói xong.

## Độ trễ latency trong voice agent là gì?
Độ trễ là khoảng thời gian từ lúc người dùng ngừng nói đến lúc nghe được âm thanh đầu tiên của bot. Hội thoại tự nhiên cần độ trễ dưới khoảng một giây. Độ trễ gồm thời gian chờ VAD, STT, thời gian ra token đầu tiên của LLM và thời gian ra âm thanh đầu tiên của TTS.

## Làm sao để giảm độ trễ?
Có thể giảm stop secs của VAD, chọn model LLM nhỏ và nhanh, giới hạn số token trả lời, dùng TTS streaming và đặt server gần người dùng. Đổi lại, stop secs quá nhỏ sẽ dễ cắt ngang khi người dùng ngập ngừng.

## Barge-in hay ngắt lời là gì?
Barge-in là khả năng người dùng nói chen ngang khi bot đang nói. Khi phát hiện người dùng nói, bot dừng phát âm thanh và lắng nghe câu mới. Trong dự án này bật tắt bằng biến ALLOW INTERRUPTIONS.

## Function calling giúp gì cho voice agent?
Function calling cho phép LLM gọi công cụ như tra cứu tài liệu, kiểm tra đơn hàng hay đặt lịch. Nhờ vậy câu trả lời dựa trên dữ liệu thật thay vì mô hình tự đoán, giảm hiện tượng bịa thông tin.

## Pipecat là gì?
Pipecat là framework mã nguồn mở bằng Python để xây dựng voice agent thời gian thực. Pipecat ghép các thành phần như transport, STT, LLM, TTS thành một pipeline và hỗ trợ nhiều nhà cung cấp dịch vụ khác nhau.

## WebRTC có vai trò gì trong voice agent?
WebRTC là transport đưa âm thanh từ micro của trình duyệt vào agent và đưa âm thanh trả lời trở lại loa. Starter chạy giao diện tại localhost:7860/client bằng SmallWebRTC, không cần server trung gian cho phiên thử nghiệm.

## Knowledge base dùng để làm gì?
Knowledge base là tài liệu nguồn để agent tra cứu trước khi trả lời câu hỏi kiến thức. Trong bài lab, file knowledge/faq.md được phân thành các mục heading cấp hai và tool search_knowledge trả về các mục liên quan.

## Tool search_knowledge hoạt động thế nào?
search_knowledge nhận câu hỏi, chuẩn hoá chữ thường và bỏ dấu tiếng Việt, sau đó xếp hạng các mục trong knowledge base bằng mức độ trùng khớp từ khoá. Chỉ các kết quả đạt KB_MIN_SCORE mới được trả về.

## Vì sao agent phải từ chối câu hỏi ngoài tài liệu?
Agent phải từ chối câu hỏi ngoài tài liệu vì mô hình không được tự bổ sung kiến thức không có trong nguồn đã kiểm chứng. Khi search_knowledge trả về found=false, agent nói chưa có thông tin trong tài liệu và gợi ý người dùng hỏi chủ đề thuộc phạm vi.

## LLM temperature ảnh hưởng thế nào?
LLM temperature điều chỉnh mức độ biến thiên khi tạo câu trả lời. Giá trị thấp, khoảng 0 đến 0.3, giúp câu trả lời ổn định và bám tài liệu hơn; giá trị cao có thể tự nhiên hơn nhưng tăng nguy cơ diễn giải ngoài nguồn.

## ALLOW_INTERRUPTIONS dùng để làm gì?
ALLOW_INTERRUPTIONS quyết định người dùng có thể nói chen khi bot đang phát âm thanh hay không. Khi đặt true, bot dừng để nhận lượt nói mới; khi đặt false, micro được bỏ qua trong lúc bot nói và phiên ổn định hơn trong môi trường nhiều tiếng ồn.
