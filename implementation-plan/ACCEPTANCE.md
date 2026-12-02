# Ma trận kiểm thử và nghiệm thu F01–F08

Đây là ma trận kế hoạch, không phải chứng nhận mọi tính năng đã chạy. Cập nhật 29/10/2026: kết quả kiểm chứng và giới hạn được gộp trong `ACCEPTANCE.md` tại repo tổng; hợp đồng API nằm trong [API roadmap-service](../roadmap-service/API.md). Task nghiệm thu tích hợp C2–C5 còn mở sau khi bỏ bộ kiểm thử riêng. Các checkbox xuyên suốt chỉ đóng khi đủ bằng chứng toàn phạm vi A/B/C; phần chưa kiểm chứng giữ NOT RUN.

| Feature | Phase / owner | Kịch bản bắt buộc | Bằng chứng cần lưu |
| --- | --- | --- | --- |
| F01 | 2–3 / A | PDF/DOCX/ảnh/video/link, mục đích/loại/thứ tự/required; preview hoặc download; opened khác completed; đúng quyền roadmap/version | Integration file/metadata/quyền + E2E teacher/student |
| F02 | 3 / B | Bookmark node/resource; cần ôn độc lập DONE; note/highlight theo phạm vi chốt; tìm/lọc; teacher/owner/người khác không đọc dữ liệu riêng | API ownership tests + E2E My Learning |
| F03 | 1–2 / B | MCQ/TF/SA/flashcard từ nội dung node, độ khó, nguồn/đáp án/giải thích; review/edit/approve/publish; mandatory theo D02; lỗi AI/nguồn rỗng | Contract AI + integration publishing + E2E làm/chấm |
| F04 | 1–2 / C | Lớp, lời mời/link/mã theo phạm vi chốt; member state; nhiều roadmap; lịch/yêu cầu; quiz/flashcard/assignment; nhóm và thông báo lớp/nhóm | E2E hai lớp và negative permission tests |
| F05 | 1–2,5 / A | Create thủ công tạo RoadMap, Draft và Published trống ban đầu trong cùng giao dịch; một Draft độc lập với một Published hiện hành; autosave chỉ đổi Draft; Publish thủ công sau checkpoint bền vững thay Published hiện hành; không có version history/picker/pin trong luồng mới; allocation tham chiếu roadmap; attempt/submission cũ giữ snapshot và kết quả bất biến; publish/patch thông báo in-app đúng thành viên | Persistence/checkpoint acknowledgement + atomic current-Published API + immutable learning evidence + E2E two editors/publish/two allocations + migration rehearsal |
| F06 | 3–4 / C chủ trì, A/B cung cấp | Node completion từ hoạt động; video tuần tự 80% và Quiz Gate; trung bình lớp; thời gian node/chủ đề; quiz/assignment; bỏ dở/sai nhiều/inactive; so sánh lớp/bản; CSV hoặc Excel; cảnh báo | Fixture biết trước kết quả + report/API/UI/export đối chiếu |
| F07 | 4 / B (C review quyền) | Topic/mục tiêu; public roadmap; bài chia sẻ/câu hỏi độc lập của teacher/student; answer/comment; nguồn public tùy chọn; không rò dữ liệu lớp | E2E hai vai trò/khách theo D13 + quyền nguồn |
| F08 | 2–4 / C | Đặt/đổi/không đặt hạn node; ngày giờ/timezone; quá hạn khác chưa đạt và hoàn thành muộn; lịch lớp/chung và khóa/cảnh báo theo D14 | Boundary-time tests + hai lớp độc lập |

## Kiểm thử xuyên suốt

- [ ] Đổi ID class/roadmap/version/resource/file/attempt trên request bị từ chối nếu không có quyền; kiểm tra cả start/submit/result/export.
- [ ] Draft và đáp án chưa được phép không lộ qua API; public roadmap không public member/grade/submission/note.
- [ ] Nộp/chấm/publish retry không tạo kết quả trùng; lỗi lưu/storage/AI/notification không báo thành công sai.
- [ ] Video frontier dưới/đúng/trên 80%; HTTP Range và media authorization; seek/replay/reload/API trực tiếp; video completion không tự hoàn thành node.
- [ ] Không tính node trang trí/edge; optional không chặn; assignment nộp chờ chấm hoàn thành theo D01 (29/10), reject thì làm lại; pending không coi điểm 0; mẫu số 0 xử lý rõ.
- [ ] Không trộn dữ liệu giữa lớp, allocation hoặc phiên bản. Note/highlight bản cũ không tự chuyển nguồn.
- [ ] Migration giữ ID/liên kết/file/snapshot kết quả, chạy lại an toàn, báo dữ liệu không ánh xạ được; restore được kiểm tra.
- [ ] Hồi quy đăng nhập, chia sẻ roadmap, editor, import, quiz, assignment, flashcard, storage quota và notification.

## Định nghĩa hoàn tất cho một task

1. Có PR gắn task/Fxx, owner và reviewer; API/UI/dữ liệu tích hợp, tải lại được.
2. Có unit cho logic quan trọng, integration cho DB/service/quyền và E2E cho luồng người dùng phù hợp; không viết test chỉ lặp lại implementation.
3. Có kết quả test thực tế, phân biệt pass/fail/not-run; fixture không thay cho chứng nhận tích hợp.
4. Quyết định nghiệp vụ ảnh hưởng đã được ghi nhận; không nhận giả định làm tiêu chí đã duyệt.
5. Không làm mất dữ liệu/hỏng luồng cũ; tài liệu cấu hình cập nhật khi có thay đổi.

## Mẫu ghi kết quả khi triển khai

| Task / case | Commit / môi trường | Người chạy | Kết quả | Bằng chứng / issue |
| --- | --- | --- | --- | --- |
| 29/10/2026 | C — lớp/tiến độ/report/cảnh báo | Repo tổng: ACCEPTANCE_C1–C6.md | PASS trong phạm vi report; A/B toàn bộ NOT RUN | C2 browser8/8, C3 5/5, C4 3/3, C5 4/4; xem report riêng và giới hạn clock/provider/baseline |

## A5 — kết quả triển khai hiện tại (07/11/2026)

Đã thêm evidence/session cho tài nguyên, reader PDF và node content, video HTML5 đo được, gate theo từng Quiz, D04/D05 và phần D11 thống kê A5. Xác minh mới nhất: backend targeted A5 33/33 PASS trên Mongo test container cô lập, teacher-grading isolation test 12/12 PASS; ungated Quiz-start behavior được bao phủ trong targeted A5 suite; frontend A5 Vitest 18/18 PASS, build PASS, lint PASS (12 warnings), type-check FAIL với 82 lỗi ngoài A5; MP4 duration parser 2/2 PASS. Full roadmap backend lần mới nhất dừng ở test compilation do hai overload mơ hồ trong `AdminRoadmapOverviewServiceIT` (ngoài A5); full frontend Vitest có 8 failure/245 ở 4 files ngoài A5. OpenSpec change A5 validate PASS độc lập. Teacher-to-learner UI/API E2E chưa chạy. Tasks 2.1–2.4, 3.1–3.3 và 4.1–4.2 đã được xác minh; B/C review cho 1.3/4.3 và E2E còn mở. Xem chi tiết trong `openspec/changes/a5-activity-tracking-video-quiz-gate/implementation-report.md`; kết quả này không đánh dấu F01 hoặc F06 hoàn tất.