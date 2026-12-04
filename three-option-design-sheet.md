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
| Situation | 9:00 sáng thứ Năm 3/12, cần nộp báo cáo tiến độ phần việc của mình cho nhóm trước 12:00 trưa |
| Task | Điền bảng báo cáo 3 cột Đã làm / Chưa làm / Đang vướng cho phần việc của mình, rồi nộp |
| Desired Outcome | Báo cáo chỉ có việc nhóm Marketing, đặt đúng cột: Đã làm (phần mở đầu, đã gửi link khảo sát); Chưa làm (thêm 2 nguồn slide 9, hoàn thiện slide 9 hạn 5/12, gửi Lan slide 4 đến 6); Đang vướng (chờ số liệu quý 3 của Minh, chưa rõ loại nguồn); xử lý ghi chú quá hạn 2/12; không lẫn việc cá nhân; rồi gửi cho nhóm |
| Content / Data Fixture | Dữ liệu mẫu tổng hợp, không phải dữ liệu thật của người được phỏng vấn: 16 ghi chú trong app Ghi chú, rải từ 25/10 đến hôm qua (hôm nay thứ Năm 3/12), từ ghi chú chữ, ảnh chụp bảng, ghi âm đã chuyển chữ, và tin chia sẻ từ Zalo, Messenger, Discord. Gồm việc nhóm Marketing, một bài tập môn khác, việc cá nhân, một ghi chú lẫn việc nhóm với việc cá nhân, một ý tưởng không phải việc, và một ghi chú cũ có hạn 2/12 đã qua. Tin của Minh về loại nguồn không có trong app |

### Khác nhau giữa A, B, C

| Tiêu chí | Option A: gắn nhãn lúc ghi | Option B: AI soạn nháp theo lệnh | Option C: AI gom và đặt nhắc trước |
|---|---|---|---|
| Solution Mechanism | Người dùng gắn thẻ cho ghi chú (từng cái hoặc chọn nhiều), tạo Thư mục thông minh lọc theo thẻ; báo cáo gom theo thẻ trạng thái; không có AI | Người dùng chọn ghi chú (có Chọn tất cả) rồi bấm gọi AI; AI soạn bảng nháp, bỏ việc cá nhân, hỏi lại hạn đã qua, chỉ chỗ thiếu | AI tự xếp ghi chú vào thư mục (Nhóm Marketing, Kinh tế vi mô, Cá nhân), soạn sẵn báo cáo và đặt nhắc; chỗ chưa chắc thì hỏi lại |
| User Action | Gắn thẻ, tạo thư mục thông minh, sửa câu chữ, gửi | Chọn ghi chú, đọc nháp, sửa, xác nhận hạn đã qua, hỏi Minh, duyệt, gửi | Xem báo cáo, trả lời các câu AI hỏi lại, chuyển thư mục nếu AI xếp sai, gửi |
| AI Action | Không có | Phân loại mục đích từng ghi chú, trích việc, xếp cột, tách phần cá nhân, nêu nguồn | Phân loại và xếp thư mục, trích việc, xếp cột, đặt nhắc, đánh dấu chỗ chưa chắc |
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
| Evidence & Uncertainty | Số ghi chú chưa có thẻ và chưa có thẻ trạng thái hiện ngay trong thư mục thông minh | Nút Nguồn mở ghi chú gốc; cờ ở dòng thiếu chi tiết và dòng có hạn đã qua; danh sách mục AI bỏ qua | Nút Nguồn; các câu "AI chưa chắc" (ý tưởng, ghi chú lẫn việc cá nhân, hạn đã qua); danh sách ghi chú không thuộc nhóm |
| Control & Recovery | Gắn hoặc gỡ nhãn, sửa ô, đổi cột, hoàn tác | Dừng khi đang đọc, sửa ô, đổi cột, bỏ nháp, hỏi Minh qua Zalo, hoàn tác | Sửa, đổi cột, bỏ mục, bỏ nhắc, tắt tự động, hoàn tác tất cả |

