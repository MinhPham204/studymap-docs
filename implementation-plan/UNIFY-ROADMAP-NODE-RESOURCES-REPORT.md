# Báo cáo triển khai — unify-roadmap-node-resources

Ngày: 01/11/2026  
Owner: A / A3 / F01  
Review: không yêu cầu B/C theo quyết định của chủ dự án.  
UI test: không chạy theo yêu cầu của chủ dự án.

## Kết quả

- Tài liệu học tập được quản lý ở `node.resources` trên Topic và Resource node trong Draft qua luồng Hocuspocus hiện có. UI nói rõ autosave ghi Draft và học sinh chỉ thấy thay đổi sau Publish.
- Danh mục Resources đầu trang là chỉ đọc, lấy các node từ Published đang hiển thị, nhóm theo node và sắp thứ tự theo node/resource. Chọn tên node dùng focus request sẵn có để điều hướng tới node.
- Community/public preview trước đây đọc graph từ `RoadMap`; nay endpoint public ghép metadata/quyền từ RoadMap với graph Published hiện hành. Do đó dữ liệu Draft không được trả qua luồng xem public.
- Đã gỡ các REST route `GET/POST/DELETE /api/roadmap/{roadmapId}/resources`, xóa client methods và xóa các method writer legacy khỏi `IRoadMapService`/`RoadmapService`. Field/model legacy vẫn còn để file-reference guard nhận ra tham chiếu cũ; không migration dữ liệu cũ vào node.
- Quyền storage Draft/Published/evidence được giữ qua `CanAccessRoadmapFile`; không thay policy hoặc xóa bytes. Đã thêm checklist reset dev; database không bị reset trong change này.
- Cập nhật API contract, hướng dẫn giáo viên/người học và sequence diagram UC08/UC25. UI dùng palette/token và typography hiện có, có hover cùng focus-visible.

## Repo và file chính

- `memap-frontend`: `RightNodePanel.tsx`, `ResourceProperties.tsx`, `RoadmapResourcesPanel.tsx`, `ViewRoadmapPage.tsx`, `roadmap.service.ts`.
- `roadmap-service`: `RoadMapController.java`, `IRoadMapService.java`, `RoadmapService.java`, `RoadmapMapper.java`; thêm regression test public response và cập nhật constructor test integration.
- `storage-service`: không đổi implementation; xác minh policy hiện có bằng permission tests.
- `docs`: `api/node-learning-resources.md`, `user-manual/node-learning-resources.md`, `sequence-diagram/UC08-ViewRoadmap.md`, `sequence-diagram/UC25-ManageResourceOfRoadmap.md`, `implementation-plan/UNIFY-ROADMAP-NODE-RESOURCES-RESET-CHECKLIST.md`.

## Kiểm tra

| Lệnh | Kết quả |
| --- | --- |
| `npm run type-check` (memap-frontend) | PASS |
| `npm run build` (memap-frontend) | PASS; Vite báo warning asset `/img/keycloak-logo-text.png` được resolve runtime và bundle chunk lớn hơn 500 kB |
| `mvnw.cmd "-Dtest=RoadmapPublishApiPermissionTest,RoadmapGrpcFileAccessTest,RoadmapDraftCheckpointTest,RoadmapVersionServiceTest,RoadmapServiceTest" test` (roadmap-service) | PASS — 31 tests; gồm regression public node resources lấy từ Published |
| `mvnw.cmd "-Dtest=FileControllerPermissionTest" test` (storage-service) | PASS — 6 tests |
| `mvnw.cmd "-Dmaven.test.skip=true" package` (roadmap-service, storage-service) | PASS — production compile/package |
| UI functional/browser test | NOT RUN — theo yêu cầu |
| Reset database dev | NOT RUN — chưa chọn/xác minh target stack; checklist đã tạo |
| B/C review | NOT REQUIRED — theo yêu cầu |

Các test permission xác minh public Published access, từ chối truy cập không đủ quyền, xóa file còn tham chiếu và không cache metadata/access. Roadmap tests xác minh checkpoint sequencing, publish/current snapshot, file lookup permission, public response và API permission. Đây là kiểm tra service/controller tự động; chưa chạy E2E trên stack dùng database riêng.

## Quyết định và bàn giao

- Giữ `RoadMap.resources` legacy trong entity/reference guard để không bỏ sót file cũ; không còn REST/API writer hoặc UI reader/writer cho field này. Khi có dữ liệu legacy cần xử lý, cần change riêng.
- Không tự xóa storage bytes. Orphan cleanup nằm ngoài phạm vi.
- Không reset database trong code task. Nếu cần reset dev, xác minh đúng compose project/database/collections và các allocation/evidence/storage references theo checklist trước khi chạy.
- UI chưa được thao tác thủ công; có thể dùng hướng dẫn tại `docs/user-manual/node-learning-resources.md` để tự kiểm tra.
