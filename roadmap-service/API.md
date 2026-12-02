# Roadmap Service API Documentation

## Resource study tracking (`ResourceStudyController`)

Base path: `/api/roadmaps/{roadmapId}/nodes/{nodeId}/resources/{resourceId}/study` (`allocationId` is an optional query parameter).

For student reading progress on the node-content resource (`resourceId=__node_content__`), `GET /evidence` is read-only: it returns the current Published revision, an ordered `contentManifest`, accumulated block milliseconds, completion coverage, and the last reading location. It does not create state or a session. The first `POST /sessions` must include `startEvidence` (`contentRevision`, `blockIndex`, `visible=true`, `focused=true`); the server creates the session only if the current Published revision and block match.

`POST /sessions/{sessionId}/activity` accepts cumulative per-session block snapshots and a separate resume location:

```json
{
  "eventId": "stable-id-for-this-retry",
  "sequence": 1,
  "contentRevision": "sha256-of-current-published-html",
  "contentBlocks": [{ "blockIndex": 0, "sessionQualifiedMillis": 3000 }],
  "contentLocation": { "blockIndex": 0, "blockOffset": 0, "scrollOffset": 0 },
  "visible": true,
  "focused": true
}
```

The client sends dirty snapshots at most every 10 seconds, reusing the event ID and sequence on retry. The server rejects stale revisions, duplicate block entries, decreasing cumulative time, and time beyond the session age. A compare-and-set update on the single `ResourceStudyState` document merges overlapping sessions and records each session checkpoint; accepted active intervals become `CONTENT_ACTIVITY` events. Block coverage is capped at each manifest block's required duration. Completion is automatic at 90% of total server-defined block weight, sets `completedAt` once, and records `completionEvidenceType=CONTENT_COVERAGE`; `/reached-end` and `/complete` are not accepted for node content. Closing a session leaves a 12-hour tombstone to reject late snapshots. Content evidence remains separate; the server-side node completion reconciliation may use it only together with all required resources and allocation activities.

The reader starts tracking only after a rendered block is at least 70% visible in the reader scroll area while the document and window are active. Opening the content panel or fetching evidence alone creates no activity. On resume, the reader restores the saved block/offset (or scroll offset) before it begins tracking. A new Published HTML revision starts with zero reading coverage.

This contract records content-reading evidence only; content completion alone never writes `NodeProgress` or completes a node. `POST /api/roadmap-tracking-progress/{roadmapId}/{nodeId}/reconcile-completion` is STUDENT-only and has no client-supplied completion facts. The server resolves current Published content and current learner/allocation scope, checks content completion (when non-empty), every required Published resource, and every required allocation activity, then persists `DONE` only when all applicable requirements are satisfied. The endpoint retains learner/allocation/version isolation; the legacy client update route still rejects client-supplied `DONE`.

For PDF learning in the current Published revision, `POST /sessions/{sessionId}/activity` accepts cumulative snapshots:

```json
{
  "pageCount": 132,
  "pages": [{ "page": 4, "viewedZones": 511, "qualifiedMillis": 5000 }],
  "visible": true,
  "focused": true
}
```

`viewedZones` is a 10-bit mask; `qualifiedMillis` is bounded to 0–5000. Backend merges each page mask with atomic OR and time with atomic MAX in `ResourceStudyState`. Only changed page snapshots should be sent; the reader heartbeats every 15 seconds. The response includes `pdfPageCount`, `pdfPages`, and `validPdfPages`. A page is valid at nine zones and 5000ms; the server sets `completedAt` when valid pages reach `ceil(pageCount * 0.9)`, with `completionEvidenceType=PDF_PAGE_COVERAGE`. PDF activity does not create a `ResourceStudyEvent` per heartbeat and does not use `lastReadPosition`, `/reached-end`, or `/complete` for new completion decisions.

PDF study endpoints permit STUDENT and TEACHER roles, while service authorization still requires current self-study/public/shared access or a valid learner allocation. ADMIN is not granted study access. Video pulse remains STUDENT-only; its tracking contract is unchanged. Missing PDF progress fields on old documents mean no new page evidence; completed legacy resources remain completed.

### Temporary PDF completion confirmation

The frontend temporary switch `READING_TRACKING_ENABLED` currently pauses automatic PDF and node-content reading trackers while keeping their code paths available. In this mode, opening a PDF does not call `/evidence`, `POST /sessions`, or `/activity`; it creates no reader session and records no reading time/page coverage. The reader continues rendering the PDF and only enables the completion action at the end of its scroll viewport. Sequential video tracking remains enabled, and resource lists may call read-only `/evidence` for PDF/video status so `Done` survives reopening; these GETs do not create sessions or activity.

`POST /api/roadmaps/{roadmapId}/nodes/{nodeId}/resources/{resourceId}/study/confirm-complete` accepts `{ "eventId": "<UUID>" }` for STUDENT only. It resolves the current Published target and authorized self-study/allocation scope on the server. It accepts either a tracked PDF (`kind=PDF` and a file ID) or node content (`resourceId=__node_content__`) and records `completedAt` with `completionEvidenceType=SELF_CONFIRMED`. Repeating the same event ID is idempotent. If the target is already completed, the existing completion timestamp and evidence type are preserved. The endpoint does not create a `ResourceStudySession`, page coverage, active time, `NodeProgress`, or node unlock. Other resources, stale/unavailable targets, invalid event IDs and unauthorized scopes are rejected without changing completion.

## Sequential video tracking and media streaming

`GET /storage/file/{fileId}/access` serves Storage video inline and supports HTTP Range (206/416). The browser first calls `POST /storage/file/{fileId}/media-cookie` with its normal Keycloak Bearer token; the response sets an HttpOnly, file-path-scoped media cookie. The cookie contains a short-lived HS256 media token; it is not returned in a URL or response body and cannot authenticate normal business APIs. Storage verifies the token and rechecks current file authorization on every access/Range request. Configure `app.storage.media-token-secret` from a secret value and `app.storage.media-cookie.secure=true` for HTTPS deployments. The default token TTL is 15 minutes.

