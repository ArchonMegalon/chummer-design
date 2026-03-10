# Local Mirror Publish Evidence (WL-D008)

Date: 2026-03-10 (latest preflight refresh at 2026-03-10T13:23:32Z, current cycle)

Evidence format:
- `publish_ref`: destination repo commit checked during this cycle
- `program_milestones_source_sha256`: checksum of canonical `products/chummer/PROGRAM_MILESTONES.yaml`
- `program_milestones_target_sha256`: checksum of destination `.codex-design/product/PROGRAM_MILESTONES.yaml` (when repo present)
- `result`: publish/freshness outcome for this cycle

| Backlog ID | Target Repo | publish_ref | program_milestones_source_sha256 | program_milestones_target_sha256 | result |
|---|---|---|---|---|---|
| WL-D008-01 | chummer-core-engine | `9d3120b3` | `42f8660c888b2da7c4433d84856c85bb0328d421600510995d2fb9f7671f128f` | `42f8660c888b2da7c4433d84856c85bb0328d421600510995d2fb9f7671f128f` | done (freshness check re-run on 2026-03-10 in current cycle; `PROGRAM_MILESTONES.yaml` parity confirmed; write probe to `.codex-design` still returned `Permission denied`) |
| WL-D008-02 | chummer-presentation | `b096ad0d` | `42f8660c888b2da7c4433d84856c85bb0328d421600510995d2fb9f7671f128f` | `42f8660c888b2da7c4433d84856c85bb0328d421600510995d2fb9f7671f128f` | done (freshness check re-run on 2026-03-10 in current cycle; `PROGRAM_MILESTONES.yaml` parity confirmed; write probe to `.codex-design` returned `Permission denied`) |
| WL-D008-03 | chummer.run-services | `1584d2cc` | `42f8660c888b2da7c4433d84856c85bb0328d421600510995d2fb9f7671f128f` | `a0ac205b911b7b5ddf420ad80151002162e47f24d45213e3b397389ac517d3a3` | blocked (freshness check re-run on 2026-03-10 in current cycle; `PROGRAM_MILESTONES.yaml` drift persists; write probe to `.codex-design` still returned `Permission denied`) |
| WL-D008-04 | chummer-play | `04a9bc37` | `42f8660c888b2da7c4433d84856c85bb0328d421600510995d2fb9f7671f128f` | `42f8660c888b2da7c4433d84856c85bb0328d421600510995d2fb9f7671f128f` | done (freshness check re-run on 2026-03-10 in current cycle; `PROGRAM_MILESTONES.yaml` parity confirmed; write probe to `.codex-design` still returned `Permission denied`) |
| WL-D008-05 | chummer-ui-kit | `b6d4e996` | `42f8660c888b2da7c4433d84856c85bb0328d421600510995d2fb9f7671f128f` | `42f8660c888b2da7c4433d84856c85bb0328d421600510995d2fb9f7671f128f` | done (freshness check re-run on 2026-03-10 in current cycle; `PROGRAM_MILESTONES.yaml` parity confirmed; write probe to `.codex-design` still returned `Permission denied`) |
| WL-D008-06 | chummer-hub-registry | `d43834fb` | `42f8660c888b2da7c4433d84856c85bb0328d421600510995d2fb9f7671f128f` | `42f8660c888b2da7c4433d84856c85bb0328d421600510995d2fb9f7671f128f` | done (freshness check re-run on 2026-03-10 in current cycle; `PROGRAM_MILESTONES.yaml` parity confirmed; write probe to `.codex-design` still returned `Permission denied`) |
| WL-D008-07 | chummer-media-factory | `n/a` | `42f8660c888b2da7c4433d84856c85bb0328d421600510995d2fb9f7671f128f` | `n/a` | blocked (destination repo path `/docker/chummercomplete/chummer-media-factory` not present; unblock by provisioning repo checkout) |
