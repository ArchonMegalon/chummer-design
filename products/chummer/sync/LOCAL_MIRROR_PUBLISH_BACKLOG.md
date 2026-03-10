# Local Mirror Publish Backlog

Purpose: executable backlog for WL-D008 to publish approved design subsets into each code repo under `.codex-design/product`, `.codex-design/repo`, and `.codex-design/review`.

Status key:
- `queued`
- `in_progress`
- `blocked`
- `done`

Execution order:
1. chummer-core-engine
2. chummer-presentation
3. chummer.run-services
4. chummer-play
5. chummer-ui-kit
6. chummer-hub-registry
7. chummer-media-factory

| Backlog ID | Status | Target Repo | Source of Truth | Mirror Targets (code repo) | Publish Evidence |
|---|---|---|---|---|---|
| WL-D008-01 | queued | chummer-core-engine | `products/chummer/sync/sync-manifest.yaml` mirror entry for `chummer-core-engine` | `.codex-design/product`, `.codex-design/repo/IMPLEMENTATION_SCOPE.md`, `.codex-design/review/REVIEW_CONTEXT.md` | commit/PR link + checksum/date + freshness check date |
| WL-D008-02 | queued | chummer-presentation | `products/chummer/sync/sync-manifest.yaml` mirror entry for `chummer-presentation` | `.codex-design/product`, `.codex-design/repo/IMPLEMENTATION_SCOPE.md`, `.codex-design/review/REVIEW_CONTEXT.md` | commit/PR link + checksum/date + freshness check date |
| WL-D008-03 | queued | chummer.run-services | `products/chummer/sync/sync-manifest.yaml` mirror entry for `chummer.run-services` | `.codex-design/product`, `.codex-design/repo/IMPLEMENTATION_SCOPE.md`, `.codex-design/review/REVIEW_CONTEXT.md` | commit/PR link + checksum/date + freshness check date |
| WL-D008-04 | queued | chummer-play | `products/chummer/sync/sync-manifest.yaml` mirror entry for `chummer-play` | `.codex-design/product`, `.codex-design/repo/IMPLEMENTATION_SCOPE.md`, `.codex-design/review/REVIEW_CONTEXT.md` | commit/PR link + checksum/date + freshness check date |
| WL-D008-05 | queued | chummer-ui-kit | `products/chummer/sync/sync-manifest.yaml` mirror entry for `chummer-ui-kit` | `.codex-design/product`, `.codex-design/repo/IMPLEMENTATION_SCOPE.md`, `.codex-design/review/REVIEW_CONTEXT.md` | commit/PR link + checksum/date + freshness check date |
| WL-D008-06 | queued | chummer-hub-registry | `products/chummer/sync/sync-manifest.yaml` mirror entry for `chummer-hub-registry` | `.codex-design/product`, `.codex-design/repo/IMPLEMENTATION_SCOPE.md`, `.codex-design/review/REVIEW_CONTEXT.md` | commit/PR link + checksum/date + freshness check date |
| WL-D008-07 | queued | chummer-media-factory | `products/chummer/sync/sync-manifest.yaml` mirror entry for `chummer-media-factory` | `.codex-design/product`, `.codex-design/repo/IMPLEMENTATION_SCOPE.md`, `.codex-design/review/REVIEW_CONTEXT.md` | commit/PR link + checksum/date + freshness check date |

Completion gate:
1. Every mirror row from `sync-manifest.yaml` has a corresponding WL-D008 row with status.
2. Each target repo records publish evidence with date for product/repo/review paths.
3. Mirror freshness checks are recorded for all repos in the same cycle as publication evidence.
4. Any blocked row includes an owner and explicit unblock condition.
