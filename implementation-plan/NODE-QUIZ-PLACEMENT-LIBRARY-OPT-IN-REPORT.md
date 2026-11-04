# Báo cáo A3 — Quiz, Assignment, Flashcard theo node và opt-in thư viện

**Ngày hoàn tất:** 02/11/2026  
**OpenSpec change:** `node-quiz-placement-and-library-opt-in`  
**Trạng thái:** Hoàn tất các task trong change; chưa archive theo quy trình OpenSpec.

## Kết quả

- Quiz, Assignment và Flashcard mới được tạo/gắn trong node Draft đã lưu hoặc node Published của allocation lớp. Luồng lớp tạo asset và placement theo request idempotent trong transaction; không bật `Quiz.visible` toàn cục để phục vụ placement riêng lớp.
- Record activity legacy cấp roadmap tiếp tục đọc theo đúng identity cũ, được ghi rõ là `Legacy · unplaced`; giáo viên có thể tạo tham chiếu mới tới node mà không di chuyển hoặc sửa attempt/submission evidence.
- Thư viện là catalog độc lập với quyền hiển thị cho người học. `libraryListed` điều khiển danh sách giáo viên; record cũ thiếu field vẫn được xem như đã liệt kê. Tạo từ Content Library tạo asset đã liệt kê nhưng chưa gắn. Tạo tại node/lớp lưu trước rồi mới hỏi giáo viên có đưa asset vào thư viện hay không. Có thể thêm/bỏ catalog sau đó mà không xóa attachment, placement hoặc evidence.
- API thư viện hỗ trợ tạo, tìm kiếm/phân trang theo loại/tên và thay đổi catalog flag riêng cho chủ asset. Danh sách không bao gồm câu hỏi/đáp án.
- Assignment giữ hai hình thức `TEXT_SUBMISSION` và `FILE_UPLOAD`. File có giới hạn 10 MiB mỗi tệp, allowlist PDF/DOC/DOCX/XLS/XLSX, mã nguồn văn bản và archive project; MIME/extension và owner được xác thực ở server. File không được thực thi. Retry submission tái dùng ID file đã upload khi payload giữ nguyên.
- Quyền đọc file bằng chứng đi qua storage gRPC với owner identity; người nộp và giáo viên phụ trách allocation được đọc theo quyền hiện có. Submission/evidence cũ được giữ nguyên.
- Hợp đồng bàn giao C3 được ghi rõ: Quiz có thể là gate; ngưỡng đạt và công thức tiến độ do C chốt ở C3; Assignment không chặn mở node nhưng chưa nộp thì tiến độ chưa đầy đủ; Flashcard không ảnh hưởng tiến độ. Change này không triển khai gate, ngưỡng hoặc tính phần trăm.
- Các luồng editor node, class panel, Content Library và `ViewRoadmapPage` được đồng bộ với quy tắc node-only. Giao diện dùng cấu trúc, palette và pattern hiện có của frontend, có hover/focus-visible/disabled/loading/error và bố cục responsive. Theo yêu cầu chủ dự án, không chạy test giao diện bằng điều khiển màn hình.

## Repo và tài liệu

- `roadmap-service`: node attachment/placement, Content Library API, metadata `libraryListed`, xác thực assignment submission, quyền truy cập file, DTO/gRPC và test.
- `storage-service`: hợp đồng file owner metadata qua gRPC.
- `memap-frontend`: editor node, class placement panel, Content Library, chọn node từ trang roadmap, dialog opt-in, và retry upload submission.
- Tài liệu cập nhật: `docs/business/MEMAP_FEATURES_BUSINESS_REQUIREMENTS.md`, `docs/implementation-plan/DECISIONS.md`, `docs/implementation-plan/ROADMAP-VERSION-CONTRACT.md`, `roadmap-service/docs/ROADMAP_VERSION_HISTORY_API.md`, `docs/user-manual/05-hoc-tap.md`, `docs/user-manual/09-tao-chinh-sua-lo-trinh.md` và delta/design/tasks của OpenSpec change.

## Xác minh

| Kiểm tra | Kết quả |
| --- | --- |
| `roadmap-service` — 17 lớp test liên quan (96 test tổng cộng), gồm service, Content Library, class placement, Draft, snapshot/submission, quyền file, notification và Mongo transaction/migration trên Mongo replica set riêng ở cổng 27019 | **PASS** — 96 run, 0 failure, 0 error, 0 skipped |
| `memap-frontend`: `npx vitest run src/features/assignment/hooks/useSubmission.test.tsx` | **PASS** — 1 test |
| `memap-frontend`: `npm run type-check` | **PASS** |
| `memap-frontend`: `npm run build` | **PASS** — có cảnh báo asset `/img/keycloak-logo-text.png` được để runtime resolve và một số chunk vượt 500 kB |
| `storage-service`: `mvnw -q -DskipTests compile` | **PASS** |
| `openspec validate node-quiz-placement-and-library-opt-in --strict` | **PASS** |
| `git diff --check` | **PASS** — chỉ có cảnh báo đổi line ending trên README vốn đã dirty |
| UI walkthrough bằng điều khiển màn hình | **NOT RUN — chủ dự án miễn** |
| Review B/C | **NOT RUN — chủ dự án miễn** |

Nhóm test Mongo chạy trên container tạm `a3-node-quiz-mongo-test` với database tên ngẫu nhiên do test tạo và tự dọn; không dùng database roadmap đang phát triển. Container test tạm đã được dừng sau khi xác minh.

## Lưu ý phối hợp và việc còn mở

- Change đang hoạt động `refresh-content-library-ui` có task 3.3 chưa hoàn tất và mô tả cũ về tạo/gắn Content Library trong một bước. Change hiện tại chốt quy trình tạo asset trong catalog trước, sau đó chọn đích/gắn. Cần đối chiếu hai change trước khi archive/sync để tránh hai hợp đồng UI mâu thuẫn.
- Change này không được archive và delta spec chưa được sync vào main spec; chỉ archive khi chủ dự án yêu cầu.
- Ngưỡng Quiz, trạng thái pending grading và công thức tổng hợp nhiều Quiz vẫn được giao C3 theo D01. Không nằm trong phần còn thiếu của change này.
