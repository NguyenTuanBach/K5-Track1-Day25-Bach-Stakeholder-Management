# Bài 3 · Thiết kế AI team

> Dự án **InternFlow (VIN-15)**: cổng thực tập cho sinh viên, giảng viên, quản trị viên; AI trả lời chính sách có trích dẫn, đọc giấy tờ, giám sát rủi ro; mọi quyết định qua HITL. Giai đoạn gần production, pilot 5 người chưa chạy.

- **Giai đoạn:** Gần production — đã có 3 service BE/FE/agent, bộ eval 66 câu và guardrail checks; pilot 5 người dùng thật chưa chạy, URL production chưa điền.
- **Kiến trúc:** **Kết hợp** — nền tảng AI chung (`agent-api`) cung cấp trợ lý chính sách, trích xuất, guardrail/PII/eval; AI được nhúng vào ba luồng qua backend. **Lý do:** cùng một chính sách phục vụ ba vai trò nhưng quyết định nghiệp vụ nằm ở state machine của BE. **Lợi ích:** dùng lại retrieval/verify/PII, chuẩn an toàn thống nhất, deploy AI độc lập. **Hạn chế:** nền tảng thành nút cổ chai, đổi prompt/model ảnh hưởng mọi luồng, dễ lệch ngữ cảnh; quản bằng eval gate, contract test, người đại diện luồng.
- **Team Topologies:** **Platform team** — cung cấp năng lực AI dùng chung (trợ lý chính sách, trích xuất, PII, guardrail, eval) cho các luồng sản phẩm. **Đầu ra:** dịch vụ AI có trích dẫn, guardrail, báo cáo eval đạt ngưỡng. **Phạm vi:** prompt, retrieval, model, PII, eval, sự cố AI; không sở hữu state machine/HITL, quyết định tín chỉ, UI nghiệp vụ.

## Sơ đồ và vai trò

```mermaid
flowchart LR
    SV["Sinh viên"] --> FE["Frontend 3 vai trò"]
    GV["Giảng viên"] --> FE
    QTV["Quản trị viên"] --> FE
    FE --> BE["Backend + state machine HITL"]
    BE -->|"service token"| D
    subgraph AI["AI Platform team · nhóm lab"]
        B["Bách · PM"]
        D["Đăng · Kỹ sư AI"]
        H["Hiệp · Data/QA"]
    end
    B --> D
    B --> H
    B --> QTV
    D --> P["Retrieval + trích dẫn + PII"] --> LLM["LLM ngoài"]
    H --> E["Eval + guardrail"]
    IT["IT/hạ tầng"] --> D
    GVF["Giáo viên FPT · duyệt"] --> B
    G["Cố vấn nghiệp vụ · thiếu"] -.-> D
```

| Vai trò | Hiện tại | Sau 6 tháng | Trách nhiệm |
| --- | --- | --- | --- |
| PM / Product (Bách) | Có | Cần có | Phạm vi pilot, phối hợp stakeholder, quyết định dừng. |
| Kỹ sư AI (Đăng) | Có | Cần có | Policy graph, retrieval, trích dẫn, verify. |
| Kỹ sư dữ liệu & QA (Hiệp) | Có | Cần có | Bộ eval, guardrail, dữ liệu vàng, log. |
| Kỹ sư sản phẩm BE/FE (dự án) | Có | Cần có | API, state machine HITL, RBAC/RLS, UI 3 vai trò. |
| Cố vấn nghiệp vụ (giảng viên/quản trị viên) | Thiếu | Cần có | Chốt 30 câu vàng, xác nhận quy chế. |
| Kỹ sư hạ tầng & bảo mật | Thiếu | Cần có (hợp tác/thuê ngoài) | PII/SSO/RLS, EC2/Supabase, rollback. |
| Kỹ sư MLOps / đánh giá | Thiếu | Cần có | Eval production, drift, chi phí, độ trễ. |

## Thứ tự bổ sung 3 vị trí

| Thứ tự | Vị trí | Cách bổ sung | Vì sao cần lúc này |
| ---: | --- | --- | --- |
| 1 | Cố vấn nghiệp vụ (giảng viên/quản trị viên) | Hợp tác bán thời gian | Chất lượng là điều kiện mở pilot; nhãn từ chối đúng mới 72,6% nên cần xác nhận 30 câu vàng và quy chế. |
| 2 | Kỹ sư triển khai tại đơn vị (FDE) | Tự tuyển (bán thời gian) | Cần người chạy pilot 5 người thật, quan sát và chuyển góp ý thành yêu cầu; nhóm làm từ xa, pilot chưa chạy. |
| 3 | Kỹ sư hạ tầng & bảo mật | Thuê ngoài | Chỉ cần khi mở rộng: PII/SSO/RLS, 3 service, EC2/Supabase, chi phí vận hành; pilot nhỏ dùng IT hiện có. |

**Vì sao thứ tự này:** vị trí 1 gỡ nút chặn chất lượng để pilot chạy; vị trí 2 cần sau khi có phạm vi pilot và cần quan sát người dùng thật; vị trí 3 là nhu cầu vận hành khi mở rộng.
