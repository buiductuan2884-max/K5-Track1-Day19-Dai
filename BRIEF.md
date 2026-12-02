# Brief lab ngày 19: từ insight đến ba phương án

Nhóm Đại, case 5 (ghi chú, gom việc từ ghi chú).

## 1. Insight từ ngày 17

| # | Insight | Bằng chứng nguyên văn |
|---|---|---|
| 1 | Nơi tìm đầu tiên chưa chắc có thứ cần tìm | "Lướt một hồi thì chỉ thấy tin nhắn chia làm slide thôi chứ không thấy mấy ảnh kia đâu" (Huy) |
| 2 | Tìm được mục ghi vẫn có thể thiếu chi tiết | "nên mình lại nhắn hỏi lại các bạn" (Huy) |
| 3 | Có thói quen ghi tiêu đề thì tìm lại có thể nhanh | "Nếu mà tìm lại thì sẽ khá là nhanh" (Nguyên) |

Lượt của Tuấn: thông tin rải ở nhiều nơi, "mất thời gian đi tìm, đi lục lại" (03:03), có lúc hỏi lại AI agent và tốn thêm token.

Kết luận ngày 17: giả thuyết A (khó tìm đúng mục) chưa đủ bằng chứng, vì thấy công dò tìm nhưng chưa ai kể bị bắt đầu muộn. Giả thuyết B (tìm được nhưng thiếu chi tiết) được ủng hộ trong lượt của Huy. Huy vẫn kịp nộp đúng hạn.

## 2. Nguyên nhân (giả thuyết)

| # | Nguyên nhân | Từ đâu |
|---|---|---|
| N1 | Một việc bị tách mảnh ở nhiều nơi | Huy, Tuấn |
| N2 | Mỗi mảnh vắn tắt, chỉ hiểu nhờ ngữ cảnh lúc ghi | Huy ("chỉ nhớ mang máng") |
| N3 | Lúc ghi ưu tiên tốc độ hơn đủ ý | Huy (về gấp), Nguyên (ghi không kịp) |
| N4 | Không biết mảnh ở đâu nên đoán chỗ tìm đầu tiên và đoán sai | Huy (mở nhóm chat trước) |
| N5 | Ghi chú, ảnh, chat lưu nội dung chứ không lưu "việc", nên không có điểm nào ghép lại | Suy ra từ N1 đến N4 |

Gốc rễ: việc được ghi thành mảnh rời, vắn tắt, ở nhiều chỗ, và không có bước nào ghép chúng lại trước lúc cần.

## 3. Hypothesis Problem

Khi đến lúc cần bắt đầu xử lý hoặc báo cáo một việc đã ghi nhanh từ trước, học viên có thói quen ghi nhanh việc bằng ghi chú, ảnh chụp hoặc tin nhắn gặp khó khi lấy lại đúng việc kèm đủ thông tin để làm tiếp hoặc báo cáo, bởi vì thông tin nằm rải ở nhiều nơi và phần đã ghi quá vắn tắt, thiếu bối cảnh, dẫn đến phải dò nhiều nơi, hỏi lại đồng đội (hoặc hỏi lại AI agent, tốn thêm token) và có thể bắt đầu muộn hơn dự định.

| Thành tố | Nội dung |
|---|---|
| Situation | Đến lúc cần bắt đầu xử lý hoặc báo cáo một việc đã ghi nhanh |
| User | Học viên có thói quen ghi nhanh bằng ghi chú, ảnh, tin nhắn |
| Job | Lấy lại đúng việc kèm đủ thông tin để làm tiếp hoặc báo cáo |
| Barrier | Thông tin rải nhiều nơi, ghi vắn tắt, thiếu bối cảnh |
| Consequence | Dò nhiều nơi, hỏi lại người khác, có thể bắt đầu muộn |

Ẩn số cần buổi thử trả lời: khi thông tin được gom lại, người dùng có làm tiếp hoặc báo cáo nhanh hơn không, và họ muốn tự làm hay giao cho AI khâu nào. Phần "bắt đầu muộn" chưa được chứng minh.

## 4. Cách chọn ba giải pháp

### 4.1 Solution Parking Lot ngày 17

1. Đọc ghi chú trong ngày, gom việc, đoán hạn và nhắc (AI)
2. Chuyển ảnh chụp và tin nhắn thoại thành chữ để tìm lại (AI)
3. Người dùng đánh dấu việc ngay lúc ghi, các mục đánh dấu nằm chung một chỗ (không AI)
4. Giờ cố định mỗi tối tự rà ghi chú trong 5 phút (không AI)
5. Một sổ duy nhất cho mọi việc, làm xong thì gạch (không AI)
6. Chia sẻ lịch với người liên quan để họ cùng nhắc (không AI)

### 4.2 Tiêu chí được thêm giải pháp mới (chặng 2)

Đề không cho nghĩ danh sách mới từ đầu. Chỉ được bổ sung khi các ý cũ rơi vào một trong các trường hợp:

1. Đều có chung một cơ chế vận hành y hệt nhau.
2. Chỉ khác nhau về đồ hoạ bên ngoài (giao diện, màu, câu chữ).
3. Thiếu hẳn một hướng người dùng nắm toàn quyền (User-Led / No-Inference), hoặc hướng có con người can thiệp khi AI bế tắc (Human Escalation).
4. Không thể tạo thành ba phương án đối lập cùng giải một nhiệm vụ thử.

