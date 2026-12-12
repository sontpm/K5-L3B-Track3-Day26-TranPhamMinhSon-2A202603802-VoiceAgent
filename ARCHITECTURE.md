# Voice Agent Architecture Record — "Trợ lý Học vụ"

## 1. System overview

**Domain:** Trợ lý Quy chế học vụ & Đào tạo đại học (`Trợ lý Học vụ`).
**Người dùng mục tiêu:** Sinh viên đại học cần hỏi nhanh bằng giọng nói tiếng Việt về quy chế đào tạo, đăng ký học phần, điều kiện dự thi, học bổng, học phí và tốt nghiệp.
**Phạm vi:** 16 chủ đề quy chế học vụ trong [`knowledge/faq.md`](knowledge/faq.md). Các câu hỏi ngoài phạm vi (thời tiết, gửi xe ký túc xá, quán ăn…) được từ chối lịch sự và gợi ý quay lại chủ đề đào tạo.

```mermaid
flowchart LR
    U(["🧑 Sinh viên"]) -->|giọng nói| T1["WebRTC"]
    T1 --> VAD["Silero VAD<br/>stop 0.8s"]
    VAD --> STT["OpenAI STT (NanoGPT)<br/>gpt-4o-mini-transcribe · vi"]
    STT --> LLM["OpenAI LLM (NanoGPT)<br/>gpt-4.1-mini · temp 0.2"]
    LLM <-->|search_knowledge| KB[("📚 knowledge/faq.md<br/>16 mục")]
    LLM --> TTS["OpenAI TTS (NanoGPT)<br/>gpt-4o-mini-tts · coral · 1.15x"]
    TTS --> T2["WebRTC"] -->|giọng nói| U
    LLM -.-> LOG[("📝 logs/transcript-*.jsonl")]

    classDef io fill:#e3f2fd,stroke:#1e88e5,color:#0d47a1
    classDef ai fill:#ede7f6,stroke:#5e35b1,color:#311b92
    classDef data fill:#fff8e1,stroke:#f9a825,color:#5d4037
    class T1,T2 io
    class VAD,STT,LLM,TTS ai
    class KB,LOG data
```

Mở rộng tương thích trong [`src/voice_agent/config.py`](src/voice_agent/config.py) và [`src/voice_agent/services.py`](src/voice_agent/services.py): bổ sung `STT_BASE_URL` và `TTS_BASE_URL` (tùy chọn) để toàn bộ pipeline STT/LLM/TTS chạy qua endpoint tương thích OpenAI (`https://api.nano-gpt.com/api/v1`) bằng `OpenAITTSService` (`/audio/speech`), đồng thời giữ nguyên hành vi mặc định khi để trống.

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT | OpenAI-compatible `gpt-4o-mini-transcribe` (`STT_BASE_URL` NanoGPT) | `AGENT_LANGUAGE=vi` | Nhận dạng tiếng Việt tốt qua endpoint NanoGPT |
| LLM | OpenAI-compatible `gpt-4.1-mini` (`LLM_BASE_URL` NanoGPT) | `temperature=0.2`, `max_tokens=150` | Hỗ trợ function calling ổn định; temperature thấp và giới hạn 150 token giúp bám tài liệu và trả lời ngắn gọn |
| TTS | OpenAI-compatible `gpt-4o-mini-tts` (`TTS_BASE_URL` NanoGPT) | `voice=coral`, `speed=1.15`, `instructions="Đọc bằng tiếng Việt rõ ràng, liền mạch, tự nhiên."` | Phát âm tiếng Việt rõ và ổn định hơn `tts-1`; tốc độ `1.15` khắc phục cảm giác đọc chậm ở `1.0` |
| VAD / turn-taking | Silero VAD | `VAD_STOP_SECS=0.8`, `VAD_CONFIDENCE=0.7`, `ALLOW_INTERRUPTIONS=true` | Tăng từ `0.2s` lên `0.8s` giúp hết lỗi cắt lời khi người dùng ngập ngừng; vẫn hỗ trợ ngắt lời (barge-in) khi dùng tai nghe |
| Knowledge base | 16 mục quy chế học vụ (`knowledge/faq.md`) | `KB_TOP_K=2`, `KB_MIN_SCORE=0.2` | Top 2 đủ ngữ cảnh cho câu trả lời 1–3 câu, giữ prompt gọn hơn |

## 3. Grounding và an toàn

- System prompt trong [`src/voice_agent/prompts.py`](src/voice_agent/prompts.py) bắt buộc LLM gọi tool `search_knowledge` cho mọi câu hỏi kiến thức, chỉ sử dụng nội dung trả về từ tool, trả lời ngắn gọn bằng văn nói (không dùng markdown hay emoji).
- Khi `search_knowledge` trả về `found=false` (điểm khớp < `KB_MIN_SCORE=0.2`), bot từ chối lịch sự và gợi ý người dùng hỏi về quy chế đào tạo hoặc học vụ, không tự suy đoán.
- An toàn dữ liệu: API key lưu trong `.env` (được liệt kê trong `.gitignore`, không commit lên repo); `logs/*` cũng được ignore; transcript JSONL chỉ lưu text hội thoại, không ghi âm thanh hay secret.

## 4. Thí nghiệm tuning

