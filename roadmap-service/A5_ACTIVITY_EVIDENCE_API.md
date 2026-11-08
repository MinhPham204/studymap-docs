# A5 — hợp đồng triển khai bằng chứng tài nguyên và Video Quiz Gate

Trạng thái: API dưới đây đã có trong `roadmap-service`; checklist OpenSpec ghi riêng các xác minh còn thiếu. Owner A/A5; người tiêu thụ Quiz Attempt thuộc B, allocation/placement và D11 thuộc C. Hành vi thực tế đối chiếu controller, service, entity và test.

## Quan hệ với C3 và D08

A5 triển khai evidence cho mô hình Published hiện hành trong checkout này. Bảng đối chiếu mã C3 trên nhánh `origin/vutran` và checkout hiện tại nằm ở `docs/implementation-plan/A5-C3-CODE-AUDIT.md`; các checkbox C3 của nhánh cũ không được dùng làm bằng chứng A5 đã tích hợp hoặc nghiệm thu. Những mô tả C3 cũ về đọc tài liệu 30 giây và tracking YouTube không áp dụng cho A5: D05 yêu cầu reader tới cuối rồi xác nhận hoặc `SELF_CONFIRMED`, còn D04 chỉ cho nguồn video đo được làm gate. C3 vẫn sở hữu quy tắc tổng hợp completion/dashboard ngoài phạm vi A5.

Theo D08, Publish không viết lại evidence hoặc kết quả đã tạo. A5 giữ evidence cũ theo resource revision/snapshot identity và chỉ dùng evidence khớp revision hiện hành để hoàn thành/gate; Publish không đổi resource giữ tiến độ. A5 không tạo lại full Published history và không gán evidence legacy sang snapshot hiện hành nếu không có identity xác thực.

## Identity và quyền

Backend lấy `studentId` từ bearer token. Resource API nhận `roadmapId`, `nodeId`, `resourceId`, và `allocationId` tùy chọn. Có allocation thì backend kiểm tra học sinh thuộc allocation của roadmap; không có allocation thì ghi scope tự học riêng theo learner + roadmap. Nội dung resolve từ `RoadmapPublishedCurrent`, hoặc latest `RoadmapPublishedVersion` cho dữ liệu legacy. `contentRevision` là SHA-256 của resource ID, kind và file ID/URL (node content dùng nội dung). Vì vậy Publish không đổi tài nguyên giữ tiến độ; đổi file/nội dung tạo state mới. Client không gửi student, revision, duration, coverage hay complete flag.

## Resource evidence API

Base path: `/api/roadmaps/{roadmapId}/nodes/{nodeId}/resources/{resourceId}/study`; `allocationId` là query parameter tùy chọn. Mọi đường yêu cầu role `STUDENT`, kiểm tra quyền và trả `ApiResponse<Evidence>`.

| Method/path suffix | Request | Hành vi đã triển khai |
| --- | --- | --- |
| `GET /evidence` | scope định tuyến | Trả revision, opened/completed/reached-end, last position, evidence type, active milliseconds, last active time, session, coverage/duration, tracking support và resume position. |
| `POST /sessions` | `{eventId}` UUID | Mở session mới và ghi openedAt lần đầu; cùng event ID idempotent trong cùng state. |
| `POST /sessions/{sessionId}/activity` | `eventId`, page/totalPages/offset, visible/focused/interacted | Lưu vị trí PDF; cộng thời gian theo server clock với gap tối đa 15 giây và tương tác trong 30 giây. |
| `POST /sessions/{sessionId}/video-pulse` | event ID, sequence, start/end ms, player/visibility/focus/seeking flags | Xác thực pulse bằng clock server, sequence, duration metadata, trạng thái và vị trí liên tiếp; độ phủ hợp khoảng duy nhất. |
| `POST /sessions/{sessionId}/reached-end` | `{eventId}` UUID | Chỉ PDF reader-tracked; yêu cầu vị trí cuối trang, offset ≥ 0.98 đã ghi trong session. Ghi mốc đầu tiên, không tự complete. |
| `POST /sessions/{sessionId}/complete` | `{eventId}` UUID | PDF/nội dung reader yêu cầu reached-end; tài liệu không tracking được tự xác nhận với `SELF_CONFIRMED`; video không nhận confirm. |
| `POST /sessions/{sessionId}/close` | không có | Đóng session; request close có thể retry an toàn theo trạng thái. |

Evidence hiện trả các trường `contentRevision`, `openedAt`, `completedAt`, `reachedEndAt`, `lastReadPosition`, `completionEvidenceType`, `activeStudyMillis`, `lastActiveAt`, `readerTracked`, `sessionId`, `coveredMillis`, `durationMillis`, `trackingSupported`, `resumePositionMillis`. Client khôi phục PDF page/offset và video position từ backend.

Session hết hạn sau 12 giờ. Active intervals chỉ được ghi từ các heartbeat nối tiếp; nhiều khoảng cùng state được hợp lại khi tính tổng, tránh đếm trùng. Tài liệu cần visible/focused và tương tác gần đây; video cần player báo đang phát, visible/focused, không seeking. Đây là kiểm tra chống gian lận thông thường, không phải bằng chứng người học chú ý. Client `reachedEnd` hiện dựa trên vị trí/trang cuối đã gửi; cơ chế không chứng minh thời gian đọc hoặc hành vi mắt.

