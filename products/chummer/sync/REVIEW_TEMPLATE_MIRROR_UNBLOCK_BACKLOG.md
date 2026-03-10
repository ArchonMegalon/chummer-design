# Review Template Mirror Unblock Backlog

Purpose: executable queue work to close the last WL-D007 gap once `chummer-media-factory` is provisioned.

Status key:
- `queued`
- `in_progress`
- `blocked`
- `done`

Dependency:
- Destination repo checkout `/docker/chummercomplete/chummer-media-factory` must exist and be writable by the operator.

| Backlog ID | Status | Task | Owner | Evidence |
|---|---|---|---|---|
| WL-D010-01 | queued | Verify repo provisioning for `/docker/chummercomplete/chummer-media-factory` and capture current destination commit as `publish_ref`. | fleet/repo-provisioning | commit hash recorded in `products/chummer/sync/REVIEW_TEMPLATE_MIRROR_PUBLISH_EVIDENCE.md` for WL-D007-07 |
| WL-D010-02 | queued | Publish `products/chummer/review/media-factory.AGENTS.template.md` into `/docker/chummercomplete/chummer-media-factory/.codex-design/review/REVIEW_CONTEXT.md`. | worker with sibling-repo write access | destination path exists with current-cycle timestamp |
| WL-D010-03 | queued | Compute source and destination SHA-256 checksums and append checksum parity evidence for WL-D007-07. | worker with sibling-repo write access | matching `source_sha256` and `target_sha256` values in `products/chummer/sync/REVIEW_TEMPLATE_MIRROR_PUBLISH_EVIDENCE.md` |
| WL-D010-04 | queued | Flip WL-D007-07 status from `blocked` to `done` in `products/chummer/sync/REVIEW_TEMPLATE_MIRROR_BACKLOG.md` and update blocker notes in `WORKLIST.md`. | agent | WL-D007 entry no longer references provisioning blocker |
| WL-D010-05 | queued | Re-run local verification script (`bash scripts/ai/verify.sh`) and append dated completion note in `products/chummer/maintenance/TRUTH_MAINTENANCE_LOG.md`. | agent | verification result and dated closeout note are recorded |

Completion gate:
1. WL-D007-07 has publish evidence with checksum parity.
2. WL-D007 no longer has open provisioning blocker text in design queue docs.
3. Verification output is recorded for the closeout cycle.
