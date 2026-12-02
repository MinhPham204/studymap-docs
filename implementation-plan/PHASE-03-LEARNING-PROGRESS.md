# Phase 3 — Học cá nhân, dữ kiện học và tiến độ

Trạng thái: Planned. Dự kiến tuần 6–7. Phạm vi F01/F02/F06, tích hợp F03/F04/F05/F08. Phụ thuộc Phase 2; D01/D02/D03/D04/D05/D06/D11.

## A — Tài nguyên và video

- [ ] **P3-A1:** ResourceLearningState theo user/allocation/version/resource; openedAt khác completedAt; căn cứ hoàn thành theo D05. Không biến mở tài liệu thành đã hoàn thành.
- [ ] **P3-A2:** native HTML5 player phát video upload Storage bằng HTTP Range, media cookie ngắn hạn; lưu frontier tuần tự `maxWatchedMillis`, cố định 1x, resume và hạn chế seek trước completion, tự hoàn thành ở 80%.
- [ ] **P3-A3:** API kiểm tra completion 80% của từng video liên quan trước khi mở/làm quiz; B tích hợp vào mọi đường start quiz. UI khóa nút không đủ làm bảo vệ.
- [ ] **P3-A4:** thời gian học node tích hợp reader; gửi hoạt động trong đúng ngữ cảnh, xử lý retry/tải lại/trùng sự kiện; trình bày giới hạn đo, không tuyên bố thời gian là hiểu bài.

## B — F02 và dữ kiện đánh giá

- [ ] **P3-B1:** bookmark node/resource, cần ôn độc lập trạng thái DONE; CRUD và API danh sách cá nhân.
- [ ] **P3-B2:** ghi chú node và highlight/lưu đoạn trích theo D06; lưu user/source version/anchor hoặc trích dẫn. Không sửa HTML bài học chung để ghi dấu cá nhân.
- [ ] **P3-B3:** sửa `RoadmapNoteService.getAllNotesOnRoadmap` và API liên quan để owner/editor không đọc note riêng. Giữ note roadmap legacy thay vì đoán node.
- [ ] **P3-B4:** My Learning: tìm kiếm nội dung đã lưu, lọc chưa học/đang học/cần ôn/hoàn thành; edit/delete/unbookmark; kiểm tra quyền khi mở nguồn. Nguồn đổi/xóa/không còn quyền phải được thể hiện rõ, không tự gắn note sang node khác.
- [ ] **P3-B5:** kết nối submitted/graded/score/flashcard completion với completion của C; không dùng ngưỡng 50 hiện hữu làm ngưỡng mới nếu chưa duyệt. Triển khai video gate cùng A.

## C — Completion và dashboard nền

- [ ] **P3-C1:** thay cách nhận DONE/markAllDone ở `NodeProgressTrackingService` bằng tính kết quả theo D01/D02; bảo vệ cả API cũ để không vượt yêu cầu học.
- [ ] **P3-C2:** chỉ tính node học tập; không tính NO_TOPIC_NODE/trang trí/edge, đối chiếu mapping thực tế của frontend. Xử lý mẫu số 0 rõ ràng.
- [ ] **P3-C3:** learner dashboard hiển thị yêu cầu còn thiếu, bài đang làm/chờ chấm và bước tiếp theo; teacher xem tiến độ lớp đúng quyền.
- [ ] **P3-C4:** phân biệt completedAt, đạt/chưa đạt, trong hạn/quá hạn/hoàn thành muộn; đổi deadline cập nhật diễn giải đúng D14.
- [ ] **P3-C5:** hợp đồng activity/lastActive/node time theo D11; không tự chọn khoảng thời gian đánh giá không hoạt động.

## Tiêu chí hoàn tất

- [ ] Bookmark và cần ôn cùng tồn tại; ôn không xóa kết quả; note/highlight chỉ chính người tạo xem.
- [ ] Video frontier dưới/đúng/trên 80% được kiểm tra qua UI và gọi API; tua/xem lặp/tải lại và HTTP Range không làm sai progress hoặc quyền.
- [ ] Bài optional không chặn hoàn thành; chờ chấm không là điểm 0 hoặc đã đạt; hoàn thành đúng D01.
- [ ] Cùng node ở hai lớp/phiên bản không trộn resource state, video hoặc progress.
- [ ] Dữ kiện đủ cho Phase 4; thống nhất quy tắc trước khi tổng hợp dashboard.

Demo: student xem video, mở quiz khi đủ mốc, nộp bài, chờ chấm rồi hoàn thành theo quy tắc; lưu highlight, đánh dấu cần ôn và tìm lại qua My Learning.
