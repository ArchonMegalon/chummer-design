# Review Template Mirror Backlog

Purpose: executable backlog for WL-D007 to mirror review-guidance templates into each code repo under `.codex-design/review/REVIEW_CONTEXT.md`.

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

| Backlog ID | Status | Target Repo | Mirror Source (design repo) | Mirror Target (code repo) | Publish Evidence |
|---|---|---|---|---|---|
| WL-D007-01 | done | chummer-core-engine | `products/chummer/review/core.AGENTS.template.md` | `.codex-design/review/REVIEW_CONTEXT.md` | publish ref `394ef7d3`; checksum parity confirmed on 2026-03-10 |
| WL-D007-02 | done | chummer-presentation | `products/chummer/review/presentation.AGENTS.template.md` | `.codex-design/review/REVIEW_CONTEXT.md` | publish ref `ac237851`; checksum parity confirmed on 2026-03-10 |
| WL-D007-03 | done | chummer.run-services | `products/chummer/review/run-services.AGENTS.template.md` | `.codex-design/review/REVIEW_CONTEXT.md` | publish ref `46bc24da`; checksum parity confirmed on 2026-03-10 |
| WL-D007-04 | done | chummer-play | `products/chummer/review/play.AGENTS.template.md` | `.codex-design/review/REVIEW_CONTEXT.md` | publish ref `cdc9cd9`; checksum parity confirmed on 2026-03-10 |
| WL-D007-05 | done | chummer-ui-kit | `products/chummer/review/ui-kit.AGENTS.template.md` | `.codex-design/review/REVIEW_CONTEXT.md` | publish ref `3a2278d`; checksum parity confirmed on 2026-03-10 |
| WL-D007-06 | done | chummer-hub-registry | `products/chummer/review/hub-registry.AGENTS.template.md` | `.codex-design/review/REVIEW_CONTEXT.md` | publish ref `5638bd6`; checksum parity confirmed on 2026-03-10 |
| WL-D007-07 | blocked | chummer-media-factory | `products/chummer/review/media-factory.AGENTS.template.md` | `.codex-design/review/REVIEW_CONTEXT.md` | blocked: destination repo path `/docker/chummercomplete/chummer-media-factory` not present; owner: fleet/repo-provisioning |

Completion gate:
1. Each row has publish evidence with date.
2. Mirror target path is present in each destination repo.
3. No repo uses a mismatched review template file.

Current blocker and owner:
- WL-D007-07 owner: fleet/repo-provisioning; unblock by provisioning `/docker/chummercomplete/chummer-media-factory` and publishing `.codex-design/review/REVIEW_CONTEXT.md` from `products/chummer/review/media-factory.AGENTS.template.md`.
