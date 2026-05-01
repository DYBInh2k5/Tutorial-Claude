# CLAUDE - Hướng dẫn phát triển với API

## 1. Giới thiệu

Claude cung cấp API để tích hợp AI vào ứng dụng, chatbot và hệ thống tự động.
Hai phương thức chính:
- Messages API: quản lý luồng hội thoại.
- Managed Agents: triển khai agent trạng thái và tự động.
- Docs chính: https://platform.claude.com/docs
- Workbench: https://platform.claude.com/workbench

## 2. Các bước triển khai cơ bản

### 2.1. Đăng ký và tạo API key
- Vào https://platform.claude.com/settings/keys.
- Tạo API key mới.
- Giữ kín key và không commit vào repo công khai.

### 2.2. Chọn mô hình
- `claude-opus-4-7`: mạnh nhất, hiểu ngữ cảnh sâu.
- `claude-sonnet-4-6`: cân bằng giữa tốc độ và chi phí.
- `claude-haiku-4-5`: nhanh nhất, phù hợp throughput cao.
- Models overview: https://platform.claude.com/docs/en/about-claude/models/overview

### 2.3. Chọn client SDK hoặc cURL
- Python
- TypeScript
- Go
- Java
- Ruby
- PHP
- C#
- cURL / CLI
- Client SDKs: https://platform.claude.com/docs/en/api/client-sdks

## 3. Messages API

### 3.1. Mục đích
- Xây dựng mọi lượt hội thoại.
- Quản lý trạng thái, prompt và phản hồi thủ công.
- Phù hợp khi bạn muốn tự do điều khiển logic chat.
- Messages API reference: https://platform.claude.com/docs/en/api/messages/create

### 3.2. Ví dụ Python
```python
import anthropic

client = anthropic.Anthropic(api_key="YOUR_API_KEY")

message = client.messages.create(
    model="claude-opus-4-7",
    max_tokens=1024,
    messages=[
        {"role": "user", "content": "Viết email mời họp ngắn gọn."}
    ]
)
print(message.content[0].text)
```

### 3.3. Thông số quan trọng
- `model`: tên mô hình.
- `max_tokens`: giới hạn output.
- `messages`: danh sách lượt hội thoại.
- `temperature`: điều chỉnh độ sáng tạo.
- `top_p`, `frequency_penalty`, `presence_penalty` nếu hỗ trợ.

## 4. Claude Managed Agents

### 4.1. Mục đích
- Triển khai agent có trạng thái.
- Agent có thể gọi tools, lưu event và xử lý luồng phức tạp.
- Managed Agents docs: https://platform.claude.com/docs/en/managed-agents/quickstart

### 4.2. Khi nào dùng
- Khi cần agent làm nhiệm vụ nhiều bước.
- Khi cần lịch sử sự kiện và phải duy trì trạng thái giữa nhiều lần gọi.
- Khi muốn xây dựng công cụ tự động hóa doanh nghiệp.

## 5. Tính năng API nâng cao

### 5.1. Web search
- Kết hợp với tìm kiếm web để có dữ liệu cập nhật.
- Dùng cho nhiệm vụ cần thông tin mới.
- Web search docs: https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool

### 5.2. Vision
- Phân tích hình ảnh, nhận dạng nội dung.
- Dùng khi ứng dụng cần xử lý ảnh đầu vào.
- Vision docs: https://platform.claude.com/docs/en/build-with-claude/vision

### 5.3. Code execution
- Cho phép Claude chạy mã mẫu.
- Dùng để kiểm tra kết quả, sinh script tự động.
- Code execution docs: https://platform.claude.com/docs/en/agents-and-tools/tool-use/code-execution-tool

### 5.4. Structured outputs
- Yêu cầu Claude trả về JSON, bảng hoặc định dạng cấu trúc.
- Giúp ứng dụng parse dễ dàng.
- Structured outputs docs: https://platform.claude.com/docs/en/build-with-claude/structured-outputs

### 5.5. Streaming
- Nhận phản hồi từng phần.
- Tăng trải nghiệm thời gian thực.
- Streaming docs: https://platform.claude.com/docs/en/build-with-claude/streaming

## 6. Kiểm tra và triển khai

### 6.1. Thử nghiệm
- Dùng Workbench để test prompt.
- Chạy unit test với input/expected output.

### 6.2. Giám sát
- Theo dõi usage và error.
- Điều chỉnh prompt để giảm chi phí và tăng độ ổn định.

## 7. Lưu ý bảo mật

- Không lộ API key.
- Sử dụng môi trường biến và kho bí mật.
- Giới hạn quyền truy cập.
- Xử lý dữ liệu người dùng một cách có trách nhiệm.
- Security docs: https://trust.anthropic.com/
