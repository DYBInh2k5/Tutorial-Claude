# CLAUDE - Best practices và mẹo sử dụng

## 1. Chọn mô hình phù hợp

### 1.1. Claude Opus
- Dùng cho công việc cần suy nghĩ sâu: phân tích dữ liệu, kỹ thuật, chiến lược.
- Phù hợp khi chất lượng và độ chi tiết quan trọng hơn chi phí.
- Models overview: https://platform.claude.com/docs/en/about-claude/models/overview

### 1.2. Claude Sonnet
- Dùng cho hầu hết nhu cầu hàng ngày.
- Phù hợp cho nội dung, tóm tắt, hỗ trợ công việc nhanh.

### 1.3. Claude Haiku
- Dùng khi cần tốc độ và throughput cao.
- Phù hợp cho trả lời nhiều lượt, truy vấn gọn.

## 2. Viết prompt hiệu quả

### 2.1. Cấu trúc cơ bản
- Mô tả rõ mục tiêu.
- Cung cấp ví dụ nếu cần.
- Yêu cầu định dạng đầu ra.

### 2.2. Ví dụ prompt tốt
- "Viết email mời họp 3 câu, tone chuyên nghiệp, kết thúc với lời cảm ơn."
- "Tóm tắt báo cáo này thành 5 bullet point chính."

### 2.3. Prompt nâng cao
- Dùng role-play: "Bạn là chuyên gia marketing..."
- Yêu cầu output theo định dạng rõ ràng: JSON, bảng, checklist.
- Cung cấp dữ liệu đầu vào và kỳ vọng.
- Prompt engineering docs: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview

## 3. Quản lý chi phí và usage

### 3.1. Theo dõi usage
- Kiểm tra dashboard: https://platform.claude.com/docs/en/build-with-claude/usage-cost-api.
- So sánh lượng token hoặc lượt gọi giữa các mô hình.

### 3.2. Tối ưu chi phí
- Dùng model phù hợp với nhu cầu.
- Giảm `max_tokens` khi có thể.
- Dùng prompt caching và batching.
- Cost optimization docs: https://platform.claude.com/docs/en/about-claude/pricing

### 3.3. Sử dụng mô hình nhẹ
- Với tác vụ đơn giản hoặc nhiều lượt, ưu tiên Haiku.
- Với tác vụ cần nhiều ngữ cảnh, dùng Sonnet hoặc Opus.

## 4. Bảo mật và chính sách

### 4.1. Lưu ý dữ liệu
- Không gửi dữ liệu nhạy cảm nếu không cần.
- Kiểm tra retention policy.
- Dùng không gian riêng và quyền truy cập phù hợp.

### 4.2. Chính sách Anthropic
- Xem https://www.anthropic.com/legal/aup.
- Tuân thủ điều khoản và quy định sử dụng.
- Tránh tạo nội dung vi phạm, gây thù hằn hoặc độc hại.

## 5. Thử nghiệm và đánh giá

### 5.1. Test prompt
- Tạo bộ prompt mẫu.
- So sánh output giữa các mô hình.

### 5.2. Đánh giá chất lượng
- Kiểm tra tính chính xác, đầy đủ và dễ đọc.
- Dùng feedback để hiệu chỉnh prompt.

## 6. Tổ chức nội bộ

### 6.1. Chia sẻ kiến thức
- Lưu lại prompt tốt vào project hoặc skill.
- Chia sẻ cách dùng với đồng đội.

### 6.2. Quản lý workflow
- Dùng project và folder để tổ chức công việc.
- Sử dụng memory để giảm việc lặp lại yêu cầu.
- Triển khai skill cho quy trình lặp lại.
