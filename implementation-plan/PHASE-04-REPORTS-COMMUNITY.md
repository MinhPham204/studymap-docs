# Phase 4 — Báo cáo, cảnh báo và Community

Trạng thái: Planned. Dự kiến tuần 8–9. Phạm vi F06/F07. Reporting phụ thuộc Phase 3; Community có thể bắt đầu sớm khi version/quyền ổn định và C có thời gian. D10/D11/D12/D13 phải chốt trước nghiệm thu phần tương ứng.

## A — F06: So sánh và xuất báo cáo

- [ ] **P4-A1:** API so sánh lớp và phiên bản: hiển thị rõ nội dung/version/tập học sinh/khoảng thời gian; node/câu hỏi đã đổi không được coi tương đương âm thầm.
- [ ] **P4-A2:** export **CSV hoặc Excel** theo định dạng được nhóm chọn đáp ứng yêu cầu; dùng cùng bộ lọc và quyền với UI. Không bắt buộc làm cả hai.
- [ ] **P4-A3:** hồi quy F01/F05: snapshot/file, cache phiên bản, dữ liệu sửa/xóa; chuẩn bị script đối chiếu migration ở Phase 5.

## B — F06: Chỉ số đánh giá

- [ ] **P4-B1:** tái sử dụng attempts/answers/submissions/sessions; tổng hợp điểm quiz/assignment theo D10, phân biệt chưa làm/đang làm/chờ chấm.
- [ ] **P4-B2:** câu hỏi sai nhiều với mẫu số/loại câu hỏi rõ; không trộn câu hỏi khác revision; kết quả chấm tay chỉ tính khi có kết quả hợp lệ.
- [ ] **P4-B3:** phối hợp C về node bỏ dở và hoạt động học; fixture có đáp án tổng hợp biết trước để đối chiếu số liệu.
- [ ] **P4-B4:** hỗ trợ review API/UI Community và test learner, tránh để C tự làm và tự nghiệm thu toàn F07.

## C — Dashboard/cảnh báo và F07

- [ ] **P4-C1:** mở rộng `Dashboard.tsx`, `QuizAnalyticsPage.tsx`: tiến độ từng student, trung bình lớp, thời gian theo node/chủ đề, điểm và yêu cầu thiếu; kết hợp API A/B.
- [ ] **P4-C2:** node bỏ dở, học sinh không hoạt động theo D11; cảnh báo chậm tiến độ có nguyên nhân/mốc trễ theo D12. Tái sử dụng notification; không thêm lịch nhắc/email chưa duyệt, tránh gửi lặp cùng sự kiện.
- [ ] **P4-C3:** Topic/Post/Reply trong module Community thuộc roadmap-service; topic là mục tiêu học tập, không chỉ đổi tên category của roadmap.
- [ ] **P4-C4:** `CommunityPage.tsx` và trang topic/detail/composer: roadmap public, bài chia sẻ, câu hỏi độc lập, câu trả lời/bình luận; nguồn roadmap/node public không bắt buộc.
- [ ] **P4-C5:** quyền tác giả/quản lý topic/khách theo D13; teacher và student cùng được đóng góp. Không public note, lớp, bài nộp, điểm hoặc file riêng khi đăng nguồn.

## Cân bằng tải và tích hợp

A sở hữu toàn bộ API/UI export/compare; B sở hữu API chỉ số điểm/câu hỏi và component tương ứng. C tập trung khung dashboard, cảnh báo và Community. Nếu quá tải, đánh giá lại lịch hoặc chuyển một task Community trọn API/UI cho B sau P4-B2; không âm thầm bỏ chức năng.

## Tiêu chí hoàn tất

- [ ] Báo cáo đủ tỷ lệ node, trung bình lớp, thời gian học, quiz/assignment, bỏ dở, câu sai nhiều, không hoạt động, so sánh và export.
- [ ] Các chỉ số có phạm vi/mẫu số rõ, khớp fixture; export cùng quyền và số liệu UI.
- [ ] Cảnh báo chỉ rõ việc thiếu/trễ, gửi đúng đối tượng và thời điểm đã chốt.
- [ ] Student đăng câu hỏi trong topic không cần sở hữu/chọn roadmap; teacher/student trả lời và bình luận được.
- [ ] Chỉ nguồn public hợp lệ được chia sẻ; thay scope nguồn không làm lộ nội dung riêng qua preview cũ.
- [ ] Like/follow/accepted answer/moderation nâng cao không là điều kiện hoàn tất.

Demo: teacher so sánh hai lớp/phiên bản và xuất báo cáo; learner nhận cảnh báo đúng lý do rồi đăng một câu hỏi độc lập vào chủ đề.
