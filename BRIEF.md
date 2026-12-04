# Brief lab ngày 19: từ insight đến prototype

Nhóm Đại, case 5 (ghi chú, gom việc từ ghi chú). Hạn nộp theo hướng dẫn lab: 23:59 thứ Sáu, ngày 4/12.

Prototype cho nhóm (có tên A, B, C): https://claude.ai/artifact/MGW2K94DSxCLLHRdKNCEAd

Prototype cho người thử (không hiện tên phương án): https://claude.ai/artifact/FRZA441pvbXSDUk12gpyNa

## 1. Đã chốt gì

| Phần | Đã chốt |
|---|---|
| Giả thuyết | Gộp giả thuyết A (khó tìm đúng mục) và B (tìm được nhưng thiếu chi tiết) của ngày 17 |
| Nhiệm vụ thử | 9:00 sáng, lập báo cáo tiến độ 3 phần Đã làm, Chưa làm, Đang vướng, nộp trước 12:00 |
| Ba phương án | A gắn nhãn lúc ghi (không AI), B AI soạn nháp theo lệnh, C AI soạn sẵn và nhắc trước |
| Hình thức | Một tính năng trong app Ghi chú; tin nhắn Zalo đưa vào app bằng nút chia sẻ |
| Giao diện | Một điện thoại mở app Ghi chú, sau khi so ba hướng giao diện |
| Parking Lot | Thêm hướng 7 (có người can thiệp khi AI thiếu thông tin) |

## 2. Insight từ ngày 17

| # | Insight | Bằng chứng nguyên văn |
|---|---|---|
| 1 | Nơi tìm đầu tiên chưa chắc có thứ cần tìm | "Lướt một hồi thì chỉ thấy tin nhắn chia làm slide thôi chứ không thấy mấy ảnh kia đâu" (Huy) |
| 2 | Tìm được mục ghi vẫn có thể thiếu chi tiết | "nên mình lại nhắn hỏi lại các bạn" (Huy) |
| 3 | Có thói quen ghi tiêu đề thì tìm lại có thể nhanh | "Nếu mà tìm lại thì sẽ khá là nhanh" (Nguyên) |

Lượt của Tuấn: thông tin rải ở nhiều nơi, "mất thời gian đi tìm, đi lục lại" (03:03), có lúc hỏi lại AI agent và tốn thêm token.

Kết luận ngày 17: giả thuyết A chưa đủ bằng chứng, vì thấy công dò tìm nhưng chưa ai kể bị bắt đầu muộn. Giả thuyết B được ủng hộ trong lượt của Huy. Huy vẫn kịp nộp đúng hạn.

## 3. Nguyên nhân (giả thuyết)

| # | Nguyên nhân | Từ đâu |
|---|---|---|
| N1 | Một việc bị tách mảnh ở nhiều nơi | Huy, Tuấn |
| N2 | Mỗi mảnh vắn tắt, chỉ hiểu nhờ ngữ cảnh lúc ghi | Huy ("chỉ nhớ mang máng") |
| N3 | Lúc ghi ưu tiên tốc độ hơn đủ ý | Huy (về gấp), Nguyên (ghi không kịp) |
| N4 | Không biết mảnh ở đâu nên đoán chỗ tìm đầu tiên và đoán sai | Huy (mở nhóm chat trước) |
| N5 | Ghi chú, ảnh, chat lưu nội dung chứ không lưu "việc", nên không có điểm nào ghép lại | Suy ra từ N1 đến N4 |

Gốc rễ: việc được ghi thành mảnh rời, vắn tắt, ở nhiều chỗ, và không có bước nào ghép chúng lại trước lúc cần.

## 4. Hypothesis Problem

Khi đến lúc cần bắt đầu xử lý hoặc báo cáo một việc đã ghi nhanh từ trước, học viên có thói quen ghi nhanh việc bằng ghi chú, ảnh chụp hoặc tin nhắn gặp khó khi lấy lại đúng việc kèm đủ thông tin để làm tiếp hoặc báo cáo, bởi vì thông tin nằm rải ở nhiều nơi và phần đã ghi quá vắn tắt, thiếu bối cảnh, dẫn đến phải dò nhiều nơi, hỏi lại đồng đội (hoặc hỏi lại AI agent, tốn thêm token) và có thể bắt đầu muộn hơn dự định.

