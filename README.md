# Day 17 Submission

**Student:** Nguyễn Tiến Huy Hoàng
**Date:** 2026-04-25
**Product idea:** Một trợ lý "AI Sales Qualifier" chuyên biệt cho môi giới BĐS cao cấp, tự động tương tác và chấm điểm khách hàng ngay khi họ vừa để lại thông tin (Lead).

---

## 1. MVP Boundary Sheet

**Riskiest Assumption:**
> Môi giới BĐS cao cấp sẽ tin tưởng giao quyền tương tác với khách hàng ban đầu cho AI và chấp nhận kết quả đánh giá (chấm điểm) của nó thay vì tự mình gọi điện xác minh tất cả.

**In-Scope** (tối đa 3):
- [x] **Tích hợp AI Chatbot cơ bản** vào Zalo/Messenger để tự động gửi lời chào và hỏi 3 câu hỏi sàng lọc (Nhu cầu, Ngân sách, Thời điểm mua) khi có lead mới. — *test giả định: Khách hàng chịu trả lời AI tự nhiên.*
- [x] **Hệ thống chấm điểm Lead (Lead Scoring)** dựa trên câu trả lời, phân loại thành Nóng/Ấm/Lạnh. — *test giả định: Sales thấy giá trị của việc phân loại này chính xác.*
- [x] **Bot thông báo nội bộ (Telegram/Zalo)** bắn trực tiếp thông tin Lead Nóng kèm tóm tắt nhu cầu về cho Sales. — *test giả định: Sales dễ dàng theo dõi và gọi điện ngay từ cảnh báo mà không cần mở một nền tảng phức tạp.*

**Out-of-Scope:**
- Tự động đặt lịch hẹn (Booking) vào Calendar — lý do bỏ: Phức tạp, Sales thường muốn tự chốt lịch trực tiếp qua điện thoại sau khi đã nắm thông tin Lead Nóng.
- Web Dashboard/App quản lý riêng — lý do bỏ: Tốn công build, làm thay đổi thói quen dùng điện thoại/Zalo liên tục của môi giới.
- Gửi tài liệu dự án tự động (Brochure, Bảng giá) — lý do bỏ: Mục tiêu là thu thập thông tin để sàng lọc, việc gửi tài liệu có thể làm khách hàng im lặng không trả lời tiếp.

**Non-Goals:**
- Tạo ra một AI có thể chốt sale thay con người.
- Xây dựng một CRM đầy đủ tính năng.

---

## 2. PRD Skeleton

### Problem Statement
> Môi giới BĐS cao cấp đang lãng phí 70% thời gian vàng ngọc để gọi điện tư vấn cho những tệp dữ liệu quảng cáo (leads) kém chất lượng, dẫn đến bỏ lỡ "thời điểm vàng" để tiếp cận các khách hàng thực sự nét và làm giảm tỷ lệ chuyển đổi.

### Target User
> Cá nhân môi giới Bất động sản phân khúc Cao cấp (Luxury Real Estate Agents), những người chạy quảng cáo số và nhận lượng lead vừa phải (20-50 khách/ngày) nhưng cần độ chất lượng cao.

### User Stories
**Story 1:**
> As a môi giới BĐS cao cấp, I want nhận được thông báo ngay lập tức qua điện thoại kèm tóm tắt nhu cầu và phân loại của một khách hàng "Nóng", so that tôi có thể gọi điện chốt lịch hẹn ưu tiên ngay trong "thời điểm vàng" (5 phút đầu).

**Story 2:**
> As a môi giới BĐS cao cấp, I want xem lại nhanh lịch sử đoạn chat sàng lọc giữa AI và khách hàng, so that tôi biết khách hàng đã quan tâm đến điểm gì nhất (giá, pháp lý, vị trí) để chuẩn bị kịch bản gọi điện cá nhân hóa mà không cần hỏi lại từ đầu.

### AI-Specific

