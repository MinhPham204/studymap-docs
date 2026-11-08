# Admin storage oversight contract

Storage owns file metadata, bytes and the existing `roadmap_storage` quota counters. The admin oversight APIs are protected by backend `hasRole('ADMIN')` and never expose file names, storage paths, URLs, checksums or file bytes.

## Usage

`GET /storage/file/admin/operations/storage/usage?ownerId=&roadmapId=&page=0&size=20` returns a page of roadmap quota rows (`ownerId`, `roadmapId`, `usedBytes`, nullable `quotaBytes`, file count and update time), plus totals computed over the same filters. Rows with no stored quota are explicitly counted as unknown. Quota counters remain the current source for enforcement; shared files are not added a second time to a destination roadmap's usage.

## Read-only file health scan

`GET /storage/file/admin/operations/storage/files?cursor=&ownerId=&roadmapId=&limit=50` scans metadata IDs in ascending order, with a maximum batch of 100. The next request passes `nextCursor`; `hasMore` tells the client whether another batch exists. The scan checks object presence through the configured backend and asks `roadmap-service` to verify every original/shared roadmap reference, including Draft, current Published, legacy and learning evidence.

- `objectStatus`: `PRESENT`, `MISSING` or `UNKNOWN` when the backend cannot verify.
- `referenceStatus`: `REFERENCED` if any verified source still references the file, `ORPHAN_CANDIDATE` only when at least one roadmap source exists and every source confirms `NONE`, otherwise `UNKNOWN`.
- Metadata with no roadmap context remains `UNKNOWN`; Storage cannot claim that independent uploads or evidence are orphaned without a source to query.

Roadmap gRPC returns `verified=false` on lookup failure. A transport error or incomplete reference source is never interpreted as an orphan. Scanning is read-only and does not delete metadata or objects. Existing file info/access/download decisions remain under the A3 roadmap-reference authorization contract.
