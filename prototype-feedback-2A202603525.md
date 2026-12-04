# Prototype Feedback Note

Người điều phối: Bùi Gia Huy, 2A202603525

Tester và bối cảnh: Sinh viên, là người đã phỏng vấn ở Day 17. Thử trực tiếp, người thử tự thao tác lần lượt cả 3 phương án theo kịch bản Chặng 5 trên app Ghi chú.

Thứ tự thử A/B/C: A → B → C

| Tiêu điểm quan sát | Hành vi thực tế |
|---|---|
| First Action: bấm hoặc nhìn vào đâu đầu tiên | Bấm mở khóa màn hình → chọn app Ghi chú. Ở A: xem từng thư mục rồi vào "Tất cả ghi chú", đọc mục gắn thẻ để gom ghi chú và làm theo. Ở B: bấm thẳng vào "Tất cả ghi chú" → chọn "Soạn báo cáo bằng AI". Ở C: tiếp tục bấm thẳng vào "Tất cả ghi chú" theo thói quen nên ban đầu không thấy thẻ báo cáo AI ở màn Thư mục. |
| Hesitation: chỗ do dự, hiểu sai | Ở A: ngập ngừng 2 lần — lần 1 sau khi gắn thẻ xong chưa biết bước tiếp theo để tổng hợp và gửi (cần điều phối viên gợi ý mới quay ra tạo thư mục mới); lần 2 đặt tên thư mục xong lại chưa biết làm gì tiếp trước khi tự bấm "Biến thành Thư mục thông minh". Ở C: bấm vào "Tất cả ghi chú" không thấy AI đâu nên hỏi "AI đâu rồi?" (cần điều phối viên nhắc xem lại kỹ mới quay ra màn Thư mục thấy thẻ AI soạn sẵn). |
| Evidence Checking: có đọc nguồn, cảnh báo không | Ở A: đọc hướng dẫn gắn thẻ và kiểm tra lại ghi chú trong thư mục thông minh trước khi xem bản gửi. Ở B: tự chọn lọc các ghi chú cần thiết cho AI đọc, rà bảng nháp và xem lại trước khi gửi. Ở C: đọc phần AI tổng hợp, đọc mục AI đang phân vân (bấm "Thêm vào Chưa làm" và nhận xét "AI này biết hỏi đấy"), chú ý phần nguồn để đối chiếu ("có cả nguồn để kiểm chứng nữa này"). |
| Control & Recovery: dùng cách nào để sửa | Ở A: tạo Thư mục thông minh lọc theo nhãn rồi kiểm tra lại danh sách trước khi gửi. Ở B: chủ động chọn ghi chú đầu vào, tích/chỉnh các mục vào Đã làm / Chưa làm / Đang vướng trên bảng nháp rồi mới duyệt và lưu. Ở C: bấm thử các nút bật/tắt tự động, "Bỏ nhắc", "Hoàn tác" (nhận xét "tính năng này ok"), xử lý mục AI phân vân ("Thêm vào Chưa làm"), chỉnh nhãn Đã làm / Chưa làm / Đang vướng rồi mới gửi. |
| Selected Option (A / B / C) | C |
| Trade-offs: chọn và chấp nhận mất gì | Chọn C vì tiện lợi và có đủ các tính năng cần thiết để giải quyết công việc (soạn sẵn, hỏi lại chỗ phân vân, có nguồn kiểm chứng và nút tắt tự động/bỏ nhắc/hoàn tác). Chấp nhận đánh đổi để AI đọc tin nhắn vì người thử cho rằng mình chỉ là học viên AI nên không có thông tin bảo mật. |
| Counter-evidence: điều ngược kỳ vọng | Kỳ vọng ở C là người dùng thấy ngay báo cáo AI soạn sẵn khi mở app, nhưng thực tế người thử vẫn bấm thẳng vào "Tất cả ghi chú" theo thói quen từ A và B, không thấy AI ở đâu và phải hỏi điều phối viên. |

## OBSERVED (nguyên văn và thao tác, không suy đoán)

