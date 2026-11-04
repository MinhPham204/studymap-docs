# Bàn giao A1/F05 — Published ban đầu khi Create

Owner: A. Reviewer chính: C; B/C review hợp đồng tiêu thụ khi cần. Change: `create-roadmap-initial-published`. D15 legacy vẫn OPEN; không backfill roadmap cũ.

## Phạm vi và kết quả

Create thủ công tạo RoadMap, Published hiện hành và Draft cùng Mongo transaction; Published chứa graph rỗng, Draft tham chiếu baseline. Notification chia sẻ chạy sau commit; lỗi gửi được ghi log, hiện không có hàng đợi retry mới. Publish cập nhật vẫn cần checkpoint bền vững. Không đổi AI import hoặc duplication.

## Bằng chứng kiểm tra (môi trường thử cô lập)

- PASS `mvn -q -DskipTests compile` tại `roadmap-service`.
- PASS `RoadmapServiceTest`, `RoadmapPublishApiPermissionTest`, `RoadmapVersionServiceTest`, `RoadmapDraftCheckpointTest`.
- PASS `InitialRoadmapTransactionIntegrationTest` với Mongo 7 replica set riêng, URI thử qua `INITIAL_CREATE_TEST_MONGO_URI`: tạo ba bản, so khớp ID/category/baseline, rollback khi Draft insert lỗi, không dispatch trước commit, dispatch lỗi sau commit không rollback; checkpoint giả qua `RoadmapDocumentSyncService`, Publish cập nhật Published.
- PASS frontend `npm run type-check` và Vitest `EditorHeader.test.tsx`, `RoadmapItem.test.tsx`, `PublishedRoadmapPreviewPage.test.tsx`, `CreateRoadmapForm.test.tsx`.
- PASS API/WebSocket: roadmap-service từ mã hiện tại trên cổng thử, Mongo/Redis riêng, payment giả, JWT giả; Create → GET Published/Draft → sửa Draft qua Hocuspocus → checkpoint được lưu → Publish → GET Published. Không dùng DB thật.
- PASS UI Chromium headless với Vite từ mã hiện tại, profile/Keycloak giả và backend/Hocuspocus thử: Create New → editor → sửa tên Draft → Publish → mở Published → reload thấy tên đã sửa. Luồng UI được xác thực giả; không chứng nhận Keycloak thật hoặc toàn bộ hệ thống production.
- PASS rollback và không gửi notification khi rollback trong integration test; không thử gây lỗi ghi qua UI.

## Reviewer

Đối chiếu diff `roadmap-service`, `memap-frontend`, docs và delta OpenSpec. Lưu ý các submodule có thay đổi đã tồn tại ngoài change; chỉ review phần liên quan. Chưa commit, push, deploy hoặc sửa dữ liệu thật.

## Phần diff cần review

- `roadmap-service/src/main/java/com/techmap/roadmap/service/impl/RoadmapService.java`: khởi tạo Published/Draft, callback notification sau commit. Cùng file có thay đổi A3 đã tồn tại về detach resource; không thuộc change này.
- `roadmap-service/src/test/java/com/techmap/roadmap/service/impl/RoadmapServiceTest.java`, `InitialRoadmapTransactionIntegrationTest.java`: baseline, transaction, rollback, notification và checkpoint.
- `roadmap-service/src/test/java/com/techmap/roadmap/service/impl/RoadmapVersionServiceTest.java`: scenario preflight baseline; file cũng có thay đổi đã tồn tại.
- `roadmap-service/src/test/java/com/techmap/roadmap/controller/RoadmapPublishApiPermissionTest.java`: kiểm tra quyền Create; file đã tồn tại dưới dạng untracked trước change.
- `memap-frontend/src/features/roadmap/components/form/CreateRoadmapForm.test.tsx`, `roadmap-item/RoadmapItem.test.tsx`: điều hướng Create/mở lại; production frontend không cần sửa.
- `docs/implementation-plan/DECISIONS.md`, `PHASE-01-VERSION-FOUNDATION.md`, `ACCEPTANCE.md`: cập nhật quyết định và nghiệm thu.
- `openspec/changes/create-roadmap-initial-published/`: proposal, design, delta spec và task tracking.

Lệnh review tại từng submodule: `git diff -- src/main/java/com/techmap/roadmap/service/impl/RoadmapService.java` và `git diff -- src/test/java/com/techmap/roadmap/service/impl/RoadmapServiceTest.java src/test/java/com/techmap/roadmap/service/impl/RoadmapVersionServiceTest.java`; các file test untracked cần mở trực tiếp. Không suy diễn toàn bộ diff submodule là của change này.
