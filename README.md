# Lab ngày 19, Track 1: Prototype Interview

## 1. Case của nhóm

Case 5, Ghi chú: Gom việc từ ghi chú. Giữ từ ngày 17. Danh sách thành viên ở [TEAM.md](TEAM.md).

## 2. Hypothesis Problem

Khi đến lúc cần bắt đầu xử lý hoặc báo cáo một việc đã ghi nhanh từ trước, học viên có thói quen ghi nhanh việc bằng ghi chú, ảnh chụp hoặc tin nhắn gặp khó khi lấy lại đúng việc kèm đủ thông tin để làm tiếp hoặc báo cáo, bởi vì thông tin nằm rải ở nhiều nơi và phần đã ghi quá vắn tắt, thiếu bối cảnh, dẫn đến phải dò nhiều nơi, hỏi lại đồng đội (hoặc hỏi lại AI agent, tốn thêm token) và có thể bắt đầu muộn hơn dự định.

Cách đi từ insight đến giả thuyết và giải pháp ở [BRIEF.md](BRIEF.md).

## 3. Three Solution Options

Hình thức: một tính năng trong app Ghi chú. Tin nhắn quan trọng được đưa vào app bằng nút chia sẻ của điện thoại.

| Option | Cơ chế hoạt động | Link prototype |
|---|---|---|
| A | Người dùng gắn nhãn trạng thái cho từng mục, bảng chỉ lọc mục đã gắn nhãn, không dùng AI | [Mở A](https://claude.ai/artifact/MGW2K94DSxCLLHRdKNCEAd#only-A) |
| B | Người dùng chọn nguồn, AI soạn bảng nháp 3 cột, chỉ chỗ thiếu, người dùng duyệt | [Mở B](https://claude.ai/artifact/MGW2K94DSxCLLHRdKNCEAd#only-B) |
| C | AI tự quét, lập bảng và đặt nhắc trước, người dùng sửa sau | [Mở C](https://claude.ai/artifact/MGW2K94DSxCLLHRdKNCEAd#only-C) |

Chi tiết ở [three-option-design-sheet.md](three-option-design-sheet.md).

## 4. Đóng góp của từng thành viên

### Bùi Đức Tuấn, 2A202603902

Option phụ trách: Cả ba phương án A/B/C. Chốt luồng và hình thức prototype (một tính năng trong app Ghi chú, chạy trên một điện thoại), chốt bản cho người thử không lộ tên phương án, điều phối phiên thử #s1 với người đã phỏng vấn ở Day 17.

Đóng góp vào Human–AI Decision Table: Chốt gộp giả thuyết A và B, tình huống báo cáo 3 cột. Chốt hướng 2 (AI soạn khi được gọi, hỏi lại Minh) chỉ dùng ở B, thêm hướng 7 (chuyển cho người) vào Parking Lot. Yêu cầu C phải tự tách việc cá nhân, ghi chú trộn và xử lý hạn đã qua, không gửi việc cá nhân lên nhóm.

Hỗ trợ đồng đội: Tạo repo và mời Huy, Nguyên; viết brief cho nhóm (insight, giả thuyết, tiêu chí chọn giải pháp); đăng link prototype cho nhóm và cho người thử; gộp nhánh của các bạn vào main.

### Bùi Gia Huy, 2A202603525

Option phụ trách: Tham gia rà soát, đánh giá và góp ý cải thiện chung cả 3 phương án A/B/C; đề xuất mô phỏng theo giao diện ứng dụng Ghi chú của iPhone để cải tiến prototype.

Đóng góp vào Human–AI Decision Table: Phác thảo khung bảng Human–AI Decision Table cho cả nhóm đọc và góp ý hoàn thiện.

Hỗ trợ đồng đội: Hỗ trợ nhóm khóa Hypothesis Problem; đề xuất cải tiến prototype dựa trên ứng dụng Ghi chú của iPhone; đánh giá và góp ý hoàn thiện một số tính năng có sẵn trong prototype.

### Đinh Trần Nguyên, 2A202603517

Option phụ trách: Cùng nhóm rà soát A/B/C; điều phối phiên thử trực tiếp đủ ba phương án.

Đóng góp vào Human–AI Decision Table: Rà soát các trụ cột Human–AI và góp ý về ranh giới giữa AI soạn nháp, người dùng duyệt và các điểm cần hỏi lại; nội dung thống nhất được ghi trong design sheet.

Hỗ trợ đồng đội: Chỉnh kịch bản Chặng 5, gồm câu hỏi bối cảnh, nhiệm vụ chung và luật điều phối; ghi feedback note phiên mình và cung cấp dữ kiện để nhóm tổng hợp.

## 5. Dữ liệu kiểm thử và bài học

### Phiên của từng người

- [Bùi Đức Tuấn](prototype-feedback-2A202603902.md): thứ tự A, B, C; người thử chọn C, chấp nhận AI tham gia toàn bộ ghi chú để ít bước, lo AI xếp sai ghi chú cá nhân và API key.
- [Bùi Gia Huy](prototype-feedback-2A202603525.md): thứ tự A, B, C (trực tiếp, người phỏng vấn Day 17); người thử chọn C vì tiện lợi, có nguồn kiểm chứng, nút tắt tự động/hoàn tác và AI biết hỏi chỗ phân vân, chấp nhận cho AI đọc tin; vướng ở A (rườm rà) và ban đầu không thấy điểm vào AI khi bấm vào "Tất cả ghi chú" ở C.
- [Đinh Trần Nguyên](prototype-feedback-2A202603517.md): thử trực tiếp với người thử; bối cảnh 9:00, deadline và dữ liệu mẫu được giả lập theo kịch bản. Người thử chọn B để giữ quyền kiểm soát, chấp nhận thêm bước chọn và rà bản nháp.

### Tổng hợp 3 phiên, Next Change và Still Unproven

Chi tiết ở [group-feedback-synthesis.md](group-feedback-synthesis.md).

## 6. AI Support Log

Chi tiết ở [ai-support-log.md](ai-support-log.md).
