# Prototype Feedback Note

Người điều phối: Bùi Đức Tuấn, 2A202603902

Tester và bối cảnh: sinh viên, là người tôi đã phỏng vấn ở Day 17. Thử trực tiếp, người thử tự thao tác trên link người thử. Với câu hỏi bối cảnh về khó khăn khi tổng hợp tiến độ để báo cáo nhóm, người thử trả lời giống như ở buổi phỏng vấn Day 17.

Thứ tự thử A/B/C: link #s1, tức A rồi B rồi C.

| Tiêu điểm quan sát | Hành vi thực tế |
|---|---|
| First Action: bấm hoặc nhìn vào đâu đầu tiên | Nhìn vào "Tất cả ghi chú" vì đây là chỗ họ thường dùng. |
| Hesitation: chỗ do dự, hiểu sai | Ở A, dừng hơn 3 giây khi cố nhớ lại thông tin trong ghi chú được nhắc tới khi nào để gắn nhãn. Ở B, hiểu nhầm dòng gửi tin nhắn hỏi Minh chỉ là một ghi chú. Cần tôi giúp một lần ở A, bước gắn nhãn tay. |
| Evidence Checking: có đọc nguồn, cảnh báo không | A: có xem dòng báo số ghi chú chưa có thẻ, nhưng lúc đó chọn tất cả và gắn "đã làm", không kiểm lại kỹ. B: bỏ qua phần những ghi chú AI đã bỏ ra khỏi báo cáo, người thử nói là vì phần này quá nhỏ. C: có mở xem những ghi chú AI bỏ qua. |
| Control & Recovery: dùng cách nào để sửa | Bấm "Tắt tự động", bấm "Bỏ". Ô "Đang vướng" thường để trống. Những chỗ không sửa thì người thử nói là vì tin AI. |
| Selected Option (A / B / C) | C, người thử nói chắc chắn chọn C. |
| Trade-offs: chọn và chấp nhận mất gì | Chấp nhận để AI tham gia vào toàn bộ ghi chú, đổi lại ít bước hơn. |
| Counter-evidence: điều ngược kỳ vọng | B được thiết kế để người dùng tự chọn và duyệt kỹ, nhưng người thử chọn tất cả để AI đọc hết, nên thực tế dùng B không khác gì C. |

## OBSERVED (nguyên văn và thao tác, không suy đoán)

- Thời gian: A mất lâu nhất, khoảng 5 đến 7 phút. B khoảng 3 phút. C khoảng 1 phút.
- A: người thử thấy quá nhiều bước, phiền vì phải tạo thư mục và gắn nhãn thủ công từng ghi chú một. Tôi đã giúp một lần, giải thích rằng gắn nhãn trước là để nhớ lại các ghi chú rồi mới tổng hợp được.
- B: người thử bấm chọn tất cả vì thấy phiền và lười xem hết từng ghi chú. Họ nhận xét B giảm được số bước và số lần bấm. Họ nói B còn thiếu việc nhắc khi một việc trong ghi chú đến hạn (hạn của từng việc, không phải hạn nộp báo cáo).
- C: người thử thấy C giải quyết tốt. Họ nói vì AI đã làm giúp nên có đủ thời gian xem lại những ghi chú bị bỏ qua. Họ lo những loại ghi chú họ hay viết như lịch trình, kiến thức chung chung, câu nói hay, API key sẽ bị AI xếp sai.
- Khi tôi hỏi "Nếu AI tự chủ cao thì bạn có sợ không?", người thử trả lời: "Tôi sẽ sợ AI nếu nó đọc các thông tin cá nhân như API, thẻ ngân hàng còn các thông tin khác thì không sợ".
- Với câu hỏi có muốn AI đọc tin nhắn nhóm đã chia sẻ vào app không: người thử nói có, để ghi chú được rõ ràng hơn.

Ghi chú: ngoài câu trả lời trong ngoặc kép ở trên, các ý còn lại tôi ghi theo lời kể của người thử, không phải nguyên văn.

## INTERPRETED

Người dùng ghi chép để giải quyết việc thường bị quá tải. Khi có tính năng giúp họ kiểm kê lại các việc, họ không ngần ngại sử dụng.

## DECIDED, NEXT CHANGE

Người dùng vẫn còn điểm đau và vẫn muốn tối ưu thêm, nên tôi sẽ thay đổi cách gắn nhãn. Ở C, ghi chú nào AI không chắc thuộc loại gì (lịch trình, câu nói hay, kiến thức chung, API key) thì AI không tự xếp, mà hỏi người dùng một chạm "Đúng / Sai". Lý do: người thử chọn C nhưng lo chính các loại ghi chú này bị xếp sai, và sợ AI đụng vào API key.

## STILL UNPROVEN

Mới có một người thử, mẫu rất nhỏ nên không thể đại diện cho người dùng nói chung.
