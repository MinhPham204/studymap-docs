# Báo cáo: Learning Kit cho roadmap không allocation

## Kết quả

Đã thay lối vào **Assignments** trên trang roadmap không có `allocationId` bằng một panel **Learning Kit**. Lối **Action → Resources** được bỏ riêng trong luồng này để người dùng chỉ có một điểm vào nội dung hợp nhất. Các trang Assignment và quy trình nộp bài hiện có vẫn giữ nguyên. Với roadmap có allocation, các lối vào cũ tiếp tục hoạt động.

## Phạm vi thay đổi

### `memap-frontend`

- Thêm `LearningKitPanel.tsx`: panel Published responsive, tổng số Resource/Quiz/Assignment/Flashcard, tìm kiếm, lọc loại nội dung, nhóm có thể thu gọn theo node, mở node, loading/empty/error. Panel không có nút Edit Draft hoặc refresh/retry; đóng/mở panel tải lại dữ liệu.
- Thêm `learning-kit-model.ts`: chiếu `RoadmapPublishedResponse.nodes[].resources` và `attachments[]` thành danh sách chuẩn; giữ thứ tự, giữ item legacy chưa gắn node riêng và tính tổng từ manifest Published.
- Thêm `learning-kit-model.test.ts`: kiểm tra phân nhóm/nhiều node, Draft chưa Publish, asset trùng trong cùng node, nhóm legacy và danh sách giống nhau theo vai trò.
- Cập nhật `ViewRoadmapPage.tsx`: chỉ roadmap không allocation dùng một nút Learning Kit; mở panel từ Published hiện hành. Edit Draft vẫn nằm ở Action → Edit Draft của roadmap, không nằm trong Learning Kit.
- Cập nhật `PublishedRoadmapPreviewPage.tsx`: thêm nút Learning Kit và truyền snapshot Published đang preview vào panel; mở node từ panel đóng panel và điều hướng tới node trong preview.
- Cập nhật `flashcard.service.ts`: gọi API đọc/mở Flashcard gắn với Published roadmap.

### `roadmap-service`

- Bổ sung API đọc Flashcard Published cho giáo viên có quyền xem roadmap, không phụ thuộc quyền sở hữu asset.
- Bổ sung API cho học sinh liệt kê Flashcard theo Published roadmap và mở session với `roadmapId`.
- Các API mới dùng `@CheckRoadmapAccess`; service chỉ trả set đang có trong attachment manifest Published hiện hành và từ chối mở session cho set không còn được gắn.
- Thêm kiểm tra service cho item Published, thứ tự/dedup manifest, mở session và từ chối set không thuộc Published; thêm kiểm tra hợp đồng bảo vệ role và roadmap access trên endpoint.

### `docs`

- Báo cáo này là tài liệu bàn giao sau triển khai.

## Luồng dữ liệu và quyền

- Learning Kit chỉ tải `getCurrentPublishedRoadmap`; thay đổi Draft chưa Publish không làm đổi danh sách hoặc tổng số.
- Inventory và số tổng lấy từ Published manifest trước khi tải chi tiết. Nếu endpoint chi tiết không trả được một activity, panel vẫn giữ item/count và báo chi tiết không khả dụng.
- Giáo viên xem Published ở chế độ chỉ đọc; có thể đi tới Editor Draft nếu có quyền sửa. Panel không hiển thị tiến độ học sinh, không quản lý/chấm bài nộp và không tạo công thức tiến độ/gate mới.
- Học sinh thấy trạng thái riêng của Quiz/Assignment/Flashcard cùng hành động hiện có: bắt đầu/tiếp tục Quiz, nộp/mở Assignment, mở Flashcard. Resource tiếp tục đi qua `getResourceHref` và endpoint storage đang kiểm tra quyền.
- Quiz và Assignment lấy chi tiết/trạng thái từ API teacher/student hiện hữu rồi lọc theo ID của Published manifest. Flashcard dùng API mới theo `roadmapId` để xử lý roadmap public hoặc roadmap được chia sẻ mà học sinh không có permission record trực tiếp.
- Không trộn class placement/override vào URL không có `allocationId`; không thay luồng roadmap có allocation.

## Giao diện

- Dùng các màu `ink-*`, `primary-*` và màu theo loại hoạt động đang có trong project; bố cục dùng lại card, border, radius và typography của roadmap UI.
- Panel thích ứng màn hẹp/rộng, có trạng thái loading, empty, error, unavailable, disabled; nút và bộ lọc có hover, focus-visible. Dialog hỗ trợ Escape và giữ focus trong panel bằng Tab.
- Không thực hiện UI test, UI automation hoặc kiểm tra trực quan theo yêu cầu. Giao diện được đối chiếu bằng mã nguồn với rule trong `memap-frontend/DESIGN.md`.

## Kiểm tra

| Lệnh | Kết quả |
| --- | --- |
| `npm run type-check` (`memap-frontend`) | PASS |
| `npx vitest run src/features/roadmap/components/resources/learning-kit-model.test.ts` | PASS — 5 tests |
| `npx eslint` trên component, model, test, `ViewRoadmapPage.tsx` và `flashcard.service.ts` | PASS — không có lỗi/cảnh báo |
| `npm run build` (`memap-frontend`) | PASS |
| `./mvnw.cmd -q "-Dtest=FlashcardServiceTest,FlashcardPublishedApiContractTest" test` (`roadmap-service`) | PASS |
| UI tests / UI automation | NOT RUN — theo yêu cầu |

Build frontend có cảnh báo asset `/img/keycloak-logo-text.png` được giữ để resolve runtime và cảnh báo một số bundle vượt 500 kB. Maven in cảnh báo Mockito dynamic agent của JDK; các lệnh vẫn hoàn tất thành công.

## Giới hạn xác minh

Các unit/service/API-contract tests xác minh manifest, quyền endpoint được khai báo và hành vi service. Không chạy E2E với MongoDB/API đang chạy; không xác nhận luồng bằng tài khoản thật. Kiểm tra trực quan màn nhỏ/rộng được để người dùng tự thực hiện.
