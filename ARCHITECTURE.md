# Voice Agent Architecture Record

Team cập nhật tài liệu này cùng source. Ghi quyết định kiểm chứng được (số liệu, file, lệnh),
không ghi API key. `voice-agent submission-check` fail nếu còn chữ `TODO`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`ARCHITECTURE.example.md`](docs/examples/ARCHITECTURE.example.md)

## 1. System overview

Mô tả luồng từ âm thanh người dùng đến âm thanh trả lời, gồm transport, VAD, STT, LLM, tool,
TTS và nơi ghi transcript. Sửa sơ đồ nếu bạn thay đổi pipeline.

```text
Mic ─► WebRTC ─► Silero VAD + Smart Turn ─► Deepgram STT ─► LLM ◄──► search_knowledge ◄── knowledge/faq.md
                                                             │
Loa ◄── WebRTC ◄────────────── Cartesia TTS ◄────────────────┘
                                                             └─► logs/transcript-<session>.jsonl
```

Domain: thủ tục cấp hộ chiếu phổ thông trong nước. Người dùng: công dân Việt Nam chuẩn bị làm,
làm lại hoặc báo mất hộ chiếu. Agent trả lời về hồ sơ, lệ phí, thời hạn, nơi nộp, trẻ em và mất hộ
chiếu theo `knowledge/faq.md`. Câu ngoài phạm vi (visa, giấy phép lái xe, giá vé, thời tiết) bị từ chối.

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT | Deepgram `nova-3` | `AGENT_LANGUAGE=vi`, streaming | Có gói miễn phí, hỗ trợ tiếng Việt, nhận dạng streaming |
| LLM | Groq `openai/gpt-oss-20b` (API tương thích OpenAI, `LLM_BASE_URL`) | `LLM_TEMPERATURE=0.3`, `LLM_MAX_TOKENS=1000` (các số đo ở mục 4 và `docs/EVALUATION.md` dùng 300) | Miễn phí, có function calling, không cần sửa code |
| TTS | Cartesia (model mặc định của Pipecat) | giọng tiếng Việt `935a9060-373c-49e4-b078-f4ea6326987a` | Có gói miễn phí và giọng tiếng Việt |
| VAD / turn-taking | Silero VAD + Local Smart Turn v3.2 | `VAD_STOP_SECS=0.2`, `VAD_CONFIDENCE=0.7`, `ALLOW_INTERRUPTIONS=true` | Tự phát hiện lượt nói, không cần bấm nút |
| Knowledge base | 20 mục, nguồn ghi ở đầu `knowledge/faq.md` | `KB_TOP_K=3`, `KB_MIN_SCORE=0.2` | Tìm theo từ khoá, chạy tại máy, không tốn thêm API |

## 3. Grounding và an toàn

- System prompt (`src/voice_agent/prompts.py`) bắt buộc trả lời tiếng Việt, tối đa 3 câu ngắn,
  không markdown, và **phải** gọi `search_knowledge` trước mọi câu hỏi kiến thức.
- Câu chào, cảm ơn, tạm biệt thì không cần gọi tool.
- Tool luôn trả về `found`. Khi `found=false`, bot nói "Xin lỗi, mình chưa có thông tin này trong
  tài liệu." và gợi ý hỏi chủ đề khác. Persona cũng yêu cầu nói chưa có thông tin khi kết quả tìm
  được không trả lời đúng câu hỏi.
- Đây là ràng buộc bằng prompt, không chặn được tuyệt đối: lần chạy đầu bot đã thêm một câu không
  có trong tài liệu.
- Ở lần đánh giá 24 câu, model có lúc không gọi tool và bịa câu trả lời về hộ chiếu gấp.
- Transcript chỉ ghi văn bản hội thoại, không ghi âm thanh. API key được che trong log khởi động.
  `logs/` và `.env` không commit.

## 4. Thí nghiệm tuning

Đo latency = từ lúc ngừng nói đến lúc nghe tiếng đầu tiên của bot (bấm giờ hoặc đọc TTFB
trong log). Mỗi cấu hình hỏi cùng ≥ 5 câu.