Video pulse DTO still uses event ID, sequence, start/end milliseconds and player state. The server persists sequential progress in `ResourceStudyState.maxWatchedMillis`; it only advances from the current frontier for a valid 1x pulse. Backend marks `completedAt` when `maxWatchedMillis * 5 >= durationMillis * 4`; evidence includes `maxWatchedMillis`. Event video intervals remain activity statistics and are not read to compute progress or Quiz Gate. The player heartbeats every 10 seconds, resumes at the frontier, restricts seeking to the frontier before completion, and stops tracking after completion. No legacy progress migration is performed.

> **Branch:** `main` | **Port:** 8083 | **Context path:** `/road-map` (via gateway rewrite from `/roadmap`)
> All endpoints require a valid Keycloak JWT unless noted otherwise.

---

## Base URLs

```
Via API Gateway:  http://localhost:8090/roadmap/...
Direct:           http://localhost:8083/road-map/...
Swagger UI:       http://localhost:8083/swagger-ui.html
```

---

## Roadmap Context (`com.techmap.roadmap`)

### Roadmap CRUD — `RoadMapController`

Base: `api/roadmap`

| Method | Path | Description |
|---|---|---|
| POST | `/api/roadmap` | Create a new roadmap |
| POST | `/api/roadmap/ai-generated` | Create a roadmap from AI-generated structure |
| GET | `/api/roadmap/{roadmapId}` | Get roadmap by ID (with nodes + edges) |
| GET | `/api/roadmap/my-roadmap` | Get current user's roadmaps (paginated) |
| GET | `/api/roadmap/accessible` | Get all roadmaps the user can access (paginated) |
| DELETE | `/api/roadmap/{roadmapId}` | Delete a roadmap |
| POST | `/api/roadmap/{roadmapId}/duplicate` | Create an independent private copy from current Published or an acknowledged Draft checkpoint |
| PATCH | `/api/roadmap/node/{roadmapId}` | Update node positions/content |
| PATCH | `/api/roadmap/node/status/{roadmapId}` | Update node completion status |
| PATCH | `/api/roadmap/edge/{roadmapId}` | Update edges |

Duplicate request body:

```json
{
  "name": "Biology copy",
  "source": "DRAFT",
  "requestId": "client-generated-retry-key",
  "expectedCheckpointId": "source-roadmap:12",
  "expectedCheckpointSequence": 12
}
```

Use `source: "PUBLISHED"` with the current Published snapshot and omit checkpoint fields, or use `source: "DRAFT"` with the exact checkpoint ID and sequence returned by the Draft read API. `requestId` is required and replays a completed matching request; changed payloads, stale checkpoints, and requests still pending return a conflict. The destination receives new roadmap/node/edge/resource/activity identities and an independent Draft; Published is initially empty. File bytes and `fileId` are referenced through storage-service ACL. Allocations, class placements, learning progress, attempts, submissions, and evidence are not copied.

### Roadmap Permissions — `RoadMapAccessPermissionController`

Base: `api/roadmap`

| Method | Path | Description |
|---|---|---|
| POST | `/api/roadmap/scope/user/{roadmapId}` | Add user access (generic permission) |
| DELETE | `/api/roadmap/scope/user/{roadmapId}` | Remove user access |
| POST | `/api/roadmap/{roadmapId}/teachers` | Add a teacher to the roadmap |
| POST | `/api/roadmap/{roadmapId}/students` | Add a student to the roadmap |
| GET | `/api/roadmap/{roadmapId}/permissions` | List all users and their roles |
| PATCH | `/api/roadmap/{roadmapId}/permissions/{userId}/role` | Change a user's role |
| DELETE | `/api/roadmap/{roadmapId}/teachers/{userId}` | Remove a teacher |
| DELETE | `/api/roadmap/{roadmapId}/students/{userId}` | Remove a student |

> Adding a teacher/student triggers a gRPC call to profile-service to resolve the sender's display name, then sends a notification.

### Roadmap Interactions — `RoadmapInteractionController`

Base: `api/roadmap`

| Method | Path | Description |
|---|---|---|
| POST | `/api/roadmap/{roadmapId}/comments` | Add comment on a roadmap |
| POST | `/api/roadmap/{roadmapId}/nodes/{nodeId}/comments` | Add comment on a specific node |
| DELETE | `/api/roadmap/comments/{commentId}` | Delete a comment |
| GET | `/api/roadmap/comments/{commentId}` | Get a comment by ID |
| GET | `/api/roadmap/{roadmapId}/comments` | List roadmap comments (paginated) |
| GET | `/api/roadmap/{roadmapId}/nodes/{nodeId}/comments` | List node comments (paginated) |
| POST | `/api/roadmap/{roadmapId}/reactions` | Toggle reaction on roadmap |
| POST | `/api/roadmap/comments/{commentId}/reactions` | Toggle reaction on comment |
| GET | `/api/roadmap/{roadmapId}/reactions` | List all reactions on a roadmap |

> `toggleRoadmapReaction` calls profile-service via gRPC to resolve the reactor's display name.

### Roadmap Notes — `RoadmapNoteController`

Base: `api/roadmap`

| Method | Path | Description |
|---|---|---|
| POST | `/api/roadmap/{roadmapId}/notes` | Create a personal note |
| GET | `/api/roadmap/{roadmapId}/notes` | Get the current user's note |
| GET | `/api/roadmap/{roadmapId}/notes/all` | Get all notes on a roadmap (paginated) |
| PATCH | `/api/roadmap/{roadmapId}/notes/{noteId}` | Update a note |
| DELETE | `/api/roadmap/{roadmapId}/notes/{noteId}` | Delete a note |

### Focus Tracking — `RoadmapFocusTrackingController`

