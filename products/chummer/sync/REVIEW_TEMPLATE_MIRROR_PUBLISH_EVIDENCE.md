# Review Template Mirror Publish Evidence (WL-D007)

Date: 2026-03-10

Evidence format:
- `publish_ref`: destination repo commit checked during publish validation
- `source_sha256`: checksum of design template source
- `target_sha256`: checksum of destination `.codex-design/review/REVIEW_CONTEXT.md`
- `result`: publish outcome for this cycle

| Backlog ID | Target Repo | publish_ref | source_sha256 | target_sha256 | result |
|---|---|---|---|---|---|
| WL-D007-01 | chummer-core-engine | `9d3120b3` | `24a430ffa62f1c089e1e893b9a0b1c253e1fa9eb3b2d758ce8c1039b3b726ab3` | `11c9c7a5bfce235bacf4be79623e5e97a7acaa55833c1c6c240467e9ca4a87e3` | blocked (drift detected on `2026-03-10T14:08:32Z`; attempted republish failed with `Permission denied` writing `/docker/chummercomplete/chummer-core-engine/.codex-design/review/REVIEW_CONTEXT.md`) |
| WL-D007-02 | chummer-presentation | `f581971d` | `92ac1b58d9845ec5fb20ce2d7895b4c6a33e005808107edc42c111684c3f211e` | `11c9c7a5bfce235bacf4be79623e5e97a7acaa55833c1c6c240467e9ca4a87e3` | blocked (drift detected on `2026-03-10T14:08:32Z`; attempted republish failed with `Permission denied` writing `/docker/chummercomplete/chummer-presentation/.codex-design/review/REVIEW_CONTEXT.md`) |
| WL-D007-03 | chummer.run-services | `91e61e90` | `2e84400ee530fcf6cc414704e78ee3e3feb07bb3a2e7610f7251248722c7c2e9` | `11c9c7a5bfce235bacf4be79623e5e97a7acaa55833c1c6c240467e9ca4a87e3` | blocked (drift detected on `2026-03-10T14:08:32Z`; attempted republish failed with `Permission denied` writing `/docker/chummercomplete/chummer.run-services/.codex-design/review/REVIEW_CONTEXT.md`) |
| WL-D007-04 | chummer-play | `eb00e91a` | `b5adf39e3e0a31fd2a2690e109fceb3415e681409c9b2b8dd12a805a8ef636c7` | `11c9c7a5bfce235bacf4be79623e5e97a7acaa55833c1c6c240467e9ca4a87e3` | blocked (drift detected on `2026-03-10T14:08:32Z`; attempted republish failed with `Permission denied` writing `/docker/chummercomplete/chummer-play/.codex-design/review/REVIEW_CONTEXT.md`) |
| WL-D007-05 | chummer-ui-kit | `b6d4e996` | `d033775703bb56f5324a67b59eb087981df2a8ae91abc15e05dedc972f8ea9fa` | `11c9c7a5bfce235bacf4be79623e5e97a7acaa55833c1c6c240467e9ca4a87e3` | blocked (drift detected on `2026-03-10T14:08:32Z`; attempted republish failed with `Permission denied` writing `/docker/chummercomplete/chummer-ui-kit/.codex-design/review/REVIEW_CONTEXT.md`) |
| WL-D007-06 | chummer-hub-registry | `d43834fb` | `711b6ad527b08f0230200ec2fc4defdb0aa845aeb5c7268a18b6e1776142ec21` | `11c9c7a5bfce235bacf4be79623e5e97a7acaa55833c1c6c240467e9ca4a87e3` | blocked (drift detected on `2026-03-10T14:08:32Z`; attempted republish failed with `Permission denied` writing `/docker/chummercomplete/chummer-hub-registry/.codex-design/review/REVIEW_CONTEXT.md`) |
| WL-D007-07 | chummer-media-factory | `n/a` | `672bb3a8b521decc9e79aad24c6c679d3d5f43879bac99565e9c8001bcf46697` | `n/a` | blocked (preflight rechecked at `2026-03-10T15:25:34Z`; destination repo path `/docker/chummercomplete/chummer-media-factory` not present; unblock by provisioning repo checkout) |

## Cycle 2026-03-10T16:31:29Z (WL-D007-01..06 rerun)