| # | Thay đổi so với baseline | Latency TB (s) | Số lần bị cắt lời | Đúng / tổng | Nhận xét |
| --- | --- | ---: | ---: | ---: | --- |
| 0 | Baseline: cấu hình mục 2, `VAD_STOP_SECS=0.2` (phiên `c4290f10`) | 1.62 | 0 | 4 / 5 | Sai lệ phí do mục KB cũ (đã sửa sau phiên này); câu thời hạn thêm một ý ngoài tài liệu |
| 1 | `VAD_STOP_SECS=0.6` (phiên `27ef8e4a`) | 2.45 | 0 | 5 / 5 | Một câu bị smart-turn cho là chưa xong, chờ thêm 3 s (4.40 s); một câu trả lời bị lặp hai lần |
| 2 | `KB_TOP_K=1`, `VAD_STOP_SECS=0.2` (phiên `3eeb4f06`) | 1.46 | 0 | 5 / 5 | Nhanh hơn baseline một chút (5 mẫu, chênh lệch nhỏ); câu hỏi thêm về giấy tờ bị bịa thông tin |
| 3 | `VAD_STOP_SECS=1.0`, `KB_TOP_K=3` (phiên `bfce78fa`) | 3.45 | 0 | 5 / 5 | 2/5 câu bị smart-turn cho là chưa xong, chờ thêm (5.88 s và 4.51 s); câu mất hộ chiếu thêm một ý ngoài tài liệu |

Cách đo latency: lấy từ log terminal, = (lúc bot bắt đầu nói − lúc smart-turn kiểm tra hết lượt lần
đầu) + `VAD_STOP_SECS`. Đây là ước lượng, chưa tính độ trễ phát ở trình duyệt.

Lưu ý khi so sánh:

- Cột "Đúng / tổng" của hàng 0 và 1 dùng hai phiên bản KB khác nhau (mục lệ phí được sửa ở giữa).
- Với `VAD_STOP_SECS=0.6` còn một phiên bị bỏ dở (`1c0e16d6`), không tính vào trung bình: STT nghe
  "mất" thành "một", bot từ chối sau khoảng 5.2 s.
- Với `KB_TOP_K=1`, câu hỏi thứ sáu (ngoài bộ 5 câu) "Làm hộ chiếu cần những giấy tờ gì?" chỉ lấy
  được mục về trẻ em. Bot tự thêm "ảnh 3x4", "mẫu TK01" và "lệ phí", không có trong kết quả tìm
  được. Phiên `8a78dbab` (STT nghe sai, bỏ dở) không tính vào trung bình.

Kết luận cấu hình chốt và trade-off: giữ `VAD_STOP_SECS=0.2`, `KB_TOP_K=3`.

- Tăng `VAD_STOP_SECS` làm latency trung bình tăng (1.62 → 2.45 → 3.45 s), còn số lần bị cắt lời đã
  là 0 ngay ở 0.2 nên không được lợi gì thêm. Phần tăng gồm cả thời gian chờ im lặng và các lần
  smart-turn chờ đủ 3 s.
- `KB_TOP_K=1` chỉ nhanh hơn 0.16 s nhưng model thiếu thông tin và đã tự bịa ở một câu hỏi về giấy tờ.
- Khi chạy đủ 24 câu ở cấu hình chốt (`docs/EVALUATION.md`), 2 câu bị cắt thành hai lượt, nên
  kết quả "0 lần bị cắt" ở trên chỉ đúng với 5 câu ngắn. Cả hai vẫn được trả lời, một câu chỉ đúng
  một phần.
- Hạn chế: mỗi cấu hình chỉ 5 câu, do một người nói, một lần chạy. Smart-turn cũng từng chờ 3 s ở
  0.2 (phiên `3d15373c`), nên chênh lệch nhỏ không đáng tin.

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Đã kiểm tra? |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | Từ chối lịch sự, gợi ý chủ đề khác | Có: câu hỏi visa Nhật (phiên `c4290f10`, `27ef8e4a`) |
| STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn | Đạt một phần: phiên `8a78dbab` bot hỏi lại; phiên `1c0e16d6` bot từ chối |
| Người dùng ngắt lời | Bot dừng nói và nghe câu mới | Có: phiên `3eeb4f06`, bot dừng ngay khi phát hiện tiếng người dùng |
| Provider lỗi 401/429/timeout | Ghi lỗi ra log, người dùng kết nối lại; kiểm tra key bằng `voice-agent check --online` | Chưa kiểm tra |
| Người dùng im lặng lâu | Bot chờ, không tự nói (chưa có xử lý idle) | Chưa kiểm tra |

## 6. Reproducibility

- Python 3.12.10, `pipecat-ai` 1.18.0, Windows 11, Chrome 158, chạy trên `localhost` qua WebRTC.
- Model: Groq `openai/gpt-oss-20b`, Deepgram `nova-3`, Cartesia TTS. Cần ba API key tương ứng.
- Trong `.env`: `LLM_BASE_URL=https://api.groq.com/openai/v1`, `LLM_MODEL=openai/gpt-oss-20b`,
  `OPENAI_API_KEY` chứa key Groq, `STT_PROVIDER=deepgram`, `STT_MODEL=nova-3`,
  `TTS_PROVIDER=cartesia`, `TTS_VOICE` như mục 2.
- Lệnh: `pip install -e ".[dev]"`, `voice-agent check --online`, `voice-agent run`, rồi mở
  <http://localhost:7860/client>.
