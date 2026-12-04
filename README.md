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

Option phụ trách:

Đóng góp vào Human–AI Decision Table:

Hỗ trợ đồng đội:

### Bùi Gia Huy, 2A202603525

Option phụ trách: Rà soát, đánh giá và góp ý cải thiện chung cả 3 phương án A/B/C (gợi ý chuyển prototype theo hướng app Ghi chú của iPhone và cải thiện các tính năng sẵn có).

Đóng góp vào Human–AI Decision Table: Phác thảo khung bảng Human–AI Decision Table để cả nhóm đọc, rà soát và góp ý hoàn thiện.

Hỗ trợ đồng đội: Hỗ trợ nhóm khóa Hypothesis Problem, gợi ý chỉnh sửa prototype dựa trên ứng dụng Ghi chú của iPhone, đánh giá và cải thiện các tính năng sẵn có, và điều phối phiên thử trực tiếp với người phỏng vấn Day 17.

### Đinh Trần Nguyên, 2A202603517

Option phụ trách:

Đóng góp vào Human–AI Decision Table:

Hỗ trợ đồng đội:

## 5. Dữ liệu kiểm thử và bài học

### Phiên của từng người

- [Bùi Đức Tuấn](prototype-feedback-2A202603902.md): thứ tự A, B, C; người thử chọn C, chấp nhận AI tham gia toàn bộ ghi chú để ít bước, lo AI xếp sai ghi chú cá nhân và API key.
- [Bùi Gia Huy](prototype-feedback-2A202603525.md): thứ tự A, B, C; người thử (Day 17, thử trực tiếp) chọn C vì tiện lợi, có nguồn kiểm chứng, nút tắt tự động/hoàn tác và AI biết hỏi chỗ phân vân, chấp nhận cho AI đọc tin nhắn vì không có thông tin bảo mật; vướng ở A (rườm rà) và ban đầu không thấy điểm vào AI khi bấm vào "Tất cả ghi chú" ở C.
- [Đinh Trần Nguyên](prototype-feedback-2A202603517.md): thứ tự A, B, C; người thử chọn B để giữ quyền kiểm soát, chấp nhận thêm bước chọn và rà bản nháp.

### Tổng hợp 3 phiên, Next Change và Still Unproven

Chi tiết ở [group-feedback-synthesis.md](group-feedback-synthesis.md).

## 6. AI Support Log

Chi tiết ở [ai-support-log.md](ai-support-log.md).