| Thành tố | Nội dung |
|---|---|
| Situation | Đến lúc cần bắt đầu xử lý hoặc báo cáo một việc đã ghi nhanh |
| User | Học viên có thói quen ghi nhanh bằng ghi chú, ảnh, tin nhắn |
| Job | Lấy lại đúng việc kèm đủ thông tin để làm tiếp hoặc báo cáo |
| Barrier | Thông tin rải nhiều nơi, ghi vắn tắt, thiếu bối cảnh |
| Consequence | Dò nhiều nơi, hỏi lại người khác, có thể bắt đầu muộn |

Ẩn số cần buổi thử trả lời:
- Khi thông tin được gom lại, người dùng có làm tiếp hoặc báo cáo nhanh hơn không.
- Họ muốn tự làm hay giao cho AI khâu nào.
- Họ có chịu để AI đọc tin nhắn nhóm chat không.

Phần "bắt đầu muộn" chưa được chứng minh.

## 5. Cách chọn ba giải pháp

### 5.1 Solution Parking Lot ngày 17

1. Đọc ghi chú trong ngày, gom việc, đoán hạn và nhắc (AI)
2. Chuyển ảnh chụp và tin nhắn thoại thành chữ để tìm lại (AI)
3. Người dùng đánh dấu việc ngay lúc ghi, các mục đánh dấu nằm chung một chỗ (không AI)
4. Giờ cố định mỗi tối tự rà ghi chú trong 5 phút (không AI)
5. Một sổ duy nhất cho mọi việc, làm xong thì gạch (không AI)
6. Chia sẻ lịch với người liên quan để họ cùng nhắc (không AI)

### 5.2 Tiêu chí được thêm giải pháp mới (chặng 2)

Đề không cho nghĩ danh sách mới từ đầu. Chỉ được bổ sung khi các ý cũ rơi vào một trong các trường hợp:

1. Đều có chung một cơ chế vận hành y hệt nhau.
2. Chỉ khác nhau về đồ hoạ bên ngoài (giao diện, màu, câu chữ).
3. Thiếu hẳn một hướng người dùng nắm toàn quyền (User-Led / No-Inference), hoặc hướng có con người can thiệp khi AI bế tắc (Human Escalation).
4. Không thể tạo thành ba phương án đối lập cùng giải một nhiệm vụ thử.

Nhóm bổ sung theo trường hợp 3. Sáu ý cũ có hướng người dùng nắm quyền (ý 3, 4, 5) nhưng không có hướng nào để con người can thiệp khi AI chưa đủ thông tin. Ý 6 có người khác tham gia nhắc, nhưng không gắn với lúc AI bế tắc.

Hướng 7 (bổ sung): AI ghép các mảnh nằm ở nhiều nơi thành một việc có nguồn, chỉ chỗ còn thiếu và gợi ý hỏi người liên quan.

### 5.3 Tiêu chí chọn ba phương án

- Cùng một Hypothesis Problem, cùng người dùng, cùng nhiệm vụ và đích đến.
- Khác nhau về cơ chế và cách chia quyền giữa người và AI, trải từ không AI đến AI tự làm.
- Mỗi phương án đánh vào nguyên nhân đã thấy và có ưu thế thật, không dựng phương án yếu để hai phương án kia thắng.
- Thử được trong khoảng 4 phút mỗi phương án.

### 5.4 Ba phương án

| | A: gắn thẻ lúc ghi | B: AI soạn nháp theo lệnh | C: AI tự sắp xếp và soạn sẵn |
|---|---|---|---|
| Từ Parking Lot | Ý 3 | Hướng 7, dựa trên ý 2 và 6 | Ý 1 |
| Trong app | Gắn thẻ cho ghi chú (từng cái hoặc chọn nhiều), tạo Thư mục thông minh lọc theo thẻ, báo cáo gom theo thẻ trạng thái | Bấm "Soạn báo cáo bằng AI", chọn ghi chú (có Chọn tất cả), AI soạn nháp | AI đã xếp ghi chú vào thư mục Nhóm Marketing, Kinh tế vi mô, Cá nhân và soạn sẵn báo cáo, nhắc nộp 11:00 |
| Người làm | Gắn thẻ, tạo thư mục, sửa câu chữ, gửi | Chọn ghi chú, sửa, xác nhận hạn đã qua, hỏi Minh, duyệt, gửi | Trả lời các câu AI hỏi lại, chuyển thư mục nếu sai, gửi |
| AI làm | Không có | Phân loại mục đích, bỏ việc cá nhân, trích việc, xếp cột, chỉ chỗ thiếu | Phân loại, xếp thư mục, soạn báo cáo, đặt nhắc, đánh dấu chỗ chưa chắc |
| Ưu | Chính xác theo ý người dùng | Giữ quyền kiểm soát, thấy chỗ thiếu | Có sẵn báo cáo khi mở |
| Nhược | Tốn công gắn thẻ, quên gắn là sót, câu chữ thô | Phải chọn ghi chú, thêm một bước duyệt | Phải tin AI đọc hết ghi chú, dễ duyệt lướt |
| Gỡ nguyên nhân | N5, một phần N1 và N4 | N1, N5, chỉ ra N2, một phần N4 | N1, N4, N5 |

