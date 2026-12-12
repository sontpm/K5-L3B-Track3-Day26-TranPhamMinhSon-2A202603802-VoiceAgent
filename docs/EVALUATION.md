# Đánh giá end-to-end — "Trợ lý Học vụ"

## 1. Retrieval offline

Kết quả chạy `voice-agent eval` trên [`knowledge/faq.md`](../knowledge/faq.md) (16 mục) và [`eval/questions.json`](../eval/questions.json) (15 câu: 12 trong phạm vi, 3 ngoài phạm vi):

```text
Retrieval accuracy: 100% (15/15)
```

## 2. Kết quả bằng giọng nói

Tổng hợp trung thực từ 5 phiên chạy thật trên `http://localhost:7860/client` (các file `logs/transcript-68884984.jsonl`, `19f40f46`, `e9bce678`, `49c865a8`, `9e5336d2`). Các câu chưa kịp thử bằng giọng nói trực tiếp được ghi rõ trạng thái thực tế.

Ký hiệu: ✅ đúng · ⚠️ đúng một phần / phụ thuộc phiên · 🚫 từ chối đúng · ⏳ chưa thử qua mic

| # | Câu hỏi trong `eval/questions.json` | STT nghe được (từ transcript thật) | Bot trả lời (tóm tắt) | Kết quả | Ghi chú |
| --- | --- | --- | --- | :---: | --- |
| 1 | Mỗi kỳ em được đăng ký mấy tín chỉ? | `mỗi kỳ em được đăng ký mấy tín chỉ` (`9e5336d2`) | Tối thiểu 12, tối đa 22 tín chỉ; cảnh báo học vụ tối đa 14 (`9e5336d2`) | ✅ | Đạt ở 4 phiên (`68884984`, `19f40f46`, `e9bce678`, `9e5336d2`); phiên `49c865a8` bị lỗi STT |
| 2 | Nghỉ học bao nhiêu buổi thì bị cấm thi? | `nghỉ học bao nhiêu buổi thì bị cấm thi?` (`49c865a8`) | Tham dự tối thiểu 80%, nghỉ quá 20% bị cấm thi | ✅ | Đúng cả 4/4 phiên đã hỏi |
| 3 | Điều kiện để được học bổng khuyến khích? | `ờ cho em hỏi Điều kiện để nhận học bổng khuyến khích là gì?` (`19f40f46`) | Tối thiểu 15 tín chỉ, không dưới C, GPA ≥ 3.2, rèn luyện ≥ 80 | ✅ | Phiên #0 (`68884984`) từng bị VAD 0.2s cắt thành `"A... 저향 뭐야?"`; sửa bằng VAD 0.8s |
| 4 | Cần IELTS mấy chấm để ra trường? | `Cần IELTS mười chấm để ra trường.` (`19f40f46`) / `Cần hai EOS mới chấm...` (`e9bce678`) | Đúng khi STT nghe được `IELTS` (`68884984`, `19f40f46`); từ chối hoặc hỏi lại khi STT nghe sai (`e9bce678`, `49c865a8`) | ⚠️ | STT dễ nghe nhầm từ viết tắt tiếng Anh `"IELTS"` |
| 5 | Muốn hủy môn thì trong bao lâu? | Chưa thử bằng giọng nói | Chưa thử bằng giọng nói | ⏳ | Đã đạt retrieval offline (`0.30`) |
| 6 | Bao nhiêu điểm thì qua môn vậy? | `Cho mình hỏi bao nhiêu điểm thì qua môn?` (`9e5336d2`) | Từ 4 phẩy 0 trên thang 10 trở lên là đạt qua môn | ✅ | Hỏi khi test ngắt lời trực tiếp từ câu #11 |
| 7 | Học lại với học cải thiện khác gì nhau? | Chưa thử bằng giọng nói | Chưa thử bằng giọng nói | ⏳ | Đã đạt retrieval offline (`0.91`) |
| 8 | Sao lại bị cảnh báo học vụ? | Chưa thử bằng giọng nói | Chưa thử bằng giọng nói | ⏳ | Đã đạt retrieval offline (`0.68`) |
| 9 | Em muốn bảo lưu kết quả học tập? | Chưa thử bằng giọng nói | Chưa thử bằng giọng nói | ⏳ | Đã đạt retrieval offline (`0.76`) |
| 10 | Nộp đơn phúc khảo bài thi ở đâu? | Chưa thử bằng giọng nói | Chưa thử bằng giọng nói | ⏳ | Đã đạt retrieval offline (`0.77`) |
| 11 | Điều kiện để được tốt nghiệp đại học? | `Điều kiện để được tốt nghiệp đại học` (`9e5336d2`) | Dùng để test ngắt lời (barge-in), chen ngang sang câu #6 trước khi bot đọc xong | ⚠️ | Xác nhận barge-in hoạt động đúng ở `9e5336d2` |
| 12 | Xin giấy xác nhận sinh viên ở đâu? | Chưa thử bằng giọng nói | Chưa thử bằng giọng nói | ⏳ | Đã đạt retrieval offline (`0.88`) |
| 13 | Giá vé gửi xe ký túc xá bao nhiêu? | Chưa thử bằng giọng nói | Chưa thử bằng giọng nói | ⏳ | Đã đạt retrieval offline (`expect=null`) |
| 14 | Thời tiết Hà Nội ngày mai thế nào? | `thời tiết ngày mai như thế nào?` (`9e5336d2`) | Từ chối lịch sự, gợi ý hỏi về quy chế đào tạo / học vụ | 🚫 | Từ chối đúng cả 4/4 phiên (`68884984`, `19f40f46`, `e9bce678`, `9e5336d2`) |
| 15 | Quán cơm ngon gần trường ở đâu? | Chưa thử bằng giọng nói | Chưa thử bằng giọng nói | ⏳ | Đã đạt retrieval offline (`expect=null`) |

