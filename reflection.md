# Reflection – Hackathon MedReminder
**Role**: Product Manager  
**Ngày**: 2026-04-09

---

## 1. Role cụ thể trong nhóm

**Product Manager** – người định nghĩa bài toán, xác định phạm vi MVP, và đảm bảo cả nhóm build đúng thứ cần build, không chỉ build thứ dễ build.

Cụ thể hơn: tôi là người quyết định *cắt* feature nào ra khỏi MVP khi thời gian cạn (ví dụ: multi-user profile, widget màn hình chính), giữ nhóm tập trung vào 4 tính năng P0 thay vì bị phân tán. Tôi không viết code, nhưng tôi là người đầu tiên bị hỏi "tại sao làm cái này?" và phải trả lời được.

---

## 2. Phần phụ trách cụ thể

**Đóng góp 1 – Viết PRD (Product Requirements Document)**  
Output: file `PRD_MedReminder.md` với đầy đủ 13 mục – từ mô tả sản phẩm, phân tích đối thủ, kiến trúc hệ thống, thiết kế UI, yêu cầu kỹ thuật, bảo mật, roadmap đến KPIs. Đây là tài liệu nhóm dùng làm "source of truth" khi có conflict về tính năng.

**Đóng góp 2 – Vẽ Flowchart toàn bộ user journey**  
Output: file `FLOWCHART_MedReminder.md` với 7 luồng người dùng chi tiết (luồng chính, quét đơn thuốc, nhắc nhở, chatbot, cài đặt, AI xử lý, xác nhận uống thuốc). Flowchart này trực tiếp được dev dùng để implement màn hình CrossCheck và logic AlarmService với attempt_counter.

**Đóng góp 3 – Xác định priority P0/P1/P2/P3 cho toàn bộ feature list**  
Output: bảng feature matrix trong PRD (mục 3.1 và 3.2) với 12 tính năng được gán mức ưu tiên rõ ràng. Quyết định này giúp nhóm ship MVP đúng hạn mà không bị scope creep.

---

## 3. SPEC phần nào mạnh nhất, phần nào yếu nhất?

**Mạnh nhất: Phần 5 – Kiến trúc hệ thống và Phần 3 – Tính năng**  
Hai phần này cụ thể, có phân layer rõ ràng (UI → Services → AI Core → External), feature được chia P0–P3 với lý do. Dev có thể đọc và build mà không cần hỏi lại nhiều. Flowchart bổ sung cho PRD rất tốt – đặc biệt luồng AlarmService với snooze/attempt logic được viết đến mức pseudo-code.

**Yếu nhất: Phần 10 – KPIs**  
Các chỉ số như "100,000 lượt tải trong 6 tháng" hoặc "giảm tái nhập viện > 20%" được đặt ra nhưng không có baseline, không có phương pháp đo lường, và không thực tế với một MVP hackathon. Đây là KPI "để điền cho đủ mục" chứ không phải KPI có thể track được. Nếu có thêm thời gian, tôi sẽ thay bằng các chỉ số đo được ngay từ tuần đầu: tỷ lệ AI đọc đơn thuốc thành công, thời gian từ lúc quét đến lúc lịch được tạo, số lần người dùng phải chỉnh sửa thủ công sau khi AI trích xuất.

---

## 4. Đóng góp cụ thể khác (ngoài mục 2)

**Test prompt cho AI đọc đơn thuốc**: Tôi tự chụp 6–8 ảnh đơn thuốc thật (bao gồm đơn viết tay, đơn in mờ, đơn bị che khuất một phần) để kiểm tra độ ổn định của prompt extraction. Phát hiện ra rằng AI hay bỏ sót trường "số ngày dùng thuốc" khi bác sĩ viết tắt kiểu "x5n" – báo lại cho dev để thêm few-shot example vào system prompt.

**Làm trọng tài scope khi có conflict**: Ở giữa hackathon, dev muốn thêm tính năng "ảnh đơn thuốc lưu vào gallery" vì "dễ làm". Tôi từ chối với lý do cụ thể: tính năng này liên quan đến quyền bộ nhớ ngoài, có rủi ro privacy với ảnh y tế, và không nằm trong P0–P1. Tiết kiệm được khoảng 2–3 giờ build.

**Viết nội dung cho màn hình CrossCheck**: Draft các label, placeholder text, và warning message ("⚠️ BẮT BUỘC xác nhận trước khi lưu") để đảm bảo UX đúng với ngữ cảnh y tế – không để dev tự điền string mặc định.

---

## 5. 1 điều học được trong hackathon mà trước đó chưa biết

Trước hackathon tôi nghĩ PM chỉ cần viết PRD rồi "quản lý" nhóm. Trong thực tế hackathon, tôi học được rằng **flowchart có giá trị kỹ thuật trực tiếp hơn PRD trong môi trường tốc độ cao**.

