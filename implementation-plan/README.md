# MeMap — Kế hoạch triển khai cho nhóm 3 người

Ngày lập: 17/10/2026. Trạng thái: **Đề xuất chờ duyệt; chưa triển khai**.

## Phạm vi và cách sử dụng

- Nguồn nghiệp vụ: [MEMAP_FEATURES_BUSINESS_REQUIREMENTS.md](../business/MEMAP_FEATURES_BUSINESS_REQUIREMENTS.md).
- Giữ đầy đủ F01–F08; mục 11 là quyết định chưa chốt; mục 12 không thuộc nghiệm thu hoặc phụ thuộc bắt buộc.
- Kế hoạch dựa trên đọc mã tại `D:\Projects\StudyMap`; chưa chứng nhận runtime, test hay dữ liệu production hoạt động đúng.
- Chỉ bộ tài liệu này được tạo. Không sửa ứng dụng, cấu hình hay dữ liệu; không chạy migration/seed/service.
- A/B/C là vai trò để gán tên thành viên. Mỗi người chịu trách nhiệm API, UI, test và tài liệu của đầu việc mình nhận.
- Khi được duyệt, tạo issue theo mã task. Checklist chỉ đánh dấu hoàn tất khi có PR, kết quả kiểm thử và demo tương ứng.

## Danh sách tài liệu

| File | Nội dung |
| --- | --- |
| [Quyết định nghiệp vụ](DECISIONS.md) | Câu hỏi, giả định tạm, phần bị ảnh hưởng và cổng nghiệm thu |
| [Phase 0](PHASE-00-BASELINE.md) | Hợp đồng dữ liệu/quyền, môi trường, baseline và phân công |
| [Phase 1](PHASE-01-VERSION-FOUNDATION.md) | Draft/Version, đường lưu editor, nền AI và lớp |
| [Phase 2](PHASE-02-CONTENT-CLASSROOM.md) | Tài nguyên, knowledge check, giao học, nhóm, deadline |
| [Phase 3](PHASE-03-LEARNING-PROGRESS.md) | My Learning, video, hoàn thành node và tiến độ |
| [Phase 4](PHASE-04-REPORTS-COMMUNITY.md) | Dashboard, so sánh, export, cảnh báo và Community |
| [Phase 5](PHASE-05-MIGRATION-ACCEPTANCE.md) | Migration dữ liệu cũ, retire legacy writer, hồi quy và nghiệm thu |
| [Ma trận nghiệm thu](ACCEPTANCE.md) | Truy vết F01–F08, quyền và dữ liệu |

## Phân công

| Thành viên | Trách nhiệm chính | Hỗ trợ để cân bằng tải |
| --- | --- | --- |
| A | F05 phiên bản/editor realtime Draft; F01 tài nguyên/storage; migrate và retire legacy snapshot writer | F06 dữ kiện video, export và so sánh báo cáo |
| B | F03 AI/quiz/flashcard/assignment; F02 học cá nhân | F06 kết quả học, công thức thống nhất và phân tích câu hỏi |
| C | F04 lớp/nhóm; F08 deadline; F07 Community | Chủ trì dashboard/cảnh báo F06; A/B đảm nhiệm các phần báo cáo riêng |

Không dồn toàn bộ F06 cho C. A sở hữu hợp đồng version/resource; B sở hữu assessment/result; C sở hữu class/allocation. Thay đổi schema dùng chung cần người tiêu thụ review trước khi merge.

## Lịch tương đối và năng lực

Ước lượng sơ bộ **10–12 tuần**, giả định 3 người làm toàn thời gian, có thể làm cả React và Java, được chốt nghiệp vụ kịp thời. Đây không phải cam kết ngày phát hành. Không có dữ liệu năng suất của nhóm để ước lượng chính xác hơn; cuối Phase 0 phải cập nhật theo mức phức tạp và thời gian thực tế của nhóm.

