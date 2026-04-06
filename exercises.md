# Ngày 1 — Bài Tập & Phản Ánh
## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ  
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:
```bash
python template.py
```
Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature
Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)
> Temperature càng thấp, câu trả lời càng cứng nhắc, nhất quán và giống như đọc từ từ điển. Temperature càng cao, câu văn càng bay bổng, sáng tạo nhưng đôi khi dễ bị lạc đề hoặc ảo giác

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Khoảng 0.0 đến 0.3. Vì chatbot hỗ trợ khách hàng cần sự chính xác, nhất quán và tuân thủ đúng tài liệu của công ty, không được tự ý sáng tạo thông tin sai lệch

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> Dựa vào bảng giá trong code, GPT-4o giá $0.010/1K token, GPT-4o-mini giá $0.0006/1K token. Tỷ lệ đắt hơn là 0.010 / 0.0006 = 16,7 lần

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> Một doanh nghiệp triển khai chatbot tư vấn pháp lý hoặc tài chính cho khách hàng.
> Xây dựng chatbot chăm sóc khách hàng cơ bản cho sàn thương mại điện tử (trả lời FAQ, tra cứu đơn hàng, phản hồi nhanh).

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> Streaming cực kỳ quan trọng đối với các ứng dụng Chatbot tương tác trực tiếp (như ChatGPT, Gemini web), nó giúp người dùng không phải chờ đợi lâu khi model đang sinh câu trả lời dài, mang lại cảm giác thời gian thực. Non-streaming phù hợp hơn cho các tác vụ chạy ngầm (background jobs) như xử lý hàng loạt dữ liệu, dịch tự động toàn bộ file, hoặc trích xuất JSON vào cơ sở dữ liệu, nơi mà ta chỉ quan tâm đến kết quả cuối cùng


## Danh Sách Kiểm Tra Nộp Bài
- [ ] Tất cả tests pass: `pytest tests/ -v`
- [ ] `call_openai` đã triển khai và kiểm thử
- [ ] `call_openai_mini` đã triển khai và kiểm thử
- [ ] `compare_models` đã triển khai và kiểm thử
- [ ] `streaming_chatbot` đã triển khai và kiểm thử
- [ ] `retry_with_backoff` đã triển khai và kiểm thử
- [ ] `batch_compare` đã triển khai và kiểm thử
- [ ] `format_comparison_table` đã triển khai và kiểm thử
- [ ] `exercises.md` đã điền đầy đủ
- [ ] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 