Dev không đọc PRD 13 mục khi đang code. Họ nhìn vào flowchart để biết "sau bước này đi đâu", "nếu AI fail thì fallback như thế nào". Luồng AlarmService trong FLOWCHART (với logic attempt_counter, snooze timing, và điều kiện MISSED) được implement gần như 1-1 từ sơ đồ. Trong khi đó, nhiều đoạn trong PRD (đặc biệt phần KPI và business model) không được tham chiếu lần nào trong suốt quá trình build. Bài học: với hackathon, PM nên dành nhiều thời gian hơn cho spec hành vi (behavioral spec) và ít hơn cho business case.

---

## 6. Nếu làm lại, đổi gì?

**Đổi 1 – Viết acceptance criteria cho từng tính năng P0 ngay từ đầu, không phải sau**  
Trong hackathon này, tôi viết PRD mô tả tính năng nhưng không định nghĩa "done" là gì. Kết quả là tính năng "Đọc đơn thuốc bằng AI" được coi là xong khi API trả về JSON – nhưng không ai kiểm tra trường hợp đơn thuốc tiếng Anh, đơn có ký hiệu đặc biệt, hoặc ảnh chụp nghiêng. Nếu làm lại, với mỗi P0 feature tôi sẽ viết 3 dòng: happy path, error case, và edge case – trước khi dev bắt tay vào.

**Đổi 2 – Dùng shared doc thay vì file markdown tĩnh cho PRD**  
PRD và Flowchart là file .md trên máy tôi, mỗi lần cập nhật phải gửi lại. Có ít nhất 2 lần dev build theo phiên bản cũ. Nếu làm lại, tôi sẽ dùng Notion hoặc Google Doc có version history ngay từ đầu, và đặt link vào README của repo.

---

## 7. AI (trong sản phẩm) giúp gì? AI sai/mislead ở đâu?

**AI giúp được:**

- **OCR + trích xuất đơn thuốc (GPT-4o-mini qua LangGraph)**: Đây là tính năng cốt lõi và AI thực sự làm được việc – với đơn thuốc in rõ, chuẩn format, AI trích xuất đúng tên thuốc, liều lượng, tần suất trong vòng dưới 5 giây. Nhờ đó người dùng không cần nhập tay, giảm friction đáng kể so với các app nhắc thuốc truyền thống.
- **Chatbot phân loại triệu chứng**: AI giúp người dùng mô tả triệu chứng bằng ngôn ngữ tự nhiên và nhận về phân loại mức độ (nhẹ / cần theo dõi / cần đến viện ngay). Tính năng này giải quyết được bài toán thực: người dùng thường không biết triệu chứng của mình có nghiêm trọng không, và AI cho họ định hướng ban đầu mà không cần gặp bác sĩ ngay.
- **Fallback về nhập tay khi AI thất bại**: Luồng thiết kế có xử lý graceful degradation – nếu AI đọc sai hoặc thiếu thông tin, hệ thống chuyển sang CrossCheck Screen để người dùng sửa tay. Đây là quyết định đúng đắn vì bối cảnh y tế không cho phép AI sai mà không có người kiểm tra.

**AI sai/mislead:**

- **Bỏ sót trường "số ngày dùng thuốc" với cách viết tắt của bác sĩ Việt Nam**: AI trích xuất tốt với đơn in chuẩn, nhưng khi bác sĩ viết tay kiểu "x5n" (dùng 5 ngày) hay "s/sáng" (uống buổi sáng), model thường trả về null hoặc nhầm sang trường khác. Người dùng phải sửa tay nhiều hơn kỳ vọng – làm giảm giá trị của tính năng AI scan.
- **Chatbot phân loại triệu chứng thiếu guardrail y tế**: Trong quá trình test, khi người dùng mô tả triệu chứng mơ hồ ("hơi mệt, đau đầu nhẹ"), AI đôi khi trả lời theo hướng reassuring quá mức ("có thể chỉ do mệt mỏi, không cần lo lắng") thay vì khuyên theo dõi thêm. Trong bối cảnh y tế, AI mislead theo hướng "an toàn giả" còn nguy hiểm hơn là không trả lời. Đây là điểm PRD chưa đặt ra yêu cầu rõ về tone và safety threshold cho chatbot.
- **Độ tin cậy của AI chưa được hiển thị cho người dùng**: AI extract đơn thuốc nhưng không trả về confidence score hay dấu hiệu nào để người dùng biết kết quả nào cần kiểm tra kỹ hơn. Người dùng có xu hướng tin vào output AI mà bấm "xác nhận" nhanh mà không đọc kỹ – đúng với rủi ro đã nêu trong PRD mục 11 ("AI đọc sai đơn thuốc") nhưng giải pháp hiện tại chỉ là "bắt buộc xác nhận" chứ chưa giúp người dùng biết *chỗ nào* cần xác nhận kỹ hơn.
