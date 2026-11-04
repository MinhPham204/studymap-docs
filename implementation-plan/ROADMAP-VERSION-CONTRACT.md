# Roadmap Draft and Current Published Contract

This is the current contract for new flows. Version-specific endpoints and `roadmapVersionId` fields remain compatibility-only for legacy records; do not use them to pin or switch new allocations.

## Read Draft

`GET /api/roadmap/{roadmapId}/draft` returns the teacher-editable mutable Draft. The endpoint requires roadmap edit access. Editor writes happen only through the authenticated Hocuspocus/Yjs connection; there is no REST whole-Draft write endpoint.

## Publish

`POST /api/roadmap/{roadmapId}/publish`

Request:

```json
{
  "publishRequestId": "client-generated-unique-retry-key"
}
```

The service asks Hocuspocus to capture an immediate checkpoint, waits for its Mongo durable staging record, then atomically replaces the roadmap's current Published content. Repeating the same request ID is idempotent. Keep a compact publish event/diff for notification and audit, not a selectable full graph history.

Success response `result` shape:

```json
{
  "roadmapId": "roadmap-id",
  "publishEventId": "publish-event-id",
  "checkpointId": "roadmap-id:checkpoint-sequence",
  "checkpointSequence": 12,
  "name": "Roadmap title",
  "description": "Description",
  "nodes": [],
  "edges": [],
  "category": null,
  "publishedBy": "teacher-user-id",
  "publishedAt": "2026-10-25T00:00:00Z"
}
```

If no durable checkpoint arrives before `ROADMAP_PUBLISH_CHECKPOINT_TIMEOUT_MS` (default 15 seconds), Publish returns the service's standard error envelope with code `DRAFT_CHECKPOINT_NOT_CONFIRMED`; it never falls back to an older Draft snapshot. A later retry can use the same request ID.

## Read Published content

- `GET /api/roadmap/{roadmapId}/published` returns the current Published content.
- Legacy `GET /api/roadmap/{roadmapId}/versions/latest` and `GET /api/roadmap/{roadmapId}/versions/{roadmapVersionId}` may remain for existing records/clients during migration. New flows do not expose version selection or full Published history.

The current Published response identifies the roadmap and publish event, not a selectable `roadmapVersionId`.

## Reusable activity attachments and class placements