**Model Selection:**
- Model: GPT-4o-mini hoặc Claude 3.5 Haiku.
- Lý do chọn: Cân bằng tốt giữa chi phí (token rẻ) và khả năng xử lý ngôn ngữ tiếng Việt tự nhiên, tốc độ phản hồi siêu tốc (low latency) phù hợp cho việc chat realtime trên Messenger/Zalo.
- Trade-offs chấp nhận: AI có thể không hiểu sâu sắc được các tiếng lóng BĐS quá phức tạp hoặc từ viết tắt vùng miền.
- Trade-offs không chấp nhận: Phản hồi chậm quá 3 giây (làm khách hàng mất kiên nhẫn bỏ đi) hoặc AI bị prompt injection để nói linh tinh.

**Data Requirements:**
- Nguồn: Thông tin dự án cơ bản do Sales cung cấp ban đầu (tên, vị trí, khoảng giá, điểm nổi bật, chính sách vay).
- Owner: Sales (người dùng hệ thống) tự cập nhật.
- Update frequency: Cập nhật thủ công mỗi khi có thay đổi về giỏ hàng hoặc chính sách bán hàng.

**Fallback UX:**
- Chiến lược: **Graceful Handover (Chuyển giao mượt mà)**.
- Trigger: Khi AI không nhận diện được ý định khách hàng (Confidence score < 70%), khách hỏi các vấn đề pháp lý phức tạp vượt context, khách tỏ thái độ khó chịu, hoặc khi khách nói "Cho tôi gặp trực tiếp môi giới".
- Hành động: AI sẽ trả lời: *"Dạ những câu hỏi chuyên sâu này, chuyên viên tư vấn cao cấp của dự án sẽ hỗ trợ anh/chị tốt nhất. Em đã gửi thông tin để chuyên viên liên hệ anh/chị ngay bây giờ ạ."* Đồng thời, hệ thống báo đỏ (Alert khẩn cấp) về Telegram của Sales.
- User options: Sales bấm vào link để trực tiếp take over (tiếp quản) cuộc chat hoặc gọi điện thoại ngay lập tức.

### Success Metrics
- Primary metric: Tỷ lệ cuộc gọi chất lượng (Qualified Call Rate) - số cuộc gọi kéo dài > 3 phút trên tổng số cuộc gọi cho các Lead được báo "Nóng".
- Ngưỡng thành công: > 50% Lead "Nóng" có cuộc gọi chất lượng.
- Timeframe đo lường: 4 tuần sau khi sử dụng.

### Dependencies & Constraints
- Phụ thuộc lớn vào API của Zalo OA và Messenger.
- Ngân sách cho MVP hạn chế, cần tối ưu chi phí vận hành AI.

---

## 3. Hypothesis Table

### Hypothesis 1 (cho tính năng Tương tác & Chấm điểm Lead)
> "Chúng tôi tin rằng **hệ thống AI tự động hỏi và chấm điểm Lead**
> sẽ giúp **môi giới BĐS cao cấp**
> đạt được **sự tập trung thời gian vào top 20% khách hàng tiềm năng nhất**.
> Chúng tôi sẽ biết mình đúng khi thấy **Tỷ lệ cuộc gọi kéo dài trên 3 phút (Qualified Call Rate)** đạt **> 50%** trong **4 tuần đầu sử dụng**."

Riskiest assumption: Khách hàng cao cấp sẵn sàng chat với AI và cung cấp thông tin tài chính/nhu cầu thật sự thay vì im lặng.
Cách test cheapest: Dùng tài khoản cá nhân, giả làm bot (Wizard of Oz) hoặc dùng công cụ Automation đơn giản (như Chatfuel/Zapier) chat theo kịch bản với 50 leads mới đầu tiên để xem tỷ lệ phản hồi trước khi lập trình AI thực sự.

---

## 4. PMF Scorecard

