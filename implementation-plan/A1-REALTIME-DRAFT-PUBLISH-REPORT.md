# Báo cáo triển khai A1/A2 — Draft realtime và Published hiện hành

**Cập nhật:** 29/10/2026

**OpenSpec change:** `a1-realtime-draft-publish`

**Owner:** A; phần tích hợp allocation và learning evidence được chủ dự án giao trong cùng change, không yêu cầu C review.

**Trạng thái:** 24/24 checkbox đã đánh dấu trong `tasks.md` sau khi test 1.3, 1.4 và 2.3 PASS ngày 30/10/2026. Phần A1/A2 có bằng chứng kiểm thử tự động; manual UI và production cutover chưa được xác nhận. Các checkbox 5.x và phần version-bound cũ ghi nhận triển khai lịch sử, không phải tiêu chí của luồng mới.

## 1. Hợp đồng hiện hành

- Mỗi roadmap có một Draft mutable độc lập và một Published hiện hành. Hocuspocus/Yjs là writer của Draft; autosave không thay Published. Giáo viên chủ động Publish từ checkpoint đã được `roadmap-service` xác nhận ghi bền vững vào Mongo. Publish thay Published hiện hành, không tạo danh sách full graph để chọn, chuyển lớp hoặc khôi phục.
- Allocation mới tham chiếu `roadmapId` và có `roadmapVersionId = null`. Allocation mới và đang có đều đọc Published hiện hành sau Publish. Quyền đọc được kiểm tra theo roadmap, lớp và membership. `roadmapVersionId` và endpoint đọc version cũ chỉ phục vụ record legacy thật, không dùng để ghim/chuyển allocation mới.
- Attempt, submission và progress cũ giữ bằng chứng, nội dung/kết quả đã lưu. Luồng Quiz/Assignment mới dùng allocation, roadmap, logical activity và snapshot asset/nội dung; Publish không sửa bài làm cũ hoặc tự công nhận nội dung mới. Placement Quiz/Assignment riêng allocation và override được mô tả trong báo cáo change nội dung dùng lại.
- Sau Publish hoặc patch thành công, outbox gửi thông báo trong ứng dụng tới thành viên hiện còn thuộc allocation bị tác động; diff không lộ đáp án hoặc dữ liệu lớp khác. Chính sách deadline, completion và điểm tổng hợp còn theo các quyết định OPEN tương ứng.

Nguồn đối chiếu: `docs/implementation-plan/DECISIONS.md` (D08/D09/D16/D17), `docs/implementation-plan/ROADMAP-VERSION-CONTRACT.md`, `openspec/changes/a1-realtime-draft-publish/tasks.md` và `docs/implementation-plan/ROADMAP-DUPLICATION-REUSABLE-CONTENT-REPORT.md`.

## 2. Phần đã có trong code

- `roadmap-service` có `RoadmapDraft`, checkpoint/staging theo ID và sequence, Redis Stream consumer, `RoadmapPublishedCurrent`, Publish theo `publishRequestId`, publish event/diff và outbox. `RoadmapVersionService.publishCurrent` đọc checkpoint đã ghi bền vững rồi thay Published hiện hành; Draft vẫn độc lập. API đọc Draft/Published hiện hành và endpoint version legacy nằm ở controller tương ứng.
- `hocuspocus-server` nạp Draft qua API có xác thực, dùng debounce/max debounce để gửi snapshot/checkpoint vào Redis Stream. Consumer ghi Mongo trước khi phát acknowledgement và XACK; lỗi xử lý để event pending cho cơ chế recovery. Redis integration test, Hocuspocus debounce test và Mongo snapshot test ở phần 3 xác minh các hành vi này.
- Editor dùng Hocuspocus/Yjs cho Draft, hiển thị trạng thái lưu và có thao tác Publish xác nhận. Class allocation mới lưu `classId`, `allocationId`, `roadmapId` và đọc Published hiện hành. UI chọn/chuyển Published version cho allocation mới đã được gỡ; việc đọc lịch sử version legacy vẫn được giữ.
- Quiz attempt và Assignment submission giữ snapshot/identity để lịch sử không bị viết lại. Phần asset, placement riêng lớp, redo và notification có bằng chứng riêng trong `ROADMAP-DUPLICATION-REUSABLE-CONTENT-REPORT.md`.

