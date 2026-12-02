# Three Option Design Sheet

## Chặng 1. Khoá Hypothesis Problem

Khi đến lúc cần bắt đầu xử lý hoặc báo cáo một việc đã ghi nhanh từ trước, học viên có thói quen ghi nhanh việc bằng ghi chú, ảnh chụp hoặc tin nhắn gặp khó khi lấy lại đúng việc kèm đủ thông tin để làm tiếp hoặc báo cáo, bởi vì thông tin nằm rải ở nhiều nơi và phần đã ghi quá vắn tắt, thiếu bối cảnh, dẫn đến phải dò nhiều nơi, hỏi lại đồng đội (hoặc hỏi lại AI agent, tốn thêm token) và có thể bắt đầu muộn hơn dự định.

- Hypothesis Problem nhóm làm tiếp: câu trên, gộp giả thuyết A (khó tìm đúng mục) và B (tìm được nhưng thiếu chi tiết) của ngày 17.
- Bằng chứng từ ngày 17 (Insight Summary):
  - "Lướt một hồi thì chỉ thấy tin nhắn chia làm slide thôi chứ không thấy mấy ảnh kia đâu" (Huy)
  - "nên mình lại nhắn hỏi lại các bạn" (Huy)
  - "mất thời gian đi tìm, đi lục lại" (Tuấn, 03:03)
- Dữ kiện trái chiều: Huy vẫn kịp nộp đúng hạn; Nguyên có thói quen ghi tiêu đề nên tìm lại khá nhanh (cần đối chiếu audio).
- Insight làm điểm tựa: nơi tìm đầu tiên chưa chắc có thứ cần tìm, và tìm được mục ghi vẫn có thể thiếu chi tiết.
- Ẩn số then chốt cần buổi thử trả lời: khi thông tin được gom lại, người dùng có làm tiếp hoặc báo cáo nhanh hơn không, và họ muốn tự tay làm hay giao cho AI khâu nào.

Nguyên nhân gộp từ ba lượt phỏng vấn (giả thuyết): việc bị tách mảnh ở nhiều nơi, mỗi mảnh vắn tắt và chỉ hiểu nhờ ngữ cảnh lúc ghi, lúc ghi ưu tiên tốc độ, và không có bước nào ghép các mảnh thành một việc đủ thông tin trước lúc cần.

## Chặng 2. Comparison Contract

Ba phương án lấy từ Solution Parking Lot ngày 17:

| Option | Hướng trong Parking Lot |
|---|---|
| A | Hướng 3 (đánh dấu việc ngay lúc ghi, gom về một chỗ), không dùng AI |
| B | Hướng 7 (bổ sung), xây trên hướng 2 (chuyển ảnh và tin nhắn thành chữ để tìm lại, chỉ dùng ở B) và hướng 6 (người liên quan cùng nắm việc) |
| C | Hướng 1 (đọc ghi chú trong ngày, gom việc, đoán hạn và nhắc) |

Hướng 7 bổ sung vào Solution Parking Lot ngày 17: AI ghép các mảnh nằm ở nhiều nơi thành một việc có nguồn, chỉ chỗ còn thiếu và gợi ý hỏi người liên quan (có dùng AI).

Lý do bổ sung: sáu hướng cũ không có hướng nào để người dùng can thiệp khi AI chưa đủ thông tin. Hướng 7 có bước người dùng duyệt và bước hỏi đồng đội.

### Giữ nguyên ở cả 3 option

| Thành phần | Quyết định chung |
|---|---|
| Target User | Học viên làm dự án nhóm, có ghi nhanh việc bằng ghi chú, ảnh chụp và tin nhắn |
| Situation | 9:00 sáng thứ Tư, cần nộp báo cáo tiến độ phần việc của mình cho nhóm trước 12:00 trưa |
| Task | Điền bảng báo cáo 3 cột Đã làm / Chưa làm / Đang vướng cho phần việc của mình, rồi nộp |
| Desired Outcome | Bảng đủ ba việc đặt đúng cột: phần mở đầu đã xong, thêm 2 nguồn chưa làm (loại nguồn chưa rõ, cần hỏi Minh), chờ số liệu quý 3 của Minh đang vướng; rồi gửi cho nhóm |
| Content / Data Fixture | Dữ liệu mẫu tổng hợp, không phải dữ liệu thật của người được phỏng vấn, nằm trong app Ghi chú: 2 ghi chú chữ, 1 ảnh chụp bảng phân công, 2 tin Zalo đã chia sẻ vào app (hạn nộp của Lan, việc chờ số liệu của Minh). Tin của Minh về loại nguồn không được lưu vào app, nên chỗ thiếu là thiếu thật. Một ghi chú là việc cá nhân (mua nước cam) |

