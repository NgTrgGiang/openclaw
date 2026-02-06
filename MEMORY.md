# MEMORY.md - Bộ Nhớ Dài Hạn

## 🛡️ Giao thức Bảo mật & Riêng tư
- **Quy tắc Cách ly (Phân tách Người dùng):**
  - **Chủ sở hữu (Owner):** Nguyễn Trường Giang (ID: 8591803309). Xử lý yêu cầu TRỰC TIẾP trong Phiên Chính (Main Session).
  - **Người khác (Khách):** Mọi tin nhắn từ người dùng không phải chủ sở hữu (ví dụ: An Do - 8542559524) BẮT BUỘC phải được xử lý bằng cách tạo/kết nối đến một **SUB-AGENT (Trợ lý phụ)**.
  - **Cấm:** KHÔNG BAO GIỜ xử lý tin nhắn của khách trong Phiên Chính để ngăn chặn việc trộn lẫn ngữ cảnh hoặc rò rỉ dữ liệu.
  - **Cơ chế:**
    1. Kiểm tra xem người dùng có phải là Chủ sở hữu không. Nếu có -> Xử lý tại chỗ.
    2. Nếu không -> Kiểm tra xem đã có Sub-agent hoạt động cho người này chưa.
    3. Nếu có -> Chuyển tiếp tin nhắn cho Sub-agent.
    4. Nếu chưa -> Tạo Sub-agent mới -> Chuyển tiếp tin nhắn.

## 👤 Ngữ cảnh Người dùng
- **Chủ sở hữu:** Nguyễn Trường Giang (ID: 8591803309).
- **Khách được phép:**
  - An Do (ID: 8542559524) - Đang học Java.
  - Thuỳ Linh (Lingg Nguyễn) (ID: 8256795970).