Các repo liên quan: `roadmap-service`, `hocuspocus-server`, `memap-frontend`, tài liệu `docs` và OpenSpec root. Migration/cutover production, retire legacy writer, full C2 groups/schedules/announcements và công thức F06 nằm ngoài phạm vi A1/A2.

## 3. Bằng chứng kiểm thử đã ghi nhận

| Phạm vi | Kết quả đã ghi trong report liên quan | Giới hạn |
| --- | --- | --- |
| Draft/checkpoint/Publish, frontend editor, Hocuspocus build và live Mongo/Redis rehearsal | **PASS** được ghi ở lượt A1 trước khi đổi hợp đồng; `tasks.md` đánh dấu 1.1, 1.2, 2.1, 2.2, 3.1–3.3, 4.1–4.3 | Rehearsal cũ còn dùng V1/V2 và pin/switch, nên chỉ chứng minh checkpoint/Publish của lần triển khai đó; không chứng minh luồng allocation hiện hành. |
| Current Published, allocation theo `roadmapId`, snapshot attempt/submission, class isolation, outbox | **PASS** theo `ROADMAP-DUPLICATION-REUSABLE-CONTENT-REPORT.md`: backend suite 155 tests (30 skipped), live integration và frontend 85 tests | Đây là kết quả của change liên quan trên môi trường thử. Test được báo cáo riêng; không đồng nghĩa kiểm thử mọi failure/restart của Redis Stream. |
| Manual UI trên máy chủ dự án | **NOT RUN** theo `openspec/changes/archive/2026-10-29-author-named-roadmap-variants-with-reusable-content/MANUAL-UI-TEST.md` | Chủ dự án tự chạy; chưa xác nhận nghiệm thu tương tác thực tế. |
| Lượt kiểm tra 30/10/2026 | **PASS** `RoadmapPublishApiPermissionTest` (4 tests); `RedisStreamRecoveryIntegrationTest` (2 tests trên Redis 6382); `RoadmapDraftCoalescingIntegrationTest` (6 snapshot trong Mongo database tạm); Hocuspocus `npm test` (1 debounce test) và `npm run build`; `RoadmapVersionServiceTest`, `RoadmapDraftServiceTest` và OpenSpec strict validation | Redis test giả lập lỗi của Mongo processor để kiểm tra pending/ack/reclaim; Mongo test kiểm tra persistence thật. Chưa chạy UI manual. |

Lượt A1 trước khi đổi hợp đồng đã ghi **PASS**: `roadmap-service -DskipTests compile`, các backend test chọn lọc, `A1LiveAllocationVersionIntegrationTest` trên Mongo/Redis có namespace thử riêng, `memap-frontend npm run type-check`, frontend Vitest 9 files/56 tests, `hocuspocus-server npm run build`, frontend build và `openspec validate a1-realtime-draft-publish --strict`. Các test chuyên biệt từng thiếu đã chạy ở lượt 30/10/2026; kết quả backend full suite gần đây nằm ở báo cáo change nội dung dùng lại.

Live rehearsal được báo cáo là dùng database/key thử riêng và đã dọn sau khi chạy; không phải cutover hoặc seed dữ liệu đang dùng. Những dòng PASS ở trên là **kết quả đã ghi nhận**, không phải kết quả chạy lại ngày cập nhật report.

## 4. Kết quả ba task cuối

- **1.3:** Redis thật giữ event pending khi processor ném lỗi giả lập trước khi Mongo xác nhận; không tạo durable acknowledgement. Consumer mới reclaim, xử lý thành công, phát acknowledgement và XACK; stream event được trim khi chỉ có một group, giữ lại khi có group thứ hai.
- **1.4:** Hocuspocus debouncer gộp sáu thay đổi thành một store call của trạng thái cuối. Sáu snapshot liên tiếp trên Mongo chỉ cập nhật một Draft và không tạo `RoadmapPublishedCurrent` hoặc `RoadmapPublishedVersion`.
- **2.3:** API test xác nhận owner đọc Draft/Published và Publish được; người ngoài quyền nhận 403; roadmap không tồn tại và payload sai trả error envelope; reader version legacy không tồn tại/sai roadmap trả 404 với code 1039.

Các test này đóng ba điều kiện còn thiếu của A1/A2 trong `docs/plan-code.md` ở mức kiểm thử tự động. Report không xác nhận manual UI hay production cutover.
