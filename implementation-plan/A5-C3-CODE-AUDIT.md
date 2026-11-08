# A5/C3 — đối chiếu mã trước khi tích hợp

Ngày đối chiếu: 07/11/2026. Đây là kiểm tra mã Git, không phải nghiệm thu UI/API.

| Thành phần | `TuanKit` đang checkout | `origin/vutran` | Cách dùng cho A5 |
| --- | --- | --- | --- |
| Backend evidence | `roadmap-service` commit `5a0980c` chưa có `StudyEvidenceService`, `StudyEvent`, `StudyResourceState` | Commit `5520bc5` có các lớp này trong `com.techmap.classes` | Tái sử dụng ý tưởng event idempotent, clock server, hợp đoạn xem; chuyển identity sang Published hiện hành, resource revision và self-study |
| Backend quiz gate | `QuizAttemptServiceImpl.startAttempt` và `startAttemptWithQuestions` chưa gọi gate | `startScopedAttempt` gọi `assertQuizReady` khi có `StudyEvidenceService`; các đường khác không thấy guard chung | Đặt guard chung trước mọi đường tạo attempt có cấu hình gate; không sao chép nguyên đường legacy |
| Frontend media | `memap-frontend` commit `32eb5a5` mở video tài nguyên qua preview URL; `VideoNodeView` chỉ có `<video controls>` | Commit `8e76e40` có `TrackedMedia` và `useStudyHeartbeat` 5 giây | Tái sử dụng cấu trúc hook; không dùng YouTube làm nguồn gate, bổ sung reader PDF, session và vị trí đọc |
| Scope/version | Checkout hiện hành dùng `RoadmapPublishedCurrent`, `ClassRoadmapAllocation` gắn roadmap; D08 không ghim version cho luồng mới | C3 dùng `legacy-allocations/{allocationId}/study/{versionId}` và `LearningScope.versionId` | Chỉ giữ legacy evidence theo identity thật; evidence A5 mới dùng allocation hoặc self-study + revision của tài nguyên |

OpenSpec `implement-c3-activity-tracking/tasks.md` có checkbox đã xong trên cơ sở nhánh C3 cũ, nhưng `4.1` nghiệm thu chung vẫn mở. Trạng thái đó không chứng minh mã C3 đã được tích hợp vào `TuanKit` hoặc phù hợp D05 mới. Không sửa checkbox C3 khi chưa đối chiếu test/ứng dụng chung.
