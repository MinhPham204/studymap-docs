# Checklist reset dữ liệu roadmap dev

Chỉ áp dụng nếu chủ dự án quyết định reset đúng stack dev. Tài liệu này không tự cho phép chạy lệnh xóa dữ liệu và không được dùng với production/DB dùng chung.

## Trước khi reset

- [ ] Xác nhận compose project, MongoDB host/database/collection và Redis instance là môi trường dev đích; kiểm tra process/container và connection string đã được chọn mà không in secret.
- [ ] Kiểm tra có allocation, assignment/evidence, tiến độ, quiz/result, notification/outbox hoặc user data nào tham chiếu roadmap không; nếu có, dừng và lập phạm vi riêng.
- [ ] Kiểm tra Draft, checkpoints, Published snapshot/events và Hocuspocus/Yjs document.
- [ ] Kiểm tra storage metadata/bytes và các `fileId` được tham chiếu bởi node Draft, Published, learning evidence hoặc legacy `RoadMap.resources`.
- [ ] Tạo backup/snapshot dev có thể khôi phục; ghi thời điểm, database/collections và người thực hiện.
- [ ] Chỉ định chính xác collections và file references cần xóa; không xóa cả Mongo/Redis volume hoặc bucket theo wildcard.

## Thực hiện và xác minh

- [ ] Dừng writer cần thiết và reset đúng tập dữ liệu đã duyệt.
- [ ] Xác minh roadmap, Draft, checkpoint, Published, allocation/evidence và Hocuspocus document không còn tham chiếu cũ theo phạm vi đã duyệt.
- [ ] Không xóa bytes của storage chỉ vì đã xóa roadmap; orphan cleanup cần change riêng có đối chiếu tham chiếu.
- [ ] Tạo roadmap dev mới, thêm tài liệu vào node, checkpoint, Publish và xác nhận Published đọc được.
- [ ] Ghi lệnh, môi trường, backup, phạm vi xóa và kết quả vào báo cáo triển khai.

**Trạng thái change này:** checklist được chuẩn bị; chưa thực hiện reset database.