Base: `api/roadmap`

| Method | Path | Description |
|---|---|---|
| POST | `/api/roadmap/{roadmapId}/focus-tracking/sessions` | Start a focus session |
| PATCH | `/api/roadmap/focus-tracking/sessions/{sessionId}` | Update focused minutes |
| GET | `/api/roadmap/focus-tracking/sessions` | Get focus sessions (paginated) |
| GET | `/api/roadmap/focus-tracking/statistics` | Get focus statistics for current user |

### Progress Tracking — `RoadmapProgressTrackingController`

Base: `api/roadmap-tracking-progress`

| Method | Path | Description |
|---|---|---|
| GET | `/api/roadmap-tracking-progress/{roadmapId}` | Get full tracking state |
| GET | `/api/roadmap-tracking-progress/{roadmapId}/{nodeId}` | Get status of a single node |
| PATCH | `/api/roadmap-tracking-progress/{roadmapId}` | Update node tracking status |
| POST | `/api/roadmap-tracking-progress/{roadmapId}/{nodeId}/reconcile-completion` | Recompute node Done from current server-owned evidence (STUDENT only) |
| POST | `/api/roadmap-tracking-progress/reset/{roadmapId}` | Reset all progress |
| POST | `/api/roadmap-tracking-progress/done/{roadmapId}` | Mark all nodes as done |

### Roadmap Categories — `RoadmapCategoryController`

Base: `api/roadmap-category`

| Method | Path | Description |
|---|---|---|
| GET | `/api/roadmap-category` | List all categories |
| GET | `/api/roadmap-category/{roadmapCategoryId}` | Get category by ID |
| POST | `/api/roadmap-category` | Create category |
| PUT | `/api/roadmap-category/{roadmapCategoryId}` | Update category |
| DELETE | `/api/roadmap-category/{roadmapCategoryId}` | Delete category |

---

## Learning Context (`com.techmap.learning`)

### Quizzes — `QuizController`

Base: `/api/v1/quizzes` (also `/learning/api/v1/quizzes`)

| Method | Path | Description |
|---|---|---|
| POST | `/api/v1/quizzes` | Create a quiz (teacher) |
| POST | `/api/v1/quizzes/{quizId}/duplicate` | Copy an owned quiz into a new unplaced draft with new quiz/question/option IDs |
| PUT | `/api/v1/quizzes/{quizId}/visibility` | Toggle quiz visibility |
| DELETE | `/api/v1/quizzes/{quizId}` | Delete a quiz |
| GET | `/api/v1/quizzes/{quizId}` | Get quiz details |
| GET | `/api/v1/quizzes/{quizId}/questions` | List questions in a quiz |
| GET | `/api/v1/quizzes/my-quizzes` | Get quizzes created by current user |
| PUT | `/api/v1/quizzes/{quizId}` | Update a quiz |

### Student Quiz — `StudentQuizController`

| Method | Path | Description |
|---|---|---|
| GET | `/api/v1/quizzes/available` | Get quizzes available to the student; class allocations pass `roadmapId` and `allocationId` |
| GET | `/api/v1/quizzes/by-node/{nodeId}` | Get visible quizzes for a node; class allocations pass `roadmapId`, `allocationId` and optionally `roadmapVersionId` |

### Questions — `QuestionController`

Base: `/api/v1/quizzes/{quizId}/questions`

| Method | Path | Description |
|---|---|---|
| POST | `/api/v1/quizzes/{quizId}/questions` | Create a question |
| GET | `/api/v1/quizzes/{quizId}/questions/{questionId}` | Get a question |
| PUT | `/api/v1/quizzes/{quizId}/questions/{questionId}` | Update a question |
| DELETE | `/api/v1/quizzes/{quizId}/questions/{questionId}` | Delete a question |
| PUT | `/api/v1/quizzes/{quizId}/questions/reorder` | Reorder questions |

### Quiz Attempts (Teacher view) — `QuizAttemptController`

| Method | Path | Description |
|---|---|---|
| POST | `/api/v1/quizzes/{quizId}/attempts` | Start attempt (teacher/admin) |
| PUT | `/api/v1/attempts/{attemptId}/submit` | Submit attempt |
| GET | `/api/v1/attempts/{attemptId}` | Get attempt by ID |
| GET | `/api/v1/quizzes/{quizId}/attempts` | List all attempts for a quiz (paginated) |
| GET | `/api/v1/quizzes/{quizId}/results` | Get submitted attempts with answer details for analytics |
| GET | `/api/v1/quizzes/{quizId}/statistics` | Quiz statistics |

### Quiz Attempts (Student view) — `StudentQuizAttemptController`

| Method | Path | Description |
|---|---|---|
| POST | `/api/v1/quizzes/{quizId}/attempts/start` | Start a new attempt |
| GET | `/api/v1/quiz-attempts/{attemptId}/status` | Get attempt status |
| GET | `/api/v1/quiz-attempts/active` | Get active attempt by quiz ID |
| GET | `/api/v1/quiz-attempts/{attemptId}/active` | Get active attempt by attempt ID |
| PUT | `/api/v1/quiz-attempts/{attemptId}/auto-save` | Auto-save answers |
| POST | `/api/v1/quiz-attempts/{attemptId}/submit` | Submit attempt |
| GET | `/api/v1/quizzes/{quizId}/attempts/count` | Count attempts for student |

### Assignments (Teacher) — `TeacherAssignmentController`

| Method | Path | Description |
|---|---|---|
| POST | `/api/roadmap/{roadmapId}/assignments` | Create assignment on a roadmap |
| POST | `/api/assignment/{id}/duplicate` | Copy owned assignment content into a new unassigned draft with no due dates |
| PUT | `/api/assignment/{id}` | Update assignment |
| PATCH | `/api/assignment/{id}/file-url` | Set file URL for assignment |
| DELETE | `/api/assignment/{id}` | Delete assignment |
| GET | `/api/assignment/my-assignments` | List assignments created by teacher (paginated) |
| GET | `/api/assignment/{id}/submissions` | List submissions for an assignment (paginated) |
| PATCH | `/api/assignment/{id}/submissions/{subId}/grade` | Grade a submission |

