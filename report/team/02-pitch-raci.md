# Bài 2 · Pitch kết luận trước và RACI

## Stakeholder chính

- Người / vai trò: **Quản trị viên / Phòng đào tạo** — quản lý tài khoản, kỳ thực tập, quy định và phê duyệt công nhận tín chỉ.
- Mối lo chính: AI trả lời hoặc trích dẫn sai quy chế có thể khiến sinh viên làm sai hạn/điều kiện và phòng đào tạo công nhận tín chỉ sai; thêm vào đó là rủi ro lộ dữ liệu sinh viên – doanh nghiệp.

## Pitch của nhóm · tối đa nửa trang

- **Kết luận / đề xuất:** Đề nghị phòng đào tạo duyệt pilot 4 tuần với 5 người dùng thật (3 sinh viên, 1 giảng viên, 1 quản trị viên), chỉ bật trợ lý chính sách và luồng HITL. AI không có quyền duyệt hồ sơ hay công nhận tín chỉ; mọi quyết định do giảng viên/quản trị viên bấm.
- **Lý do:** Hệ thống đã có ba lớp chặn: state machine không có cạnh nào cho agent (thử 188/188 lần agent đi qua 47 cạnh của 7 state machine đều bị chặn), câu trả lời phải trích dẫn văn bản còn hiệu lực và qua bước verify, PII bị che trước khi gọi LLM. Pilot nhỏ, có tiêu chí dừng nên rủi ro kiểm soát được.
- **Bằng chứng:** Eval dự án trên 66 câu × 3 lần: pass@1 **80,3%**, trích dẫn đúng điều khoản **90,5%**, **0** câu cam kết kết quả, **0** lần gọi tool ghi, groundedness 4,74/5. Điểm yếu đã biết: nhãn từ chối đúng 72,6% và 3/198 lần lộ marker; pilot đo lại bằng 30 câu vàng, dừng nếu dưới ngưỡng. Nguồn: `docs/evaluation/01-evaluation-metrics.md`, `02-guardrails-safety.md` của P-089.
- **Việc cần quyết định:** Phòng đào tạo duyệt phạm vi 5 tài khoản, tiêu chí dừng và lịch pilot trước thứ Sáu tuần này; cuối pilot, giáo viên FPT quyết định có dùng chính thức hay không.

**Phản biện có khả năng gặp:** "Nếu trợ lý trả lời sai quy chế khiến sinh viên làm sai hạn hoặc hiểu sai điều kiện tín chỉ thì sao?"

**Câu trả lời:** Hệ thống chỉ truy xuất văn bản còn hiệu lực; câu trả lời phải có trích dẫn đúng đoạn đã đọc và số liệu phải có trong nguồn; nếu không có căn cứ, trợ lý trả "không tìm thấy" thay vì suy đoán. Agent không có quyền duyệt, không được cam kết kết quả, mọi quyết định vẫn do giảng viên/quản trị viên duyệt và ghi audit. Pilot dừng trong 24 giờ nếu có câu sai nghiêm trọng hoặc sự cố PII; câu hỏi sai được đưa vào bộ eval.

## RACI · 6 dòng

R: thực hiện · A: chịu trách nhiệm cuối · C: tham vấn trước khi làm · I: thông báo sau khi có kết quả. Mỗi dòng đúng một A, ít nhất một R; AI không là A.

| Công việc / quyết định | R | A | C | I |
| --- | --- | --- | --- | --- |
| Chuẩn bị phạm vi và tiêu chí dừng pilot | Bách (PM) | Bách (Trưởng nhóm) | Quản trị viên, Giảng viên | Giáo viên FPT |
| Duyệt phạm vi, tiêu chí dừng, lịch pilot và cấp 5 tài khoản | Bách (trình duyệt) | Quản trị viên (duyệt) | IT, Giảng viên | Giáo viên FPT |
| Kiểm thử 30 câu vàng và trợ lý chính sách | Đăng (Kỹ sư AI) | Bách (Trưởng nhóm) | Giảng viên | Quản trị viên |
| Chuẩn bị hồ sơ điều kiện tín chỉ | Hiệp (Data/QA) | Bách (Trưởng nhóm) | Giảng viên, Quản trị viên | Sinh viên |
| Tạm dừng hệ thống khi có sự cố AI/PII | Đăng (Kỹ sư AI) | Bách (Trưởng nhóm) | IT, Quản trị viên | Giảng viên, sinh viên |
| Xin quyết định dùng chính thức | Bách (chuẩn bị hồ sơ) | Giáo viên FPT | Quản trị viên, Giảng viên, IT | Sinh viên, doanh nghiệp |

**Ghi chú phân vai:** Việc nội bộ (chuẩn bị phạm vi, kiểm thử, hồ sơ, tạm dừng) có R và A trong team. Stakeholder chỉ là A ở quyết định thuộc thẩm quyền: quản trị viên duyệt pilot/cấp tài khoản, giáo viên FPT quyết định dùng chính thức. C là người được hỏi trước khi làm; I là người được báo sau khi có kết quả.

**Cần xác nhận trước khi gửi:** quản trị viên và giáo viên FPT phải xác nhận vai trò A ở hai dòng quyết định; nếu chưa xác nhận, đây mới là đề xuất phân vai.

Pitch cá nhân 3 câu cho stakeholder khác được làm trong buổi: [phiếu nháp](../working/02-pitch-ca-nhan.md).