Nhóm bổ sung theo trường hợp 3: sáu ý cũ có hướng người dùng nắm quyền (ý 3, 4, 5) nhưng không có hướng nào để con người can thiệp khi AI chưa đủ thông tin. Ý 6 có người khác tham gia nhắc, nhưng không gắn với lúc AI bế tắc.

Hướng 7 (bổ sung): AI ghép các mảnh nằm ở nhiều nơi thành một việc có nguồn, chỉ chỗ còn thiếu và gợi ý hỏi người liên quan.

### 4.3 Tiêu chí chọn ba phương án

- Cùng một Hypothesis Problem, cùng người dùng, cùng nhiệm vụ và đích đến.
- Khác nhau về cơ chế và cách chia quyền giữa người và AI, trải từ không AI đến AI tự làm.
- Mỗi phương án đánh vào nguyên nhân đã thấy và có ưu thế thật, không dựng phương án yếu để hai phương án kia thắng.
- Thử được trong khoảng 4 phút mỗi phương án.

### 4.4 Ba phương án

| | A: gắn nhãn lúc ghi | B: AI soạn nháp theo lệnh | C: AI gom và đặt nhắc trước |
|---|---|---|---|
| Từ Parking Lot | Ý 3 | Hướng 7, dựa trên ý 2 và 6 | Ý 1 |
| Người làm | Gắn nhãn Đã làm, Chưa làm, Đang vướng, sửa, nộp | Chọn nguồn, bấm soạn, sửa, hỏi đồng đội, duyệt | Xem bảng, sửa chỗ sai, nộp |
| AI làm | Không có | Trích việc, xếp cột, chỉ chỗ thiếu | Tự chọn việc, xếp cột, đặt nhắc |
| Ưu | Chính xác theo ý người dùng | Giữ quyền kiểm soát, thấy chỗ thiếu | Có sẵn bảng khi mở |
| Nhược | Tốn công gắn nhãn, quên gắn là sót | Phải biết chọn nguồn, thêm một bước duyệt | Dễ xếp nhầm cột, lẫn việc cá nhân |
| Gỡ nguyên nhân | N5, một phần N1 và N4 | N1, N5, chỉ ra N2, một phần N4 | N1, N4, N5 |

Ý 4 và 5 không được chọn vì cùng cơ chế tự làm bằng tay như A. Ý 2 và 6 được dùng bên trong B.

## 5. Nhiệm vụ thử và dữ liệu mẫu

9:00 sáng thứ Tư, cần nộp báo cáo tiến độ trước 12:00 dưới dạng bảng 3 cột Đã làm, Chưa làm, Đang vướng. Dữ liệu mẫu tổng hợp: 2 ghi chú, 1 ảnh bảng phân công, 3 tin nhắn nhóm chat.

Đáp án mong đợi: phần mở đầu đã làm; thêm 2 nguồn (ưu tiên báo cáo ngành) chưa làm; chờ số liệu quý 3 của Minh đang vướng.

### Tình huống thử lấy từ đâu

Dữ liệu mẫu là tổng hợp (đề cho phép sinh dữ liệu mẫu), nhưng loại tình huống lấy từ ba lượt phỏng vấn ngày 17.

| Chi tiết trong prototype | Nguồn |
|---|---|
| Phải tổng hợp để báo cáo trước giờ hạn | Lượt của Tuấn: tìm lại trước buổi báo cáo mentor thứ Ba |
| Cần biết đã làm gì, còn thiếu gì | Lượt của Tuấn (02:58–03:03) |
| Ảnh chụp bảng phân công ghi vắn tắt | Lượt của Huy |
| Phải hỏi lại đồng đội về loại nguồn | Lượt của Huy |
| Tin của Minh về loại nguồn không có trong app, phải hỏi lại | Lượt của Huy: ảnh chỉ ghi vắn tắt, phải nhắn hỏi nhóm |
| Là tính năng trong app Ghi chú, tin nhắn đưa vào bằng chia sẻ | Đề case 5; cách đưa tin nhắn vào là nhóm tự chọn |
| Thông tin rải ở ghi chú, ảnh, nhóm chat | Lượt của Tuấn và Huy |
| Tên Lan, Minh, slide 9, số liệu quý 3 | Dữ liệu mẫu, tự đặt |
| Báo cáo đúng 3 cột, có cột "Đang vướng" | Nhóm tự chọn định dạng, chưa có bằng chứng |

Lượt của Nguyên (họp và ghi tiêu đề) không nằm trong tình huống. Nếu người thử của Nguyên chưa từng gặp tình huống này, phiên của họ chỉ dùng để tìm chỗ tương tác bị vấp, không dùng để kết luận giá trị.

## 6. Dự đoán trước khi thử

B có vẻ khớp bằng chứng nhất vì ghép được việc đã ghi sẵn và chỉ ra chỗ thiếu. Đây là dự đoán. Next Change chỉ chốt sau khi ba người thử, và ba người chưa đủ để gọi là đã kiểm chứng.

## 7. Còn lại

- Phân công ai phụ trách A, B, C.
- Mỗi người hẹn người đã phỏng vấn ở ngày 17.
- Bật link prototype công khai, điền `prototype-link.md`.
- Mỗi người tự viết phiếu phiên test và phần đóng góp của mình.