### Flashcards (Teacher)

Base: `/api/v1/flashcard-sets`

| Method | Path | Description |
|---|---|---|
| POST | `/api/v1/flashcard-sets/{setId}/duplicate` | Copy an owned set into a new unplaced draft with new card IDs |

### Assignments (Student) — `StudentAssignmentController`

| Method | Path | Description |
|---|---|---|
| POST | `/api/assignment/{id}/submit` | Submit an assignment |
| GET | `/api/assignment/{id}/my-submission` | Get own submission |

### Assignment Queries — `AssignmentQueryController`

| Method | Path | Description |
|---|---|---|
| GET | `/api/roadmap/{roadmapId}/assignments` | List assignments for a roadmap (paginated) |
| GET | `/api/assignment/{id}` | Get assignment by ID |

---

## gRPC Server (port 9083)

Consumed by `roadmap-ai-service`.

| RPC | Purpose |
|---|---|
| `RoadmapLookupService.GetRoadmapName(roadmap_id)` | Returns `{name, found}` for a given roadmap ID |

---

## Response Envelope

All REST endpoints return:

```json
{
  "code": 1000,
  "message": null,
  "result": { ... }
}
```

Errors use non-1000 codes. See `docs/ERROR_CODES.md`.

---

## Caching

- Roadmap queries are cached with a **Caffeine + Redis** dual-layer cache.
- Eviction happens on write operations (create/update/delete roadmap).

## Current Published roadmap contract

New learning flows use one mutable Draft and one current Published snapshot per roadmap. These endpoints use `publishEventId` for the latest change event; they do not expose a selectable Published version.

| Method | Path | Description |
|---|---|---|
| POST | `/api/roadmap/{roadmapId}/publish` | Checkpoint the saved Draft and atomically replace current Published content; body includes `publishRequestId` for idempotent retry |
| GET | `/api/roadmap/{roadmapId}/published` | Read current Published content |

Publish fails with a conflict when the Draft's Published baseline is stale. Legacy `/versions/**` routes and `roadmapVersionId` fields remain read-compatible only; do not use them to pin or switch new allocations. Allocation readers use `roadmapId`; attempts/submissions preserve their content/result snapshot across Publish.

## Draft activity attachments

| Method | Path | Description |
|---|---|---|
| DELETE | `/api/roadmap/{roadmapId}/draft/attachments/{logicalActivityId}` | Remove a Quiz attachment from a node in the current Draft |

The request body must include `expectedAssetId`, `expectedNodeId`, `expectedCheckpointId`, and `expectedCheckpointSequence`. The teacher must have edit access to the roadmap and own the attached Quiz. The operation succeeds only when the logical activity is still a Quiz attached to the expected node and the Draft checkpoint matches; stale or changed attachments return the existing Draft conflict error. Success returns the updated `RoadmapDraftResponse` in the standard API envelope. This removes only the Draft attachment: it does not delete the Quiz asset, change its Library listing, alter the Published roadmap, or modify existing learner evidence.

### Class roadmap allocations

`POST /api/classes/{classId}/allocations` assigns a roadmap by `roadmapId`. A new allocation has no `roadmapVersionId`; `GET /api/classes/{classId}/allocations/{allocationId}/published` checks class membership and returns the roadmap's current Published content. Publishing a later update changes what every allocation for that roadmap reads. Legacy version-history and historical read endpoints remain available only for existing evidence.

## Legacy version-bound allocation compatibility

---

## Giao học, tiến độ, dashboard và cảnh báo lớp

### Mở roadmap được giao trong ứng dụng chung

- `GET /api/assigned-roadmaps` (qua gateway `/roadmap/api/assigned-roadmaps`): danh sách lần giao của các lớp học sinh hiện còn tham gia, lọc nhóm theo quyền hiện tại. Mỗi mục có `classId`, `allocationId`, `roadmapId`, `versionId`, `className`, `name`, `schedule`, `started`; không trả nội dung node/đáp án. Chủ lớp quản lý lần giao tại trang lớp.
- Tab Roadmap/Shared With Me hiển thị từng lần giao và tên lớp. Cùng một nguồn được giao ở hai lớp vẫn có hai mục riêng. URL mở là `/roadmap/{roadmapId}?classId={classId}&allocationId={allocationId}`.
- Trang `ViewRoadmapPage` hiện hữu tải snapshot từ API chi tiết allocation và mở bằng `RoadmapViewer`/`ContentView`. Nội dung node, reader/video, bài tập và tiến độ dùng scope của lần giao. Không gọi API roadmap mutable hoặc kết quả toàn cục thay cho snapshot khi thiếu quyền/lỗi/start date chưa tới.
- Trang lớp giữ cấu hình giao học/lịch/chuyển phiên bản, báo cáo và nút mở roadmap; không chứa sơ đồ/reader/bài làm riêng. Chủ lớp cấu hình Activity bắt buộc trong trang roadmap được giao.
- Flashcard của roadmap được giao xuất hiện trong tab Flashcard học sinh (`/flashcards/student`), không có giao diện học thẻ nhúng trên roadmap. `GET /api/v1/student/flashcards/sets` bổ sung bộ thẻ snapshot được giao đang đến ngày học, với `scope`, `className`, `effectiveDeadline` và progress riêng theo instance allocation/version. Start dùng endpoint flashcard của allocation; sau đó màn `FlashcardStudyPage` dùng các API session hiện hữu (đọc/rate/complete), server kiểm tra lại scope/quyền. Flashcard được chia sẻ trực tiếp ngoài lớp giữ luồng cũ. Kết quả hoàn thành vẫn góp vào tiến độ node tương ứng của roadmap.
- Bản xuất bản không cấp quyền sửa Draft. Các công cụ chỉ hỗ trợ nguồn mutable (ghi chú nguồn, glossary, comment nguồn) không được chuyển sang snapshot khi chưa có hợp đồng scope; chúng vẫn giữ nguyên ở luồng roadmap ngoài lớp. Lịch sử focus/viewport/node đang mở được tách theo allocation/version.

