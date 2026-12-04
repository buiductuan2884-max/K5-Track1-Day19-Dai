# Group Feedback Synthesis

| Nội dung | Phiên Tuấn | Phiên Huy | Phiên Nguyên | Pattern hoặc điểm đối lập |
|---|---|---|---|---|
| First Action | Nhìn vào "Tất cả ghi chú", chỗ người thử thường dùng | Mở app Ghi chú; ở A xem từng thư mục rồi vào "Tất cả ghi chú"; ở B và C đều bấm thẳng vào "Tất cả ghi chú" | A: đọc thẻ gợi ý gắn thẻ; B: bấm ngay "Soạn báo cáo bằng AI"; C: bấm ngay thẻ báo cáo AI soạn sẵn | Cả 3 phiên đều có xu hướng bắt đầu từ "Tất cả ghi chú" quen thuộc (riêng phiên Nguyên ở C bấm ngay thẻ AI ngoài màn Thư mục) |
| Major Breakdown | A: dừng hơn 3 giây khi nhớ lại ghi chú để gắn nhãn, cần điều phối viên giúp; B: hiểu nhầm dòng hỏi Minh chỉ là ghi chú | A: ngập ngừng 2 lần sau khi gắn thẻ và đặt tên thư mục, cần gợi ý để tạo Thư mục thông minh ("rườm rà, không tự nhiên"); C: vào "Tất cả ghi chú" không thấy AI đâu phải hỏi điều phối viên | A: do dự khi rà 16 ghi chú để gắn đủ thẻ chủ đề và thẻ trạng thái, tưởng chỉ cần #marketing | Cả 3/3 phiên vướng nặng nhất ở A (gắn thẻ thủ công và tạo Thư mục thông minh rườm rà; Tuấn và Huy đều phải gợi ý). Ở C có hai loại vấp: không thấy điểm vào AI trong "Tất cả ghi chú" (Huy) và lo ngại quyền riêng tư/AI tự chạy trước khi hỏi (Tuấn, Nguyên) |
| Control Taken | Bấm "Tắt tự động", bấm "Bỏ"; ô Đang vướng để trống; chỗ không sửa thì nói vì tin AI | B: tự chọn lọc ghi chú đầu vào và chỉnh cột; C: bấm thử "Tắt tự động", "Bỏ nhắc", "Hoàn tác", xử lý mục AI phân vân ("Thêm vào Chưa làm"), xem nguồn và chỉnh cột | Gắn thẻ hàng loạt, đổi cột, mở ghi chú gốc; ở C xác nhận tách câu và thêm ý tưởng vào Chưa làm | Phiên Huy và Nguyên tương tác nhiều với công cụ kiểm soát/nguồn hơn phiên Tuấn (chủ yếu tin AI); ở C cả 3 phiên đều ghi nhận người thử quan tâm tới nút tắt tự động/hoàn tác hoặc câu AI hỏi lại chỗ chưa chắc |
| Selected Option | C | C | B | 2/3 phiên chọn C (Tuấn, Huy), 1/3 phiên chọn B (Nguyên); không phiên nào chọn A |
| Key Trade-off | Chấp nhận để AI tham gia vào toàn bộ ghi chú, đổi lại ít bước | Chọn C vì tiện lợi và đủ tính năng; chấp nhận đánh đổi để AI đọc tin nhắn vì là học viên AI nên không có gì bảo mật | Chấp nhận thêm bước chọn ghi chú và rà nháp để tránh việc AI tự chạy trước khi được cho phép | Đối lập về mức tự chủ AI: Tuấn và Huy chấp nhận đánh đổi cho AI đọc dữ liệu/tin nhắn để giảm thao tác (riêng người thử Tuấn vẫn ngại API key/thẻ ngân hàng), còn Nguyên chọn B để tránh AI tự chạy trước khi được cho phép |

## Next Change (đúng một)

Giữ phương án C làm luồng chính (2/3 phiên chọn), nhưng với các ghi chú AI chưa chắc chắn hoặc có dấu hiệu nhạy cảm/cá nhân (như API key, lịch trình, ghi chú gộp, ý tưởng), AI không tự xếp sẵn vào thư mục/báo cáo mà chuyển sang mục chờ người dùng xác nhận một chạm ("Đúng / Bỏ qua") ngay trong báo cáo nháp.

## Dữ kiện dẫn tới quyết định

- Thời gian ở phiên Tuấn: A khoảng 5 đến 7 phút, B khoảng 3 phút, C khoảng 1 phút.
- Ở phiên Tuấn, B được thiết kế để người dùng chọn và duyệt kỹ, nhưng người thử bấm chọn tất cả vì lười xem hết.
- Người thử phiên Tuấn: "Tôi sẽ sợ AI nếu nó đọc các thông tin cá nhân như API, thẻ ngân hàng còn các thông tin khác thì không sợ". Họ lo các ghi chú lịch trình, kiến thức chung, câu nói hay, API key bị AI xếp sai.
- Ở phiên Nguyên, C không tiết kiệm hết thời gian vì người dùng vẫn phải dừng lại xác nhận các câu hỏi ngoại lệ của AI.
- Ở phiên Huy (người phỏng vấn Day 17, thử trực tiếp), người thử chọn C vì tiện lợi, phản hồi tích cực khi AI chủ động hỏi ở mục phân vân ("AI này biết hỏi đấy"), có nguồn kiểm chứng ("có cả nguồn để kiểm chứng nữa này"), có nút tắt tự động/bỏ nhắc/hoàn tác ("tính năng này ok"), và chấp nhận cho AI đọc tin nhắn vì không có thông tin bảo mật.
- Cả 3/3 phiên đều vướng ở A; riêng phiên Huy còn ghi nhận ở C người thử bấm thẳng vào "Tất cả ghi chú" theo thói quen nên không thấy thẻ AI ngoài màn Thư mục (cần lưu ý lối vào ở vòng sau).

## Still Unproven

- Mẫu mới có 3 người thử và cả 3 phiên đều chạy cùng thứ tự A → B → C; chưa kiểm chứng được kết quả khi xoay vòng sang B → C → A (#s2) hoặc C → A → B (#s3).
- Phiên Tuấn và Huy có gợi ý từ điều phối viên ở điểm vấp (A và C) nên chưa chắc người dùng tự hoàn thành nếu không có hỗ trợ.
- Mức độ chấp nhận cho AI đọc tin nhắn nhóm chat trong thực tế chưa được kiểm chứng rộng: người thử phiên Tuấn và Huy đều đồng ý (người thử Tuấn trừ thông tin như API key/thẻ ngân hàng; người thử Huy cho rằng không có thông tin bảo mật), còn phiên Nguyên chưa có dữ liệu người thử thật cho câu hỏi này.
- Chưa kiểm chứng người dùng có bấm xem nguồn gốc khi không có điều phối viên quan sát trực tiếp không.
