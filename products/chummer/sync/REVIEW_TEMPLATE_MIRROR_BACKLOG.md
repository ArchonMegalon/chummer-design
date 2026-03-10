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
| WL-D007-01 | queued | chummer-core-engine | `products/chummer/review/core.AGENTS.template.md` | `.codex-design/review/REVIEW_CONTEXT.md` | commit/PR link + checksum/date |
| WL-D007-02 | queued | chummer-presentation | `products/chummer/review/presentation.AGENTS.template.md` | `.codex-design/review/REVIEW_CONTEXT.md` | commit/PR link + checksum/date |
| WL-D007-03 | queued | chummer.run-services | `products/chummer/review/run-services.AGENTS.template.md` | `.codex-design/review/REVIEW_CONTEXT.md` | commit/PR link + checksum/date |
| WL-D007-04 | queued | chummer-play | `products/chummer/review/play.AGENTS.template.md` | `.codex-design/review/REVIEW_CONTEXT.md` | commit/PR link + checksum/date |
| WL-D007-05 | queued | chummer-ui-kit | `products/chummer/review/ui-kit.AGENTS.template.md` | `.codex-design/review/REVIEW_CONTEXT.md` | commit/PR link + checksum/date |
| WL-D007-06 | queued | chummer-hub-registry | `products/chummer/review/hub-registry.AGENTS.template.md` | `.codex-design/review/REVIEW_CONTEXT.md` | commit/PR link + checksum/date |
| WL-D007-07 | queued | chummer-media-factory | `products/chummer/review/media-factory.AGENTS.template.md` | `.codex-design/review/REVIEW_CONTEXT.md` | commit/PR link + checksum/date |

Completion gate:
1. Each row has publish evidence with date.
2. Mirror target path is present in each destination repo.
3. No repo uses a mismatched review template file.
