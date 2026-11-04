# Clarify Learner History and Resources — Implementation Report

## Hoàn thành

- Khu Focus đổi thành **Focus Session History**; “Session Snapshot” đổi thành **Study Overview**, tách nhãn Current progress và Latest focus session.
- Local history key bao gồm learner ID và roadmap ID, vẫn giữ tối đa 12 phiên. Không đọc key legacy chỉ có roadmap ID để tránh trộn chủ sở hữu; các bản ghi legacy đó không xuất hiện trong UI mới. Dữ liệu vẫn chỉ local trên thiết bị, chưa đồng bộ giữa thiết bị.
- Gỡ hướng dẫn mở/khôi phục full graph Version History khỏi user manual 04/05/06. Giữ lịch sử attempt/submission theo record và chỉ nhận version identity nếu record có.
- Thiết kế lại modal Roadmap resources: trạng thái Published, tổng số node/tài liệu, search, nhóm theo thứ tự node Published, metadata và order của resource, hành động Open node riêng với Preview/Download/Open link, empty/no-result/unavailable states, responsive rows, hover, focus-visible, Escape và focus trap. Vẫn dùng `Node.resources` của Published graph và helper URL/storage hiện có.

## File/repo thay đổi

- `memap-frontend/src/pages/ViewRoadmapPage.tsx`
- `memap-frontend/src/features/roadmap/components/resources/RoadmapResourcesPanel.tsx`
- `docs/user-manual/04-xem-lo-trinh.md`
- `docs/user-manual/05-hoc-tap.md`
- `docs/user-manual/06-quiz.md`
- OpenSpec change `clarify-learner-history-and-resources`

Không đổi API/backend; các contract và storage permission hiện hữu tiếp tục được dùng.

## Kiểm tra

- `npm run type-check` tại `memap-frontend`: **PASS**.
- `npm run build` tại `memap-frontend`: **PASS**. Có warning ảnh `/img/keycloak-logo-text.png` không resolve lúc build và chunk >500 kB.
- `git diff --check`: **PASS**; có cảnh báo line ending CRLF trên các file dirty khác trong submodule.
- `openspec validate clarify-learner-history-and-resources --strict`: **PASS**.
- UI test/walkthrough: **NOT RUN** theo yêu cầu.
- B/C review: **NOT REQUIRED** theo yêu cầu.
- DB reset/migration: **NOT RUN**, không cần cho thay đổi UI/tài liệu.

## Giới hạn và bàn giao

Focus Session History vẫn là local-only, tối đa 12 bản ghi trên mỗi tài khoản/roadmap/thiết bị; muốn đồng bộ cần change/hợp đồng backend riêng. Modal dùng native file navigation và storage vẫn kiểm tra quyền theo từng request. Không còn quyết định nghiệp vụ chặn apply. Chưa archive change.
