# Các quyết định cần chốt

Trạng thái được ghi theo từng quyết định bên dưới. Các quyết định **OPEN** chưa được chủ dự án xác nhận; quyết định **CONFIRMED** được chốt với chủ dự án ngày 24/10/2026.

**Cập nhật 30/10/2026 — người dùng xác nhận:** cho phép tự đánh dấu hoàn thành từng node và bỏ đánh dấu trong outline hoặc bảng nội dung node. Thay đổi này áp dụng cho trạng thái tracking cá nhân; không tự tạo điểm quiz, bài nộp hoặc dữ kiện đã đọc/xem. Các điều kiện đánh giá hoạt động và tiến độ học theo bằng chứng vẫn được tính riêng. Không khôi phục thao tác hoàn thành hàng loạt; lịch sử lớp chỉ đọc không bị ghi lại.

Trong roadmap được giao của lớp, học sinh cũng có các thao tác node này. Tracking cá nhân được tách theo user/allocation/Published identity hiện hành của lần giao; không dùng tracking toàn cục của roadmap để ghi đè dữ liệu lớp. Quiz ở node dùng API học của đúng lần giao. Không cho ghi tracking vào bản cũ hoặc node ngoài bản được giao.

| ID | Câu hỏi cần chốt | Phương án tạm để lập kế hoạch | Ảnh hưởng / chốt trước |
| --- | --- | --- | --- |
| D01 | **CONFIRMED 29/10/2026 — người dùng** | Node hoàn thành khi đạt hết hoạt động bắt buộc. Quiz đạt >= 50%. Assignment hoàn thành khi nộp, vẫn hiển thị chờ chấm; giáo viên reject thì phải làm lại. | C3/F06; thay các mô tả phase cũ yêu cầu chấm đạt mới hoàn thành assignment |
| D02 | **CONFIRMED 29/10/2026 — người dùng** | Cờ bắt buộc ở cấp Activity. Cờ từng câu yêu cầu trả lời trước submit, không là điều kiện hoàn thành node riêng. | Publication/assessment/requirements và C3 |
| D03 | Short Answer đối chiếu đáp án hay chấm tay? Biến thể hợp lệ? | So chuỗi hiện có chỉ là lựa chọn; không bổ sung AI chấm | F03, kết quả pending/graded; Phase 2 |
| D04 | **CONFIRMED phép đo 29/10/2026 — người dùng**; danh sách nguồn video chưa được chỉ định | Hợp các đoạn phát thực tế, không tính tua nhảy cóc hoặc xem trùng. Đạt >= 2/3 thời lượng video mới đạt; chặn start quiz nếu video liên quan chưa đạt. | Player/server gate, C3; không coi URL/player chưa hỗ trợ là video đã đạt |
| D05 | **CONFIRMED 29/10/2026 — người dùng** | Mở tài liệu chỉ ghi opened. Sau cuộn/đọc tối thiểu 30 giây mới cho xác nhận; học sinh chủ động bấm đã học xong mới ghi completed. | Reader/server evidence và C3; không tự hoàn thành khi mở |
| D06 | Highlight trong nội dung app, PDF/DOCX hay nguồn ngoài? | Đề xuất văn bản app + đoạn trích có nguồn; chưa loại định dạng chưa chốt | F02 vẫn bắt buộc; đánh giá phạm vi trước Phase 3 |
| D07 | Lời mời/link/mã triển khai theo thứ tự nào? Có duyệt gia nhập không? | Giữ cả ba khả năng trong backlog; không tự thêm bước duyệt | F04; trước hoàn thiện membership Phase 1–2 |
| D08 **CONFIRMED** | Ai giữ/chuyển bản? Bài đang làm và tiến độ cũ xử lý ra sao? | Mỗi roadmap có một Published hiện hành và một Draft độc lập. Allocation mới và cũ đều tham chiếu `roadmapId`, không ghim Published version; sau khi Publish, các lớp đang dùng roadmap thấy Published hiện hành. Progress, attempt và submission cũ giữ nguyên snapshot/nội dung/kết quả lúc tạo; thay đổi Published không viết lại evidence cũ. Dữ liệu version-bound legacy tiếp tục đọc theo identity đã lưu và không bị gán lại. | F05/F04/F06; API roadmap, allocation, progress và result |
| D09 **CONFIRMED** | Chọn thời điểm xuất bản bằng thao tác chủ động hay hẹn giờ? | Giáo viên chủ động chọn Publish; sau khi checkpoint Draft được xác nhận lưu bền vững, thao tác thay Published hiện hành một cách nguyên tử. Không tạo lịch sử/full snapshot version để chọn, chuyển allocation hay khôi phục; không làm scheduled publish trong phạm vi đã chốt. | F05; Publish API/checkpoint |
| D10 | **CONFIRMED 29/10/2026 — người dùng** | Quiz lấy HIGHEST. Điểm trung bình lớp chỉ trên người đã nộp. Tiến độ lớp trên toàn bộ sĩ số. | C4/B4/F06; công bố rõ mẫu số |
| D11 | **CONFIRMED 29/10/2026 — người dùng** | Học chủ động qua heartbeat tương tác, timeout 2 phút. Inactive 7 ngày; bỏ dở node 3 ngày. | C3/C4/C5; scope lớp/allocation/version, tránh cộng trùng nhiều tab |
| D12 | **CONFIRMED 29/10/2026 — người dùng** | Nhắc trước hạn 24h và quá hạn cho học sinh; Inactive 7 ngày cho giáo viên; In-App Notification lúc 08:00 sáng. | C5; múi giờ dự án UTC+7 (Asia/Bangkok), chống gửi lặp, kiểm tra lại deadline/quyền trước gửi |
| D13 | Ai quản lý topic? Khách đọc được gì? Có duyệt bài không? | Quyền tác giả/quản lý tách biệt; chưa thêm moderation workflow | F07; trước phát hành Community Phase 4 |
| D14 | Deadline riêng lớp hay chung? Cảnh báo hay khóa? Quan hệ hạn quiz/assignment? | Đề xuất lịch ở allocation của lớp; chưa chọn hành vi sau hạn | F08; Phase 2 |
| D15 | Roadmap cũ map Draft/Published/Archived thế nào? | Đề xuất snapshot nền giữ quyền và khả năng xem hiện tại; không tạo lịch sử giả | F05 migration; chốt trước rehearsal Phase 5 |
| D16 **CONFIRMED** | Draft realtime được lưu và chốt Publish ra sao? | Hocuspocus/Yjs là writer duy nhất của Draft; Redis Stream chuyển snapshot coalesced, roadmap-service ghi vào một Draft hiện hành. Publish chốt `checkpointId/sequence`, chỉ thay Published hiện hành sau khi Mongo xác nhận đúng checkpoint; timeout/lỗi thì dừng, không xuất bản checkpoint cũ. Autosave không đổi Published. Chỉ dọn event Redis đã được xác nhận; giữ pending để xử lý lại. | F05; A1/A2; không cho REST whole-Draft ghi cạnh tranh |
| D17 **CONFIRMED** | Ai nhận thông báo khi Publish và thời điểm/kênh gửi là gì? | Sau khi Publish/patch Published hoặc patch placement ghi thành công, gửi thông báo trong ứng dụng tới học sinh hiện còn là thành viên của allocation bị tác động. Nội dung diff chỉ nêu thay đổi có bằng chứng, không lộ đáp án/lớp khác; event/outbox có ID idempotent và retry. Không mặc định email hoặc lịch nhắc. | F05; Publish/patch, notification outbox và recipient authorization |

## Quy tắc xử lý quyết định

1. Ghi câu trả lời, người xác nhận, ngày và tác động tới API/schema/test ngay trong bảng hoặc issue liên kết. D08/D09/D16 đã được chủ dự án xác nhận ngày 24/10/2026; D08/D09/D16/D17 được chủ dự án chốt lại theo mô hình một Draft/một Published ngày 28/10/2026.
2. Task chưa phụ thuộc quyết định vẫn tiếp tục. Task phụ thuộc được đánh dấu blocked cụ thể, không coi toàn phase bị chặn mặc định.
3. Không đánh dấu tính năng đạt nghiệm thu nếu quy tắc chi phối nó còn OPEN.
4. Ngưỡng đậu 50, khóa nộp sau hạn, chấm sau hạn đang có trong code không tự trở thành quyết định mới.
5. Không mặc định số ngày không hoạt động, lịch nhắc, tự kế thừa kết quả hoặc duyệt thành viên.