## Video Quiz gate API

Teacher config request: `{ "requiredVideoResourceIds": ["..."] }`.

- `PUT /api/roadmap/{roadmapId}/draft/attachments/{logicalActivityId}/video-gate`
- `PUT /api/roadmap/{roadmapId}/published/attachments/{logicalActivityId}/video-gate`
- `PUT /api/classes/{classId}/allocations/{allocationId}/activities/{placementId}/video-gate`

Configuration chỉ chấp nhận video resource thuộc phạm vi attachment/placement, có `fileId` và duration dương do storage metadata trả về. Quiz dùng lại asset; gate được lưu theo Published attachment hoặc class placement. Với quiz có placement trong allocation, placement là cấu hình áp dụng; nếu không có placement thì resolve attachment Published. Quiz tự học dùng attachment Published và scope SELF. Đường legacy không nhận allocation nên chạy trong scope SELF. Nếu không có Published attachment nhận diện Quiz nhưng có class placement đang hoạt động khiến gate bị mơ hồ, backend fail closed. Khi Published attachment tồn tại, SELF chỉ resolve gate của attachment đó; cấu hình placement chỉ áp dụng theo allocation.

Hai đường tạo Attempt trong `QuizAttemptServiceImpl` gọi gate trước khi tạo attempt. Từng video cần `coveredMillis * 3 >= durationMillis * 2`; video optional không bị gate. Lỗi HTTP 409, mã `3529 / VIDEO_GATE_NOT_MET`, có danh sách resource còn thiếu. Không dùng phần trăm frontend làm căn cứ. Resource cấu hình mất/không tracking không được bỏ qua gate.

## Ví dụ scope để review hợp đồng

```http
GET /api/roadmaps/r-17/nodes/n-3/resources/video-8/study/evidence?allocationId=alloc-42
Authorization: Bearer <student token>
```

Request trên đọc/ghi evidence riêng của `alloc-42`. Cùng learner và resource nhưng bỏ `allocationId` sẽ dùng scope tự học; không lấy coverage của allocation để mở Quiz tự học hoặc ngược lại.

```http
POST /api/v1/quizzes/quiz-9/attempts/start?allocationId=alloc-42
Authorization: Bearer <student token>
```

Đường này xác thực learner thuộc allocation trước khi đọc video evidence theo cùng allocation. Self-study gọi cùng start API nhưng bỏ query parameter; gate chỉ resolve từ Published attachment. Legacy start `POST /api/v1/quizzes/{quizId}/attempts` không nhận allocation và chạy trong scope SELF. Nếu không có Published attachment nhận diện Quiz nhưng có class placement đang hoạt động gợi ý gate, backend từ chối fail-closed; không dùng evidence SELF cho allocation của lớp. Nếu Published attachment tồn tại, route này chỉ resolve gate của attachment.

Ví dụ phản hồi khi một video còn dưới ngưỡng:

```json
{
  "code": 3529,
  "message": "Video gate not met",
  "result": [
    { "resourceId": "video-8", "title": "Bài giảng", "coveredMillis": 5999, "durationMillis": 9000 }
  ]
}
```

Ngưỡng ở ví dụ là 6000 ms; 5999 ms bị từ chối, 6000 ms được chấp nhận. Nếu Publish mới chỉ thay activity/metadata nhưng giữ nguyên resource identity, revision evidence được giữ. Khi file hoặc nội dung resource đổi, revision mới tạo evidence riêng; Quiz Published hiện hành không dùng coverage của revision cũ. Bản legacy resolve theo snapshot/version identity được lưu, không tự gán sang Published hiện hành.

## Phạm vi, hạn chế và điểm kiểm toán

- State tách learner + allocation/self + roadmap + node + resource + revision; allocation khác nhau và SELF không dùng chung state.
- Publish giữ state khi file/nội dung resource không đổi; thay resource sinh state mới; evidence cũ không bị ghi đè.
- Coverage video được hợp interval duy nhất, bỏ pulse seek/ẩn/replay không hợp lệ. Storage-service đọc duration MP4 từ metadata container; định dạng/URL khác không đủ điều kiện gate.
- D11 có API tổng hợp cho consumer C: `GET /api/classes/{classId}/allocations/{allocationId}/study-activity?nodeId=...` (gateway prefix `/roadmap`). Chỉ teacher owner của class/allocation được đọc. Response gồm học sinh còn trong roster, thời gian chủ động của node (hợp các interval giữa resource để tránh chồng), `lastActiveAt`, cùng evidence completed/reached-end/type theo resource và revision. Learner rời lớp và allocation khác không được trả. Frontend client được export qua `resourceStudyService.allocationNodeActivity`; dashboard C chưa tích hợp ở A5. C review API contract trước khi dùng vào dashboard.
- Chưa chạy full teacher-to-learner UI/API E2E trên stack cô lập; unit/service/API tests không được xem là thay thế E2E.
- Checklist tác vụ và kết quả thực chạy là nguồn nghiệm thu, không phải nhãn trạng thái trong tài liệu này.

