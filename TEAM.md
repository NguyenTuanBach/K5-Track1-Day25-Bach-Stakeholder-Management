# Thông tin nhóm

- Tên nhóm: NhomBDH
- Trưởng nhóm và tài khoản GitHub: Nguyễn Tuấn Bách — NguyenTuanBach
- Tên dự án, mô tả ngắn và giai đoạn hiện tại: **InternFlow (VIN-15)** — cổng hỗ trợ thực tập bằng AI cho sinh viên, giảng viên và quản trị viên/phòng đào tạo. AI trả lời chính sách có trích dẫn, đọc giấy tờ và giám sát rủi ro; mọi quyết định duyệt hồ sơ, ngoại lệ, công nhận tín chỉ đều qua người thật (HITL). Giai đoạn gần production: đã có 3 service BE/FE/agent và bộ eval 66 câu; pilot 5 người dùng thật chưa chạy, URL production còn placeholder.
- Link repo chung của nhóm: https://github.com/NguyenTuanBach/K5-Track1-Day25-Bach-Stakeholder-Management
- Repo dự án: https://github.com/AI20K-Build-Phase-Cohort-5/P-089 (nhánh đang làm: `feature/resource-hub-library-landing`)

## Thành viên

| STT | Họ và tên | MSSV | Vai trò | Phân công |
| ---: | --- | --- | --- | --- |
| 1 | Nguyễn Tuấn Bách | 2A202603596 | Trưởng nhóm / PM | Điều phối chung; đọc tài liệu P-089 để lấy bối cảnh; viết Bài 2 (mối lo, pitch, phản biện, RACI); rà Bài 1 và Bài 4; chốt commit cuối. |
| 2 | Vũ Đình Đăng | 2A202602946 | Kỹ sư AI | Đối chiếu kiến trúc 3 service và luồng agent; viết Bài 3; kiểm tra số eval 80,3/90,5/72,6; góp ý phản biện Bài 2. |
| 3 | Vũ Tuấn Hiệp | 2A202502527 | Kỹ sư dữ liệu & QA | Kiểm tra số liệu eval/pilot và RACI; viết Bài 4; rà ma trận Bài 1; tổng hợp phiếu điểm cá nhân. |

## Sử dụng AI

| Công cụ | Dùng vào việc gì | Nhóm đã kiểm tra thế nào |
| --- | --- | --- |
| opencode, ChatGPT, Claude | Gợi ý bố cục bốn bài, rà ngôn ngữ, kiểm tra chéo RACI và các mục còn thiếu so với RUBRIC; hỗ trợ đọc/đối chiếu tài liệu dài của P-089. | Nhóm đối chiếu từng mục với [RUBRIC.md](RUBRIC.md), mở lại file gốc trong `P-089/docs` để kiểm tra số liệu, bỏ nội dung không khớp dự án và tự viết lại câu chữ; không dùng số liệu do AI sinh. |

## INDIVIDUAL · Đóng góp cá nhân

### NguyenTuanBach-2A202603596

- Công việc đã làm và phần bài phụ trách: Trưởng nhóm, điều phối tiến độ; đọc `problem-statement`, `logic-chuc-nang`, `nghiep-vu-thuc-tap` và các báo cáo eval của P-089; chủ trì Bài 2 (chọn stakeholder chính, viết pitch kết luận trước, phản biện, bảng RACI); rà soát Bài 1, Bài 4 và TEAM.md.
- Bằng chứng đóng góp: [Bài 2](report/team/02-pitch-raci.md), [pitch cá nhân](report/working/02-pitch-ca-nhan.md), [TEAM.md](TEAM.md).
- Điều đã học hoặc cách áp dụng vào dự án: Pitch phải nêu đề xuất ở câu đầu và tách người chuẩn bị hồ sơ khỏi người có thẩm quyền quyết định; áp dụng vào dòng "Xin quyết định dùng chính thức" của RACI.

### VuDinhDang-2A202602946

- Công việc đã làm và phần bài phụ trách: Đối chiếu kiến trúc thật của P-089 (backend FastAPI, `agent-api`, FE Next.js sau Caddy, Postgres Supabase) để chọn kiến trúc kết hợp và Platform team; viết Bài 3, sơ đồ Mermaid và thứ tự bổ sung ba vị trí; góp ý câu trả lời phản biện.
- Bằng chứng đóng góp: [Bài 3](report/team/03-ai-team.md), phần sơ đồ Mermaid và bảng vai trò.
- Điều đã học hoặc cách áp dụng vào dự án: Nền tảng AI dùng chung phù hợp giai đoạn pilot nhưng thiếu người xác nhận nghiệp vụ là nút chặn; vì vậy cố vấn nghiệp vụ được xếp ưu tiên số một.

### VuTuanHiep-2A202502527

- Công việc đã làm và phần bài phụ trách: Kiểm tra số liệu eval/pass@1/trích dẫn/nhãn từ chối và trạng thái pilot; chấm điểm Team Health cá nhân, tổng hợp khoảng thấp–cao và viết kế hoạch 30 ngày; rà ma trận Bài 1 và tính nhất quán của RACI.
- Bằng chứng đóng góp: [Bài 4](report/team/04-team-health-growth.md), [phiếu điểm cá nhân](report/working/04-diem-ca-nhan.md), [Bài 1](report/team/01-stakeholder.md).
- Điều đã học hoặc cách áp dụng vào dự án: Điểm lệch lớn nhất phải được chuyển thành việc có người phụ trách và dấu hiệu hoàn thành kiểm tra được, thay vì chỉ ghi nhận xét chung.
