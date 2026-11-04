# Các quyết định cần chốt

Trạng thái được ghi theo từng quyết định bên dưới. Các quyết định **OPEN** chưa được chủ dự án xác nhận; quyết định **CONFIRMED** được chốt với chủ dự án ngày 24/10/2026.

| ID | Câu hỏi cần chốt | Phương án tạm để lập kế hoạch | Ảnh hưởng / chốt trước |
| --- | --- | --- | --- |
| D01 | Hoàn thành node: nộp hay chấm đạt? Ngưỡng quiz? Kết hợp nhiều hoạt động? | Hợp đồng C3 đã chốt: Quiz có thể là gate; Assignment không chặn sang node tiếp theo nhưng chưa nộp thì hoạt động/node/roadmap chưa đầy đủ; Flashcard không tính tiến độ. C3 vẫn phải chốt ngưỡng đạt Quiz, trạng thái chờ chấm và công thức tổng hợp nhiều hoạt động. | C3 / Completion F06, trước nghiệm thu Phase 3 |
| D02 | Bắt buộc từng câu, cả bài hay cả hai? | Hợp đồng yêu cầu học riêng; vị trí cờ chờ quyết định | Model F03, chốt trước khi hoàn tất schema assessment Phase 1 |
| D03 | Short Answer đối chiếu đáp án hay chấm tay? Biến thể hợp lệ? | So chuỗi hiện có chỉ là lựa chọn; không bổ sung AI chấm | F03, kết quả pending/graded; Phase 2 |
| D04 | Video hỗ trợ nguồn nào; đủ 2/3 đo thế nào? | Đề xuất hợp các đoạn phát thực tế, không tính tua/xem trùng; chưa duyệt | Player và server gate; Phase 3 |
| D05 | Khi nào tài nguyên được coi hoàn thành? | Lưu opened/completed riêng; không tự đánh dấu hoàn thành khi mở | F01/F06; Phase 3 |
| D06 | Highlight trong nội dung app, PDF/DOCX hay nguồn ngoài? | Đề xuất văn bản app + đoạn trích có nguồn; chưa loại định dạng chưa chốt | F02 vẫn bắt buộc; đánh giá phạm vi trước Phase 3 |
| D07 | Lời mời/link/mã triển khai theo thứ tự nào? Có duyệt gia nhập không? | Giữ cả ba khả năng trong backlog; không tự thêm bước duyệt | F04; trước hoàn thiện membership Phase 1–2 |
| D08 **CONFIRMED** | Ai giữ/chuyển bản? Bài đang làm và tiến độ cũ xử lý ra sao? | Mỗi roadmap có một Published hiện hành và một Draft độc lập. Allocation mới và cũ đều tham chiếu `roadmapId`, không ghim Published version; sau khi Publish, các lớp đang dùng roadmap thấy Published hiện hành. Progress, attempt và submission cũ giữ nguyên snapshot/nội dung/kết quả lúc tạo; thay đổi Published không viết lại evidence cũ. Dữ liệu version-bound legacy tiếp tục đọc theo identity đã lưu và không bị gán lại. | F05/F04/F06; API roadmap, allocation, progress và result |
| D09 **CONFIRMED** | Chọn thời điểm xuất bản bằng thao tác chủ động hay hẹn giờ? | Khi tạo roadmap thủ công, hệ thống tạo Published trống ban đầu cùng RoadMap và Draft trong một giao dịch. Mọi lần cập nhật Published sau đó do giáo viên chủ động chọn Publish; sau khi checkpoint Draft được xác nhận lưu bền vững, thao tác thay Published hiện hành một cách nguyên tử. Không tạo lịch sử/full snapshot version để chọn, chuyển allocation hay khôi phục; không làm scheduled publish trong phạm vi đã chốt. | F05; Create API, Publish API/checkpoint |
| D10 | Nhiều lượt làm lấy kết quả nào? Trung bình lớp gồm ai? | Lưu kết quả gốc và tập học sinh; chưa chọn lượt hoặc trọng số | F06; Phase 4 |
| D11 | Định nghĩa bỏ dở, không hoạt động và thời gian học? | Lưu activity với ngữ cảnh; chưa gán số ngày/phút | F06; Phase 3–4 |
| D12 | Cảnh báo cho ai, khi nào, kênh nào? | Đề xuất notification trong app có sẵn; chưa mặc định email/lịch nhắc | F06; Phase 4 |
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
