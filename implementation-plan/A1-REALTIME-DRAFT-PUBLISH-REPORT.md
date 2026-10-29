# Báo cáo triển khai A1 — Draft realtime, Publish version và dữ liệu theo allocation

## 1. Thông tin task (Xác định công việc)

- **OpenSpec change:** `a1-realtime-draft-publish` (`spec-driven`).
- **Task kế hoạch:** A1/A2 — Draft realtime, checkpoint, Publish version; mở rộng có chủ đích sang allocation của C và learning evidence của B.
- **Owner:** A (người dùng làm chính). Chủ dự án ủy quyền triển khai các phần tích hợp tối thiểu của B/C trong cùng change; không yêu cầu C review.
- **Repos bị tác động:** `roadmap-service`, `hocuspocus-server`, `memap-frontend`, OpenSpec root và tài liệu kế hoạch/hướng dẫn.
- **Trạng thái checklist:** 18/24 mục đã xác minh và đánh dấu; 6 mục còn mở do thiếu các ca kiểm chứng chuyên biệt nêu ở phần 3 và 4. Không coi phần chưa tick là đã nghiệm thu.

## 2. Mục tiêu (Hiểu yêu cầu)

- Giữ Draft giáo viên sửa riêng với Published version learner đọc.
- Hocuspocus/Yjs là writer duy nhất của Draft; Redis vận chuyển checkpoint đã coalesce; REST đọc Draft/Publish, không ghi toàn bộ Draft cạnh tranh.
- Chỉ xác nhận checkpoint sau khi `roadmap-service` ghi Mongo thành công; Publish tạo version bất biến chính xác từ checkpoint đó.
- Ghim mỗi class allocation vào một `roadmapVersionId`; lớp/học sinh đang dùng tiếp tục ở version đã giao cho tới khi giáo viên chủ động đổi allocation.
- Progress, quiz attempt, assignment/submission lưu `allocationId` và version resolve từ server; dữ liệu cũ không được chuyển/bù sang version mới.

## 3. Phạm vi (Phát hiện làm quá phạm vi)

**Đã triển khai:** nền Draft/checkpoint/Publish; API Published version; UI editor; class allocation tạo/list/đổi version/đọc snapshot; progress theo allocation/version; quiz attempt theo allocation/version; assignment và submission giữ identity; UI class detail/learner route và frontend gửi allocation context.

**Ngoài phạm vi theo quyết định:** toàn bộ C2 groups/schedules/announcements; F06 completion/dashboard formula; migrate/backfill evidence cũ; retire/cutover writer legacy và thao tác migration trên môi trường production; không tạo microservice mới; không thực hiện review C.

**Các tiêu chí chưa đóng trong OpenSpec:** 1.3 cần test consumer Redis thật cho lỗi/retry/restart/trim; 1.4 cần test debounce/coalesce nhiều snapshot; 2.3 cần API tests quyền/error/version sai roadmap; 6.2 và 6.3 cần kiểm thử lifecycle attempt và submit/grade/read ở class allocation; 7.1 cần kiểm thử end-to-end lifecycle quiz/assignment thay vì chỉ kiểm tra persistence identity. Code tương ứng đã có nhưng các tiêu chí này chưa được tick.

## 4. Tóm tắt triển khai (Nắm kết quả)

- `RoadmapDraft` là dữ liệu mutable riêng; `RoadmapPublishedVersion` lưu snapshot bất biến. Checkpoint có ID/sequence; consumer bỏ qua event cũ/lặp và ghi Draft trước acknowledgement.
- Hocuspocus tải Draft qua API có bearer token, khởi tạo sequence từ Draft đã lưu, debounce mặc định 2 giây và max debounce 10 giây, đưa checkpoint vào Redis Stream. Publish yêu cầu checkpoint hiện tại; service chỉ xuất bản staging đã durable, cùng request retry trả version cũ.
- Class allocation lưu `classId/roadmapId/roadmapVersionId`; tạo mới lấy latest, đổi version chỉ cập nhật allocation được chọn và owner của class mới có quyền.
- Trang class hiển thị allocation/version, có thao tác đổi version với xác nhận, mở roadmap được giao và workspace assignment với `allocationId`.
- Learner route tải Published snapshot theo allocation; progress được phân vùng theo allocation/version. Quiz attempt lưu version từ allocation và query active/count/history theo allocation; assignment lấy allocation từ request rồi resolve version phía server; submission nhận lại identity từ assignment.
- Live integration test đã chạy trên Mongo/Redis hiện tại với database/key ngẫu nhiên riêng: checkpoint Redis → Mongo Draft → Publish V1/V2 chính xác trong khi Draft tiếp tục mới hơn; hai allocation cùng giữ V1, chỉ A được chuyển V2; progress của learner không dùng chung giữa allocation/version. Quiz attempt và assignment submission trong test hiện xác minh identity trực tiếp ở Mongo, chưa chạy qua toàn bộ service lifecycle.
- Không chạy seed hay migration lên DB chung; live test xóa database/key do test tạo.

## 5. File thay đổi (Dễ kiểm tra source)

**OpenSpec/kế hoạch/tài liệu**

