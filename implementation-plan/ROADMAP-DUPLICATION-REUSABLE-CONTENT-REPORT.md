# Báo cáo triển khai — roadmap và nội dung dùng lại

**Trạng thái:** hoàn thành phần có thể kiểm tra bằng code/API và test tự động; manual UI chưa chạy theo yêu cầu chủ dự án.  
**Change:** `author-named-roadmap-variants-with-reusable-content`  
**Người thực hiện:** Codex cùng chủ dự án; không yêu cầu review đồng nghiệp.  
**Ngày cập nhật:** 2026-10-29

## Kết quả

Đã hoàn thành toàn bộ 28/28 task theo checklist trong [tasks.md](../../openspec/changes/author-named-roadmap-variants-with-reusable-content/tasks.md). Task 6.2 được xác minh bằng test service/API, test component và integration rehearsal có dùng fixture JSON; không coi fixture đơn lẻ hoặc health check là E2E. Các ca cần mở và điều khiển UI trực tiếp trên máy chủ dự án được để `NOT RUN` trong [MANUAL-UI-TEST.md](../../openspec/changes/author-named-roadmap-variants-with-reusable-content/MANUAL-UI-TEST.md).

- Roadmap giữ Draft độc lập với Published hiện hành; Publish tạo diff/outbox, chống ghi đè xung đột và cho giải quyết attachment theo logical activity. Có thể nhân bản Draft hoặc Published thành roadmap mới với node/activity IDs riêng, không sao chép allocation hoặc result.
- Quiz, Assignment, Flashcard có thư viện và API nhân bản thành asset ID mới. Gắn asset vào Draft có kiểm tra quyền/node; luồng “Tạo tại đây” tạo asset và attachment trong một Mongo transaction.
- Có API tra usage theo Draft, Published, allocation, placement và override. Thay tài nguyên Published chung hoặc thay riêng Quiz/Assignment theo allocation được xác nhận riêng, có CAS/quyền/outbox; override giữ logical activity ID nhưng chỉ ảnh hưởng allocation đã chọn. Flashcard chỉ hỗ trợ thay ở Published chung.
- Class roadmap đọc Published hiện hành qua allocation theo `roadmapId`; nội dung Quiz/Assignment riêng allocation được gắn ở ROADMAP/NODE. Publish kiểm tra placement mồ côi, bắt buộc quyết định chuyển vị trí hoặc ẩn trước khi ghi snapshot.
- Quiz attempt và Assignment submission lưu snapshot nội dung, asset, allocation, roadmap và identity hoạt động; attempt đang mở/bài đã nộp không bị sửa khi Published thay đổi. Redo có requirement theo học sinh/allocation/activity/event; Assignment tạo round mới và giữ round cũ.
- Có lịch sử activity theo lớp/allocation và student, panel cho thấy các round cũ/mới và trạng thái cần làm lại. Publish có modal redo theo allocation/học sinh, mặc định bỏ chọn và yêu cầu xác nhận riêng.
- Publish/patch/placement tạo thông báo in-app qua outbox, giới hạn đúng allocation, dedupe và retry. Lịch sử thay đổi hiển thị trạng thái gửi cùng diff an toàn.
- UI roadmap, Content Library, class placements, Published preview và redo được cập nhật theo quy định thiết kế; tài liệu Editor, checklist manual và báo cáo này được đồng bộ.
- Demo `/demo/roadmap-content` đã được sửa theo mô hình hiện hành: không còn version picker/đổi version allocation hoặc tạo revision; mock thể hiện một Published hiện hành, Draft độc lập, nhân bản asset và nội dung riêng allocation.
- Đã gỡ luồng UI/API cho giáo viên chọn Published version cũ hoặc đổi version allocation. Trường `roadmapVersionId` và reader lịch sử vẫn được giữ riêng cho tương thích dữ liệu cũ/result đã có.
- Tạo placement lần đầu cùng lúc từ hai request được chặn bằng deterministic document ID; integration rehearsal xác nhận chỉ một placement được lưu và request cạnh tranh nhận conflict.
- Migration rehearsal chạy trên database UUID dùng riêng cho mỗi lượt; không chạy cutover hoặc sửa dữ liệu lớp đang dùng.

## Repo và tài liệu bị tác động

- `roadmap-service`: Draft/Published hiện hành, duplication, thư viện/attachments, patch/override allocation, placements, attempt/submission snapshots, redo, lịch sử, outbox, migration và tests.
- `memap-frontend`: dashboard nhân bản roadmap, Content Library, Published preview, class placements, redo/history, API/DTO và component tests.
- `notification-serice`: consumer `ROADMAP_UPDATED`, template, idempotency và retry tests.
- `docs` submodule: hợp đồng, hướng dẫn Editor và báo cáo triển khai.
- OpenSpec root: artifacts change, fixture synthetic và checklist manual.

Không commit, push, deploy hoặc archive change trong lượt này. Các thay đổi có sẵn của người dùng ở repository khác được giữ nguyên.

## Kiểm tra

