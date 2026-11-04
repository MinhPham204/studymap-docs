# Phase 1 — Nền phiên bản, lớp và nội dung AI

Trạng thái: Planned. Dự kiến tuần 2–3. Phạm vi F05, nền F03/F04. Phụ thuộc: hợp đồng Phase 0; D02/D07 được chốt đủ cho nhánh tương ứng. D08/D09/D16 đã được chốt cho F05; D17 về thông báo không chặn nền Draft/Publish.

## A — F05: Draft và Published

- [ ] **P1-A1:** khi tạo roadmap thủ công, tạo RoadMap, Draft và Published ban đầu trống trong cùng giao dịch; duy trì một Draft mutable và một Published hiện hành riêng trong module roadmap, giữ định danh node/edge/resource cần thiết; Published được thay khi Publish, không lưu lịch sử version để chọn/khôi phục.
- [ ] **P1-A2:** giữ Hocuspocus/Yjs làm writer duy nhất của Draft. Coalesce full snapshots qua Redis vào một Draft hiện hành; lưu `checkpointId/sequence` để roadmap-service chỉ xác nhận sau khi Mongo ghi thành công. Autosave không tạo version; lỗi persistence không được báo đã lưu.
- [ ] **P1-A3:** giữ editor trên Hocuspocus realtime cho các thao tác Draft; đảm bảo load/save/reconnect, trạng thái đồng bộ, undo/redo và tài nguyên Draft hoạt động. Không thêm REST whole-Draft writer cạnh tranh.
- [ ] **P1-A4:** thêm Publish thủ công từ checkpoint đã xác nhận; timeout/lỗi thì từ chối. Thay Published hiện hành nguyên tử và cung cấp API đọc Published hiện hành; không có version picker/history trong luồng mới. Allocation theo `roadmapId`; attempt/submission giữ snapshot bất biến riêng. API đọc version và các record `roadmapVersionId` cũ chỉ phục vụ tương thích legacy.

Kết quả: giáo viên cộng tác và tải lại Draft; Publish chỉ chụp checkpoint đã lưu rồi thay Published hiện hành; learner không thấy thay đổi nháp. Mọi allocation của roadmap đọc Published hiện hành sau Publish. Evidence cũ giữ snapshot/kết quả gốc; record version-bound legacy vẫn đọc theo dữ liệu đã lưu. Không yêu cầu đồng nghiệp review theo chỉ đạo của chủ change.

## B — F03: Sinh bản cần duyệt từ node

- [ ] **P1-B1:** tái sử dụng AI executor và khả năng lấy node trong `NodeScopeHandler`; thêm knowledge-check request gồm nguồn node/revision, loại và độ khó. Kiểm tra quyền sửa nội dung nguồn.
- [ ] **P1-B2:** prompt/schema cho MCQ, True/False, Short Answer và Flashcard, có đáp án/giải thích/nguồn; validate kết quả. Không tái dùng nguyên prompt quiz theo title ở `RoadmapScopeHandler`.
- [ ] **P1-B3:** UI Generate Knowledge Check và màn review/edit bản AI; lưu trạng thái cần duyệt trong learning module, không cho learner thấy.
- [ ] **P1-B4:** xử lý node rỗng, lỗi nhà cung cấp, kết quả sai schema và nguồn đã thay đổi trong lúc sinh; không tự publish hay gắn bắt buộc.

Kết quả: teacher sinh và sửa được nội dung AI từ bài học thật. Review: A kiểm tra source/version; C kiểm tra quyền và lỗi.

## C — F04: Lớp và membership

- [ ] **P1-C1:** module Class/Membership trong `roadmap-service`, frontend danh sách/chi tiết lớp; tái dùng profile/user identity.
- [ ] **P1-C2:** lời mời, link và mã lớp theo D07; giữ cả ba trong backlog bắt buộc, không tự thu hẹp. Phân biệt người được mời/chưa tham gia/đã tham gia; không tự thêm bước duyệt.
- [ ] **P1-C3:** kiểm tra quản lý lớp theo quan hệ cụ thể; kiểm tra truy cập bằng ID trực tiếp, không chỉ route guard.

Kết quả: teacher tạo lớp, student tham gia, danh sách đúng trạng thái. Review: B; A review API quyền dùng chung.

## Tích hợp và nghiệm thu phase

- [ ] Draft persistence thất bại không hiển thị checkpoint đã lưu; checkpoint publish không được xác nhận trước Mongo persistence; cập nhật cũ không ghi đè checkpoint mới hơn.
- [ ] Node/edge/content/style/resource tải lại đúng; import hiện hữu không bị mất dữ liệu.
- [ ] Published không đổi khi Draft đổi; một autosave không tạo version; Publish V2 chỉ từ checkpoint đã xác nhận; chưa duyệt AI không xuất hiện cho student.
- [ ] Allocation mới/cũ tham chiếu roadmap và đọc Published hiện hành sau Publish; không có switch/pin trong luồng mới. Progress, quiz attempt và assignment submission giữ snapshot/kết quả gốc; legacy version identity vẫn đọc được.
- [ ] Teacher khác không quản lý lớp hoặc sửa roadmap chỉ vì có role TEACHER.
- [ ] API schema version/assessment/class được merge trước khi Phase 2 dùng.

Demo cuối tuần 3: teacher tạo roadmap với Published ban đầu trống, sửa/lưu Draft rồi Publish nội dung, tạo lớp và nhận bản câu hỏi AI để sửa. Đây là demo nền, chưa phải nghiệm thu toàn bộ F03/F04/F05.
