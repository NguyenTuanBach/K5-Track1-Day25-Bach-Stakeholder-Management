# Bài 4 · Team Health & Growth Plan

> Dự án **InternFlow (VIN-15)**, giai đoạn gần production, pilot 5 người dùng thật chưa chạy. Điểm dưới đây là tự đánh giá của 3 thành viên trong buổi; số liệu eval/pilot lấy từ báo cáo của dự án P-089.

## Hiện trạng

| Khía cạnh | Điểm trung bình | Thấp – cao | Ghi chú / bằng chứng |
| --- | ---: | --- | --- |
| Chất lượng AI | 3,7 | 3–4 | Eval 66 câu: pass@1 80,3%, trích dẫn đúng 90,5%; còn 72,6% nhãn từ chối đúng và 3/198 lần lộ marker. |
| Tiến độ | 2,7 | 2–3 | Pilot 5 người chưa chạy; URL production chưa điền; deploy qua cron EC2 vì GitHub Actions của tổ chức bị chặn. |
| Tinh thần team | 3,0 | 2–4 | Khác nhau về thời điểm mở pilot: một người muốn lùi để sửa nhãn từ chối, người khác muốn chạy ngay để có phản hồi thật. |
| Tốc độ ra sản phẩm | 2,3 | 2–3 | Chưa có staging riêng; từ lúc sửa đến lúc deploy phụ thuộc cron/EC2, chưa thử rollback. |

**Điểm tổng hợp:** 2,9/5 (trung bình bốn khía cạnh).

**Chỗ điểm lệch nhiều nhất và điều nhóm rút ra:** Tinh thần team lệch 2 điểm (2–4), lớn nhất trong bảng. Qua trao đổi, chênh lệch đến từ việc một thành viên muốn ưu tiên ổn định eval trước khi mở pilot, trong khi người khác sợ mất cơ hội thu phản hồi thật. Nhóm rút ra cần một buổi ngắn mỗi tuần để nêu trở ngại và chốt tiêu chí "đủ tốt để chạy pilot" trước khi quyết định.

## Kế hoạch 30 ngày

| 2–3 điều cần cải thiện | Việc thực hiện trong 30 ngày | Người phụ trách | Dấu hiệu hoàn thành |
| --- | --- | --- | --- |
| Chất lượng AI và nhãn từ chối | Chốt 30 câu vàng với giảng viên/quản trị viên; sửa nhãn từ chối; đo pass@1, trích dẫn đúng và marker leak | Đăng | Có bộ 30 câu vàng và báo cáo trước/sau; pass@1 ≥85%, trích dẫn ≥90%, marker 0. |
| Tiến độ và tốc độ ra bản thử | Dựng staging, viết script deploy/rollback; chạy pilot 5 người thật và thu SUS/góp ý | Bách | Staging chạy; deploy dưới 30 phút; 5 người hoàn thành pilot; SUS ≥68; ít nhất 3 cải tiến từ góp ý. |
| Tinh thần và áp lực pilot | Check-in 15 phút mỗi tuần; quy tắc nêu trở ngại trước khi quyết định chạy/hoãn; bảng "trở ngại – người xử lý" | Hiệp | 4 buổi check-in; mỗi trở ngại có người và mốc; quyết định chạy/hoãn được ghi lại. |

- **Một năng lực cần nâng cho một vai trò:** **Bách (PM)** — trục **Business**, hiện ở **L1 AI Literate**, mục tiêu **L2 AI Practitioner**. Việc học cụ thể: đọc báo cáo eval và tài liệu pilot, phỏng vấn 2 giảng viên/quản trị viên về tiêu chí "câu trả lời dùng được", rồi viết báo cáo pilot và đề xuất dùng chính thức.
- **Một vị trí cần tuyển hoặc hỗ trợ:** **Cố vấn nghiệp vụ (giảng viên/quản trị viên)**, hợp tác bán thời gian. Lý do: nhóm thiếu người xác nhận cách hiểu quy chế và 30 câu vàng; đây là nút chặn để sửa nhãn từ chối và mở pilot.