- `openspec/changes/a1-realtime-draft-publish/{proposal.md,design.md,tasks.md,specs/roadmap-versioned-publishing/spec.md}`
- `docs/plan-code.md`
- `docs/implementation-plan/ROADMAP-VERSION-CONTRACT.md`
- `docs/guides/ROADMAP_EDITOR_DRAFT_PUBLISH.md`
- `docs/implementation-plan/A1-REALTIME-DRAFT-PUBLISH-REPORT.md` (file này)

**roadmap-service**

- Draft/version: `RoadmapDraft`, `RoadmapDraftCheckpoint`, `RoadmapPublishedVersion`, `RoadmapVersionSequence`, `RoadmapDraftService`, `RoadmapDocumentSyncService`, `RoadmapVersionService`, `RoadmapStreamProcessor`, `RedisStreamConsumerConfig`, `RoadmapDraftController`, `RoadmapVersionController` và DTO/error/config liên quan.
- Class: `ClassRoadmapAllocation`, `ClassRoadmapAllocationDtos`, `ClassRoadmapAllocationService`, `ClassRoadmapAllocationController`.
- Learning: `NodeProgressTrackingService`/entity/repository/DTO/controller; `QuizAttemptServiceImpl`, quiz entity/mapper/DTO/controller; `AssignmentServiceImpl`, `AssignmentSubmissionServiceImpl`, assignment entity/repository/DTO/controller.
- Kiểm thử: Draft/version/progress/quiz/assignment/class tests và `A1LiveAllocationVersionIntegrationTest`.

**hocuspocus-server**

- `src/server.ts`, `README.md`, `Dockerfile`.

**memap-frontend**

- Editor Draft/Publish: `src/features/roadmap/context/HocusProvider.tsx`, `src/features/roadmap/hooks/providerRegistry.ts`, `src/pages/EditorRoadmapPage.tsx`, `src/components/Header/EditorHeader.tsx`, roadmap API/DTO và tests.
- Allocation/learner: `src/features/classes/class.service.ts`, `src/pages/classes/ClassDetailPage.tsx`, `src/pages/classes/Classes.test.tsx`, `src/pages/ViewRoadmapPage.tsx`, `src/features/roadmap/components/RoadmapViewer.tsx`, `src/features/roadmap/components/right-panel/content/ContentView.tsx`, `src/features/quiz/context/QuizAttemptProvider.tsx` cùng API request liên quan.

## 6. Luồng xử lý (Hiểu logic)

1. Editor gọi GET Draft; `roadmap-service` kiểm tra quyền và trả Draft hiện có hoặc tạo Draft ban đầu từ roadmap hiện hữu.
2. Hocuspocus nạp Draft vào Yjs. Các thay đổi được debounce/coalesce; mỗi snapshot lưu có sequence tăng dần và đi vào Redis Stream.
3. Consumer kiểm tra sequence/idempotency, ghi Draft vào Mongo rồi mới gửi application acknowledgement và XACK event. Event lỗi còn pending để recovery; không báo đã lưu khi chưa có durable acknowledgement.
4. Publish yêu cầu Hocuspocus chụp checkpoint hiện tại. Khi checkpoint đó đã được xác nhận durable, `roadmap-service` tạo Published version bất biến từ staging; editor có thể tiếp tục sửa Draft.
5. Giáo viên giao roadmap cho lớp: service resolve Published latest và tạo allocation ghim version đó. Publish sau này không tự đổi allocation. Giáo viên chủ động đổi một allocation sang version khác nếu cần.
6. Learner mở roadmap qua `allocationId`, đọc snapshot Published được ghim. Các API học xác minh membership và lấy `roadmapVersionId` từ allocation; progress/quiz/assignment evidence lưu identity này. Khi version allocation thay đổi, evidence version cũ vẫn nguyên và không được tính là evidence của version mới.

### Kết quả kiểm tra

- **PASS:** `roadmap-service` `-DskipTests compile`.
- **PASS:** test chọn lọc backend: class controller, progress allocation, quiz attempt count/scope, assignment create/pin, Draft/checkpoint/version service.
- **PASS:** live Mongo/Redis `A1LiveAllocationVersionIntegrationTest` (1 test, database/key có namespace riêng; đã cleanup).
- **PASS:** frontend `npm run type-check` và `npx vitest run src --pool=forks --poolOptions.forks.singleFork` (9 files, 56 tests).
- **PASS:** `hocuspocus-server npm run build`.
- **PASS:** frontend `npm run build`; build có warning asset `/img/keycloak-logo-text.png` unresolved lúc build và cảnh báo chunk lớn, exit code 0.
- **PASS:** `openspec validate a1-realtime-draft-publish --strict` sau khi cập nhật task scope.
- **NOT RUN:** toàn bộ backend suite mặc định; lần chạy các test mục tiêu không thay thế full suite. Repo hiện có test legacy từng báo lỗi compile do thiếu `com.memap.grpc.profile.UserProfileData`; cần chạy/đánh giá riêng trước khi tuyên bố toàn suite xanh.
- **NOT RUN:** Hocuspocus debounce/coalesce test, consumer retry/restart Redis recovery test, API permission matrix Draft/Publish, quiz attempt lifecycle class và assignment submit/grade/read lifecycle qua service; xem mục 3.