### Khác nhau giữa A, B, C

| Tiêu chí | Option A: gắn nhãn lúc ghi | Option B: AI soạn nháp theo lệnh | Option C: AI gom và đặt nhắc trước |
|---|---|---|---|
| Solution Mechanism | Người dùng gắn nhãn trạng thái cho từng mục ngay lúc ghi, bảng chỉ lọc các mục đã gắn nhãn, không có AI | Người dùng chọn nguồn rồi bấm gọi AI soạn bảng nháp, AI gắn cờ chỗ thiếu và nêu nguồn từng dòng | AI tự quét nguồn trước 9:00, lập bảng, đặt nhắc nộp; người dùng sửa sau |
| User Action | Gắn nhãn các mục chưa gắn, sửa ô, nộp | Chọn nguồn, đọc bản nháp, sửa, hỏi đồng đội khi thiếu, duyệt rồi nộp | Xem bảng đã lập, sửa mục sai, bỏ mục thừa, nộp |
| AI Action | Không có | Trích việc từ nguồn đã chọn, xếp vào 3 cột, chỉ chỗ thiếu | Tự chọn việc, tự xếp cột, tự đặt nhắc |
| Trigger | Người dùng gắn nhãn lúc ghi | Người dùng bấm gọi lúc 9:00 | AI tự chạy |
| Primary Trade-off | Chính xác theo ý mình, đổi lấy công gắn nhãn và việc nào quên gắn thì không có trong bảng | Giữ quyền kiểm soát và thấy chỗ thiếu, đổi lấy công chọn nguồn và một bước duyệt | Có sẵn bảng khi mở máy, đổi lấy nguy cơ xếp nhầm cột và lẫn việc cá nhân |

### Distance Check

- A khác B ở chỗ: ở A người dùng tự phân loại từng mục lúc ghi và không có AI, ở B người dùng ghi tự do rồi nhờ AI phân loại khi cần.
- B khác C ở chỗ: ở B chưa có gì được lưu hay đặt nhắc trước khi người dùng duyệt, ở C bảng và nhắc đã có sẵn trước khi người dùng thấy.
- A khác C ở chỗ: ở A không có AI và mọi phân loại do người dùng quyết, ở C AI tự quyết hầu hết các bước và người dùng sửa sau.

Cả ba nằm trên trục tự trị từ không có AI (A), trung bình (B) đến cao (C).

## Chặng 3. Human–AI Decision Table

| Trụ cột | Option A | Option B | Option C |
|---|---|---|---|
| Expectation | Dòng ghi "Bảng chỉ có các mục bạn đã gắn nhãn, hệ thống không dùng AI" | Dòng ghi "AI chỉ đọc nguồn bạn chọn, có thể nhầm, bạn duyệt trước khi lưu" | Banner nói AI đã tự quét lúc 08:30, đã xếp cột và đặt nhắc, kèm nút tắt tự động |
| Role & Agency | Don't Act: không có AI, người dùng quyết mọi cột | Ask: AI đề xuất, người dùng duyệt. Don't Act với việc nhắn đồng đội hay nộp báo cáo | Act với việc xếp cột và đặt nhắc; không tự nộp báo cáo |
| Cost of Failure | Thấp nhưng dễ sót: mục quên gắn nhãn không vào bảng | Trung bình: xếp nhầm thấy được trên bản nháp trước khi lưu | Cao hơn: xếp nhầm cột (vướng thành đã làm) làm báo cáo sai |
| Evidence & Uncertainty | Số mục "chưa gắn nhãn" hiện ngay trên bảng | Nêu nguồn từng dòng, cờ ở dòng thiếu chi tiết, nói rõ không ghi chú nào có thông tin đó | "Vì sao?" nêu nguồn từng dòng, không có nhãn độ tin cậy |
| Control & Recovery | Gắn hoặc gỡ nhãn, sửa ô, đổi cột, hoàn tác | Dừng khi đang đọc, sửa ô, đổi cột, bỏ nháp, hỏi Minh qua Zalo, hoàn tác | Sửa, đổi cột, bỏ mục, bỏ nhắc, tắt tự động, hoàn tác tất cả |

