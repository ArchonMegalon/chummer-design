# chummer-media-factory

`chummer-media-factory` is the render plant and artifact execution runtime for Project Chummer.

Its job is simple:

- accept already-grounded upstream render plans
- execute bounded image, document, preview, thumbnail, and video jobs
- persist immutable artifacts and manifests
- enforce retention, lineage, TTL, and canonical-selection rules
- return safe asset handles and job status back to `chummer.run-services`

Its job is **not** to decide what should be rendered, who should see it, what is canon, or what the rules say. Those decisions stay in other repos.

## North-star rule

**`run-services` decides _why_ an artifact exists; `media-factory` decides _how_ it gets rendered and stored.**

## Documentation map

- [`chummer-media-factory.design.v1.md`](./chummer-media-factory.design.v1.md) — authoritative repo overview
- [`docs/VISION_AND_MILESTONES.md`](./docs/VISION_AND_MILESTONES.md) — product vision and milestone spine
- [`docs/BOUNDARIES_AND_CONTRACTS.md`](./docs/BOUNDARIES_AND_CONTRACTS.md) — ownership, package boundaries, and DTO rules

Subsystem designs:

- [`docs/parts/01-render-kernel.md`](./docs/parts/01-render-kernel.md)
- [`docs/parts/02-document-rendering.md`](./docs/parts/02-document-rendering.md)
- [`docs/parts/03-portrait-forge.md`](./docs/parts/03-portrait-forge.md)
- [`docs/parts/04-video-pipeline.md`](./docs/parts/04-video-pipeline.md)
- [`docs/parts/05-asset-lifecycle-and-storage.md`](./docs/parts/05-asset-lifecycle-and-storage.md)
- [`docs/parts/06-service-integration.md`](./docs/parts/06-service-integration.md)
- [`docs/parts/07-observability-security-ops.md`](./docs/parts/07-observability-security-ops.md)

Milestone designs:

- [`docs/milestones/M0-repo-and-contract-reset.md`](./docs/milestones/M0-repo-and-contract-reset.md)
- [`docs/milestones/M1-asset-kernel-and-lifecycle.md`](./docs/milestones/M1-asset-kernel-and-lifecycle.md)
- [`docs/milestones/M2-document-rendering.md`](./docs/milestones/M2-document-rendering.md)
- [`docs/milestones/M3-portrait-forge.md`](./docs/milestones/M3-portrait-forge.md)
- [`docs/milestones/M4-video-pipeline.md`](./docs/milestones/M4-video-pipeline.md)
- [`docs/milestones/M5-run-services-integration.md`](./docs/milestones/M5-run-services-integration.md)
- [`docs/milestones/M6-hardening-and-release-readiness.md`](./docs/milestones/M6-hardening-and-release-readiness.md)

## Release intent

The repo is complete for first release when:

- the package plane is real via `Chummer.Media.Contracts`
- `run-services` no longer renders media directly
- documents, portraits, previews, and bounded videos render through one shared job substrate
- artifact lifecycle, TTL, and canonicalization are enforced centrally
- clients never call media vendors or media-factory directly
- the service is operationally boring: observable, recoverable, and safe under provider failure
