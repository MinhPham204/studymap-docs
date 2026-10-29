# Phase 5 — Chuyển dữ liệu cũ, retire legacy writer và nghiệm thu

Trạng thái: Planned. Dự kiến tuần 10, dự phòng 11–12. Phạm vi F01–F08. Chỉ thực hiện sau khi được duyệt triển khai; chạy trên dữ liệu thật/cutover cần lịch và phê duyệt cụ thể.

## Đầu vào

- Phase 1–4 đạt test; các quyết định liên quan đã chốt, đặc biệt D08/D15.
- Có môi trường thử và bản sao dữ liệu/file; xác định writer, Redis backlog và phiên editor đang hoạt động.
- Có checklist backup/restore, phép đối chiếu và phương án quay lại; không coi rollback code là đủ rollback dữ liệu.

## A — Migration và cutover F05

- [ ] **P5-A1:** kiểm kê RoadMap, nodes/edges/style/content, ResourceNode/RoadmapResource, URL nhúng, FileMetadata/file thực; giữ ID và quan hệ. Kiểm tra cả định dạng ID cũ string/ObjectId mà Hocuspocus hiện xử lý.
- [ ] **P5-A2:** tạo snapshot nền theo D15, giữ scope/permissions; không tạo lịch sử xuất bản giả hoặc công khai nội dung cũ. Note roadmap giữ nguyên cấp roadmap; title/url resource cũ được ánh xạ có nguồn gốc.
- [ ] **P5-A3:** giữ legacy progress/results riêng khi không đủ thông tin class/version; không tự công nhận kết quả giữa lớp/bản. Giữ snapshot quiz trong attempt nếu đã có; lịch sử không khôi phục được phải thể hiện giới hạn.
- [ ] **P5-A4:** kiểm tra tham chiếu file của bản cũ và submissions; không xóa vật lý file còn dùng. Script chạy lại an toàn, báo các bản ghi không ánh xạ được thay vì bỏ qua im lặng.
- [ ] **P5-A5:** rehearsal trên bản sao: chặn ghi từ legacy editor, chờ/đối chiếu hết Redis event và checkpoint đã nhận, tạo baseline Draft/Published theo D15, chuyển API/UI sang versioned read và Draft Hocuspocus. Không cắt Hocuspocus Draft writer.
- [ ] **P5-A6:** fence legacy snapshot consumer để không ghi vào Draft/Published sau cutover; kiểm thử editor và checkpoint Publish khi Hocuspocus hoạt động. Sau khi đối chiếu/restore đạt mới retire legacy graph writer và định dạng event cũ; giữ Hocuspocus/Yjs cùng Redis stream cho Draft persistence.
- [ ] **P5-A7:** thử restore backup và rollback. Nếu bản mới đã có ghi dữ liệu, phải xác định cách giữ những thay đổi đó trước khi quay lại; không ghi đè bằng backup cũ một cách mù quáng.

## B — E2E learning và dữ liệu cá nhân

- [ ] **P5-B1:** teacher tạo node/tài nguyên → AI review/edit/approve/publish → giao → student học/làm quiz/flashcard/assignment → chấm → tiến độ.
- [ ] **P5-B2:** kiểm tra đủ loại câu hỏi, optional/required, pending grading, video gate, note/highlight/private search.
- [ ] **P5-B3:** hồi quy autosave attempt, timeout/nộp, file submission, nhập nội dung và flashcard study; phân biệt lỗi mới với baseline.

## C — E2E lớp/report/community và bàn giao

- [ ] **P5-C1:** hai lớp/cùng roadmap/cùng student, nhóm, invitation/link/code; quyền teacher khác/student bị gỡ; deadline và đổi hạn theo chính sách.
- [ ] **P5-C2:** so sánh/export/notification đúng dữ liệu và đối tượng; Community independent question và nguồn public/private.
- [ ] **P5-C3:** hướng dẫn khởi động, môi trường, demo và thao tác quản trị cần thiết; ghi cấu hình thời gian, storage volume, AI/provider và khóa nội bộ bằng tên biến, không đưa secret vào tài liệu.

## Bộ demo và kiểm kê môi trường

- Hai teacher độc lập, nhiều student; một student ở hai lớp; nhóm và người ngoài lớp.
- Public/private roadmap, node học/trang trí, hai phiên bản thêm/xóa/sửa; bản cũ vẫn đang được học.
- PDF/DOCX/ảnh/video/link, required/reference; đủ loại knowledge check và assignment; pending/graded/late.
- Note/highlight riêng, Community độc lập, file legacy và nguồn lỗi.
- Frontend/gateway/Keycloak/profile/roadmap/storage/notification; DB tương ứng, Redis/RabbitMQ theo luồng đang dùng; AI service với cấu hình thực. Payment theo quota hiện hữu. Hocuspocus/Yjs và Redis stream tiếp tục phục vụ Draft realtime sau khi legacy writer được retire.
- Local storage/MinIO cần volume bền vững; host/container URL phải đúng. Không dùng dữ liệu production làm seed demo.

## Gate nghiệm thu

- [ ] Tất cả mục trong [ACCEPTANCE](ACCEPTANCE.md) đạt hoặc có thay đổi phạm vi được chủ dự án duyệt rõ ràng.
- [ ] Có kết quả unit/integration/E2E, đối chiếu migration và restore; không chỉ dựa vào health UP.
- [ ] Không mất graph, nội dung, file, note, bài nộp hoặc điểm cũ; bản không đủ nguồn lịch sử được đánh dấu đúng.
- [ ] Legacy snapshot writer không ghi ngược; chỉnh sửa/lưu/checkpoint/tải lại Draft hoạt động qua Hocuspocus/Yjs sau khi legacy cutover hoàn tất.
- [ ] Chủ dự án duyệt bản demo và lịch cutover; sau đó mới triển khai lên môi trường mục tiêu.

Rủi ro trực tiếp: snapshot lớn, file ngoài thay đổi, pending Redis update, quyền file cũ, timezone và dữ liệu thiếu class/version. Xử lý bằng đo dữ liệu thật trên bản sao, giữ tham chiếu bất biến, kiểm tra quyền, chuẩn hóa thời gian và không suy đoán lịch sử.
