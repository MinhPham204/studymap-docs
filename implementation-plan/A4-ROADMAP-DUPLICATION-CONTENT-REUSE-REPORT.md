# Báo cáo A4 — Roadmap duplication và content reuse

**Change:** `a4-roadmap-duplication-content-reuse`  
**Phạm vi:** A/A4, F04–F05, Phase 2  
**Trạng thái triển khai:** Hoàn tất các mục trong change; các giới hạn kiểm chứng được ghi rõ bên dưới.  
**Review:** **B/C review NOT REQUIRED** theo yêu cầu chủ dự án.  
**UI test:** **NOT RUN** theo yêu cầu chủ dự án.

## Kết quả

- Duplicate từ Published hiện hành hoặc Draft checkpoint đã xác nhận; yêu cầu Draft gửi `expectedCheckpointId`/`expectedCheckpointSequence`, và request có `requestId` để retry. Bản sao có roadmap ID, node/edge/resource/logical-activity ID mới, Draft riêng và Published ban đầu rỗng. Chỉ giáo viên chủ động Publish mới đưa bản sao vào dùng.
- Không sao chép allocation, class placement, tiến độ, attempt, submission hoặc evidence. Draft checkpoint cũ bị từ chối; duplicate retry đã hoàn tất trả lại cùng kết quả. Request đang `PENDING` bị từ chối để tránh tạo bản sao ngoài ý muốn.
- File giữ nguyên bytes và `fileId`; storage-service có API nội bộ cấp/thu hồi tham chiếu theo roadmap, kiểm tra quyền nguồn và kiểm tra quyền theo các roadmap đang tham chiếu khi đọc metadata, xem inline, tải hoặc xóa. Duplicate lỗi sẽ thử thu hồi tham chiếu và dọn Draft/roadmap/receipt đã tạo.
- Asset Quiz/Assignment/Flashcard đã dùng được copy-on-edit với ID mới và request idempotency. Content Library hiển thị usage, cho chọn đúng một vị trí thay mỗi lần và gửi expected checkpoint/event/revision để chặn preview cũ. Asset/evidence cũ được giữ nguyên.
- Khi Publish xóa node còn placement riêng lớp, UI buộc giáo viên chọn cho từng placement: chuyển sang node còn trong Published mới hoặc gỡ khỏi màn học sinh. Việc lưu quyết định được gắn với Published hiện hành; tài sản và evidence cũ không bị xóa.
- Publish/patch tiếp tục dùng event/outbox gọn và chỉ phát thông báo sau khi nội dung/placement được ghi thành công. Tài liệu API, hướng dẫn Draft/Published và hướng dẫn giáo viên đã được đồng bộ. UI tuân thủ typography, palette, hover, focus-visible và trạng thái tương tác theo rule của frontend.

## Repo và file chính

- **`roadmap-service`** — duplicate roadmap/checkpoint/idempotency/rollback; duplicate asset idempotency; usage mapping; replace theo expected revision; placement reconciliation; test backend.
- **`storage-service`** — metadata tham chiếu nhiều roadmap, API grant/revoke nội bộ, xác thực quyền đọc/tải/xóa và test ACL.
- **`memap-frontend`** — dialog duplicate; library usage/replace; lựa chọn reconciliation theo placement; API client và trạng thái giao diện.
- **`docs`** — API contract, user manual, hướng dẫn Draft/Published và báo cáo này.
- **OpenSpec root** — proposal, design, specs và checklist của change A4.

## Xác minh

| Lệnh / kiểm tra | Kết quả |
|---|---|
| `roadmap-service: .\mvnw.cmd -q -DskipTests compile` | PASS |
| `roadmap-service: .\mvnw.cmd -q -DskipTests test-compile` | PASS |
| `roadmap-service: .\mvnw.cmd -q '-Dtest=RoadmapDuplicationServiceTest,AssetDuplicateRequestServiceTest,QuizServiceImplTest,AssignmentServiceImplTest,FlashcardServiceTest,RoadmapAssetUsageServiceTest,RoadmapVersionServiceTest,RoadmapPublishNotificationDispatcherTest,RoadmapDraftCheckpointTest,ClassActivityPlacementServiceTest,RoadmapDraftAttachmentTest,AssignmentSubmissionServiceImplTest,QuizAttemptServiceImplTest' test` | PASS — 85 tests, 0 failures, 0 errors |
| `storage-service: .\mvnw.cmd -q '-Dtest=FileReferenceControllerTest,FileControllerTest' test` | PASS — 5 tests, 0 failures, 0 errors |
| `memap-frontend: npm run type-check` | PASS |
| `memap-frontend: npx eslint src/pages/ViewRoadmapPage.tsx src/components/Header/EditorHeader.tsx src/service/roadmap.service.ts src/pages/ContentLibraryPage.tsx src/features/classes/class.service.ts` | PASS |
| `memap-frontend: npm run build` | PASS — có cảnh báo sẵn về `/img/keycloak-logo-text.png` chưa resolve lúc build và một số bundle lớn |
| `git diff --check` | PASS |
| `openspec validate a4-roadmap-duplication-content-reuse --strict` | PASS |
| UI tests / thao tác màn hình | **NOT RUN** theo yêu cầu chủ dự án |
| `A1LiveAllocationVersionIntegrationTest` với Mongo riêng, gồm luồng hai lớp và evidence | **NOT RUN** — môi trường chưa cung cấp `A1_LIVE_MONGO_URI`; không ghi vào DB dev đang dùng |
| B/C review | **NOT REQUIRED** theo yêu cầu chủ dự án |

`docs/codex/README.md` và `docs/codex/VERIFICATION.md` không tồn tại trong workspace khi thực hiện change; việc chọn lệnh xác minh dựa trên task A4, test hiện có, các contract/acceptance liên quan và kiểm tra build của từng repo.

## Giới hạn và quyết định còn mở

- Receipt duplicate có trạng thái `PENDING` được giữ an toàn bằng conflict, nên retry đồng thời hoặc retry sau khi tiến trình dừng giữa chừng không tạo thêm roadmap. Hiện chưa có worker tự phục hồi receipt `PENDING` sau crash; cần xử lý vận hành/dọn receipt mồ côi nếu tình huống đó xảy ra.
- Kiểm tra tích hợp hai lớp với Mongo thật chưa chạy. Unit test bao phủ hai allocation cùng đọc một Published activity nhưng giữ override độc lập; live integration vẫn cần chạy ở môi trường test riêng.
- D15 về migration record legacy vẫn OPEN và nằm ngoài A4. Không tạo `roadmapVersionId`/lịch sử giả cho bản sao mới.
- Không reset hoặc migrate database dev.

## Bàn giao

Change A4 đã được triển khai và xác minh bằng compile, test backend, type-check, lint, build và OpenSpec validation như bảng trên. UI test và B/C review được bỏ qua đúng yêu cầu. Change chưa được archive.