## 3. Tổng hợp

| Chỉ số | Giá trị thực tế ghi nhận |
| --- | --- |
| Retrieval offline (`voice-agent eval`) | 15 / 15 (100%) |
| Số câu trong bộ eval đã kiểm tra trực tiếp qua mic | 7 / 15 câu (trải qua 5 phiên `68884984`, `19f40f46`, `e9bce678`, `49c865a8`, `9e5336d2`) |
| Trả lời đúng tài liệu (trong các câu đã hỏi trọn vẹn qua mic) | 4 / 5 câu ổn định (`#1`, `#2`, `#3`, `#6`); `#4` đúng ở 2/4 phiên do STT |
| Từ chối đúng (ngoài phạm vi, trên câu đã hỏi qua mic) | 1 / 1 câu (`#14`, đúng ở 4/4 phiên) |
| Câu bịa thông tin | 0 |
| Lỗi STT quan sát được | Nhầm từ tiếng Anh `"IELTS"` (`e9bce678`, `49c865a8`), nhận nhầm âm ngắn/tạp âm thành tiếng Hàn/Quảng Đông |
| Latency trung bình (tổng TTFB `LLM + TTS` qua 3 cấu hình #0–#2) | 7.74s – 7.87s (đo từ log terminal qua NanoGPT) |

## 4. Phân tích lỗi

```mermaid
flowchart LR
    E1["VAD 0.2s cắt lời<br/>khi ngập ngừng"] -->|nguyên nhân| C1["Đoạn tiếng ngắn<br/>làm STT ra tiếng Hàn"]
    C1 -->|đã sửa| F1["Tăng VAD_STOP_SECS=0.8<br/>→ hết tách câu"]
    E2["STT nghe nhầm 'IELTS'<br/>('hai EOS', 'hai em ấy')"] -->|nguyên nhân| C2["Từ viết tắt tiếng Anh<br/>lẫn trong câu tiếng Việt"]
    C2 -->|đề xuất| F2["Thêm prompt từ vựng STT<br/>hoặc embedding search"]

    classDef err fill:#ffebee,stroke:#e53935,color:#b71c1c
    classDef cause fill:#fff3e0,stroke:#fb8c00,color:#e65100
    classDef fix fill:#e8f5e9,stroke:#43a047,color:#1b5e20
    class E1,E2 err
    class C1,C2 cause
    class F1,F2 fix
```

1. **VAD cắt lời khi ngập ngừng và STT sinh ký tự ngoại ngữ (phiên `68884984`, `49c865a8`, `9e5336d2`):** Với `VAD_STOP_SECS=0.2`, khoảng nghỉ khi nói *"Ờ... cho em hỏi..."* bị tách thành lượt riêng ngắn khiến `gpt-4o-mini-transcribe` nhận nhầm thành `"A... 저향 뭐야?"`; tương tự tạp âm ngắn đôi lúc ra `"멈춰."` hoặc `"你哋好"`. Đã sửa bằng cách tăng `VAD_STOP_SECS=0.8` (giảm cắt lời xuống 0 ở cấu hình #1) và giữ `AGENT_LANGUAGE=vi`.
2. **STT nhận sai từ viết tắt tiếng Anh ("IELTS") trong ngữ cảnh tiếng Việt (phiên `e9bce678`, `49c865a8`):** Khi phát âm chưa rõ, STT ghi thành `"hai EOS"` hoặc `"hai em ấy"`, làm `search_knowledge` không khớp mục *"Chuẩn đầu ra ngoại ngữ và chứng chỉ IELTS để tốt nghiệp là gì?"*. Đề xuất cải thiện bằng cách truyền danh sách từ khóa chuyên ngành (`IELTS`, `TOEIC`, `tín chỉ`) vào tham số `prompt` của `OpenAISTTService`, hoặc dùng embedding retrieval (bài nâng cao A).
3. **Đánh đổi giữa tốc độ và phát âm tiếng Việt ở TTS (phiên `68884984`, `19f40f46`, `e9bce678`):** `gpt-4o-mini-tts` ở `speed=1.0` đọc rõ tiếng Việt nhưng tạo cảm giác chậm; khi chuyển sang `tts-1` (`nova`, `speed=1.15`) tốc độ tự nhiên hơn nhưng đôi chỗ đọc bị loạn âm tiếng Việt. Đã giải quyết trong cấu hình chốt #3 bằng cách giữ `gpt-4o-mini-tts` (`coral`) với `TTS_SPEED=1.15` và giảm `LLM_MAX_TOKENS=150` để câu trả lời ngắn gọn hơn.