- `POST /api/roadmap/{roadmapId}/draft/attachments` attaches an existing teacher-owned Quiz, Assignment, or Flashcard asset to the independent Draft. **For new attachments, `scope` must be `NODE` and `nodeId` must exist in the current Draft graph.** The response includes `attachments` with a new `logicalActivityId` and an asset reference. This operation does not Publish.
- `POST /api/roadmap/{roadmapId}/draft/attachments/create` creates and attaches one Quiz, Assignment, or Flashcard to a saved Draft node in the same Mongo transaction. It requires a client `requestId`; the request key and payload fingerprint are retained so a retry returns the same asset/attachment and a payload mismatch conflicts. New assets start outside the library catalog. The client may opt in after this transaction commits.
- `POST /api/v1/content-library/assets` creates a standalone owner asset (`type`, `title`, optional `description`; Assignment also requires `assignmentType`), marks it `libraryListed=true`, and does not attach it. The teacher then selects and confirms a Draft node or a class allocation plus current Published node using the existing attach endpoints.
- `PATCH /api/roadmap/{roadmapId}/published/attachments/{logicalActivityId}` replaces exactly one asset reference when `expectedPublishEventId` and `expectedAssetId` still match. It changes only current Published, preserves the logical activity ID, and stores a compact outbox entry atomically with the attachment change.
- `POST /api/classes/{classId}/allocations/{allocationId}/activities` creates an allocation-private placement from a teacher-owned asset. For new placements, `scope` must be `NODE` and `nodeId` must exist in the current Published graph. `requestId` is required and makes placement creation idempotent within the allocation. Teacher reads use the `/teacher` suffix; learner reads use `/student` and require class membership.
- `POST /api/classes/{classId}/allocations/{allocationId}/activities/create` creates a new Quiz, Assignment, or Flashcard and its class placement in one Mongo transaction. The request carries `requestId`, `assetType`, `nodeId`, title/description and type-specific fields. Retrying the same request returns the existing placement; reusing the request ID with different placement data returns conflict.
- `GET /api/v1/content-library/assets?type={QUIZ|ASSIGNMENT|FLASHCARD}&query={title}&page=0&size=50` returns a paged owner-only catalog summary without question/answer content. Missing `library_listed` is treated as listed for legacy assets. Assets created directly in the library start listed; assets created at a Draft/class attachment start unlisted until the teacher opts in after commit. `PUT /api/v1/content-library/assets/{type}/{assetId}/listed` with `{ "listed": true|false }` changes only that owner's catalog visibility; it does not change learner visibility or existing references.
- `GET /api/roadmap/{roadmapId}/publish-placement-impacts` previews allocation-private placements on nodes absent from Draft. Publish requires an explicit per-placement choice: move it to a node present in the new Published graph (`MOVE_TO_NODE`) or remove it from learner views (`HIDE`). The decision is saved in the same current-Published compare-and-set and the class view applies it after reload.
- `POST /api/classes/{classId}/allocations/{allocationId}/redo-requirements` creates an idempotent redo request for named students and a changed Quiz/Assignment activity. The request stores actor, reason, change event, activity and allocation; students can read only their allocation's requests. A Quiz redo bypasses the ordinary attempt cap only for the matching pending requirement. Assignment submissions are retained as separate `submissionRound` records.
- Assignment round indexing requires the one-time migration runner `APP_LEARNING_REDO_INDEX_MIGRATION=true`; it backfills the existing single submission as round 1, installs a unique `(assignment_id, student_id, submission_round)` index, and drops the legacy two-field unique index. Rollback is rejected after a round above 1 exists. Rehearse with `ROADMAP_MIGRATION_REHEARSAL_URI` against a disposable database before enabling it for a deployment.
- A Draft attachment is copied into the durable publish checkpoint and current Published response. Roadmap duplication remaps its logical activity ID and NODE target while retaining the reusable asset ID.
- Assignment submissions use exactly one format per assignment: `TEXT_SUBMISSION` requires non-empty text and no file IDs; `FILE_UPLOAD` requires owned file IDs. The server validates metadata at submission time: a 10 MiB maximum per file, PDF/DOC/DOCX/XLS/XLSX, source-code text extensions, and project archives. Extension and MIME must match the allowlist; files are not executed. Storage metadata is read through the internal gRPC contract, including owner identity. Submitted evidence is readable by its submitting learner and the allocation's responsible teacher through the existing `CanAccessRoadmapFile` check.
- C3 completion contract only: Quiz may be configured as a gate, and C decides the passing threshold and progress formula; an uncompleted Quiz or unsubmitted Assignment leaves overall activity/node/roadmap completeness unfinished; Assignment does not block moving to the next node; Flashcard is optional reference material and does not affect progress. Pending grading and aggregation rules for multiple quizzes remain OPEN for C3. This change does not implement thresholds or progress calculations.

Implementation status as of 2026-10-29: the change implementation includes Draft attachment persistence/validation, direct Published attachment replacement with CAS/outbox, allocation-private Quiz/Assignment create/list/asset replacement, asset mutation guards, Draft-versus-Published conflict resolution, placement reconciliation decisions, allocation-scoped redo requirements, and in-app outbox delivery for Published, placement and redo changes. Quiz and Assignment result rounds retain snapshots; class detail and placement reconciliation UI exist. “Tạo tại đây” persists the asset and Draft attachment atomically. The author-facing UI supports current Published replacement and per-allocation choices; its manual UI checks remain unrun and are listed separately. Automated/API verification and migration rehearsal results are recorded in `docs/implementation-plan/ROADMAP-DUPLICATION-REUSABLE-CONTENT-REPORT.md`. This status does not certify manual UI acceptance or production cutover.