| Phase | Thời gian dự kiến | A | B | C | Kết quả demo |
| --- | --- | --- | --- | --- | --- |
| 0 | Tuần 1 | Writer và dữ liệu cũ | Learning và kết quả | Lớp, quyền, môi trường | Schema/API/test và quyết định đủ để bắt đầu |
| 1 | Tuần 2–3 | Draft/save/publish nền | Sinh bản câu hỏi cần duyệt | Lớp/member nền | Lưu Draft, Published đầu tiên, lớp và AI draft |
| 2 | Tuần 4–5 | Resource, compare/restore | Review/approve/publish, giao bài | Group/allocation/deadline | Giao bài học có tài nguyên và kiểm tra cho lớp |
| 3 | Tuần 6–7 | Resource state/video | My Learning và kết quả | Completion/progress | Học, ôn, làm bài và tiến độ đúng căn cứ |
| 4 | Tuần 8–9 | Export/so sánh | Chỉ số điểm/câu hỏi | Community/dashboard/alert | Báo cáo đầy đủ và trao đổi theo chủ đề |
| 5 | Tuần 10; dự phòng 11–12 | Migration/cutover legacy, giữ Hocuspocus Draft | E2E learning | E2E lớp/report/community | Nghiệm thu F01–F08 và dữ liệu cũ |

Thời gian của nhánh hẹn giờ xuất bản, highlight nhiều định dạng, Short Answer chấm tay được đánh giá lại khi quyết định tương ứng được chốt. Không tự loại tính năng gốc để giữ lịch.

## Phụ thuộc và cách làm song song

```mermaid
flowchart LR
  P0[Phase 0: hợp đồng và quyền] --> P1[Phase 1: Draft/Version + lớp + AI]
  P1 --> P2[Phase 2: nội dung và giao học]
  P2 --> P3[Phase 3: dữ kiện và tiến độ]
  P3 --> P4[Phase 4: báo cáo và Community]
  P4 --> P5[Phase 5: chuyển đổi và nghiệm thu]
  P1 -. Community có thể khởi động sớm khi C có năng lực .-> P4
```

- UI được làm với fixture theo hợp đồng đã thống nhất, nhưng fixture không phải bằng chứng tích hợp hoàn tất.
- Review chéo: A review tích hợp AI/version của B; B review lớp/kết quả của C; C review quyền/lưu/version của A. Task rủi ro dữ liệu thêm reviewer phía tiêu thụ.
- Mỗi tuần demo một luồng bằng tài khoản teacher và student. Mỗi PR gắn mã task, Fxx, test, ảnh/luồng demo và thay đổi schema nếu có.
- Dành thời gian review/test trong từng phase; không dời mọi lỗi tích hợp tới Phase 5.
- Ghi rõ người sửa các file dùng chung: routes, DTO, learning entities, `roadmap.service.ts`, security và compose. Không cùng đổi hợp đồng mà không thông báo.

## Giới hạn thiết kế

Dùng các service hiện hữu. Module lớp, version, dữ liệu cá nhân, Community và reporting đặt trong `roadmap-service` trước; AI sinh nội dung ở `roadmap-ai-service`; file ở `storage-service`; notification dùng service đang có. Không tự tạo microservice mới.

## Ngoài phạm vi bắt buộc

Mục 12 giữ riêng: gia hạn từng học sinh; mục tiêu/deadline tự học; accepted answer; like/follow/thông báo phản hồi Community; báo cáo vi phạm và moderation chi tiết; duyệt thành viên nâng cao/đồng giảng viên; bài nộp/điểm chung nhóm; tự kế thừa kết quả giữa lớp/phiên bản; lịch nhắc cố định; phân tích nâng cao/dự báo bỏ học. Chỉ thêm khi chủ dự án duyệt riêng.

Highlight, nhóm trong lớp, so sánh/khôi phục phiên bản và so sánh lớp/phiên bản **vẫn bắt buộc**. Không dùng danh sách ngoài phạm vi để loại các yêu cầu này.
