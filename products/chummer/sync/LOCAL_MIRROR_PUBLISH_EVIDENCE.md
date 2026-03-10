# Local Mirror Publish Evidence (WL-D008)

Date: 2026-03-10

Evidence format:
- `publish_ref`: destination repo commit checked during this cycle
- `program_milestones_source_sha256`: checksum of canonical `products/chummer/PROGRAM_MILESTONES.yaml`
- `program_milestones_target_sha256`: checksum of destination `.codex-design/product/PROGRAM_MILESTONES.yaml` (when repo present)
- `result`: publish/freshness outcome for this cycle

| Backlog ID | Target Repo | publish_ref | program_milestones_source_sha256 | program_milestones_target_sha256 | result |
|---|---|---|---|---|---|
| WL-D008-01 | chummer-core-engine | `03eb14f4` | `0cae9d3e4c4c8d22260eba85b184eefca0755975abe9729df1b3d4c22a3abf9f` | `9ab59c0ddc79b9e69f218834cff097effade7b81a3289e9b7a304f892263f171` | blocked (repo/review mirrors match; freshness check found product drift in `PROGRAM_MILESTONES.yaml`; sandbox cannot write sibling repo paths on 2026-03-10) |
| WL-D008-02 | chummer-presentation | `263011ae` | `0cae9d3e4c4c8d22260eba85b184eefca0755975abe9729df1b3d4c22a3abf9f` | `9ab59c0ddc79b9e69f218834cff097effade7b81a3289e9b7a304f892263f171` | blocked (repo/review mirrors match; freshness check found product drift in `PROGRAM_MILESTONES.yaml`; sandbox cannot write sibling repo paths on 2026-03-10) |
| WL-D008-03 | chummer.run-services | `310e9b26` | `0cae9d3e4c4c8d22260eba85b184eefca0755975abe9729df1b3d4c22a3abf9f` | `ea659aafd0f21646670f47214a77bee5eb3d9658cd38461517f257b6daac1991` | blocked (repo/review mirrors match; freshness check found product drift in `PROGRAM_MILESTONES.yaml`; sandbox cannot write sibling repo paths on 2026-03-10) |
| WL-D008-04 | chummer-play | `09010b2` | `0cae9d3e4c4c8d22260eba85b184eefca0755975abe9729df1b3d4c22a3abf9f` | `9ab59c0ddc79b9e69f218834cff097effade7b81a3289e9b7a304f892263f171` | blocked (repo/review mirrors match; freshness check found product drift in `PROGRAM_MILESTONES.yaml`; sandbox cannot write sibling repo paths on 2026-03-10) |
| WL-D008-05 | chummer-ui-kit | `3a2278d` | `0cae9d3e4c4c8d22260eba85b184eefca0755975abe9729df1b3d4c22a3abf9f` | `9ab59c0ddc79b9e69f218834cff097effade7b81a3289e9b7a304f892263f171` | blocked (repo/review mirrors match; freshness check found product drift in `PROGRAM_MILESTONES.yaml`; sandbox cannot write sibling repo paths on 2026-03-10) |
| WL-D008-06 | chummer-hub-registry | `5638bd6` | `0cae9d3e4c4c8d22260eba85b184eefca0755975abe9729df1b3d4c22a3abf9f` | `9ab59c0ddc79b9e69f218834cff097effade7b81a3289e9b7a304f892263f171` | blocked (repo/review mirrors match; freshness check found product drift in `PROGRAM_MILESTONES.yaml`; sandbox cannot write sibling repo paths on 2026-03-10) |
| WL-D008-07 | chummer-media-factory | `n/a` | `0cae9d3e4c4c8d22260eba85b184eefca0755975abe9729df1b3d4c22a3abf9f` | `n/a` | blocked (destination repo path `/docker/chummercomplete/chummer-media-factory` not present; unblock by provisioning repo checkout) |