- Mở đầu: bấm mở khóa màn hình, chọn ứng dụng Ghi chú.
- Cách 1 (A): xem từng thư mục rồi vào "Tất cả ghi chú", đọc hướng dẫn gắn thẻ để gom ghi chú và làm theo. Gắn thẻ xong thì ngập ngừng chưa biết làm gì tiếp; điều phối viên gợi ý ("bình thường khi checklist xong thì làm gì để tổng hợp rồi gửi") → người thử quay lại tạo thư mục mới, đặt tên thư mục → lại ngập ngừng chưa biết làm gì tiếp → tự bấm "Biến thành Thư mục thông minh" để lọc các ghi chú vừa gắn nhãn → bấm biểu tượng dấu tích (V) → mở thư mục vừa tạo kiểm tra xem đúng ghi chú chưa → bấm "Xem bản gửi" → bấm "Gửi cho nhóm". Người thử nhận xét cách 1 "rườm rà, không tự nhiên".
- Cách 2 (B): bấm thẳng vào "Tất cả ghi chú" → chọn "Soạn báo cáo bằng AI" → tự chọn các ghi chú cần thiết cho AI đọc → bấm "Soạn bảng nháp" → xem bảng nháp, tích/chỉnh các mục vào Đã làm / Chưa làm / Đang vướng → bấm "Duyệt và lưu" → xem lại rồi bấm "Gửi cho nhóm". Người thử nhận xét cách 2 "dễ làm hơn, đỡ bị phức tạp như cách 1".
- Cách 3 (C): bấm vào "Tất cả ghi chú" nhưng không thấy gì → hỏi "AI đâu rồi?". Điều phối viên nói cần xem lại kỹ → người thử quay lại màn hình Thư mục thấy thẻ "AI đã soạn sẵn báo cáo tiến độ" và đoán "chắc lần này là soạn sẵn hết rồi gì" → bấm vào đọc những gì AI tổng hợp → bấm thử các nút bật/tắt tự động, bỏ nhắc, hoàn tác và nhận xét "tính năng này ok" → đọc mục AI đang phân vân, bấm "Thêm vào Chưa làm" rồi nói "AI này biết hỏi đấy" → xem các ghi chú AI soạn sẵn, chỉnh nhãn Đã làm / Chưa làm / Đang vướng → thấy phần nguồn thì nói "có cả nguồn để kiểm chứng nữa này" → bấm "Xem bản gửi" → bấm "Gửi cho nhóm".
- Tổng quan: người thử chọn phương án C vì tiện lợi và có nhiều tính năng cần thiết để giải quyết công việc.
- Đánh đổi và câu hỏi AI đọc tin nhắn: người thử chấp nhận đánh đổi để AI đọc tin nhắn vì cho rằng mình chỉ là học viên AI nên cũng không có gì bảo mật.

Ghi chú: các cụm trong ngoặc kép được ghi theo lời tường thuật lại của điều phối viên sau phiên thử.

## INTERPRETED

- Phương án A tạo ma sát thao tác lớn nhất: việc tách rời bước gắn thẻ (trong *Tất cả ghi chú*) với bước tạo *Thư mục thông minh* (ngoài màn *Thư mục*) không tự nhiên với thói quen người dùng, khiến người thử khựng 2 lần và cần gợi ý.
- Phương án B dễ nắm bắt hơn A vì điểm kích hoạt đặt ngay trong *Tất cả ghi chú*; người thử chủ động chọn lọc ghi chú cần thiết và hoàn thành trọn luồng không cần trợ giúp.
- Phương án C được chọn vì tiết kiệm công soạn mà vẫn tạo được sự yên tâm nhờ 3 điểm rõ ràng: AI biết hỏi lại ở mục phân vân, có nguồn đối chiếu và có nút kiểm soát (tắt tự động, bỏ nhắc, hoàn tác). Tuy nhiên, vị trí đặt thẻ AI soạn sẵn ngoài màn *Thư mục* lệch với thói quen bấm thẳng vào *Tất cả ghi chú*.

## DECIDED, NEXT CHANGE

- Ở phương án C, đặt thêm lối vào thẻ "Báo cáo AI đã soạn sẵn" ngay đầu màn hình *Tất cả ghi chú* (song song với màn *Thư mục*). Lý do: người thử chọn C nhưng bước đầu lại bấm thẳng vào *Tất cả ghi chú* theo thói quen nên không tìm thấy AI và phải hỏi điều phối viên.

## STILL UNPROVEN

- Phiên mới có 1 người thử và vẫn chạy theo thứ tự A → B → C, chưa kiểm chứng được kết quả khi xoay vòng thứ tự sang B → C → A hoặc C → A → B.
- Quan điểm chấp nhận cho AI đọc tin nhắn xuất phát từ bối cảnh cá nhân người thử (học viên AI, không có dữ liệu bảo mật), chưa đại diện cho người dùng có thông tin nhạy cảm hơn.
- Ở A và C có 2 lần điều phối viên gợi ý bằng lời nên chưa chắc người dùng tự vượt qua điểm vấp khi không có người hỗ trợ.
