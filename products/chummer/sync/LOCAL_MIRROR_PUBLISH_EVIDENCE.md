# Local Mirror Publish Evidence (WL-D008)

Date: 2026-03-10 (latest preflight refresh at 2026-03-10T13:55:47Z, current cycle)

Evidence format:
- `publish_ref`: destination repo commit checked during this cycle
- `program_milestones_source_sha256`: checksum of canonical `products/chummer/PROGRAM_MILESTONES.yaml`
- `program_milestones_target_sha256`: checksum of destination `.codex-design/product/PROGRAM_MILESTONES.yaml` (when repo present)
- `result`: publish/freshness outcome for this cycle

| Backlog ID | Target Repo | publish_ref | program_milestones_source_sha256 | program_milestones_target_sha256 | result |
|---|---|---|---|---|---|
| WL-D008-01 | chummer-core-engine | `9d3120b3` | `42f8660c888b2da7c4433d84856c85bb0328d421600510995d2fb9f7671f128f` | `42f8660c888b2da7c4433d84856c85bb0328d421600510995d2fb9f7671f128f` | done (freshness check re-run on 2026-03-10 in current cycle; `PROGRAM_MILESTONES.yaml` parity confirmed; write probe to `.codex-design` still returned `Permission denied`) |
| WL-D008-02 | chummer-presentation | `7dff8c1d` | `42f8660c888b2da7c4433d84856c85bb0328d421600510995d2fb9f7671f128f` | `42f8660c888b2da7c4433d84856c85bb0328d421600510995d2fb9f7671f128f` | done (freshness check re-run on 2026-03-10 in current cycle; `PROGRAM_MILESTONES.yaml` parity confirmed; write probe to `.codex-design` returned `Permission denied`) |
| WL-D008-03 | chummer.run-services | `b6225847` | `42f8660c888b2da7c4433d84856c85bb0328d421600510995d2fb9f7671f128f` | `539f9c621a23ac41f372ff8403ba26d29a3bf193ea603515f5adaa83e0d2d329` | blocked (freshness check re-run on 2026-03-10 in current cycle; `PROGRAM_MILESTONES.yaml` drift persists; write probe to `.codex-design` still returned `Permission denied`) |
| WL-D008-04 | chummer-play | `fac426e5` | `42f8660c888b2da7c4433d84856c85bb0328d421600510995d2fb9f7671f128f` | `42f8660c888b2da7c4433d84856c85bb0328d421600510995d2fb9f7671f128f` | done (freshness check re-run on 2026-03-10 in current cycle; `PROGRAM_MILESTONES.yaml` parity confirmed; write probe to `.codex-design` still returned `Permission denied`) |
| WL-D008-05 | chummer-ui-kit | `b6d4e996` | `42f8660c888b2da7c4433d84856c85bb0328d421600510995d2fb9f7671f128f` | `42f8660c888b2da7c4433d84856c85bb0328d421600510995d2fb9f7671f128f` | done (freshness check re-run on 2026-03-10 in current cycle; `PROGRAM_MILESTONES.yaml` parity confirmed; write probe to `.codex-design` still returned `Permission denied`) |
| WL-D008-06 | chummer-hub-registry | `d43834fb` | `42f8660c888b2da7c4433d84856c85bb0328d421600510995d2fb9f7671f128f` | `42f8660c888b2da7c4433d84856c85bb0328d421600510995d2fb9f7671f128f` | done (freshness check re-run on 2026-03-10 in current cycle; `PROGRAM_MILESTONES.yaml` parity confirmed; write probe to `.codex-design` still returned `Permission denied`) |
| WL-D008-07 | chummer-media-factory | `n/a` | `42f8660c888b2da7c4433d84856c85bb0328d421600510995d2fb9f7671f128f` | `n/a` | blocked (destination repo path `/docker/chummercomplete/chummer-media-factory` not present; unblock by provisioning repo checkout) |
