# Phase 2 — Tài nguyên, duyệt nội dung, giao học và deadline

Trạng thái: Planned. Dự kiến tuần 4–5. Phạm vi F01/F03/F04/F05/F08. Phụ thuộc: Phase 1; D02/D03/D07/D08/D09/D14 cho các hành vi liên quan.

## A — Tài nguyên và hoàn thiện phiên bản

- [ ] **P2-A1:** mở rộng ResourceNode thành tài nguyên có ID, fileId/URL, loại, mục đích, required/reference và thứ tự; cập nhật DTO/mapper/node panels/reader. Giữ đọc dữ liệu title/url cũ.
- [ ] **P2-A2:** hỗ trợ PDF/DOCX/ảnh/video/link/tài liệu tham khảo; preview định dạng được hỗ trợ, thông báo và cho tải khi không preview được. Không hứa native preview mọi định dạng.
- [ ] **P2-A3:** sửa `FileController`, `FileServiceImpl` và quyền gateway: kiểm tra read/download/info theo roadmap/version/class. Đường public hiện tại không được tiếp tục làm lộ file riêng.
- [ ] **P2-A4:** thay xóa file ngay trong `RoadmapService.removeResource` bằng gỡ tham chiếu; giữ file còn thuộc bản Published hoặc bài nộp. Kiểm thử lỗi storage để quota/metadata không bị coi đã thành công sai.
- [ ] **P2-A5:** compare hai phiên bản theo node/edge/content/resource/assessment; restore vào Draft mới, giữ lịch sử. Hoàn thiện archive, xuất bản theo D09, thông báo cập nhật và luồng giữ/chuyển bản cùng C theo D08.

## B — Review → Edit → Approve → Publish và learning

- [ ] **P2-B1:** mở rộng `QuizServiceImpl`, `QuestionServiceImpl`, `FlashcardService` với trạng thái duyệt, source revision và phạm vi bắt buộc theo D02. Mỗi bước có dấu vết người/thời điểm thực hiện phù hợp.
- [ ] **P2-B2:** snapshot nội dung assessment trong phiên bản; learner dùng quiz/flashcard hiện có, không làm hệ thống làm bài riêng cho AI.
- [ ] **P2-B3:** chấm Short Answer theo D03: so đáp án mẫu đã chuẩn hóa trước; câu khác được AI chấm nhị phân theo ý nghĩa. Chấp nhận ít nhất một ý đúng có ý nghĩa, liên quan trực tiếp dù chưa đầy đủ; đáp án mẫu là tham chiếu, không phải checklist. Câu trống sai; chỉ sai lầm nghiêm trọng làm sai lệch kiến thức cốt lõi mới khiến câu mixed bị chấm sai. Correct nhận toàn bộ points, Incorrect nhận 0; feedback hỗ trợ và nhất quán. Giữ mức 1 credit mỗi câu AI chấm hợp lệ.
- [ ] **P2-B4:** thêm ngữ cảnh allocation/version vào quiz attempts, assignment submissions, flashcard sessions và API làm bài. Điều chỉnh unique/index để cùng student làm cùng nội dung ở hai lớp độc lập.
- [ ] **P2-B5:** rà chống lộ đáp án, kiểm tra quyền lúc start/submit/result; teacher quản lý lớp nhận kết quả trong phạm vi được phép, không mặc định chỉ teacher tạo quiz hoặc mọi teacher.

## C — Nhóm, allocation và deadline

- [ ] **P2-C1:** nhóm trong lớp, thêm/bớt thành viên; không bổ sung bài nộp/điểm chung nhóm.
- [ ] **P2-C2:** giao một/nhiều roadmap Published và quiz/flashcard/assignment; allocation gắn lớp/version, ngày bắt đầu/hạn và yêu cầu hoàn thành. Giao cho nhóm khi phù hợp phạm vi F04.
- [ ] **P2-C3:** deadline node theo D14; thống nhất với cửa sổ quiz/assignment. Không áp dụng ngầm quy tắc khóa sau hạn/chấm sau hạn đang có trong code.
- [ ] **P2-C4:** tích hợp giữ/chuyển phiên bản cùng A; bảo toàn bài đang làm và kết quả cũ theo D08, không tự kế thừa kết quả giữa phiên bản.
- [ ] **P2-C5:** gửi thông báo lớp/nhóm qua notification hiện có; backend xác định tập người nhận và quyền gửi. Hoàn tất mọi hình thức tham gia F04 còn lại từ Phase 1.

## Tiêu chí hoàn tất

- [ ] Teacher giao được nội dung có tài nguyên và assessment đã duyệt cho lớp/nhóm; student mở đúng phiên bản.
- [ ] Hai lớp dùng cùng roadmap có lịch/member/result tách biệt; thay deadline một lớp không tác động lớp khác nếu D14 chọn lịch riêng.
- [ ] Tài nguyên bắt buộc/tham khảo và thứ tự hiển thị đúng; resource read/download có quyền.
- [ ] Xóa/thay resource ở Draft không làm mất file của bản cũ; compare/restore bao gồm nội dung liên quan.
- [ ] Deadline có ngày/giờ rõ; hành vi sau hạn đúng quyết định, không tự thêm gia hạn cá nhân.
- [ ] Bản AI chưa duyệt không dùng được qua cả UI và API trực tiếp.

Demo: hai lớp dùng một roadmap; teacher xuất bản bản mới, lớp giữ/chuyển theo chính sách; student xem tài nguyên, làm quiz/flashcard/nộp assignment trong đúng lần giao.