Phần này mô tả hợp đồng của code trong working tree ngày 29/10/2026, không chứng nhận đã nghiệm thu luồng chung. Các module thuộc roadmap-service hiện hữu, learning không phải service riêng. Tích hợp notification dùng transport hiện có. Quyết định nghiệp vụ xem [DECISIONS.md](../implementation-plan/DECISIONS.md); trạng thái kiểm chứng xem ACCEPTANCE.md tại repo tổng.

### C2 — Phiên bản xuất bản, giao học và hợp đồng learning

Owner chính: C; phần publication tối thiểu thuộc A, mở rộng learning thuộc B. Người dùng đã cho phép triển khai các phụ thuộc A2/B2 trong phiên 29/10/2026 và yêu cầu coi review A/B là đã hoàn tất. Đây không phải xác nhận toàn bộ F05, B2 hoặc C3–C6 đã đạt nghiệm thu.

#### Phiên bản xuất bản

- `GET /api/publications/sources`: nguồn roadmap do giáo viên hiện tại sở hữu, kèm định danh nội dung để chọn.
- `GET /api/publications/{roadmapId}/versions`: danh sách snapshot xuất bản. Kiểm tra quyền nguồn; metadata không chứa đáp án.
- `POST /api/publications/{roadmapId}/versions`: `{quizIds, flashcardIds, assignmentIds, approveContent:true}`. Chỉ chủ roadmap có role TEACHER được xuất bản. Người xuất bản xác nhận đã xem/sửa/duyệt nội dung trước thao tác này. Nội dung phải thuộc đúng nguồn và người xuất bản; quiz/flashcard không được rỗng. Nội dung cấp roadmap chưa có node vẫn được xuất bản; nếu đã chỉ định node thì node phải tồn tại trong roadmap và không phải node trang trí. Snapshot giữ nguyên scope nguồn, không tự gán node hoặc sửa nội dung nguồn.

Collection `PublishedRoadmapVersion` chứa snapshot node/edge và nội dung quiz, flashcard, assignment tại lần xuất bản. Mongo converter tạo bản sao sâu, bỏ các back-reference transient. Không có endpoint sửa/xóa snapshot. Không suy diễn `visible=true` hoặc một roadmap mutable thành phiên bản xuất bản. Nội dung chọn trong allocation phải có trong snapshot.

Phần này cung cấp publication để C2 hoạt động; không tuyên bố hoàn tất compare/restore/archive, vòng đời migration/realtime, workflow AI hoặc mọi yêu cầu tài nguyên của A.

#### Allocation và lịch

Prefix: `/api/classes/{classId}/legacy-allocations`. GET danh sách/`/{allocationId}` kiểm tra thành viên hiện tại và nhóm hiện tại. POST chỉ chủ lớp/TEACHER:

```json
{
  "roadmapId": "roadmap-example",
  "versionId": "published-version-example",
  "groupId": null,
  "contentKeys": ["QUIZ:quiz-example"],
  "completionRequirements": "Yêu cầu học do giáo viên mô tả",
  "schedule": {
    "startsAt": "2026-11-01T01:00:00Z",
    "deadline": "2026-11-07T16:00:00Z",
    "nodeDeadlines": {"node-example": "2026-11-05T16:00:00Z"}
  }
}
```

`classId`, `allocationId`, `versionId` là định danh riêng. `completionRequirements` hiện lưu mô tả của giáo viên, không tự diễn giải thành công thức hoàn thành node; quy tắc tính tiến độ nằm ở phần dữ kiện học bên dưới.

- `PUT /{allocationId}/schedule`: `{schedule, revision}` thay toàn bộ lịch. Mọi thời điểm là Instant UTC; UI nhập theo múi giờ trình duyệt rồi chuyển UTC. Hạn không trước ngày bắt đầu. Xóa override bằng cách bỏ key node khỏi map; fallback sang hạn allocation; `deadline:null` và map rỗng nghĩa là không có hạn. Không sửa lịch toàn cục của nguồn.
- `PUT /{allocationId}/version`: `{versionId, contentKeys, revision}`. Giáo viên xác nhận rõ. Chỉ nhận bản đã xuất bản của cùng roadmap, kiểm tra lại quyền nguồn và lịch/node hợp lệ. Publication mới không tự chuyển bất kỳ lớp nào.
- `revision` là optimistic locking: yêu cầu cũ hoặc hai thao tác đua nhau trả 409; tải lại trước khi lưu lại. Không âm thầm ghi đè chỉnh sửa mới hơn.
- Nếu bản mới bỏ node đang có override, giáo viên bỏ override trước khi chuyển; không tự bỏ hạn mà chưa thông báo.

#### Learning cùng engine hiện hữu

Prefix: `/api/classes/{classId}/legacy-allocations/{allocationId}/learning/{versionId}`. Backend xác định `LearningScope(classId,allocationId,versionId,contentId)` từ đường dẫn đã kiểm tra; không tin userId/scope tự khai trong body.

