# Các quyết định cần chốt

Các quyết định có ghi **CONFIRMED 29/10/2026** được người dùng xác nhận trực tiếp trong phiên triển khai task Người C. Các mục khác còn **OPEN** trừ khi có xác nhận riêng được dẫn trong artifacts; phương án tạm không phải cấu hình được duyệt.

| ID | Câu hỏi cần chốt | Phương án tạm để lập kế hoạch | Ảnh hưởng / chốt trước |
| --- | --- | --- | --- |
| D01 | **CONFIRMED 29/10/2026 — người dùng** | Node hoàn thành khi đạt hết hoạt động bắt buộc. Quiz đạt >= 50%. Assignment hoàn thành khi nộp, vẫn hiển thị chờ chấm; giáo viên reject thì phải làm lại. | C3/F06; thay các mô tả phase cũ yêu cầu chấm đạt mới hoàn thành assignment |
| D02 | **CONFIRMED 29/10/2026 — người dùng** | Cờ bắt buộc ở cấp Activity. Cờ từng câu yêu cầu trả lời trước submit, không là điều kiện hoàn thành node riêng. | Publication/assessment/requirements và C3 |
| D03 | Short Answer đối chiếu đáp án hay chấm tay? Biến thể hợp lệ? | So chuỗi hiện có chỉ là lựa chọn; không bổ sung AI chấm | F03, kết quả pending/graded; Phase 2 |
| D04 | **CONFIRMED phép đo 29/10/2026 — người dùng**; danh sách nguồn video chưa được chỉ định | Hợp các đoạn phát thực tế, không tính tua nhảy cóc hoặc xem trùng. Đạt >= 2/3 thời lượng video mới đạt; chặn start quiz nếu video liên quan chưa đạt. | Player/server gate, C3; không coi URL/player chưa hỗ trợ là video đã đạt |
| D05 | **CONFIRMED 29/10/2026 — người dùng** | Mở tài liệu chỉ ghi opened. Sau cuộn/đọc tối thiểu 30 giây mới cho xác nhận; học sinh chủ động bấm đã học xong mới ghi completed. | Reader/server evidence và C3; không tự hoàn thành khi mở |
| D06 | Highlight trong nội dung app, PDF/DOCX hay nguồn ngoài? | Đề xuất văn bản app + đoạn trích có nguồn; chưa loại định dạng chưa chốt | F02 vẫn bắt buộc; đánh giá phạm vi trước Phase 3 |
| D07 | Lời mời/link/mã triển khai theo thứ tự nào? Có duyệt gia nhập không? | Giữ cả ba khả năng trong backlog; không tự thêm bước duyệt | F04; trước hoàn thiện membership Phase 1–2 |
| D08 | Ai giữ/chuyển bản? Bài đang làm và tiến độ cũ xử lý ra sao? | Pin phiên bản rõ, giữ nguyên kết quả cũ; không tự công nhận giữa bản | F05/F04; trước hoàn tất allocation Phase 2 |
| D09 | Chọn thời điểm xuất bản bằng thao tác chủ động hay hẹn giờ? | Dùng một thao tác publish; worker lịch chỉ cần nếu chọn hẹn giờ | F05; Phase 1–2; không tự làm cả hai |
| D10 | **CONFIRMED 29/10/2026 — người dùng** | Quiz lấy HIGHEST. Điểm trung bình lớp chỉ trên người đã nộp. Tiến độ lớp trên toàn bộ sĩ số. | C4/B4/F06; công bố rõ mẫu số |
| D11 | **CONFIRMED 29/10/2026 — người dùng** | Học chủ động qua heartbeat tương tác, timeout 2 phút. Inactive 7 ngày; bỏ dở node 3 ngày. | C3/C4/C5; scope lớp/allocation/version, tránh cộng trùng nhiều tab |
| D12 | **CONFIRMED 29/10/2026 — người dùng** | Nhắc trước hạn 24h và quá hạn cho học sinh; Inactive 7 ngày cho giáo viên; In-App Notification lúc 08:00 sáng. | C5; múi giờ dự án UTC+7 (Asia/Bangkok), chống gửi lặp, kiểm tra lại deadline/quyền trước gửi |
| D13 | Ai quản lý topic? Khách đọc được gì? Có duyệt bài không? | Quyền tác giả/quản lý tách biệt; chưa thêm moderation workflow | F07; trước phát hành Community Phase 4 |
| D14 | Deadline riêng lớp hay chung? Cảnh báo hay khóa? Quan hệ hạn quiz/assignment? | Đề xuất lịch ở allocation của lớp; chưa chọn hành vi sau hạn | F08; Phase 2 |
| D15 | Roadmap cũ map Draft/Published/Archived thế nào? | Đề xuất snapshot nền giữ quyền và khả năng xem hiện tại; không tạo lịch sử giả | F05 migration; chốt trước rehearsal Phase 5 |

## Quy tắc xử lý quyết định

1. Ghi câu trả lời, người xác nhận, ngày và tác động tới API/schema/test ngay trong bảng hoặc issue liên kết.
2. Task chưa phụ thuộc quyết định vẫn tiếp tục. Task phụ thuộc được đánh dấu blocked cụ thể, không coi toàn phase bị chặn mặc định.
3. Không đánh dấu tính năng đạt nghiệm thu nếu quy tắc chi phối nó còn OPEN.
4. Ngưỡng đậu 50, khóa nộp sau hạn, chấm sau hạn đang có trong code không tự trở thành quyết định mới.
5. Không mặc định số ngày không hoạt động, lịch nhắc, tự kế thừa kết quả hoặc duyệt thành viên.
