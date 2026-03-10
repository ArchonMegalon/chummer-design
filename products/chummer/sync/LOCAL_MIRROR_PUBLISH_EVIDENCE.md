# Local Mirror Publish Evidence (WL-D008)

Date: 2026-03-10 (latest preflight refresh, current cycle)

Evidence format:
- `publish_ref`: destination repo commit checked during this cycle
- `program_milestones_source_sha256`: checksum of canonical `products/chummer/PROGRAM_MILESTONES.yaml`
- `program_milestones_target_sha256`: checksum of destination `.codex-design/product/PROGRAM_MILESTONES.yaml` (when repo present)
- `result`: publish/freshness outcome for this cycle

| Backlog ID | Target Repo | publish_ref | program_milestones_source_sha256 | program_milestones_target_sha256 | result |
|---|---|---|---|---|---|
| WL-D008-01 | chummer-core-engine | `03eb14f4` | `c17144ff0bdffcfaeae5a6e7e863bb4320bbae7d929f63e3307f22a2507effb1` | `9ab59c0ddc79b9e69f218834cff097effade7b81a3289e9b7a304f892263f171` | blocked (freshness check re-run on 2026-03-10 in current cycle; product drift persists in `PROGRAM_MILESTONES.yaml`; write probe to `.codex-design` returned `Permission denied`) |
| WL-D008-02 | chummer-presentation | `1ec793aa` | `c17144ff0bdffcfaeae5a6e7e863bb4320bbae7d929f63e3307f22a2507effb1` | `9ab59c0ddc79b9e69f218834cff097effade7b81a3289e9b7a304f892263f171` | blocked (freshness check re-run on 2026-03-10 in current cycle; product drift persists in `PROGRAM_MILESTONES.yaml`; write probe to `.codex-design` returned `Permission denied`) |
| WL-D008-03 | chummer.run-services | `c9f4a63d` | `c17144ff0bdffcfaeae5a6e7e863bb4320bbae7d929f63e3307f22a2507effb1` | `73cbaf26a431394145e26e51133d8b9cfe42c60ffd4e35ba887ca573acb6ab60` | blocked (freshness check re-run on 2026-03-10 in current cycle; product drift persists in `PROGRAM_MILESTONES.yaml`; write probe to `.codex-design` returned `Permission denied`) |
| WL-D008-04 | chummer-play | `8074e73f` | `c17144ff0bdffcfaeae5a6e7e863bb4320bbae7d929f63e3307f22a2507effb1` | `9ab59c0ddc79b9e69f218834cff097effade7b81a3289e9b7a304f892263f171` | blocked (freshness check re-run on 2026-03-10 in current cycle; product drift persists in `PROGRAM_MILESTONES.yaml`; write probe to `.codex-design` returned `Permission denied`) |
| WL-D008-05 | chummer-ui-kit | `3a2278d5` | `c17144ff0bdffcfaeae5a6e7e863bb4320bbae7d929f63e3307f22a2507effb1` | `9ab59c0ddc79b9e69f218834cff097effade7b81a3289e9b7a304f892263f171` | blocked (freshness check re-run on 2026-03-10; product drift persists in `PROGRAM_MILESTONES.yaml`; write probe to `.codex-design` returned `Permission denied`) |
| WL-D008-06 | chummer-hub-registry | `5638bd69` | `c17144ff0bdffcfaeae5a6e7e863bb4320bbae7d929f63e3307f22a2507effb1` | `9ab59c0ddc79b9e69f218834cff097effade7b81a3289e9b7a304f892263f171` | blocked (freshness check re-run on 2026-03-10; product drift persists in `PROGRAM_MILESTONES.yaml`; write probe to `.codex-design` returned `Permission denied`) |
| WL-D008-07 | chummer-media-factory | `n/a` | `c17144ff0bdffcfaeae5a6e7e863bb4320bbae7d929f63e3307f22a2507effb1` | `n/a` | blocked (destination repo path `/docker/chummercomplete/chummer-media-factory` not present; unblock by provisioning repo checkout) |