- Quiz: `POST /quizzes/{contentId}/start`, `GET /quizzes/{contentId}/attempts`, `GET /quizzes/{contentId}/attempts/{attemptId}`, `POST /quizzes/{contentId}/attempts/{attemptId}/submit`. Dùng `QuizAttemptServiceImpl`, repository và mapper đang có. Start/resume không trả đáp án. Submit từ chối câu lặp, giữ raw score, không dùng ngưỡng pass legacy để suy diễn node hoàn thành.
- Flashcard: `POST /flashcards/{contentId}/start`, `PUT /flashcards/{contentId}/sessions/{sessionId}/cards/{cardId}`, `POST /flashcards/{contentId}/sessions/{sessionId}/complete`. Dùng `FlashcardService` và `FlashcardStudySession` đang có. Kết thúc phiên không phải chứng nhận node hoàn thành.
- Assignment: `GET /assignments/{contentId}`, `POST /assignments/{contentId}/submit`, `GET /assignments/{contentId}/submission`; chủ lớp dùng `GET /assignments/{contentId}/submissions` và `PUT /assignments/{contentId}/submissions/{submissionId}/grade`. Tái sử dụng service/repository/mapper/storage/profile đang có. Phần class cho phép nộp sau hạn; bài nộp PENDING đến khi chủ lớp chấm. Không áp dụng cửa sổ khóa nộp/chấm toàn cục của nguồn.

Khóa instance nội dung của engine là `allocationId:versionId:contentId`, **không phải versionId thay thế**. Nó tách count/resume/result và unique assignment/student hiện có cho từng allocation/version. Quiz chứa snapshot và scope; assignment submission/flashcard session lưu scope. Không ghi các nội dung instance vào collection Quiz/FlashcardSet/Assignment nguồn. Vì vậy không phát sinh bản clone mà API giáo viên cũ có thể sửa, hoặc nội dung class bị lẫn vào danh sách nguồn.

Kết quả scoped lưu `late` và `effectiveDeadline` tại thời điểm nộp/kết thúc. Override node áp dụng quiz/flashcard gắn node; assignment hiện hữu chưa có nodeId nên dùng hạn allocation. Ngày bắt đầu, tư cách lớp/nhóm được kiểm tra lại khi truy cập/lưu. Sau chuyển bản, chỉ đọc bằng chứng bản cũ đã từng được giao, không ghi tiếp vào bản cũ hoặc đổi nhãn kết quả. Giáo viên nguồn không tự có quyền xem bài của lớp do người khác quản lý.

API ngoài lớp giữ luồng hiện có. Các đường lấy/ghi trực tiếp quiz attempt và flashcard session scoped vẫn kiểm tra quyền allocation, tránh bypass bằng endpoint cũ. Danh sách quiz attempt toàn cục không trả scoped attempts; xem chúng trong ngữ cảnh lớp.

#### Thông báo và khả năng gửi lại

Thay đổi allocation/lịch/phiên bản lưu notice cùng allocation trước khi gửi. Mỗi notice giữ định danh sự kiện và enrollment người nhận ở thời điểm thay đổi. Dùng `ClassAnnouncementService` và template `CLASS_ANNOUNCEMENT` hiện hữu; retry chỉ gửi những enrollment còn hợp lệ trong lớp/nhóm, không gửi lại người đã có delivery evidence. Nội dung chuông chung, không chứa tên bài/nội dung lớp riêng tư.

`referenceType=CLASS_ALLOCATION`, `referenceId=classId:allocationId` điều hướng tới `/classes/{classId}#allocation-{allocationId}`; trang lớp kiểm tra quyền hiện tại. Event ID ổn định theo notice/người nhận để consumer đang có chống trùng. Chủ lớp có thể `POST /{allocationId}/notifications/retry`, hoặc retry announcement đang pending. Lỗi transport không làm mất lịch/phiên bản đã lưu.

#### Xác minh và môi trường

`ClassAllocationApiIntegrationTest` dùng MockMvc + security production + MongoDB riêng `c2_test_allocation_<UUID>`, publisher mock, storage/profile mock. Không gọi Keycloak/gateway, không phải browser E2E. Test chỉ drop database có tiền tố riêng sau khi kiểm tra tên.

```powershell
### Chạy tại roadmap-service, chỉ khi C1_TEST_MONGO_URI trỏ tới MongoDB kiểm thử đã xác định của nhóm.
.\mvnw.cmd '-Dtest=ClassAllocationApiIntegrationTest' test
```

Chỉ tính PASS khi test thực sự chạy, không skip. Không dựng container/image/stack riêng theo người phụ trách. Nghiệm thu tích hợp dùng roadmap xuất bản và nội dung duyệt qua ứng dụng chung, không seed DB để thay thế luồng A/B. Xem hướng dẫn và kết quả trong ACCEPTANCE.md tại repo tổng. Collections publication/allocation là bổ sung; không backfill kết quả lịch sử thành dữ liệu lớp.

### Dữ kiện học và tiến độ C3

Owner C/C3, tích hợp A5/B2; quyết định D01/D02/D04/D05/D11 ngày 29/10/2026. Scope kết quả luôn là classId/allocationId/versionId/studentId, không kế thừa điểm giữa các lớp hoặc snapshot.

API dưới `/api/classes/{classId}/legacy-allocations/{allocationId}/study/{versionId}`:

- GET/PUT `/plan`: giáo viên chủ lớp cấu hình Activity bắt buộc. PUT mang revision; tài nguyên chưa biết loại phải chọn DOCUMENT/VIDEO; VIDEO cần durationSeconds và quizIds. Quiz/flashcard cấp roadmap chưa gắn node và assignment cho phép giáo viên chọn node thật trong kế hoạch lớp; hoạt động bắt buộc phải có node hợp lệ. Nội dung đã gắn node trong snapshot không được chuyển node qua plan. Không thay URL snapshot qua cấu hình.
- POST `/heartbeat`: eventId UUID ổn định khi retry, activityKey, interactedAt, position/playing/playbackRate. Server dùng thời gian nhận, giới hạn tương tác 120 giây; cursor toàn user chỉ ghi nhận một ngữ cảnh, tránh cộng chồng nhiều tab/lớp.
- POST `/documents/{activityKey}/confirm`: chỉ hợp lệ khi đã mở và đủ 30.000 ms học tương tác. Mở không phải hoàn thành; xác nhận lặp không nhân dữ kiện.
- GET `/progress`: học sinh chỉ đọc mình, owner đọc học sinh thuộc lớp, không lộ tài nguyên trước startsAt. Thu hồi quyền có hiệu lực khi đọc/ghi tiếp theo.