| Lệnh / phạm vi | Kết quả |
| --- | --- |
| `$env:REDIS_HOST='localhost'; $env:REDIS_PORT='6382'; .\mvnw -q test` (`roadmap-service`) | PASS — 155 tests, 0 failures, 0 errors, 30 skipped. Các test opt-in được chạy tách khi phù hợp. |
| `$env:A1_LIVE_MONGO_URI='mongodb://localhost:27017/?directConnection=true'; $env:ROADMAP_MIGRATION_REHEARSAL_URI='mongodb://localhost:27017/?directConnection=true'; .\mvnw -q '-Dtest=A1LiveAllocationVersionIntegrationTest,RoadmapActivityCreationServiceTest,RoadmapActivityCreationTransactionTest' test` | PASS; fixture kiểm tra allocation hiện hành, override theo lớp, lịch sử và giữ snapshot attempt cũ. Test tạo/gắn nội dung kiểm tra nhánh Quiz/Assignment/Flashcard; transaction rollback xác nhận asset rollback khi attach lỗi. |
| `$env:A1_LIVE_MONGO_URI='mongodb://localhost:27017/?directConnection=true'; .\mvnw -q '-Dtest=A1LiveAllocationVersionIntegrationTest,ClassActivityPlacementServiceTest,ClassRoadmapAllocationServiceTest,RoadmapVersionServiceTest' test` | PASS — 23 test; Mongo replica-set integration kiểm tra đồng thời hai lần tạo placement cùng logical activity chỉ ghi một record. |
| `$env:ROADMAP_MIGRATION_REHEARSAL_URI='mongodb://localhost:27017/?directConnection=true'; .\mvnw -q '-Dtest=RoadmapLegacyDataMigrationRehearsalTest,AssignmentSubmissionRoundIndexMigrationTest' test` | PASS — 3 rehearsal, 0 failures/skipped; synthetic legacy data được migrate, đối chiếu và rollback trong database UUID tạm. |
| `./mvnw -q '-Dtest=QuizAttemptServiceImplTest,AssignmentSubmissionServiceImplTest,LearningActivityHistoryServiceTest,ClassActivityPlacementServiceTest,RoadmapAssetUsageServiceTest,RoadmapPublishNotificationDispatcherTest' test` | PASS — các unit/service test xác nhận snapshot, redo rounds, lịch sử, phân lập allocation, outbox/retry/quyền. Các test này cũng nằm trong full `roadmap-service` suite. |
| `npm run type-check` (`memap-frontend`) | PASS. |
| `npm test -- --run` (`memap-frontend`) | PASS — 19 files, 85 tests. |
| `npm run build` (`memap-frontend`) | PASS — có cảnh báo logo resolve lúc runtime và chunk lớn hơn 500 kB. |
| `npx eslint` trên các file frontend đã sửa | PASS — 0 errors; có 6 React Hook dependency warnings trên một số màn/components đã sửa. |
| `./mvnw -q test` (`notification-serice`, Redis `localhost:6382`, Mongo test DB riêng) | PASS — 5 tests, 0 failures/errors, 2 skipped do transport test không opt-in. |
| `openspec validate author-named-roadmap-variants-with-reusable-content --strict`; strict validation của `a1-realtime-draft-publish`, `a1-2-version-history-and-draft-ux`, `implement-c2-class-allocation`; `git diff --check` | PASS — cả bốn change hợp lệ sau khi reconcile các hợp đồng phụ thuộc. |
| C1/C2 API integration: `ClassServiceIntegrationTest`, `ClassGroupApiIntegrationTest`, `ClassApiIntegrationTest`, `ClassAnnouncementApiIntegrationTest`, `RoadmapActivityCreationServiceTest`, `RoadmapActivityCreationTransactionTest` | PASS — 28 tests tổng cộng, 0 failures/errors/skips; dùng Mongo/Redis local và database/key namespace riêng cho test harness. |
| Legacy/migration integration: `A1LiveAllocationVersionIntegrationTest`, `RoadmapLegacyDataMigrationRehearsalTest`, `AssignmentSubmissionRoundIndexMigrationTest` | PASS — 4 tests tổng cộng, 0 failures/errors/skips; migration rehearsal trên database UUID tạm. |
| Manual UI-01–UI-11 | NOT RUN — theo yêu cầu chủ dự án; các bước tự test được ghi trong `MANUAL-UI-TEST.md`. |

Một lượt chạy ban đầu của `A1LiveAllocationVersionIntegrationTest` lộ lỗi test compile và assertion còn hard-code ID cũ. Test đã được sửa để đọc fixture và so sánh với các ID/snapshot trong fixture; lượt chạy opt-in sau đó PASS. Trong lượt reconcile cuối, A1/A1.2/C2 artifacts được đồng bộ với hợp đồng current Published/roadmapId; task còn mở thuộc phạm vi độc lập của các change đó, không phải điều kiện còn thiếu của change này. Không còn lỗi FAIL chưa xử lý trong báo cáo này.

## Bàn giao và giới hạn

- Chủ dự án có thể tự chạy các ca `UI-01`–`UI-11`; kết quả manual hiện là `NOT RUN`, không được báo như đã nghiệm thu giao diện thực tế.
- Không tự chốt chính sách điểm/hoàn thành sau redo, deadline hoặc Community; các quyết định này tiếp tục theo trạng thái OPEN trong `DECISIONS.md`.
- Migration rehearsal chỉ dùng database UUID tạm. Production cutover là công việc Phase 5 riêng.
- Change chưa được archive; chỉ archive khi chủ dự án yêu cầu.
