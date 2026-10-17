# Các quyết định cần chốt

Trạng thái tất cả quyết định: **OPEN — chưa được chủ dự án xác nhận**. Phương án tạm chỉ phục vụ thiết kế; không phải cấu hình mặc định được duyệt.

| ID | Câu hỏi cần chốt | Phương án tạm để lập kế hoạch | Ảnh hưởng / chốt trước |
| --- | --- | --- | --- |
| D01 | Hoàn thành node: nộp hay chấm đạt? Ngưỡng quiz? Kết hợp nhiều hoạt động? | Lưu dữ kiện riêng, chưa gán công thức/ngưỡng | Completion F06, trước nghiệm thu Phase 3 |
| D02 | Bắt buộc từng câu, cả bài hay cả hai? | Hợp đồng yêu cầu học riêng; vị trí cờ chờ quyết định | Model F03, chốt trước khi hoàn tất schema assessment Phase 1 |
| D03 | Short Answer đối chiếu đáp án hay chấm tay? Biến thể hợp lệ? | So chuỗi hiện có chỉ là lựa chọn; không bổ sung AI chấm | F03, kết quả pending/graded; Phase 2 |
| D04 | Video hỗ trợ nguồn nào; đủ 2/3 đo thế nào? | Đề xuất hợp các đoạn phát thực tế, không tính tua/xem trùng; chưa duyệt | Player và server gate; Phase 3 |
| D05 | Khi nào tài nguyên được coi hoàn thành? | Lưu opened/completed riêng; không tự đánh dấu hoàn thành khi mở | F01/F06; Phase 3 |
| D06 | Highlight trong nội dung app, PDF/DOCX hay nguồn ngoài? | Đề xuất văn bản app + đoạn trích có nguồn; chưa loại định dạng chưa chốt | F02 vẫn bắt buộc; đánh giá phạm vi trước Phase 3 |
| D07 | Lời mời/link/mã triển khai theo thứ tự nào? Có duyệt gia nhập không? | Giữ cả ba khả năng trong backlog; không tự thêm bước duyệt | F04; trước hoàn thiện membership Phase 1–2 |
| D08 | Ai giữ/chuyển bản? Bài đang làm và tiến độ cũ xử lý ra sao? | Pin phiên bản rõ, giữ nguyên kết quả cũ; không tự công nhận giữa bản | F05/F04; trước hoàn tất allocation Phase 2 |
| D09 | Chọn thời điểm xuất bản bằng thao tác chủ động hay hẹn giờ? | Dùng một thao tác publish; worker lịch chỉ cần nếu chọn hẹn giờ | F05; Phase 1–2; không tự làm cả hai |
| D10 | Nhiều lượt làm lấy kết quả nào? Trung bình lớp gồm ai? | Lưu kết quả gốc và tập học sinh; chưa chọn lượt hoặc trọng số | F06; Phase 4 |
| D11 | Định nghĩa bỏ dở, không hoạt động và thời gian học? | Lưu activity với ngữ cảnh; chưa gán số ngày/phút | F06; Phase 3–4 |
| D12 | Cảnh báo cho ai, khi nào, kênh nào? | Đề xuất notification trong app có sẵn; chưa mặc định email/lịch nhắc | F06; Phase 4 |
| D13 | Ai quản lý topic? Khách đọc được gì? Có duyệt bài không? | Quyền tác giả/quản lý tách biệt; chưa thêm moderation workflow | F07; trước phát hành Community Phase 4 |
| D14 | Deadline riêng lớp hay chung? Cảnh báo hay khóa? Quan hệ hạn quiz/assignment? | Đề xuất lịch ở allocation của lớp; chưa chọn hành vi sau hạn | F08; Phase 2 |
| D15 | Roadmap cũ map Draft/Published/Archived thế nào? | Đề xuất snapshot nền giữ quyền và khả năng xem hiện tại; không tạo lịch sử giả | F05 migration; chốt trước rehearsal Phase 5 |

## Quy tắc xử lý quyết định

1. Ghi câu trả lời, người xác nhận, ngày và tác động tới API/schema/test ngay trong bảng hoặc issue liên kết.
2. Task chưa phụ thuộc quyết định vẫn tiếp tục. Task phụ thuộc được đánh dấu blocked cụ thể, không coi toàn phase bị chặn mặc định.
3. Không đánh dấu tính năng đạt nghiệm thu nếu quy tắc chi phối nó còn OPEN.
4. Ngưỡng đậu 50, khóa nộp sau hạn, chấm sau hạn đang có trong code không tự trở thành quyết định mới.
5. Không mặc định số ngày không hoạt động, lịch nhắc, tự kế thừa kết quả hoặc duyệt thành viên.