Video chỉ tăng `maxWatchedMillis` khi pulse tiếp nối đúng frontier hiện tại, phát 1x, trang hiển thị và không seeking/buffering; bỏ qua khoảng tua và không cộng phát lặp. Backend tự hoàn thành một lần khi frontier đạt 80% duration và chặn start quiz liên quan dù gọi API trực tiếp. Player dùng native HTML5 streaming qua Storage HTTP Range; endpoint xác thực cấp cookie media ngắn hạn, giới hạn theo file. Nguồn không đo được không tự đạt. Duration do giáo viên cấu hình cần đúng video. YouTube live chưa được nghiệm thu trình duyệt trong phiên này.

Node hoàn thành khi mọi Activity required đạt. Quiz dùng HIGHEST >=50%; assignment đã nộp (kể cả chờ chấm) đạt, REJECTED thu hồi và nộp lại khôi phục. Câu hỏi requiredBeforeSubmit độc lập Activity required. Flashcard phải đánh giá đủ thẻ trước complete. Node chỉ có optional có thể hoàn thành khi plan đã cấu hình; node trang trí hoặc không có Activity không góp mẫu số, roadmap rỗng có 0%, không giả 100%.

Progress trả configured, totalNodes/completedNodes/percent, nodes với missing, deadline, trạng thái pending/overdue/abandoned, activeMillis và activities với score/evidence. Abandoned: node chưa hoàn thành, không hoạt động 3 ngày. C4/C5 dùng dữ kiện này, không ghi trạng thái hoàn thành thủ công. Deadline thay đổi chỉ đổi cách đánh giá thời hạn hiện tại; lịch sử attempt/scope giữ nguyên. Giáo viên chấm bài và tự động hết giờ quiz không phải hoạt động mới của học sinh.

Giới hạn: heartbeat chứng minh tín hiệu tương tác trình duyệt, không chứng minh sự chú ý của con người; không tin client gửi số giây cộng dồn. Crash giữa ghi event và cập nhật cursor có thể làm thiếu thời gian, không được nhân thời gian khi retry.

### Báo cáo lớp C4

Owner C/C4/F06, tích hợp B4/A6. D10: HIGHEST; chỉ người đã nộp góp điểm, toàn sĩ số góp tiến độ. D11: heartbeat timeout 2 phút, inactive 7 ngày, bỏ dở node 3 ngày.

**Audit source 30/11/2026:** trước change `finalize-classes-workspace`, các route `/api/classes/{classId}/dashboard`, `/dashboard/compare` và `/dashboard/export` chưa tồn tại trong `roadmap-service` checkout. Change này đã thêm `GET /api/classes/{classId}/dashboard` cho Teacher CW02 (class progress, per-allocation roadmap progress, upcoming assignment deadlines, pending review, overdue students). Đây chỉ là phần dashboard cần trực tiếp cho CW01–CW06; không thực hiện C4 student-self scope, question-level reports, compare/export.

- GET `/api/classes/{classId}/dashboard`: owner xem toàn lớp (scope CLASS); học sinh chỉ mình (SELF), không thống kê câu hỏi của người khác. Dữ liệu current allocation/version, thời gian ALL_TIME, generatedAt và sources công khai nguồn tính. Học sinh chưa được mở allocation không nhận URL nội dung.
- GET `/dashboard/compare?otherClassId=...`: chỉ chủ cả hai lớp, trả left/right độc lập, giữ version và mẫu số từng lớp.
- GET `/dashboard/export`: chủ lớp, CSV UTF-8 BOM có header, record STUDENT/NODE/QUESTION/ASSESSMENT, 36 cột. Quote/escape và phòng spreadsheet formula injection. Quyền lấy lại khi request, không cung cấp URL file công khai.

Điểm quiz học sinh là trung bình HIGHEST từng quiz đã nộp trong current scope; trung bình lớp là trung bình các học sinh có điểm, quizContributors ghi mẫu số. Không lấy bài chưa nộp làm 0. Assignment có điểm theo thang riêng ở assessments; chờ chấm averageScore=null, pendingStudents tách riêng, không gộp thang assignment với phần trăm quiz.

Tiến độ học sinh là số node hoàn thành/tổng node học thực của các lần giao hiện tại; trung bình lớp lấy đủ roster hiện tại, kể cả chưa học hoặc không được giao (0%). Không cộng node trang trí/rỗng. Tổng thời gian và missing/abandoned theo dữ kiện C3. lastActiveAt gồm hoạt động học tất cả version trong lớp, không tính lúc giáo viên chấm bài hoặc server tự nộp do hết giờ. Inactive tính từ max(lastActiveAt, joinedAt), đủ 7 ngày.

questions chỉ owner: đếm trả lời đã được chấm của attempt đã submit, incorrectCount không đếm câu chưa trả lời hoặc chưa có isCorrect. Thống kê tất cả lượt nộp, không chỉ lượt HIGHEST; khác với điểm tổng kết và được hiển thị rõ trên UI. Historical version không bị sửa khi chuyển version, không nhập dữ kiện lớp khác.

### Cảnh báo học tập C5

Owner C/C5/F06; quyết định D12 ngày 29/10/2026. `LearningAlertService.scheduledScan` chạy cron `0 0 8 * * *`, zone Asia/Bangkok (UTC+7). Không có endpoint tự kích gửi ngoài lịch.

**Audit source 30/11/2026:** `LearningAlertService`, `scheduledScan` và `/api/classes/{classId}/learning-alerts` không được tìm thấy trong source `roadmap-service` checkout hiện tại. Mô tả dưới đây là contract tài liệu; C5 chưa được xác minh là đã triển khai ở checkout này.

