# Local Mirror Publish Evidence (WL-D008)

Date: 2026-03-10 (latest preflight refresh at 2026-03-10T12:51:33Z, current cycle)

Evidence format:
- `publish_ref`: destination repo commit checked during this cycle
- `program_milestones_source_sha256`: checksum of canonical `products/chummer/PROGRAM_MILESTONES.yaml`
- `program_milestones_target_sha256`: checksum of destination `.codex-design/product/PROGRAM_MILESTONES.yaml` (when repo present)
- `result`: publish/freshness outcome for this cycle

| Backlog ID | Target Repo | publish_ref | program_milestones_source_sha256 | program_milestones_target_sha256 | result |
|---|---|---|---|---|---|
| WL-D008-01 | chummer-core-engine | `c2b7d728` | `c17144ff0bdffcfaeae5a6e7e863bb4320bbae7d929f63e3307f22a2507effb1` | `c17144ff0bdffcfaeae5a6e7e863bb4320bbae7d929f63e3307f22a2507effb1` | done (freshness check re-run on 2026-03-10 in current cycle; `PROGRAM_MILESTONES.yaml` parity confirmed; write probe to `.codex-design` still returned `Permission denied`) |
| WL-D008-02 | chummer-presentation | `9d6f18a6` | `c17144ff0bdffcfaeae5a6e7e863bb4320bbae7d929f63e3307f22a2507effb1` | `9ab59c0ddc79b9e69f218834cff097effade7b81a3289e9b7a304f892263f171` | blocked (freshness check re-run on 2026-03-10 in current cycle; `PROGRAM_MILESTONES.yaml` drift persists; write probe to `.codex-design` returned `Permission denied`) |
| WL-D008-03 | chummer.run-services | `4a262b10` | `c17144ff0bdffcfaeae5a6e7e863bb4320bbae7d929f63e3307f22a2507effb1` | `c17144ff0bdffcfaeae5a6e7e863bb4320bbae7d929f63e3307f22a2507effb1` | done (freshness check re-run on 2026-03-10 in current cycle; `PROGRAM_MILESTONES.yaml` parity confirmed; write probe to `.codex-design` still returned `Permission denied`) |
| WL-D008-04 | chummer-play | `54a26285` | `c17144ff0bdffcfaeae5a6e7e863bb4320bbae7d929f63e3307f22a2507effb1` | `c17144ff0bdffcfaeae5a6e7e863bb4320bbae7d929f63e3307f22a2507effb1` | done (freshness check re-run on 2026-03-10 in current cycle; `PROGRAM_MILESTONES.yaml` parity confirmed; write probe to `.codex-design` still returned `Permission denied`) |
| WL-D008-05 | chummer-ui-kit | `4b193227` | `c17144ff0bdffcfaeae5a6e7e863bb4320bbae7d929f63e3307f22a2507effb1` | `c17144ff0bdffcfaeae5a6e7e863bb4320bbae7d929f63e3307f22a2507effb1` | done (freshness check re-run on 2026-03-10 in current cycle; `PROGRAM_MILESTONES.yaml` parity confirmed; write probe to `.codex-design` still returned `Permission denied`) |
| WL-D008-06 | chummer-hub-registry | `6226f79b` | `c17144ff0bdffcfaeae5a6e7e863bb4320bbae7d929f63e3307f22a2507effb1` | `c17144ff0bdffcfaeae5a6e7e863bb4320bbae7d929f63e3307f22a2507effb1` | done (freshness check re-run on 2026-03-10 in current cycle; `PROGRAM_MILESTONES.yaml` parity confirmed; write probe to `.codex-design` still returned `Permission denied`) |
| WL-D008-07 | chummer-media-factory | `n/a` | `c17144ff0bdffcfaeae5a6e7e863bb4320bbae7d929f63e3307f22a2507effb1` | `n/a` | blocked (destination repo path `/docker/chummercomplete/chummer-media-factory` not present; unblock by provisioning repo checkout) |