Đo thực tế trên NanoGPT (`https://api.nano-gpt.com/api/v1`) qua cùng bộ 5 câu hỏi (4 câu trong tài liệu gồm câu ngập ngừng ở lượt #3 + 1 câu ngoài tài liệu về thời tiết). Với cấu hình #0–#2, độ trễ được tính bằng tổng TTFB của `OpenAILLMService` + `OpenAITTSService` trong log terminal của từng lượt hỏi đáp.

| # | Thay đổi so với baseline | Latency TB (TTFB LLM+TTS, s) | Số lần bị cắt lời | Đúng / tổng | Nhận xét |
| --- | --- | ---: | ---: | ---: | --- |
| 0 | Baseline (`VAD_STOP_SECS=0.2`, `gpt-4o-mini-tts` `coral` `speed=1.0`, `max_tokens=300`, `temp=0.3`, `KB_TOP_K=3`, phiên `68884984`) | 7.74 | 1 | 5/5 | Cắt lời ở câu 3 khi ngập ngừng làm STT nhận nhầm tiếng Hàn (`"A... 저향 뭐야?"`); giọng đọc hơi chậm và ngắt nhịp |
| 1 | Tăng `VAD_STOP_SECS=0.8` (phiên `19f40f46`) | 7.87 | 0 | 5/5 | Hết cắt lời hoàn toàn, câu 3 ngập ngừng nhận trọn tiếng Việt; TTS trung bình 4.56s và vẫn đọc chậm |
| 2 | Đổi TTS sang `tts-1`, `voice=nova`, `speed=1.15`, bỏ `TTS_INSTRUCTIONS` (phiên `e9bce678`) | 7.78 | 1 | 4/5 | Tốc độ `1.15` vừa tai nhưng `tts-1` đọc tiếng Việt kém ổn định (loạn âm); câu 4 STT nghe nhầm `"IELTS"` thành `"hai EOS"` |
| 3 | Chốt: `VAD_STOP_SECS=0.8` + quay lại `gpt-4o-mini-tts` (`coral`) với `TTS_SPEED=1.15` + `LLM_MAX_TOKENS=150`, `LLM_TEMPERATURE=0.2`, `KB_TOP_K=2` (phiên `49c865a8`, `9e5336d2`) | Chưa thu thập bảng TTFB riêng | 0 | Đạt 3/3 tình huống demo | Kiểm chứng qua 2 phiên thực tế & video demo: tiếng Việt rõ, tốc độ vừa tai, barge-in hoạt động tức thì khi chen ngang |

**Kết luận cấu hình chốt và trade-off:** Chọn cấu hình **#3**. Đổi `VAD_STOP_SECS` từ `0.2` lên `0.8` chỉ tăng độ trễ tổng ~0.13s (từ `7.74s` lên `7.87s` ở cấu hình #1) nhưng loại bỏ lỗi cắt lời khi người dùng ngập ngừng. Về TTS, dù `tts-1` nhẹ hơn, `gpt-4o-mini-tts` (`coral`) ở tốc độ `1.15` cho chất lượng phát âm tiếng Việt rõ ràng hơn hẳn, kết hợp `LLM_MAX_TOKENS=150` giúp câu trả lời súc tích hơn khi phát qua loa.

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Đã kiểm tra? |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | Từ chối lịch sự, gợi ý chủ đề đào tạo/học vụ | ✅ Kiểm tra câu thời tiết ở cả 4 phiên (`68884984`, `19f40f46`, `e9bce678`, `9e5336d2`) và 3 câu ngoài phạm vi trong `eval` |
| STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn để làm rõ | ✅ Phiên `49c865a8`: STT nghe nhầm `"Cần hai em ấy chấm để ra trường."`, bot chủ động hỏi lại |
| Người dùng ngắt lời | Bot dừng câu đang nói và xử lý câu hỏi mới | ✅ Phiên `9e5336d2` và video demo: chen ngang khi bot đang trả lời điều kiện tốt nghiệp sang câu điểm qua môn |
| Provider lỗi 401/429/timeout | Phát hiện sớm trước khi chạy hoặc báo lỗi trong log | ✅ `voice-agent check --online` kiểm tra kết nối và key trước khi khởi động |
| Người dùng im lặng lâu | Bot chờ im lặng, không tự phát lời | ✅ Quan sát thực tế giữa các lượt (có thể mở rộng thêm nhắc im lặng bằng `on_user_turn_idle`) |

## 6. Reproducibility

- **Môi trường:** Python 3.13.5 · `pipecat-ai` 1.18.0 · Windows 11 (PowerShell) · endpoint NanoGPT (`https://api.nano-gpt.com/api/v1`).
- **Kiểm tra offline và kết nối:**
  - `ruff check .`
  - `pytest -q`
  - `voice-agent eval`
  - `voice-agent check --online`
- **Chạy voice agent:** `voice-agent run` rồi mở `http://localhost:7860/client` trên Chrome/Edge với tai nghe.
- **Tham số chốt trong `.env`:** `LLM_MODEL=gpt-4.1-mini`, `LLM_TEMPERATURE=0.2`, `LLM_MAX_TOKENS=150`, `KB_TOP_K=2`, `KB_MIN_SCORE=0.2`, `STT_MODEL=gpt-4o-mini-transcribe`, `TTS_MODEL=gpt-4o-mini-tts`, `TTS_VOICE=coral`, `TTS_SPEED=1.15`, `VAD_STOP_SECS=0.8`, `VAD_CONFIDENCE=0.7`, `ALLOW_INTERRUPTIONS=true`.