- DUE_SOON: node đã cấu hình, allocation đã bắt đầu, còn thiếu required Activity, hạn <=24h tới.
- OVERDUE: cùng điều kiện nhưng hiện tại đã vượt hạn. Đúng hạn chưa vượt thuộc DUE_SOON.
- INACTIVE: gửi owner khi học sinh đủ 7 ngày không hoạt động từ max(ngày gia nhập, hoạt động học cuối). Không dùng chấm bài làm hoạt động học.

Node hoàn thành (kể cả assignment pending), optional hoặc không có deadline không nhận cảnh báo deadline. Abandoned 3 ngày chỉ là chỉ số dashboard, không tự thêm loại thông báo.

Outbox `ClassLearningAlert` được insert trước publish. ID SHA-256 scope/type/receiver/enrollment/deadline hoặc inactivity basis, retry cùng eventId; consumer dùng `class-learning-alert:{eventId}` độc lập ID Redis. Với loại mới, notification có `_id` ổn định và insert nguyên tử để worker đồng thời không nhân inbox/push; không phụ thuộc auto-index-creation. Lỗi gửi giữ sentAt=null và thử lại lần quét tiếp theo nếu còn hiệu lực. Một DUE_SOON và một OVERDUE cho cùng deadline; không gửi lặp hàng ngày cùng loại. Đổi hạn/basis/enrollment tạo sự kiện khác.

Trước phát và khi đọc, tính lại roster/nhóm/phiên bản/requirement/hoàn thành/deadline/basis. Cảnh báo cũ mất hiệu lực không được gửi lại/hiện chi tiết. GET `/api/classes/{classId}/learning-alerts`: owner thấy cảnh báo còn hiệu lực lớp; học sinh chỉ receiver của mình và enrollment hiện tại. Không có quyền xem lớp trả 403. Chi tiết trả lý do, tên bài, hoạt động còn thiếu, basis là hạn hoặc mốc hoạt động.

Redis template/referenceType `CLASS_LEARNING_ALERT`, referenceId `{classId}:{alertId}`, metadata eventId/alertType. Inbox và SSE chỉ chứa lời nhắc chung theo loại; không chứa tên lớp, học sinh, node hay bài riêng. Frontend chuông mở `/classes/{classId}#learning-alert-{alertId}`; trang lớp lấy chi tiết lại, báo hết hiệu lực khi không còn quyền/điều kiện. Đây là kênh In-App, không email/push.

Service tắt tại giờ quét sẽ không bù các nhắc đã hết hiệu lực; lần lịch sau đánh giá điều kiện hiện tại. Không backfill hay thay dữ liệu thật. Test dùng clock kiểm soát và DB riêng; cần phân biệt xác minh clock 08:00 với chạy lịch ngoài đời đúng 08:00.

## Teacher Class Workspace read APIs (CW01–CW06)

Gateway prefix `/roadmap`; server base path `/api/classes`.

  - `GET /api/classes/{classId}/submissions` (role `TEACHER`): trả các assignment rounds đã lưu thuộc allocation hiện tại và các obligation assignment chưa nộp có deadline đến hạn, kèm roadmap title để lọc. Missing rows được tính lúc đọc, không tạo document giả. Kết quả được giới hạn theo class owner, roster hiện tại và allocation audience (kể cả legacy group).
  - `GET /api/classes/{classId}/dashboard` (role `TEACHER`): trả roster count, class progress trên current Published topic nodes, progress theo allocation, deadline Quiz/Assignment/Flashcard explicit trong 7 ngày, số assignment hiện hành chờ review và số học sinh có assignment missing. Owner authorization và allocation audience được kiểm tra server-side.
  - `GET /api/classes/{classId}/students/{studentId}/learning` (role `TEACHER`): trả node completion theo Published roadmap/allocation hiện tại, assignment history, quiz/assignment/flashcard history và resource evidence gắn với Published resources hiện tại cho student trong roster lớp. Teacher phải sở hữu lớp; student ngoài roster bị từ chối.
  - `GET /api/classes/{classId}/leaderboard` (role `TEACHER`): trả điểm tổng hợp và bốn component CW06 từ allocation/audience hiện tại; thiếu component cá nhân được đánh dấu provisional, không cấp official rank.

Các endpoint này không thay đổi C4 aggregate dashboard/compare/export hoặc C5 alert scheduling. C4 compare/export, student-self report và question-level aggregation, cùng C5 alert scheduling chưa được tìm thấy trong source checkout. Deadline resource evidence và test tích hợp toàn bộ CW01–CW06 vẫn cần hoàn thiện trước khi xem change là đạt.

## Class-only Quiz placement lifecycle (C2)

Class activity routes use `/api/classes/{classId}/allocations/{allocationId}/activities` (gateway prefix `/roadmap`). `POST` places an existing owner Quiz when it is visible, listed in that teacher's content library (including legacy records whose `library_listed` is absent, matching the library API), or attached to current Published; explicit `library_listed=false` remains excluded. The teacher ownership check still applies. `NODE` scope is Quiz-only and its `nodeId` must exist in current Published. A non-approved Quiz returns the existing `CANNOT_ACCESS_RESOURCE` error envelope (403), not an uncaught 500.

`DELETE /api/classes/{classId}/allocations/{allocationId}/activities/{placementId}` soft-removes an owned Quiz placement at a node by setting `active=false`; it returns the existing API response envelope. The operation is idempotent for the same inactive placement. It does not delete the Quiz, placement document, Published roadmap or learning evidence. Each state change appends a placement outbox event for the existing notification dispatcher.

Learner activity inventory omits inactive placements, so a new attempt cannot start from the removed node. An attempt started before removal may continue/save/submit against its stored allocation, logical activity and immutable snapshot while the learner remains an allocation member. Reassigning the same Quiz to the same allocation/node reactivates the existing placement and preserves its ID/logical activity identity and attempt history. Completion consumers see the current active inventory; automatic node-unlock recalculation is not implemented by this C2 task.
