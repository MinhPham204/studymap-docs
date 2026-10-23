# Phase 1 — Nền phiên bản, lớp và nội dung AI

Trạng thái: Planned. Dự kiến tuần 2–3. Phạm vi F05, nền F03/F04. Phụ thuộc: hợp đồng Phase 0; D02/D07/D09 được chốt đủ cho nhánh tương ứng.

## A — F05: Draft và Published

- [ ] **P1-A1:** thêm Draft/Version vào module roadmap, giữ ID node/edge; snapshot bất biến; trạng thái Draft/Published/Archived độc lập với scope quyền.
- [ ] **P1-A2:** tạo API load/save Draft có revision, kiểm tra quyền và payload graph nhất quán. Sử dụng logic/mapper ở `RoadmapService`; không coi nhiều API sửa từng node là giao dịch lưu cả graph đã hoàn tất.
- [ ] **P1-A3:** thay phụ thuộc ghi Y.Map trong `RoadmapEditor.tsx`, hooks update node/edge, `ContentEdit.tsx` và metadata panel bằng state + API Draft. Hiển thị đang lưu/đã lưu/lỗi; giữ thao tác undo/redo cần thiết.
- [ ] **P1-A4:** thêm đọc Published, lịch sử phiên bản và thao tác publish theo D09; sửa cache key để phân biệt Draft/version. Chưa tháo writer realtime cũ khỏi môi trường đang phục vụ dữ liệu.

Kết quả: sửa/tải lại Draft được; publish bản đầu; learner không thấy thay đổi nháp. Review: C kiểm tra quyền, B kiểm tra tham chiếu assessment.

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

- [ ] Draft save thất bại không hiển thị đã lưu; revision cũ bị phát hiện và không mất sửa âm thầm.
- [ ] Node/edge/content/style/resource tải lại đúng; import hiện hữu không bị mất dữ liệu.
- [ ] Published không đổi khi Draft đổi; chưa duyệt AI không xuất hiện cho student.
- [ ] Teacher khác không quản lý lớp hoặc sửa roadmap chỉ vì có role TEACHER.
- [ ] API schema version/assessment/class được merge trước khi Phase 2 dùng.

Demo cuối tuần 3: teacher tạo/lưu Draft, xuất bản bản đầu, tạo lớp và nhận bản câu hỏi AI để sửa. Đây là demo nền, chưa phải nghiệm thu toàn bộ F03/F04/F05.
