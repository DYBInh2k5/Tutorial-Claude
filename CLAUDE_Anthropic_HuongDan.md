# Hướng dẫn sử dụng Claude và hệ sinh thái Anthropic

## 1. Tổng quan về Anthropic và Claude

- Anthropic là công ty AI chuyên về bảo mật, đạo đức và phát triển mô hình ngôn ngữ thế hệ mới. Trang chủ: https://www.anthropic.com/
- Claude là thương hiệu sản phẩm chính của Anthropic, nhấn mạnh "AI như một không gian để suy nghĩ" và ưu tiên an toàn. Trang Claude: https://claude.com/
- Mục tiêu: xây dựng AI phục vụ lợi ích lâu dài của nhân loại, giảm rủi ro, và cung cấp mô hình dễ sử dụng cho doanh nghiệp và cá nhân.

## 2. Thành phần chính trong hệ sinh thái Anthropic

### 2.1. Sản phẩm văn phòng và chat
- Claude (web, iOS, Android, desktop): https://claude.com/product/overview
- Claude Code: trợ lý lập trình, hỗ trợ viết code, sửa mã, giải thích code. https://claude.com/product/claude-code
- Claude Cowork: làm việc với file cục bộ và ứng dụng đám mây, tự động hóa tác vụ văn phòng. https://claude.com/product/cowork
- Claude Security: giải pháp AI cho bảo mật doanh nghiệp. https://claude.com/product/claude-security

### 2.2. Kết nối và tích hợp
- Claude for Chrome: https://claude.com/claude-for-chrome
- Claude for Slack: https://claude.com/claude-for-slack
- Claude for Excel: https://claude.com/claude-for-excel
- Claude for PowerPoint: https://claude.com/claude-for-powerpoint
- Claude for Word: https://claude.com/claude-for-word
- Connectors / MCP (Multi-Cloud Platform) để kết nối dữ liệu, workspace và hệ thống nội bộ: https://claude.com/connectors

### 2.3. Nền tảng nhà phát triển và API
- Claude Platform: https://platform.claude.com/
- Docs chính thức: https://platform.claude.com/docs
- API key management: https://platform.claude.com/settings/keys
- Workbench để thử nghiệm trực tiếp: https://platform.claude.com/workbench

### 2.4. Mô hình Claude
- Claude Opus 4.7: mô hình mạnh nhất, dùng cho phân tích phức tạp, mã hóa, tư duy sâu.
- Claude Sonnet 4.6: cân bằng nhất giữa hiệu năng và tốc độ, dùng cho công việc hàng ngày.
- Claude Haiku 4.5: nhanh nhất, phù hợp truy vấn cao tần, phản hồi nhanh.

## 3. Các cấp độ dịch vụ và giá cả cơ bản

### 3.1. Free
- Dùng miễn phí.
- Chat trên web, iOS, Android và desktop.
- Sinh nội dung, mã, phân tích văn bản và hình ảnh.
- Có bộ nhớ cuộc trò chuyện và khả năng mở rộng qua connector.

### 3.2. Pro
- Giá ~17 USD/tháng (nếu thanh toán theo năm) hoặc ~20 USD/tháng.
- Tất cả tính năng Free.
- Claude Code, Claude Cowork.
- Nhiều dự án hơn.
- Truy cập thêm mô hình.
- Claude for Excel / PowerPoint / Word.

### 3.3. Max
- Từ ~100 USD/tháng.
- Dùng nhiều hơn gấp 5x hoặc 20x so với Pro.
- Giới hạn cao hơn.
- Truy cập sớm các tính năng mới.
- Ưu tiên khi lưu lượng cao.

## 4. Hướng dẫn sử dụng Claude cơ bản

### 4.1. Bắt đầu với Claude web
1. Truy cập https://claude.ai hoặc https://claude.com.
2. Đăng ký / đăng nhập.
3. Chọn mô hình phù hợp: Opus, Sonnet, Haiku.
4. Nhập prompt (yêu cầu) vào hộp chat.
5. Claude trả lời, bạn có thể sửa lại và yêu cầu tiếp.

### 4.2. Tạo và quản lý dự án
- Claude hỗ trợ tạo nhiều dự án để phân biệt công việc.
- Dùng Projects để gom chat, tài liệu, ghi chú và artifacts.

### 4.3. Memory
- Claude có tính năng Memory để ghi nhớ thông tin qua các cuộc trò chuyện.
- Dùng cho các phiên lâu dài và cá nhân hóa trải nghiệm.

### 4.4. Skills
- Skills là các kỹ năng có thể cấu hình nhằm tự động hóa nhiều loại tác vụ.
- Có thể triển khai skills cho nhóm hoặc tổ chức.

## 5. Hướng dẫn phát triển với API Claude

### 5.1. Luồng cơ bản
1. Đăng ký tài khoản Anthropic / Claude.
2. Lấy API key tại https://platform.claude.com/settings/keys.
3. Đọc tài liệu https://platform.claude.com/docs.
4. Chọn model: `claude-opus-4-7`, `claude-sonnet-4-6`, `claude-haiku-4-5`.
5. Gọi API với Messages API hoặc Managed Agents.

