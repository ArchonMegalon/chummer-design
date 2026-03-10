# Local Mirror Publish Evidence (WL-D008)

Date: 2026-03-10

Evidence format:
- `publish_ref`: destination repo commit checked during this cycle
- `program_milestones_source_sha256`: checksum of canonical `products/chummer/PROGRAM_MILESTONES.yaml`
- `program_milestones_target_sha256`: checksum of destination `.codex-design/product/PROGRAM_MILESTONES.yaml` (when repo present)
- `result`: publish/freshness outcome for this cycle

| Backlog ID | Target Repo | publish_ref | program_milestones_source_sha256 | program_milestones_target_sha256 | result |
|---|---|---|---|---|---|
| WL-D008-01 | chummer-core-engine | `896c9884` | `9ab59c0ddc79b9e69f218834cff097effade7b81a3289e9b7a304f892263f171` | `0cf319498d385404774fc375515a153e7f2f8617591e2814c4d556668ea61ec4` | blocked (repo/review mirrors match; product drift in `PROGRAM_MILESTONES.yaml`; attempted sync was denied by sandbox write restriction on 2026-03-10) |
| WL-D008-02 | chummer-presentation | `49d3113d` | `9ab59c0ddc79b9e69f218834cff097effade7b81a3289e9b7a304f892263f171` | `0cf319498d385404774fc375515a153e7f2f8617591e2814c4d556668ea61ec4` | blocked (repo/review mirrors match; product drift in `PROGRAM_MILESTONES.yaml`; attempted sync was denied by sandbox write restriction on 2026-03-10) |
| WL-D008-03 | chummer.run-services | `fa82e481` | `9ab59c0ddc79b9e69f218834cff097effade7b81a3289e9b7a304f892263f171` | `5789635085da1d7b6696812614fa9fe526b6a40275764dcdea9d3f7762a37b20` | blocked (repo/review mirrors match; product drift in `PROGRAM_MILESTONES.yaml`; attempted sync was denied by sandbox write restriction on 2026-03-10) |
| WL-D008-04 | chummer-play | `562a5ea` | `9ab59c0ddc79b9e69f218834cff097effade7b81a3289e9b7a304f892263f171` | `0cf319498d385404774fc375515a153e7f2f8617591e2814c4d556668ea61ec4` | blocked (repo/review mirrors match; product drift in `PROGRAM_MILESTONES.yaml`; attempted sync was denied by sandbox write restriction on 2026-03-10) |
| WL-D008-05 | chummer-ui-kit | `3a2278d` | `9ab59c0ddc79b9e69f218834cff097effade7b81a3289e9b7a304f892263f171` | `9ab59c0ddc79b9e69f218834cff097effade7b81a3289e9b7a304f892263f171` | done (product/repo/review checksum parity confirmed on 2026-03-10) |
| WL-D008-06 | chummer-hub-registry | `5638bd6` | `9ab59c0ddc79b9e69f218834cff097effade7b81a3289e9b7a304f892263f171` | `9ab59c0ddc79b9e69f218834cff097effade7b81a3289e9b7a304f892263f171` | done (product/repo/review checksum parity confirmed on 2026-03-10) |
| WL-D008-07 | chummer-media-factory | `n/a` | `9ab59c0ddc79b9e69f218834cff097effade7b81a3289e9b7a304f892263f171` | `n/a` | blocked (destination repo path `/docker/chummercomplete/chummer-media-factory` not present; unblock by provisioning repo checkout) |
