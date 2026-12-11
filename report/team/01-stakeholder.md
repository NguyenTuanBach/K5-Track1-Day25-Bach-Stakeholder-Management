# Bài 1 · Sơ đồ stakeholder và chiến lược

> Dự án thật: **InternFlow (VIN-15)** — cổng hỗ trợ thực tập bằng AI cho sinh viên, giảng viên, quản trị viên/phòng đào tạo. AI trả lời chính sách có trích dẫn, đọc giấy tờ, giám sát rủi ro; mọi quyết định duyệt hồ sơ, ngoại lệ, công nhận tín chỉ đều qua người thật (HITL). Giai đoạn gần production, pilot 5 người dùng thật chưa chạy.

## Ma trận ảnh hưởng – quan tâm

Ảnh hưởng xét theo quyền duyệt/dừng, quyền cấu hình, quyền công nhận tín chỉ và cửa kỹ thuật; quan tâm xét theo mức dùng hằng ngày và khối lượng việc bị ảnh hưởng.

| | Quan tâm thấp | Quan tâm cao |
| --- | --- | --- |
| **Ảnh hưởng cao** | Giữ hài lòng: IT/hạ tầng & bảo mật (**Blocker 1**) | Quản lý chặt: Quản trị viên/Phòng đào tạo (**Champion 1**), Giảng viên phụ trách môn (**Champion 2**), Giáo viên FPT phụ trách chương trình (duyệt dùng chính thức) (**Thận trọng 1**) |
| **Ảnh hưởng thấp** | Theo dõi: Cựu sinh viên đóng góp tài liệu (trung lập) | Thông tin đầy đủ: Sinh viên thực tập (ủng hộ), Doanh nghiệp/người hướng dẫn (trung lập) |

## Đánh giá và chiến lược

| Người / vai trò | Nhóm · thái độ | Được / mất | Mối lo | Hành động tiếp theo | Khi nào |
| --- | --- | --- | --- | --- | --- |
| Quản trị viên / Phòng đào tạo (chủ văn bản quy chế) | Quản lý chặt · **Champion 1** (ủng hộ có điều kiện, quyết định pilot) | Được audit, giảm kiểm tra tay; mất thời gian duyệt, chịu trách nhiệm nếu sai | AI trích dẫn sai quy chế → công nhận tín chỉ sai; PII; văn bản hết hiệu lực | Duyệt pilot 5 tài khoản; AI không có quyền duyệt; review audit + tiêu chí dừng | Tuần 1–3 |
| Giảng viên phụ trách môn | Quản lý chặt · **Champion 2** (ủng hộ, dùng hằng ngày) | Được giảm câu hỏi lặp, cảnh báo rủi ro; mất thời gian duyệt | AI sai/không trích dẫn; sinh viên hiểu sai hạn, điều kiện | Chốt 30 câu vàng + duyệt mẫu; thử 1 lớp; đưa câu sai vào eval | Tuần 1–2 |
| Giáo viên FPT phụ trách chương trình (duyệt dùng chính thức) | Quản lý chặt · **Thận trọng 1** (cân nhắc rủi ro/chất lượng học vụ) | Được dashboard tuân thủ, giảm trễ hạn; mất thời gian duyệt, rủi ro uy tín | Sự cố AI/PII; chất lượng học vụ; chi phí vận hành | Trình pilot + báo cáo eval + điều kiện dừng; xin nguyên tắc dùng chính thức nếu đạt ngưỡng | Tuần 1, cuối pilot |
| IT/hạ tầng & bảo mật | Giữ hài lòng · **Blocker 1** (phản đối nếu PII/SSO chưa rõ) | Được kiến trúc rõ, audit/RLS; mất công vận hành, trực sự cố | PII, SSO, RLS, EC2/Supabase, downtime | Gửi sơ đồ 3 service + luồng PII; review trước pilot; chốt rollback | Tuần 1 |
| Sinh viên thực tập | Thông tin đầy đủ · ủng hộ | Được hỏi 24/7, rõ hạn; mất thời gian học, lo bị giám sát | Tư vấn sai gây trễ hạn; lộ dữ liệu | Onboarding, nút góp ý, khảo sát SUS; công bố phạm vi | Tuần 2–4 |
| Doanh nghiệp/người hướng dẫn | Thông tin đầy đủ · trung lập | Được phiếu M5 rõ; mất thêm việc nhập/xác nhận | Dữ liệu/đánh giá; đổi biểu mẫu | Thông báo qua sinh viên/giảng viên; không tạo tài khoản; giữ M5 | Sau pilot |
| Cựu sinh viên đóng góp tài liệu (nguồn tài liệu) | Theo dõi · trung lập | Được chia sẻ tài liệu; mất thời gian, lo quyền nội dung | Nội dung lỗi thời/quyền riêng tư | Chia sẻ ẩn danh + kiểm duyệt trước khi hiển thị | Khi mở kho tài nguyên |

**Cơ sở chọn ưu tiên:** phòng đào tạo quản lý tài khoản, kỳ thực tập và quyết định pilot; giảng viên phụ trách môn duyệt nội dung và dùng hằng ngày; giáo viên FPT duyệt dùng chính thức; IT là cửa bảo mật và hạ tầng.

**Cần xác nhận:** tên cụ thể của giáo viên FPT duyệt dùng chính thức và đầu mối IT/hạ tầng trước khi gửi.