| Backlog ID | Target Repo | publish_ref | source_sha256 | target_sha256 | result |
|---|---|---|---|---|---|
| WL-D007-01 | chummer-core-engine | `9d3120b3` | `24a430ffa62f1c089e1e893b9a0b1c253e1fa9eb3b2d758ce8c1039b3b726ab3` | `11c9c7a5bfce235bacf4be79623e5e97a7acaa55833c1c6c240467e9ca4a87e3` | blocked (drift detected on `2026-03-10T16:31:29Z`; attempted republish failed with `Permission denied` writing `/docker/chummercomplete/chummer-core-engine/.codex-design/review/REVIEW_CONTEXT.md`) |
| WL-D007-02 | chummer-presentation | `fae5692a` | `92ac1b58d9845ec5fb20ce2d7895b4c6a33e005808107edc42c111684c3f211e` | `11c9c7a5bfce235bacf4be79623e5e97a7acaa55833c1c6c240467e9ca4a87e3` | blocked (drift detected on `2026-03-10T16:31:29Z`; attempted republish failed with `Permission denied` writing `/docker/chummercomplete/chummer-presentation/.codex-design/review/REVIEW_CONTEXT.md`) |
| WL-D007-03 | chummer.run-services | `015f5c8d` | `2e84400ee530fcf6cc414704e78ee3e3feb07bb3a2e7610f7251248722c7c2e9` | `11c9c7a5bfce235bacf4be79623e5e97a7acaa55833c1c6c240467e9ca4a87e3` | blocked (drift detected on `2026-03-10T16:31:29Z`; attempted republish failed with `Permission denied` writing `/docker/chummercomplete/chummer.run-services/.codex-design/review/REVIEW_CONTEXT.md`) |
| WL-D007-04 | chummer-play | `bf6e88c0` | `b5adf39e3e0a31fd2a2690e109fceb3415e681409c9b2b8dd12a805a8ef636c7` | `11c9c7a5bfce235bacf4be79623e5e97a7acaa55833c1c6c240467e9ca4a87e3` | blocked (drift detected on `2026-03-10T16:31:29Z`; attempted republish failed with `Permission denied` writing `/docker/chummercomplete/chummer-play/.codex-design/review/REVIEW_CONTEXT.md`) |
| WL-D007-05 | chummer-ui-kit | `b6d4e996` | `d033775703bb56f5324a67b59eb087981df2a8ae91abc15e05dedc972f8ea9fa` | `11c9c7a5bfce235bacf4be79623e5e97a7acaa55833c1c6c240467e9ca4a87e3` | blocked (drift detected on `2026-03-10T16:31:29Z`; attempted republish failed with `Permission denied` writing `/docker/chummercomplete/chummer-ui-kit/.codex-design/review/REVIEW_CONTEXT.md`) |
| WL-D007-06 | chummer-hub-registry | `d43834fb` | `711b6ad527b08f0230200ec2fc4defdb0aa845aeb5c7268a18b6e1776142ec21` | `11c9c7a5bfce235bacf4be79623e5e97a7acaa55833c1c6c240467e9ca4a87e3` | blocked (drift detected on `2026-03-10T16:31:29Z`; attempted republish failed with `Permission denied` writing `/docker/chummercomplete/chummer-hub-registry/.codex-design/review/REVIEW_CONTEXT.md`) |

## Cycle 2026-03-10T16:36:19Z (WL-D007-01..06 rerun)

| Backlog ID | Target Repo | publish_ref | source_sha256 | target_sha256 | result |
|---|---|---|---|---|---|
| WL-D007-01 | chummer-core-engine | `9d3120b3` | `24a430ffa62f1c089e1e893b9a0b1c253e1fa9eb3b2d758ce8c1039b3b726ab3` | `11c9c7a5bfce235bacf4be79623e5e97a7acaa55833c1c6c240467e9ca4a87e3` | blocked (drift detected on `2026-03-10T16:36:19Z`; attempted republish failed with `Permission denied` writing `/docker/chummercomplete/chummer-core-engine/.codex-design/review/REVIEW_CONTEXT.md`) |
| WL-D007-02 | chummer-presentation | `e392026c` | `92ac1b58d9845ec5fb20ce2d7895b4c6a33e005808107edc42c111684c3f211e` | `11c9c7a5bfce235bacf4be79623e5e97a7acaa55833c1c6c240467e9ca4a87e3` | blocked (drift detected on `2026-03-10T16:36:19Z`; attempted republish failed with `Permission denied` writing `/docker/chummercomplete/chummer-presentation/.codex-design/review/REVIEW_CONTEXT.md`) |
| WL-D007-03 | chummer.run-services | `015f5c8d` | `2e84400ee530fcf6cc414704e78ee3e3feb07bb3a2e7610f7251248722c7c2e9` | `11c9c7a5bfce235bacf4be79623e5e97a7acaa55833c1c6c240467e9ca4a87e3` | blocked (drift detected on `2026-03-10T16:36:19Z`; attempted republish failed with `Permission denied` writing `/docker/chummercomplete/chummer.run-services/.codex-design/review/REVIEW_CONTEXT.md`) |
| WL-D007-04 | chummer-play | `bf6e88c0` | `b5adf39e3e0a31fd2a2690e109fceb3415e681409c9b2b8dd12a805a8ef636c7` | `11c9c7a5bfce235bacf4be79623e5e97a7acaa55833c1c6c240467e9ca4a87e3` | blocked (drift detected on `2026-03-10T16:36:19Z`; attempted republish failed with `Permission denied` writing `/docker/chummercomplete/chummer-play/.codex-design/review/REVIEW_CONTEXT.md`) |
| WL-D007-05 | chummer-ui-kit | `b6d4e996` | `d033775703bb56f5324a67b59eb087981df2a8ae91abc15e05dedc972f8ea9fa` | `11c9c7a5bfce235bacf4be79623e5e97a7acaa55833c1c6c240467e9ca4a87e3` | blocked (drift detected on `2026-03-10T16:36:19Z`; attempted republish failed with `Permission denied` writing `/docker/chummercomplete/chummer-ui-kit/.codex-design/review/REVIEW_CONTEXT.md`) |
| WL-D007-06 | chummer-hub-registry | `d43834fb` | `711b6ad527b08f0230200ec2fc4defdb0aa845aeb5c7268a18b6e1776142ec21` | `11c9c7a5bfce235bacf4be79623e5e97a7acaa55833c1c6c240467e9ca4a87e3` | blocked (drift detected on `2026-03-10T16:36:19Z`; attempted republish failed with `Permission denied` writing `/docker/chummercomplete/chummer-hub-registry/.codex-design/review/REVIEW_CONTEXT.md`) |
