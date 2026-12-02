# Admin roadmap metadata API

`GET /roadmap/api/admin/operations/roadmaps` is an admin-only, metadata-only query implemented by `roadmap-service`.

## Query

- `ownerId`: exact roadmap owner subject.
- `search`: literal, case-insensitive match against roadmap name or owner ID.
- `visibility`: `PUBLIC`, `GROUP` or `ALL` from the roadmap scope model. `GROUP` covers private/group-scoped roadmaps.
- `state`: optional `DRAFT` or `PUBLISHED`; both flags can be true for one roadmap.
- `updatedFrom`, `updatedTo`: ISO-8601 instants inclusive; update time is the newest of roadmap metadata, Draft checkpoint and current Published snapshot.
- `page`: zero-based, default 0. `size`: default 20, maximum 100. Results sort by update time descending, then roadmap ID.

Response is the shared `ApiResponse` envelope containing `content`, filtered `totalElements`, `page`, `size`, and `totalPages`. Each row is an allowlist: roadmap ID, owner ID, name, visibility, Draft/Published presence, update time, and separate Draft/Published resource counts. A Draft count includes top-level roadmap resources and Draft node resources; Published counts use current Published node resources.

The query aggregates counts inside MongoDB and projects only metadata. It never returns graph nodes, node content, resource URLs, file IDs, attachments, or private roadmap body data. Backend `hasRole('ADMIN')` protects the route; UI role checks do not grant access. Content inspection and file access remain governed by their separate contracts.
