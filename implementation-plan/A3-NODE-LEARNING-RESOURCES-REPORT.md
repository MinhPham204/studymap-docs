# A3 — Node Learning Resources: implementation report

## Scope and result

Change: `a3-node-learning-resources` (A3/F01; no B/C review requested). The implementation extends `Node.resources`, writes through the existing Hocuspocus Draft path, carries metadata through checkpoints and the single current Published snapshot, and checks storage access against roadmap references. It does not migrate `RoadMap.resources` into nodes and does not run a cleanup that deletes existing bytes.

## Implemented

- Added `resourceId`, `fileId`, `kind`, `purpose`, `required`, and `order` to backend and frontend resource types. Old `{title,url}` payloads remain readable. New metadata validates required fields, allowed kinds/purposes and HTTP(S) for external URLs.
- Extended the node editor to add uploaded files and external URLs, edit title/kind/purpose/required, remove references and reorder items through `useUpdateNode`/Hocuspocus. Added keyboard-driven component tests and checked the existing Nunito/palette instructions.
- Checkpoint staging and Publish retain resource metadata in `RoadmapPublishedCurrent`; the reader continues to use current Published content through the allocation/current Published APIs. The node reader renders by `order`, opens browser preview for supported inline formats and routes DOCX to download.
- Added `CanAccessRoadmapFile` gRPC contract mirrored in storage and roadmap protos. Roadmap-service checks Draft editors, Published roadmap permissions, public Published scope, active class membership, assignment evidence and legacy top-level references. Storage checks access/download/info per request, fails closed on gRPC failure, sends `Cache-Control: no-store`, and prevents physical deletion while a reference remains. Gateway permits anonymous GET only for UUID or 24-hex Mongo ObjectId file endpoints and passes the Published read route to roadmap-service, which allows public Published content and rejects private content.
- Legacy `RoadMap.resources` removal detaches the reference without deleting bytes. A3 leaves unreferenced files in storage for later reconciliation; no automatic deletion or data migration runs in this change.
- Added API contract documentation and [manual UI test script](A3-NODE-LEARNING-RESOURCES-UI-MANUAL-TEST.md). The script covers teacher, learner, public/anonymous/private access, keyboard, focus, responsive layout and fallback download.

## Verification

| Check | Result |
|---|---|
| Frontend `npm run type-check` | PASS |
| Frontend full `npm test -- --run` | PASS — 22 files, 96 tests |
| Roadmap focused tests (`ResourceNodeJsonTest`, `RoadmapDraftCheckpointTest`, `RoadmapVersionServiceTest`, `RoadmapGrpcFileAccessTest`) | PASS after final implementation changes |
| Storage focused `FileControllerPermissionTest` | PASS — 6 tests after final implementation changes |
| `api-gateway` Maven compile | PASS |
| `openspec validate a3-node-learning-resources --strict` | PASS |
| Full `roadmap-service` `mvnw clean test` | FAIL on test application-context startup: Redis stream listener cannot connect; 171 tests, 0 assertion failures, 1 error, 33 skipped. Focused A3 and Publish tests pass. |
| Full `storage-service` `mvnw test` | FAIL on existing environment/test setup issues: 37 tests, 0 assertion failures, 8 errors. Errors are in `FileMetadataRepositoryRoadmapTest` (embedded Mongo context), `MinioStorageBackendTest` (mock backend cases), and `StorageServiceApplicationTests` (missing `app.storage.internal-api-key` test property). Focused A3 permission tests pass. |
| Manual UI run | NOT RUN. The UI script is present for the owner to execute later, as authorized. |
| Isolated cross-service upload → checkpoint → Publish → Published/resource access | PASS. Used `a3it-*` disposable Mongo/Redis/MinIO/Rabbit containers on separate loopback ports and isolated Mongo databases `roadmap_a3_test` / `storage_a3_test`; no shared StudyMap container or DB was touched. A local Payment stub returned `FREE` for roadmap quota only. |
| Draft removal, file retention, public/private revocation | PASS. Uploaded a 40-byte fixture; checkpoint `a3-checkpoint-3` sequence 3 preserved resource metadata; Publish request `a3-publish-3` created one event and retry returned the same event ID. Anonymous Published/access/download returned 200 while `PUBLIC`; after changing to `GROUP`, Published and file access/download returned 403 and Draft returned 401. Checkpoint seq 4 removed the Draft reference while Published seq 3 retained it; storage DELETE returned 409 and the owner still downloaded the 40-byte file. |
| Post-fix targeted verification | PASS: `storage-service` package and `FileControllerPermissionTest` (6 tests); roadmap `ResourceNodeJsonTest`, `RoadmapDraftCheckpointTest`, and `RoadmapVersionServiceTest` executed through Surefire (PASS); API Gateway Maven compile (PASS). The standard roadmap focused Maven lifecycle is blocked at test compilation by unrelated stale `AssignmentSubmissionServiceImplTest` import `com.memap.grpc.profile.UserProfileData`. `RoadmapGrpcFileAccessTest` passed in the earlier focused run, but its later standalone Surefire discovery failed with a test classpath `ClassNotFoundException` for `CanAccessRoadmapFileResponse`; the cross-service rehearsal verified the public/Published authorization path directly. |
| API Gateway public-route matcher | PASS: `./mvnw -q -DskipTests compile` after permitting GET `/roadmap/api/roadmap/{roadmapId}/published` and 24-hex/UUID storage IDs. Runtime through the shared gateway was not used; the isolated cross-service rehearsal called the two services directly. |

## Remaining acceptance

All OpenSpec tasks are checked. Task 4.1 uses a disposable isolated stack and a direct service/API rehearsal. Manual UI execution remains NOT RUN as the user authorized; the script is ready for later manual use. Full-suite and unrelated test-compilation issues are recorded above and are not reported as passes.

## Handoff and risk

- Public access is decided per request and cached responses are disabled. File access is only as complete as the references represented in the current Draft/Published, legacy roadmap resource and assignment-submission records. The A3 check does not implement automatic reclamation; it deliberately preserves bytes.
- Run the manual script with separate teacher, two allocation learners, outsider and anonymous roles. Record the results and screenshots without tokens/secrets.
- Assignment evidence authorization has focused service-test coverage; the isolated upload rehearsal covered Draft/Published/public/private and retained Published bytes after Draft removal. No real learner account or assignment submission was created.
