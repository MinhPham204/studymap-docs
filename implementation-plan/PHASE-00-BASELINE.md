# Phase 0 — Đường cơ sở, hợp đồng dữ liệu và quyền

Trạng thái: Planned. Dự kiến tuần 1. Owner điều phối: C; A/B cùng duyệt hợp đồng. Phạm vi: nền cho F01–F08.

## Mục tiêu và đầu vào

Đọc tài liệu nghiệp vụ, chốt các quyết định chi phối schema, xác định những luồng đã có thể tái sử dụng. Không dùng giao diện, endpoint hoặc tài liệu demo làm bằng chứng E2E.

## Task

- [ ] **P0-A1 — A:** kiểm kê writer `RoadmapEditor`, `useUpdateNode/useUpdateEdge`, `HocusProvider`, Hocuspocus `onStoreDocument`, Redis consumer và `RoadmapDocumentSyncService`; lập danh sách trường graph/content/resource phải giữ.
- [ ] **P0-A2 — A:** rà `RoadMap`, `Node`, `ResourceNode`, `RoadmapResource`, `FileMetadata`; thiết kế Draft/Version và quyền đọc file. Đầu ra: schema + mapping ID + chiến lược giữ file phiên bản cũ.
- [ ] **P0-B1 — B:** rà `QuizServiceImpl`, `QuizAttemptServiceImpl`, `AssignmentSubmissionServiceImpl`, `FlashcardService`, note và tests; ghi quy tắc hard-code, trạng thái kết quả và khoảng thiếu.
- [ ] **P0-B2 — B:** chốt hợp đồng knowledge check/source revision và result context cùng A/C; chỉ ra các nhánh còn phụ thuộc D02/D03.
- [ ] **P0-C1 — C:** thiết kế Class/Membership/Group/Allocation; phân biệt invitation tài khoản của profile với tham gia lớp; lập ma trận quyền.
- [ ] **P0-C2 — C:** rà compose, môi trường Java 21/Node, DB/Keycloak/storage/AI; xác định cách chạy dev/test tách dữ liệu thật. Gateway đang thiếu Dockerfile trong bản đã rà; override auth giả định container có sẵn — cần kiểm tra lại khi triển khai.
- [ ] **P0-ALL1 — cả nhóm:** thống nhất API/DTO, định danh `roadmapId/versionId/nodeId/resourceId/classId/allocationId`, lỗi API và timestamp/timezone; ghi quyết định nghiệp vụ trong [DECISIONS](DECISIONS.md).
- [ ] **P0-ALL2 — cả nhóm:** chạy baseline test trên môi trường được chuẩn bị khi triển khai được duyệt; ghi rõ pass/fail/not-run và lỗi có trước. Thiết kế fixture cho [ACCEPTANCE](ACCEPTANCE.md).

## Dữ liệu và quyền phải thống nhất

- Teacher role không cấp quyền toàn bộ roadmap/lớp. Quản lý lớp không đồng nghĩa sửa roadmap nguồn.
- Learner đọc Published được giao; Draft chỉ dành người có quyền sửa/xem nháp.
- Note/highlight/bookmark thuộc người tạo, lấy userId từ token.
- Kết quả theo lần giao và phiên bản; self-study/legacy có ngữ cảnh riêng, không tự gán vào lớp.
- Unique assignment/student hiện tại cần mở rộng theo lần giao để hỗ trợ cùng bài ở nhiều lớp.
- Snapshot không được tham chiếu đề bài mutable rồi thay đổi lịch sử.

## Điều kiện hoàn tất

- [ ] Ba thành viên thống nhất hợp đồng dùng chung; mỗi phần có owner/reviewer.
- [ ] Có danh sách quyết định OPEN và task bị ảnh hưởng; không ghi giả định thành yêu cầu đã duyệt.
- [ ] Có kế hoạch môi trường và baseline test; biết lỗi nào có trước.
- [ ] Có danh sách dữ liệu cần sao lưu và phép đối chiếu migration; chưa chạy migration dữ liệu thật.

Demo: trình bày một roadmap cũ đi qua schema Draft/Published và một học sinh học cùng nội dung ở hai lớp mà không trộn kết quả.