Ý 4 và 5 không được chọn vì cùng cơ chế tự làm bằng tay như A. Ý 2 và 6 được dùng bên trong B.

## 6. Hình thức và giao diện

Theo đề, đây là một tính năng trong app Ghi chú. App ghi chú không tự đọc được Zalo, nên tin nhắn quan trọng được đưa vào bằng nút "Chia sẻ" của điện thoại.

Giao diện là một điện thoại mở app Ghi chú. Nhóm đã so ba hướng (hai khung, từng việc một, tin nhắn nháp): https://claude.ai/artifact/Hm3GWdQjjPeanJFL3wfYuh. Hướng hai khung bị bỏ vì người dùng không nhận ra đó là app ghi chú.

## 7. Nhiệm vụ thử và dữ liệu mẫu

Hôm nay là thứ Năm 3/12, 9:00 sáng; báo cáo nộp trước 12:00. Dữ liệu mẫu tổng hợp, không phải dữ liệu thật của người được phỏng vấn: 16 ghi chú trong app Ghi chú, rải từ 25/10 đến hôm qua (hôm nay thứ Năm 3/12), từ ghi chú chữ, ảnh chụp bảng, ghi âm đã chuyển chữ, và tin chia sẻ từ Zalo, Messenger, Discord. Gồm việc nhóm Marketing, một bài tập môn khác, việc cá nhân, một ghi chú lẫn việc nhóm với việc cá nhân, một ý tưởng không phải việc, và một ghi chú cũ có hạn 2/12 đã qua. Tin của Minh về loại nguồn không có trong app.

Kết quả mong đợi:

| Cột | Nội dung |
|---|---|
| Đã làm | Phần mở đầu (slide 1 đến 3); đã gửi Minh link khảo sát |
| Chưa làm | Thêm 2 nguồn slide 9 (loại nguồn chưa rõ); hoàn thiện slide 9 (hạn 5/12); gửi Lan slide 4 đến 6 |
| Đang vướng | Chờ số liệu quý 3 của Minh; chưa rõ loại nguồn, cần hỏi Minh |

Ghi chú có hạn 2/12 đã qua phải được hỏi lại là xong hay chưa. Việc cá nhân, bài tập môn khác, lịch họp và ý tưởng không vào báo cáo. Mục Đang vướng có thể ghi thêm "đang vướng gì" và "hạn kế tiếp".

### Tình huống thử lấy từ đâu

Dữ liệu là mẫu (đề cho phép sinh dữ liệu mẫu), nhưng loại tình huống lấy từ ba lượt phỏng vấn ngày 17.

| Chi tiết trong prototype | Nguồn |
|---|---|
| Phải tổng hợp để báo cáo trước giờ hạn | Lượt của Tuấn: tìm lại trước buổi báo cáo mentor thứ Ba |
| Cần biết đã làm gì, còn thiếu gì | Lượt của Tuấn (02:58–03:03) |
| Ảnh chụp bảng phân công ghi vắn tắt | Lượt của Huy |
| Tìm được vẫn thiếu chi tiết, phải hỏi lại | Lượt của Huy |
| Thông tin rải ở ghi chú, ảnh, tin nhắn | Lượt của Tuấn và Huy |
| Là tính năng trong app Ghi chú, tin nhắn đưa vào bằng chia sẻ | Đề case 5; cách đưa tin nhắn vào là nhóm tự chọn |
| Tên Lan, Minh, slide 9, số liệu quý 3 | Dữ liệu mẫu, tự đặt |
| Báo cáo đúng 3 cột, có cột "Đang vướng" | Nhóm tự chọn định dạng, chưa có bằng chứng |

