# Node Resource Content Panels — implementation report

## Scope

Implemented OpenSpec change `node-resource-content-panels` for A3 / F01. Resource data remains in `Node.resources`; no REST writer or API schema was added. Draft updates continue through the existing editor/Hocuspocus path, while learners read the currently published node snapshot.

## Changes

- Added shared `NodeResourcesEditor` for Topic and Resource nodes, including file/HTTPS creation, metadata edits (title, type, purpose, required), order changes, removal, and storage upload.
- Topic properties show the resource count. **Edit Content** opens the learning editor; **Manage Resources** opens it and scrolls to the resource section.
- Resource node properties retain node styling controls and expose **Manage Resources**, which opens the same editor in a focused resource-only view.
- Topic reader shows its Published resources below node content. Resource node selection opens a resource reader. Readers sort by `order`, show empty states and metadata, use inline access for PDF/image/video, download for other file types, and open validated HTTPS URLs.
- File links use the configured backend base URL and the shared storage endpoint path; this avoids sending `/storage/...` navigation to the frontend dev server.
- Selecting a node from **Actions → Resources** now focuses that node and opens its resource reader. Both surfaces use the loaded Published graph.
- Updated `docs/user-manual/node-learning-resources.md` to match the editor and learner flows.

## Authorization review

No backend changes were needed. Source inspection confirmed that storage authorizes each file request against roadmap-service's current Draft/Published references and current actor scope. Anonymous access is limited to files referenced by the current Published snapshot of a public roadmap; private Published access requires an applicable roadmap/allocation permission. This was a code review, not an integration or browser permission test.

## Verification

- `npm run type-check` in `memap-frontend`: **PASS**.
- `npm run build` in `memap-frontend`: **PASS**. Existing build warnings remain for `/img/keycloak-logo-text.png` resolution and large chunks over 500 kB.
- `openspec validate node-resource-content-panels --strict`: **PASS** (run after final task checklist update).
- UI tests / manual UI walkthrough: **NOT RUN**, as requested.
- B/C review: **NOT REQUIRED**, as requested.
- Database reset / migration: **NOT RUN**. No migration was needed for this UI and documentation change.

## Limits and handoff

Runtime browser behavior, upload connectivity, and permission enforcement were not exercised in this change. The owner can use `docs/implementation-plan/A3-NODE-LEARNING-RESOURCES-UI-MANUAL-TEST.md` as a later manual checklist. No blocking business decisions remain. Archive only when requested.