- Messages API reference: https://platform.claude.com/docs/en/api/messages/create
- Managed Agents quickstart: https://platform.claude.com/docs/en/managed-agents/quickstart

### 5.2. Ví dụ Python đơn giản
```python
import anthropic

client = anthropic.Anthropic()

message = client.messages.create(
    model="claude-opus-4-7",
    max_tokens=1024,
    messages=[{
        "role": "user",
        "content": "Hello, Claude"
    }]
)
print(message.content[0].text)
```

### 5.3. Luồng Messages API
- Xây dựng mọi lượt hội thoại.
- Quản lý trạng thái cuộc trò chuyện.
- Phù hợp cho ứng dụng chat tùy chỉnh.

### 5.4. Claude Managed Agents
- Hạ tầng agent được quản lý.
- Triển khai agent tự động với trạng thái và lịch sử.
- Dùng khi muốn agent có khả năng tự hành động, gọi tool, và lưu trữ sự kiện.

### 5.5. Các tính năng phát triển quan trọng
- Web search: sử dụng Claude với tìm kiếm web.
- Vision: phân tích hình ảnh.
- Code execution: chạy mã mẫu, tạo và sửa file.
- Structured outputs: xuất dữ liệu theo định dạng JSON hoặc bảng.
- Prompt caching: tăng tốc độ và tiết kiệm chi phí.
- Streaming: nhận dữ liệu từng phần khi model trả về.

## 6. Hệ sinh thái đối tác và nền tảng mở rộng

### 6.1. Đối tác cơ sở hạ tầng
- Amazon Bedrock: https://claude.com/partners/amazon-bedrock
- Google Cloud Vertex AI: https://claude.com/partners/google-cloud-vertex-ai
- Microsoft Foundry: https://claude.com/partners/microsoft-foundry

### 6.2. Marketplace và Connectors
- Marketplace của Claude cho phép tích hợp dữ liệu, plugin, công cụ: https://claude.com/platform/marketplace
- Connectors dùng để kết nối dữ liệu từ Google Drive, Slack, hệ thống nội bộ: https://claude.com/connectors

### 6.3. Khả năng mở rộng doanh nghiệp
- SSO, SCIM, quản lý người dùng, bảng điều khiển tập trung.
- Audit logs, usage analytics.
- Compliance API và HIPAA-ready.
- Quản lý dữ liệu và quyền truy cập connector.

## 7. Best practices & mẹo sử dụng

### 7.1. Chọn mô hình phù hợp
- Nếu cần phân tích sâu, coding, trình bày phức tạp: `claude-opus-4-7`.
- Nếu cần cân bằng giữa chi phí và hiệu năng: `claude-sonnet-4-6`.
- Nếu cần phản hồi nhanh và tích hợp nhiều lượt: `claude-haiku-4-5`.

### 7.2. Viết prompt tốt
- Rõ ràng, ngắn gọn, có bối cảnh.
- Nêu rõ định dạng đầu ra cần nhận.
- Dùng câu hỏi cụ thể, ví dụ chi tiết.
- Nếu cần, yêu cầu Claude xuất thành danh sách, bảng hoặc JSON.

### 7.3. Quản lý chi phí
- Theo dõi usage qua dashboard.
- Dùng model nhẹ hơn cho tác vụ không cần suy nghĩ sâu.
- Tự động hóa bằng prompt caching và batching.

### 7.4. Bảo mật và chính sách
- Xem kỹ chính sách sử dụng: https://www.anthropic.com/legal/aup.
- Với dữ liệu nhạy cảm, điều chỉnh retention và quyền truy cập.
- Kiểm tra https://trust.anthropic.com/ cho thông tin bảo mật và compliance.

## 8. Tài nguyên tham khảo quan trọng

- Claude chính thức: `https://claude.com/`
- Anthropic: `https://www.anthropic.com/`
- Docs Claude Platform: `https://platform.claude.com/docs`
- Pricing: `https://claude.com/pricing`
- Support: `https://support.claude.com/`
- Status: `https://status.anthropic.com/`
- Claude Constitution: `https://www.anthropic.com/constitution`
- Responsible Scaling Policy: `https://www.anthropic.com/responsible-scaling-policy`

## 9. Tổng kết

- Claude không chỉ là một chatbot, mà là một nền tảng AI toàn diện cho chat, code, cowork, agent và tích hợp doanh nghiệp.
- Anthropic tập trung vào an toàn, minh bạch và trợ giúp người dùng xây dựng sản phẩm AI có trách nhiệm.
- Với hệ sinh thái của Claude, bạn có thể dùng sản phẩm trực tiếp, tích hợp API, triển khai agent hoặc kết nối dữ liệu trong doanh nghiệp.

---

*Ghi chú: Hướng dẫn này dựa trên thông tin công khai từ trang chủ và tài liệu Anthropic/Claude tính đến năm 2026.*