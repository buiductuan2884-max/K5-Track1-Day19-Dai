# Prototype Feedback Note

Người điều phối: Đinh Trần Nguyên, 2A202603517

Tester và bối cảnh: Sinh viên/thành viên nhóm Marketing (giả lập theo kịch bản Chặng 5: 9:00 sáng thứ Năm 3/12, hạn nộp báo cáo tiến độ phần việc trước 12:00 trưa vào nhóm Zalo Marketing; dữ liệu gồm 16 ghi chú hỗn hợp từ ghi chú chữ, ảnh chụp bảng phân công, ghi âm, Zalo, Messenger, Discord trong app Ghi chú trên điện thoại; hình thức: chạy thử đủ 3 phương án và ghi nhận theo góc nhìn nghiệm thu mảnh kim cương phải của Double Diamond).

Thứ tự thử A/B/C: A → B → C

| Tiêu điểm quan sát | Hành vi thực tế |
|---|---|
| First Action: bấm hoặc nhìn vào đâu đầu tiên | **Màn khóa & Home:** Bấm "Mở khoá" trên màn hình khóa → mở app "Ghi chú".<br>**Cách 1 (A):** Đọc thẻ gợi ý "Gắn thẻ để gom ghi chú" trong *Tất cả ghi chú*, sau đó tìm nút "Chọn" để gắn thẻ.<br>**Cách 2 (B):** Bấm ngay vào thẻ "Soạn báo cáo bằng AI" nằm đầu màn hình *Tất cả ghi chú*.<br>**Cách 3 (C):** Bấm thẳng vào thẻ "AI đã soạn sẵn báo cáo tiến độ" ngay ngoài màn hình *Thư mục*. |
| Hesitation: chỗ do dự, hiểu sai | **Cách 1 (A):** Do dự lâu (>3 giây) khi phải tự rà qua 16 ghi chú lẫn việc cá nhân/môn học để gắn đủ cả thẻ chủ đề (`#marketing`) lẫn thẻ trạng thái (`#đã-làm`, `#chưa-làm`, `#đang-vướng`), rồi lại quay ra màn *Thư mục* → *Thư mục mới* → *Biến thành Thư mục thông minh* → *Bộ lọc*. Hiểu nhầm ban đầu rằng chỉ cần gắn `#marketing` là mục sẽ hiện trong báo cáo, sau đó mới thấy cảnh báo ghi chú chưa có thẻ trạng thái sẽ bị loại.<br>**Cách 2 (B):** Phân vân lúc chọn ghi chú đầu vào (nên tự lọc bỏ việc cá nhân/môn *Kinh tế vi mô* hay bấm "Chọn tất cả" để AI tự lọc).<br>**Cách 3 (C):** Ngập ngừng khi thấy AI đã tự chạy lúc 08:30, tách ghi chú gộp ("Gửi Lan file slide 4 đến 6... Nhớ mua quà sinh nhật Linh") và để riêng mục "Slide 5: biểu đồ cột doanh thu theo quý" ngoài bảng. |
| Evidence Checking: có đọc nguồn, cảnh báo không | **Cách 1 (A):** Có đọc banner thông báo số ghi chú chưa gắn thẻ và cảnh báo các mục thiếu thẻ trạng thái sẽ không xuất hiện trong báo cáo.<br>**Cách 2 (B):** Có đọc hộp giải thích AI bỏ qua việc cá nhân/môn học và đọc 2 cảnh báo vàng: thiếu chi tiết loại nguồn ở ảnh chụp bảng phân công ("Thêm 2 nguồn tham khảo vào slide 9") và hạn 2/12 đã qua ("Gửi nhóm bảng câu hỏi khảo sát").<br>**Cách 3 (C):** Có đọc xác nhận tách câu việc cá nhân/nhóm, giải thích lý do chưa đưa ý tưởng slide 5 vào báo cáo, và danh sách thu gọn các ghi chú AI đã bỏ ra. |
| Control & Recovery: dùng cách nào để sửa | **Cách 1 (A):** Dùng nút "Chọn" để gắn thẻ hàng loạt, đổi cột trực tiếp bằng thanh chuyển cột (*Đã làm / Chưa làm / Đang vướng*), bấm "Mở ghi chú" để kiểm tra nguồn gốc, hoặc dùng "Hoàn tác, làm lại từ đầu" ở màn xem trước.<br>**Cách 2 (B):** Sửa nội dung trực tiếp trên ô nhập của từng dòng nháp, chuyển cột, điền lý do vướng/hạn kế tiếp, bấm "Hỏi Minh qua Zalo" ngay trên cảnh báo thiếu nguồn, hoặc bấm "Bỏ bản nháp" để làm lại.<br>**Cách 3 (C):** Bấm xác nhận "Đúng / Không, giữ cả câu" cho phần tách việc cá nhân, bấm "Thêm vào Chưa làm" cho ý tưởng slide 5, chỉnh lại thư mục AI xếp trên từng ghi chú, hoặc dùng "Tắt tự động / Bỏ nhắc / Hoàn tác tất cả". |
| Selected Option (A / B / C) | **B (AI soạn nháp theo lệnh)** — kết hợp một phần sự minh bạch nguồn/cảnh báo như B & C. |
| Trade-offs: chọn và chấp nhận mất gì | Chọn **B** để không phải mất công gắn thẻ và dựng bộ lọc thủ công từ đầu như **A**, đồng thời tránh cảm giác AI tự ý chạy ngầm trước khi mình cho phép như **C**; chấp nhận đánh đổi thêm bước chọn ghi chú đầu vào, đọc kỹ bảng nháp AI tạo ra và tự xử lý các chỗ thiếu thông tin (như hỏi Minh loại nguồn cho slide 9). |
| Counter-evidence: điều ngược kỳ vọng | Dù **C** tự động hóa cao nhất (xếp sẵn thư mục và soạn sẵn báo cáo lúc 08:30), người dùng không hoàn toàn tiết kiệm hết thời gian vì vẫn phải dừng lại xác nhận các câu hỏi ngoại lệ của AI (tách câu gộp, ý tưởng hay đầu việc, hạn quá hạn). Ngoài ra, dù bấm "Hỏi Minh qua Zalo" ở **B**, thông tin trả lời của Minh không thể cập nhật tức thì vào báo cáo trong prototype. |