**Aha Moment:**
> Khi Sales mở điện thoại, thấy tin nhắn từ Bot báo: *"Có 1 Lead Nóng: Khách quan tâm Biệt thự, ngân sách 30 tỷ, sẵn sàng xem nhà cuối tuần"*, gọi điện cho khách ngay lập tức và khách hàng phản hồi vô cùng tích cực vì Sales đã nắm rõ nhu cầu của họ.

**Actionable Metric:**
> Tỷ lệ chốt hẹn thành công (Meetings Booked Rate) tính trên nhóm Lead được AI phân loại là "Nóng".

**PMF Method:**
> Sean Ellis Test
> Ngưỡng thành công: > 40% người dùng trả lời "Very disappointed" (Rất thất vọng) nếu bị tước đi quyền sử dụng công cụ AI này.

**Vanity Metrics tôi sẽ không dùng để tự lừa:**
- Tổng số lượng tin nhắn AI đã gửi thành công.
- Số lượng khách hàng ấn vào nút "Bắt đầu" (Get Started) trên quảng cáo.

---

## 5. AI Critique Log

**Điểm AI chỉ ra:**
1. **[Scope Creep]** In-Scope ban đầu có thể chứa một "Web Dashboard" để quản lý Lead. AI chỉ ra rằng việc bắt Sales phải mở thêm một nền tảng Web là đi ngược lại hành vi (thường dùng Zalo/Điện thoại) và tốn thời gian build.
   - Action: **Accept**
   - Lý do: Chuyển hoàn toàn In-Scope 3 thành "Nhận thông báo qua Telegram/Zalo Bot" thay vì Web Dashboard.

2. **[AI Fallback Holes]** AI chỉ ra rằng chưa có biện pháp xử lý khi khách hàng dùng tiếng lóng BĐS, ngôn ngữ cộc lốc hoặc mất kiên nhẫn.
   - Action: **Accept**
   - Lý do: Bổ sung thêm trigger cho Fallback UX là "nhận diện thái độ tiêu cực" hoặc "yêu cầu gặp người thật" để Graceful Handover ngay.

3. **[Vanity Metric Trap]** "Thời gian phản hồi khách hàng" có thể là vanity metric vì trả lời nhanh nhưng sai trọng tâm sẽ mất khách.
   - Action: **Accept**
   - Lý do: Chuyển metric cốt lõi sang "Qualified Call Rate" (Tỷ lệ cuộc gọi chất lượng > 3 phút) để chứng minh AI đã sàng lọc đúng người.

**Thay đổi lớn nhất giữa Version A và Version B:**
> Thu hẹp tối đa MVP (bỏ Web Dashboard, tập trung vào Notification Bot) và siết chặt chiến lược Fallback UX (Graceful Handover) vì nhận ra môi giới cao cấp rất sợ mất deal do AI "lỡ lời" với khách VIP.

---

## 6. Self-assessment

Mắt xích nào trong [MVP Boundary → PRD → Hypothesis → PMF] bạn đang yếu nhất?
> **Phần Fallback UX.** Bất động sản cao cấp là ngành dịch vụ khách hàng cực kỳ nhạy cảm. Việc cân chỉnh "độ nhạy" để AI biết khi nào nên tiếp tục khai thác thông tin, và khi nào nên dừng lại, xin lỗi và chuyển ngay cho người thật là rất mong manh. Nếu AI quá cứng nhắc sẽ giống bot cũ, nếu AI quá lấn lướt sẽ làm khách VIP bực mình.

Open questions bạn muốn giải đáp tiếp:
1. Thiết kế Prompt (System Instruction) như thế nào để AI có thể hỏi về Ngân sách một cách tinh tế mà không gây phản cảm?
2. Có nên cho khách hàng biết ngay từ đầu họ đang chat với Trợ lý AI (Expectation Management), hay để AI đóng vai "Trợ lý trực tuyến của anh [Tên Sales]"?