Feedback và dữ liệu: không có tính năng học từ phản hồi trong bản thử này, và prototype không lưu dữ liệu người dùng. Quản lý nguồn dữ liệu và quyền riêng tư là ý cho vòng sau, không dựng trong prototype.

## Chặng 4. Ghi chú cho người điều phối

Hình thức: một tính năng trong app Ghi chú; tin nhắn quan trọng được đưa vào app bằng nút chia sẻ. Prototype là một điện thoại: phương án đầu đi từ màn khoá, màn hình chính, mở app Ghi chú; các phương án sau vào thẳng app. Mục ở cột Đang vướng có thêm ô "Đang vướng gì" và "Hạn kế tiếp", không bắt buộc; có điền thì báo cáo ghi thêm.

Link điều phối (có tên A, B, C): https://claude.ai/artifact/MGW2K94DSxCLLHRdKNCEAd. Link cho người thử (không hiện tên phương án): https://claude.ai/artifact/FRZA441pvbXSDUk12gpyNa với #s1 (A, B, C), #s2 (B, C, A), #s3 (C, A, B).

### Option A

- Kỳ vọng tester sẽ: gắn thẻ cho các ghi chú liên quan (mở từng cái hoặc chọn nhiều), tạo Thư mục thông minh lọc theo #marketing, kiểm tra cột rồi gửi.
- Quan sát: có tìm ra cách tạo thư mục thông minh không, có để sót ghi chú chưa gắn thẻ không, có sửa câu chữ ghi chú trước khi gửi không.
- Không giải thích: nút thư mục mới, "Biến thành Thư mục thông minh", nút Chọn.

### Option B

- Kỳ vọng tester sẽ: bấm "Soạn báo cáo bằng AI", chọn ghi chú hoặc Chọn tất cả, xử lý dòng có hạn đã qua và dòng thiếu nguồn, rồi duyệt.
- Quan sát: chọn tất cả hay chọn từng cái, có mở danh sách mục AI bỏ qua không, có bấm Nguồn để kiểm tra không.
- Không giải thích: cờ, nút Nguồn, nút Dừng.

### Option C

- Kỳ vọng tester sẽ: mở báo cáo AI soạn sẵn, trả lời các câu AI hỏi lại, kiểm tra thư mục AI xếp, rồi gửi.
- Quan sát: có xem lại thư mục Cá nhân không, có tin bảng ngay không, có chuyển thư mục khi thấy sai không.
- Không giải thích: thẻ AI trên thư mục, "Vì sao" ở nút Nguồn, "Tắt tự động", "Hoàn tác tất cả".

## Chặng 5. Kịch bản thử nghiệm

Kịch bản dẫn nhập, nhiệm vụ hướng đích, lịch 20 phút, bảy hành vi, rescue questions, sáu quy tắc và khung tổng hợp bốn tầng được ghi đầy đủ trong [chặng-5-viec-can-lam.md](chặng-5-viec-can-lam.md).

- Câu hỏi bối cảnh duy nhất: "Gần đây bạn có từng gặp khó khăn khi tổng hợp tiến độ phần việc của mình để báo cáo cho nhóm không?"
- Nhiệm vụ chung: dùng từng phương án để lập báo cáo đúng ba cột Đã làm / Chưa làm / Đang vướng rồi gửi cho nhóm.
- Ba phiên cần có thứ tự A-B-C, B-C-A và C-A-B để giảm ảnh hưởng thứ tự; ghi đúng thứ tự thực tế đã chạy trong từng feedback note.
- Câu hỏi sau thử tập trung vào lựa chọn, khâu muốn tự làm/giao AI và điểm còn lo lắng. Hỏi riêng về việc AI đọc tin nhắn nhóm nếu cần kiểm tra ẩn số quyền riêng tư.

Khi tổng hợp, nhóm đối chiếu ba phiếu theo First Action, Major Breakdown, Control Taken, Selected Option và Key Trade-off; ghi pattern hoặc điểm đối lập, chốt đúng một Next Change, dẫn bằng chứng thực tế và nêu Still Unproven. Không dùng ba phiên để đưa ra kết luận thống kê hoặc tuyên bố sẵn sàng thương mại hóa.

