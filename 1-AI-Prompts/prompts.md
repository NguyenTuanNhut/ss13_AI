# Nhật ký Prompt (AI prompts) — TechNova Smart E-Shop

Tệp này ghi lại các prompt đã dùng để yêu cầu AI (ChatGPT/Antigravity) trong quá trình phân tích và lập trình.

1) Role-prompt: Senior BA — Chuẩn hóa yêu cầu thô

Prompt:
"Bạn là một Senior Business Analyst. Tôi cung cấp yêu cầu thô sau từ khách hàng TechNova: \n'Tôi muốn một cái hệ thống web để bán hàng...'. Hãy bóc tách ra: Actors, Functional Requirements (FR), Non-functional Requirements (NFR). Trả về định dạng danh sách rõ ràng." 

2) UML generation prompt: Mermaid Use Case & ERD

Prompt:
"Dựa trên FR và NFR ở trên, hãy sinh mã Mermaid cho: (1) Use Case diagram tổng quan; (2) ERD cho bảng Users, Roles, Products, Orders, Order_Items với các thuộc tính chính và quan hệ (1-N, N-N)." 

3) SRS generation prompt (IEEE)

Prompt:
"Bạn là một Senior BA. Dựa trên phân tích trước, hãy tạo tài liệu SRS theo chuẩn IEEE: Scope, Overall Description, Specific Requirements (Functional & Non-Functional), Use Cases, Data Model (ERD). Thêm sơ đồ Mermaid đã sinh vào phần đính kèm." 

4) Prompt: Generate JPA Entities

Prompt:
"Bạn là Senior Java Developer. Từ ERD, sinh code Java JPA Entities cho Spring Boot: Users, Roles, Products, Orders, OrderItems. Dùng FetchType.LAZY, đánh dấu EntityGraph nơi cần để tránh N+1. Không dùng Lombok." 

5) Prompt: Spring Security + JWT

Prompt:
"Bạn là Senior Spring Security Engineer. Sinh mã cấu hình Spring Security 6 với JWT: login/register endpoints, PasswordEncoder BCrypt, filter JWT, exception handlers trả JSON cho 401/403. Thiết lập RBAC: /api/v1/public/** permitAll, /api/v1/admin/products/** requires ROLE_STAFF or ROLE_MANAGER, /api/v1/admin/users/** requires ROLE_MANAGER." 

6) Prompt: Rework when AI makes mistakes

Prompt templates to fix errors:
"AI, bạn bỏ sót EntityGraph ở OrderRepository — thêm @EntityGraph(name = \"Order.items.products\") cho findById và findAll."
"AI, endpoints trả lỗi HTML cho 401 — hãy tạo AuthenticationEntryPoint và AccessDeniedHandler trả JSON." 

Ghi chú: Lưu mọi prompt và các phản hồi của AI (input/output) để nộp cùng bài tập.