Authoring scope audit for `node-quiz-placement-and-library-opt-in`: new Draft attachments and class placements accept only node scope. The editor has a node activity panel for all three types, Content Library creates listed standalone assets and then offers attachment to a Draft node or a class Published node, the class panel selects a Published node, and `ViewRoadmapPage` now selects a saved Draft node before creating a Quiz. Existing roadmap-level records remain readable by persisted identity and are labeled legacy/unplaced; attaching the same asset to a chosen node creates a new reference and leaves the legacy record and evidence unchanged. Server-side file metadata validation and owner checks are applied when submitting file assignments.

## Consumer rules

- New allocations store `roadmapId` and read the current Published content. Existing allocations for the same roadmap also see its current Published content after successful Publish.
- New attempts/submissions store allocation and roadmap identity plus an immutable content/result snapshot sufficient to preserve what the learner attempted or submitted. Publish never mutates existing evidence.
- Legacy allocations/results with `roadmapVersionId` retain their stored identity and remain readable; do not invent a version mapping or silently migrate their history.
- Placement/override unique to a class is scoped by `allocationId`; it does not change shared Published content or Draft.

## Checkpoint delivery

Hocuspocus coalesces edits using `HOCUSPOCUS_DEBOUNCE_MS` (default 2000) and `HOCUSPOCUS_MAX_DEBOUNCE_MS` (default 10000). Redis Stream XADD means queued, not saved. `roadmap-service` writes the single mutable Draft to Mongo and then emits `checkpoint_saved`; it XACKs the stream entry only after the durable write and keeps failed entries pending for retry.

Abandoned pending entries are reclaimed after `ROADMAP_STREAM_PENDING_MIN_IDLE_MS` (default 30000) and retried. An acknowledged stream item is deleted only when no other consumer group exists; when other groups exist, the item is retained so their cursors/pending deliveries are not invalidated. Configure Redis stream retention outside the application only with consumer-group pending state accounted for.

## Roadmap and learning asset duplication

`POST /api/roadmap/{roadmapId}/duplicate` requires edit access and an idempotency `requestId`. Choose `source: "PUBLISHED"` to duplicate the current Published snapshot, or `source: "DRAFT"` with the `expectedCheckpointId` and `expectedCheckpointSequence` returned by the Draft read API. A stale Draft identity is rejected. The result has a new roadmap ID, new node/edge/resource/logical-activity IDs, an independent Draft, and no current Published record; the teacher must Publish it. Allocations, class placements, progress, attempts, submissions, and evidence are not copied.

Example:

```json
{
  "name": "Biology copy",
  "source": "DRAFT",
  "requestId": "client-generated-retry-key",
  "expectedCheckpointId": "roadmap-id:checkpoint-sequence",
  "expectedCheckpointSequence": 12
}
```

Retrying a completed duplicate request with the same actor, source roadmap, request ID, name, source type, and checkpoint returns its existing result. Reusing an ID with a different payload or while an earlier request is still pending returns conflict.

File bytes and `fileId` are reused. Roadmap-service grants the destination reference through storage-service's internal `POST /file/internal/references/grant`; failure compensates created references and the roadmap/Draft. Storage authorizes inline, download, and metadata reads by checking the current Draft/Published/evidence rules for the file's original and referenced roadmap IDs. `POST /file/internal/references/revoke` removes only the destination reference; it does not delete bytes or the original reference. Legacy `roadmapId` metadata remains readable.

Quiz, Assignment, and Flashcard duplicate endpoints also require a `requestId`; they create a new hidden/unattached asset ID and replay the existing asset for a matching retry. Existing content remains unchanged. Placement replacement is a one-usage action guarded by the expected asset/event, and Publish requires an explicit resolution for each class placement whose node was removed.