Lượt của Nguyên (họp và ghi tiêu đề) không nằm trong tình huống. Nếu người thử của Nguyên chưa từng gặp tình huống này, phiên của họ chỉ dùng để tìm chỗ tương tác bị vấp, không dùng để kết luận giá trị.

## 8. Cách chạy phiên thử (20 phút mỗi người)

Mỗi thành viên dẫn người thử trực tiếp, dùng link không hiện tên phương án. Link hỗ trợ ba thứ tự luân phiên; hồ sơ của ba phiên đã ghi thứ tự A → B → C cho cả ba:

| Phiên / thứ tự ghi trong feedback | Thứ tự | Link |
|---|---|---|
| Tuấn | A, B, C | https://claude.ai/artifact/FRZA441pvbXSDUk12gpyNa#s1 |
| Huy | A, B, C | https://claude.ai/artifact/FRZA441pvbXSDUk12gpyNa#s1 |
| Nguyên | A, B, C | https://claude.ai/artifact/FRZA441pvbXSDUk12gpyNa#s1 |

Các link `#s2` và `#s3` vẫn có sẵn để xoay thứ tự ở vòng kiểm chứng sau; ba phiên hiện tại chưa xoay vòng.

- Phút 0 đến 2: câu bối cảnh.
- Phút 2 đến 14: người thử tự làm cả ba phương án, khoảng 4 phút mỗi phương án.
- Phút 14 đến 18: hỏi so sánh.
- Phút 18 đến 20: ghi phiếu.

Câu hỏi và luật điều phối nằm ở chặng 5 của [three-option-design-sheet.md](three-option-design-sheet.md). Bấm "Đặt lại" ở thanh trên trước mỗi người thử mới.

## 9. Phân công

| Thành viên | Phụ trách phương án | Người thử (đã phỏng vấn ngày 17) | Thứ tự | Giờ hẹn |
|---|---|---|---|---|
| Bùi Đức Tuấn | Cùng nhóm rà A/B/C | Sinh viên đã phỏng vấn ngày 17 (trực tiếp) | A, B, C (#s1) | Đã hoàn thành |
| Bùi Gia Huy | Rà, đánh giá và góp ý cải tiến A/B/C theo app Ghi chú iPhone | Người đã phỏng vấn ngày 17 (trực tiếp) | A, B, C | Đã hoàn thành |
| Đinh Trần Nguyên | Cùng nhóm rà A/B/C | Người thử trực tiếp; tình huống và dữ liệu trong prototype được giả lập theo kịch bản Chặng 5 | A, B, C | Đã hoàn thành |

Code prototype do Claude dựng, và đã khai trong `ai-support-log.md`. "Phụ trách" nghĩa là người đó rà, góp ý và trả lời về phương án của mình.

## 10. Dự đoán trước khi thử và kết quả sau thử

B có vẻ khớp bằng chứng nhất vì ghép được việc đã ghi sẵn và chỉ ra chỗ thiếu; đây là dự đoán trước phiên thử. Sau ba phiên trực tiếp, Tuấn và Huy chọn C, Nguyên chọn B. Mẫu nhỏ này giúp nhóm chọn một Next Change cho vòng sau, chưa chứng minh phương án nào tốt nhất hay có giá trị thị trường.

## 11. Trạng thái hoàn thành và phần còn lại

- Ba phiếu feedback đã được điền; cả ba phiên (Tuấn, Huy, Nguyên) đều là kiểm thử trực tiếp. Bối cảnh và dữ liệu thử là giả lập theo kịch bản Chặng 5.
- Bảng phân công và tổng hợp nhóm đã được cập nhật. Next Change là đề xuất vòng sau, chưa phải thay đổi đã triển khai hoặc kiểm chứng.
- README mục 4 đã được điền theo các đóng góp được ghi trong brief, feedback notes và AI Support Log.
- `ai-support-log.md` đã ghi các mục Claude của Tuấn, Antigravity của Huy, ChatGPT của Nguyên và lượt hỗ trợ Codex khi đối chiếu, hoàn thiện repo theo rubric.
- Việc dán link repo vào Lab Submission là bước nộp ngoài repo; từng thành viên cần xác nhận đã làm.