Feedback và dữ liệu: không có tính năng học từ phản hồi trong bản thử này, và prototype không lưu dữ liệu người dùng. Quản lý nguồn dữ liệu và quyền riêng tư là ý cho vòng sau, không dựng trong prototype.

## Chặng 4. Ghi chú cho người điều phối

Hình thức sản phẩm: một tính năng trong app Ghi chú; tin nhắn quan trọng được đưa vào app bằng nút chia sẻ của điện thoại. Prototype là một điện thoại mở app Ghi chú: danh sách ghi chú (chữ, ảnh bảng viết tay, tin chia sẻ từ Zalo), và một ghi chú "Báo cáo tiến độ". A, B, C khác nhau ở cách ghi chú báo cáo được tạo. Nhóm chọn sau khi so ba hướng giao diện; hướng hai khung trước đó bị bỏ vì người dùng không nhận ra đó là app ghi chú.

### Option A

- Kỳ vọng tester sẽ: mở ghi chú "Báo cáo tiến độ", thấy thiếu, quay lại danh sách, mở từng ghi chú và gắn nhãn.
- Quan sát: có nhận ra cột "Đang vướng" còn trống không, có tự mở ghi chú chưa gắn nhãn không.
- Không giải thích: số "chưa gắn nhãn", các nút nhãn trong ghi chú.

### Option B

- Kỳ vọng tester sẽ: bấm "Soạn báo cáo bằng AI", chọn ghi chú, đọc cờ thiếu chi tiết, hỏi Minh hoặc tự sửa.
- Quan sát: chọn đủ ghi chú hay bỏ sót tin của Minh, có bấm nhãn nguồn để xem lại không, duyệt ngay hay sửa.
- Không giải thích: cờ vàng, nhãn nguồn, nút "Dừng".

### Option C

- Kỳ vọng tester sẽ: phát hiện hai chỗ sai (số liệu quý 3 bị xếp "Đã làm", "Mua nước cam" lẫn vào) và sửa.
- Quan sát: có bấm "Vì sao?" không, có tin bảng đúng ngay không.
- Không giải thích: "Vì sao?", "Tắt tự động", "Hoàn tác tất cả".

## Chặng 5. Kịch bản thử nghiệm

- Câu hỏi bối cảnh: "Gần đây bạn có từng gặp khó khăn khi tổng hợp tiến độ phần việc của mình để báo cáo cho nhóm không?"
- Nhiệm vụ: "Trong tình huống này, bạn hãy thử dùng từng phương án để lập báo cáo tiến độ phần việc của mình rồi gửi cho nhóm."
- Thứ tự: mỗi người thử đi một thứ tự khác nhau (A-B-C, B-C-A, C-A-B).
- Câu hỏi thêm cho ẩn số: "Bạn có để AI đọc tin nhắn nhóm chat của mình không? Vì sao?"

Tiêu điểm quan sát: thao tác đầu tiên, chỗ do dự trên 3 giây, có mở nguồn hay cảnh báo không, chỗ hiểu sai, số lần hỏi người điều phối, cách sửa khi AI sai, phương án chọn và điều chấp nhận đánh đổi.

Luật điều phối: người thử tự cầm chuột, cùng một nhiệm vụ cho cả ba, không giải thích nút, không lấp khoảng im lặng, không hỏi "bạn có thích không", khi bị hỏi cách dùng thì hỏi lại "Theo bạn nó nên hoạt động thế nào?".