## OBSERVED (nguyên văn và thao tác, không suy đoán)

- Bắt đầu từ màn hình khóa 09:00 thứ Năm 3/12 với thông báo Zalo của Lan nhắc nộp báo cáo trước 12:00.
- Ở **A**: người thử mở *Tất cả ghi chú* (16 ghi chú), gắn thẻ `#marketing` và thẻ trạng thái cho các mục liên quan, thoát ra màn *Thư mục* bấm biểu tượng thêm thư mục → chọn *Biến thành Thư mục thông minh* → vào *Bộ lọc* chọn thẻ → mở thư mục vừa tạo → xem bản gửi → bấm *Gửi cho nhóm*.
- Ở **B**: người thử bấm *Soạn báo cáo bằng AI* → chọn các ghi chú (hoặc *Chọn tất cả*) → bấm *Soạn bảng nháp* → chờ màn hình tải → rà các mục trong 3 cột *Đã làm*, *Chưa làm*, *Đang vướng*, bấm *Hỏi Minh qua Zalo* ở mục slide 9, xác nhận trạng thái mục quá hạn 2/12 → bấm *Duyệt và lưu* → *Gửi cho nhóm*.
- Ở **C**: người thử mở ngay thẻ *AI đã soạn sẵn báo cáo tiến độ* trên màn hình *Thư mục* → xử lý hộp hỏi tách câu việc cá nhân ("mua quà sinh nhật Linh"), xem mục ý tưởng slide 5 và danh sách ghi chú AI đã bỏ qua → bấm *Xem bản gửi* → *Gửi cho nhóm*.
- Ở cả 3 cách, người thử đều có thể mở lại ghi chú gốc (ảnh bảng phân công, tin nhắn Zalo/Messenger/Discord, ghi âm) và điều chỉnh cột/nội dung trước khi gửi.

## INTERPRETED

- **Về trải nghiệm người dùng trên A/B/C:**
  - **A** cho mức kiểm soát minh bạch và không phụ thuộc AI, nhưng chi phí thao tác cao (nhiều bước chuyển màn hình giữa gắn thẻ và tạo Thư mục thông minh) và dễ bỏ sót mục nếu quên gắn đủ 2 loại thẻ.
  - **B** cân bằng tốt nhất giữa tốc độ và quyền kiểm soát: người dùng chủ động kích hoạt AI, kiểm soát phạm vi dữ liệu đầu vào và được cảnh báo rõ những điểm mơ hồ/quá hạn để tự quyết định trước khi gửi.
  - **C** tối ưu tốc độ khởi điểm nhờ tự động xếp thư mục và dựng sẵn báo cáo, nhưng tạo ma sát nhẹ về tâm lý "AI tự đọc và tự tách nội dung trước khi hỏi", đòi hỏi cơ chế hoàn tác và giải thích rõ ràng để giữ niềm tin.
- **Về góc nhìn nghiệm thu (nửa phải Double Diamond — Hội tụ & Kiểm chứng):**
  - Bộ 3 prototype và kịch bản Chặng 5 đã hội tụ đúng vào điểm nghẽn cốt lõi của bài toán: tổng hợp thông tin phân mảnh đa nguồn trong thời gian gấp (3 tiếng trước deadline) mà vẫn giữ tính chính xác và trách nhiệm giải trình của người báo cáo.
  - Việc ẩn nhãn A/B/C trong bản chạy cho người thử và đặt câu hỏi xoay quanh *lựa chọn – đánh đổi – quyền riêng tư đọc tin nhắn nhóm* giúp thu thập bằng chứng hành vi thực chất thay vì cảm nhận bề mặt.

## DECIDED, NEXT CHANGE

- Giữ luồng **B (AI soạn nháp theo lệnh)** làm xương sống chính vì đảm bảo tính chủ động và khả năng kiểm chứng nguồn.
- Bổ sung cơ chế gợi ý/tự động phân nhóm nhẹ nhàng (tương tự thư mục gợi ý của **C** nhưng ở trạng thái chờ người dùng xác nhận) và giữ nguyên các cảnh báo nguồn/hạn quá hạn rõ ràng như trong **B**.
- Làm rõ hơn trên giao diện các giới hạn dữ liệu (ví dụ: trạng thái chờ phản hồi từ thành viên khác như Minh) để người dùng biết phần nào cần tự cập nhật trước giờ chốt báo cáo.

## STILL UNPROVEN

- Người thử thực tế ở các phiên xoay vòng thứ tự khác nhau (`BCA`, `CAB`) có giữ cùng lựa chọn **B** hay nghiêng sang **C** khi áp lực thời gian cao hơn.
- Mức độ sẵn sàng của người dùng thật đối với việc cho phép AI tự động đọc tin nhắn nhóm chia sẻ từ Zalo/Messenger/Discord vào app Ghi chú (câu hỏi chốt sau khi thử cả A/B/C).
- Tỷ lệ người dùng thực sự bấm vào nút "Nguồn" để đối chiếu lại ảnh chụp/tin nhắn gốc khi không có điều phối viên quan sát trực tiếp.