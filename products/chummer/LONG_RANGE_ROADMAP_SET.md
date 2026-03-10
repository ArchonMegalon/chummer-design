# Project Chummer - long-range roadmap set

The public graph now shows 15 repos on `ArchonMegalon`, including the active Chummer program repos `chummer-design`, `chummer-core-engine`, `chummer-presentation`, `chummer.run-services`, `chummer-play`, `chummer-ui-kit`, `chummer-hub-registry`, and `chummer-media-factory`, plus legacy `chummer5a`. The newest split repos are still bootstrap-scale: `chummer-ui-kit` and `chummer-hub-registry` each show 1 commit, `chummer-play` 2 commits, `chummer-media-factory` 2 commits, and `chummer-design` 5 commits. The design repo still marks milestone coverage incomplete, and its active-repo list currently stops at `chummer-hub-registry` even though the public profile now also contains `chummer-media-factory`. ([GitHub][1])

The central architecture still says the split order is: `Chummer.Engine.Contracts`, `Chummer.Play.Contracts`, finish `chummer-play`, then `chummer-ui-kit`, `chummer-hub-registry`, `chummer-media-factory`, shrink `chummer.run-services`, and purify `chummer-core-engine`. That is still the correct sequencing, but it needs to be extended all the way to a finished product vision instead of stopping at repo extraction. ([GitHub][2])

I am treating `executive-assistant` and `fleet` as adjacent infrastructure/reference repos, not part of the main Chummer release train, because the canonical design repo's active-repo list currently enumerates the Chummer program around the eight repos above. ([GitHub][3])

## Program-wide release spine

Use this as the umbrella sequence that every repo roadmap aligns to:

1. **Phase A - Canon and package plane**
   Finish central design truth, package names, contract ownership, and repo-local mirror rules.

2. **Phase B - Surface split completion**
   Finish `chummer-play`, establish `chummer-ui-kit` as the only shared UI package, and correct `chummer-presentation` ownership.

3. **Phase C - Service extraction**
   Move registry/publication to `chummer-hub-registry` and media execution to `chummer-media-factory`, then shrink `chummer.run-services`.

4. **Phase D - Truth and session canon**
   Finalize `Chummer.Engine.Contracts`, session event canon, runtime DTO canon, explain provenance canon, and reducer/runtime-bundle truth.

5. **Phase E - Product completion**
   Complete workbench UX, play/session UX, Hub, registry/publication, media generation, Spider/Director, Coach/EA, and end-to-end install and delivery flows.

6. **Phase F - Hardening and release**
   Accessibility, localization, performance, replay safety, observability, disaster recovery, release train, and legacy sunset. ([GitHub][2])

---

## `chummer-design`

`chummer-design` is already the canonical cross-repo front door, but it is still under-filled: it declares milestone coverage incomplete, advertises repo-specific project docs and mirror workflows, and currently carries top-level media-factory design files alongside the central product tree. That makes it the first repo that needs a "finish the design system itself" roadmap. ([GitHub][4])

**Finished-state vision:**
`chummer-design` becomes the single source of truth for architecture, ownership, contracts, milestones, release gates, drift detection, and mirror publication. After its last milestone, no cross-repo Chummer decision should require reconstructing intent from code repos.

### D0 - Repo normalization and roadmap completion

Create one roadmap file per Chummer repo, move stray top-level design artifacts into `products/chummer`, align the active-repo list with the live public graph, and make `PROGRAM_MILESTONES.yaml` complete rather than explicitly incomplete.
**Exit:** the central repo tree matches the real repo graph; every active repo has a roadmap, ownership page, and design page.

### D1 - Contract canon registry v1

Turn `CONTRACT_SETS.yaml` into a real contract registry: package ids, owning repo, compatibility rules, versioning policy, wire-compatibility guarantees, and deprecation windows.
**Exit:** every shared package and contract family has an owner and compatibility rule.

### D2 - Group blockers as first-class program data

Replace prose-only blocker tracking with machine-readable blocker records tied to repos, milestones, contract families, and Fleet queue guards.
**Exit:** "contract blocked" and similar states are queryable, publishable, and enforceable.

### D3 - Mirror and sync discipline

Formalize what is mirrored into code repos, which docs are authoritative centrally, what local mirrors may add, and how auditors detect drift.
**Exit:** no repo-local design doc can silently diverge from central truth without an auditor-visible mismatch.

### D4 - Release train governance

Add cross-repo milestone gates, release-candidate rules, rollback rules, and architectural acceptance checklists.
**Exit:** every milestone can be evaluated program-wide rather than repo-by-repo in isolation.

### D5 - ADR and decision-memory system

Add architecture decision records, supersession links, and "why this changed" trails so future workers and maintainers can follow design history.
**Exit:** major contract, repo-boundary, and product-direction changes have durable rationale.

### D6 - Vision complete

`chummer-design` is the stable architecture/governance repo for the whole product. Code repos mirror only the subset they need, auditors can verify drift mechanically, and the release train can be run from this repo without reconstructing program truth from scattered READMEs.

---

## `chummer-core-engine`

The repo-local design is strong: `chummer-core-engine` is supposed to own mechanics truth, runtime fingerprints, RuntimeLock, explain traces, ruleset evaluation, Lua sandboxing, and deterministic event application. The public root still shows boundary smell, though: `Chummer.Presentation.Contracts`, `Chummer.RunServices.Contracts`, browser infrastructure, and legacy utility surfaces are still present. ([GitHub][5])

**Finished-state vision:**
`chummer-core-engine` is a pure deterministic rules and state engine with published engine contracts, stable capability ABI, authoritative explain provenance, deterministic session reducers, and zero UI/service/media leakage.

### E0 - Purify the repo boundary

Remove or move any presentation-only, hosted-service-only, or browser-only source that does not belong in the engine. Consolidate onto `Chummer.Engine.Contracts` as the authoritative shared engine contract package.
**Exit:** the repo contains engine runtime, rulesets, engine contracts, and engine tests only.

### E1 - Runtime DTO canon

Finalize `runtime_dtos_vnext`: character/runtime digests, RuntimeLock, runtime bundle identity, pack/profile provenance, capability descriptors, and deterministic serialization rules.
**Exit:** `runtime_dtos_vnext` is versioned, package-published, and consumed everywhere without source copies.

### E2 - Explain provenance canon

Make `explain_trace_vnext` authoritative here: structured steps, modifier sources, before/after diffs, provenance, evidence pointers, and localization-safe keys.
**Exit:** no other repo invents a second explain model.

### E3 - Session reducer canon

Finish `session_events_vnext` at the engine semantics layer: reducer events, overlay/projected state, actor/device identity, causation/idempotency, scene revision, and runtime-bundle alignment.
**Exit:** there is one semantic event family for mutation truth.

### E4 - Ruleset ABI stabilization

Lock the host-neutral ruleset/plugin/script ABI, including SR4/SR5/SR6 extensibility, capability negotiation, Lua or script pack boundaries, and RuntimeLock compilation behavior.
**Exit:** content/ruleset expansion does not require widening app/service/UI seams.

### E5 - Explain Everywhere backend

Complete the backend substrate for "Explain Everywhere": every derived value, legality failure, availability decision, and state transition can produce structured explain output.
**Exit:** UI and AI surfaces can request explanations rather than recompute them.

### E6 - Build Lab and simulation kernel

Ship deterministic compare/simulate primitives for variant builds, progression planning, trap-choice detection, legality diffs, and path comparison.
**Exit:** Build Lab is powered by structured engine outputs, not prose or heuristics.

### E7 - Legacy fidelity and migration certification

Use `chummer5a` as the oracle for import/export fidelity, save upgrading, rules parity where intended, and migration safety.
**Exit:** the engine can explain and validate migration from legacy data without hand-wavy parity claims.

### E8 - Performance and concurrency hardening

Optimize hot paths, verify deterministic behavior under concurrency, freeze serialization guarantees, and publish engine package baselines.
**Exit:** the engine is package-ready for desktop, web, mobile, and hosted use.

### E9 - Vision complete

`chummer-core-engine` is a clean, deterministic mechanics platform: published engine contracts, authoritative reducers, authoritative explain traces, stable capability ABI, and no stray UI/service/media authority left inside.

---

## `chummer-presentation`

The README has moved in the right direction: it now says dedicated play/mobile and coach heads live outside the repo in `chummer-play` and `Chummer.Ui.Kit`, and that `chummer-play` owns the shipped `/session` and `/coach` web heads. The repo-local design doc still says `chummer-presentation` is the desktop, browser, and mobile rendering repo, so the first milestone must be alignment before expansion. ([GitHub][6])

**Finished-state vision:**
`chummer-presentation` is the workbench/browser/desktop frontend for building, inspecting, comparing, publishing, and administering Chummer content and characters. It consumes packages; it does not own play mode, rules logic, or hosted-service execution.

### P0 - Ownership correction and split cleanup

Update the repo-local design, remove stale "mobile owner" language, and purge any remaining direct play-host codepaths that no longer belong here.
**Exit:** README, design doc, and repo contents agree that play/mobile lives in `chummer-play`.

### P1 - Package-only UI consumption

Move shared visual primitives into `Chummer.Ui.Kit` and make this repo consume the package rather than own duplicated shell components or tokens.
**Exit:** all shared design system code is package-consumed, not source-copied.

### P2 - Workbench shell completion

Finish the workbench shell: navigation, inspectors, dashboards, layout persistence, deep-link handling, and multi-pane workflows for desktop/browser.
**Exit:** the repo has one coherent workbench surface instead of partial heads with ad hoc UX seams.

### P3 - Explain Everywhere UX

Build the full explain UI: drawers, diff panels, availability reasons, step-by-step traces, evidence chips, and source/provenance inspection.
**Exit:** every important derived value in the workbench can be inspected rather than trusted blindly.

### P4 - Build Lab UX

Complete concept compare, progression compare, variant branching, trap-choice display, role overlap view, and recommendation rendering.
**Exit:** Build Lab is a first-class workbench feature rather than a thin wrapper around engine calls.

### P5 - Registry/publishing authoring surfaces

Consume `chummer-hub-registry` projections and `run-services` workflows to support publishing, installation preview, moderation review, compatibility review, and authoring/admin flows.
**Exit:** creators and moderators can work entirely through the workbench/browser surface.

### P6 - Desktop/web parity

Ensure Avalonia, Blazor, and desktop-hosted variants behave consistently around navigation, explain UX, Build Lab, offline-safe drafts, and account-scoped actions.
**Exit:** platform choice no longer changes the conceptual product.

### P7 - Accessibility, localization, and performance

Lock keyboard navigation, screen-reader semantics, reduced-motion behavior, translation hooks, and virtualized/dense UI performance.
**Exit:** the repo is ready for release-level quality expectations.

### P8 - Vision complete

`chummer-presentation` is the polished workbench/browser/desktop head of Chummer: strong inspectors, strong authoring, strong explainability, and zero leakage of play-mode, rules truth, or hosted execution.

---

## `chummer-play`

`chummer-play` is real now, but it is still scaffold-stage: the public repo shows 2 commits, a small source tree, README scope centered on player/GM play-mode shells and local-first ledger handling, and a bootstrap web host that currently exposes `/health` plus a simple `/api/play/bootstrap` descriptor. The README also still says it consumes `Chummer.Contracts`, while its build props reference `Chummer.Engine.Contracts`, `Chummer.Play.Contracts`, and `Chummer.Ui.Kit`, which means the package plane is still settling. ([GitHub][7])

**Finished-state vision:**
`chummer-play` is the session OS client for Chummer: player shell, GM tactical shell, observer surfaces, offline-first ledger, sync/replay, media caching, play-safe Coach/Spider views, and mobile/PWA delivery.

### L0 - Package-plane and contract enforcement

Freeze the allowed package set, remove any drift between README/package ids, and make package-only consumption real rather than aspirational.
**Exit:** `chummer-play` cannot depend on raw source from engine, presentation, or services.

### L1 - Local-first ledger and sync substrate

Implement durable local event-log storage, replay/rebase, sync cursors, conflict handling, reconnect flows, and local mutation queues.
**Exit:** the repo owns a real offline ledger rather than only bootstrap scaffolding.

### L2 - Player shell v1

Deliver the first complete player experience: condition monitors, resources, active effects, pools, quick actions, inventory shortcuts, explain-safe derived-value inspection, and reconnect-safe local state.
**Exit:** a player can actually run a session from the play client.

### L3 - GM tactical shell v1

Deliver the first complete GM experience: initiative rail, roster cards, tactical scene overlays, Spider cards, NPC quick actions, stale-state indicators, and approval-safe one-tap operations.
**Exit:** a GM can run live tactical session flow without falling back to workbench.

### L4 - Relay and runtime-bundle convergence

Harden session relay consumption, runtime-bundle refresh/rebind flows, scene transition behavior, and event ordering against real network churn.
**Exit:** play mode behaves coherently online, offline, and during reconnect.

### L5 - Coach, Spider, and delivery surfaces

Add play-scoped Coach replies, GM Spider annotations, player notifications, read-safe delivery inboxes, and bounded artifact/media display inside the play client.
**Exit:** play mode becomes the session-facing surface for live assistance and session ops.

### L6 - Mobile/PWA and cache-complete shell

Complete installable PWA/mobile packaging, aggressive media/runtime caching, background-safe sync strategies, and device-specific layout modes.
**Exit:** the repo is genuinely mobile-first rather than "web that happens to shrink."

### L7 - Observer mode and cross-device continuity

Add spectator/observer mode, second-screen GM flows, handoff between devices, and kiosk/presenter variants for at-table use.
**Exit:** sessions can be run across multiple devices and roles cleanly.

### L8 - Release hardening

Security review, cache invalidation rules, telemetry, accessibility, reduced-motion support, and soak tests for long sessions.
**Exit:** `chummer-play` is production-safe.

### L9 - Vision complete

`chummer-play` is the finished session OS client for Chummer: players and GMs can run live games, recover from disconnection, inspect grounded game state, view media/artifacts, and operate across desktop, browser, and mobile without workbench leakage.

---

## `chummer-ui-kit`

`chummer-ui-kit` is the clearest case of "needs a roadmap now." Publicly it is a one-commit bootstrap repo with `src/Chummer.Ui.Kit`, tests, and a tiny design doc whose current seed scope is only token canon, theme compilation, and preview/gallery manifests; it explicitly excludes domain DTOs and HTTP clients. ([GitHub][8])

**Finished-state vision:**
`chummer-ui-kit` is the only shared design-system package for Chummer. It owns tokens, themes, primitives, dense data controls, shell chrome, accessibility patterns, and Chummer-specific UI patterns, but never domain contracts or service logic.

### U0 - Roadmap, package identity, and API baseline

Create the full design/roadmap/ADR set, freeze package id and versioning rules, and add public API baselines so the package can evolve safely.
**Exit:** `ui-kit` is no longer a bootstrap seed; it is a governed shared package.

### U1 - Token canon and theme compiler

Formalize color, spacing, typography, elevation, animation, icon, z-layer, and density tokens; emit CSS custom properties and framework-friendly theme outputs.
**Exit:** every consuming head can compile the same theme vocabulary.

### U2 - Primitive control library

Build foundational components: buttons, inputs, toggles, selects, tabs, cards, lists, badges, progress indicators, typography, icons, and layout primitives.
**Exit:** workbench and play can stop each inventing their own primitives.

### U3 - Application chrome and shell patterns

Add app shell, command bars, top/bottom navigation, drawers, dialogs, snackbars, banners, empty states, skeletons, and shell composition patterns.
**Exit:** both workbench and play have a shared shell language.

### U4 - Dense data and interaction controls

Add virtualized grids, property sheets, trees, faceted filters, split panes, sticky action rows, table toolbars, detail panels, and keyboard-heavy controls.
**Exit:** workbench-grade data density is supported from the shared kit.

### U5 - Chummer-specific patterns

Add Explain drawers, modifier chips, evidence pills, Spider cards, offline badges, approval chips, artifact cards, build comparison cards, runtime-state pills, and stale-state banners.
**Exit:** Chummer product language exists as reusable components instead of duplicated custom code.

### U6 - Accessibility and localization framework

Finalize keyboard conventions, focus behavior, reduced-motion rules, contrast themes, screen-reader annotations, bidi support, and localization hooks.
**Exit:** accessibility and localization stop being per-head reinventions.

### U7 - Component catalog and visual regression system

Build a package-local gallery/storybook equivalent, visual regression tests, screenshot baselines, and design-token documentation.
**Exit:** the package is inspectable, testable, and reviewable on its own.

### U8 - Multi-head release discipline

Version the package like infrastructure: semantic versioning, changelog, deprecation policy, migration notes, and support matrix for presentation/play consumers.
**Exit:** UI breakage becomes manageable rather than repo-wide surprise.

### U9 - Vision complete

`chummer-ui-kit` is the shared design system of Chummer: one package, one token canon, one accessibility model, one component catalog, and no domain/service leakage.

---

## `chummer-hub-registry`

`chummer-hub-registry` also shows a very early split state: one commit, one contracts package, one verify harness, and a tiny design doc that only seeds immutable DTOs and vocabulary for registry artifacts while leaving real service implementations and persistence elsewhere for now. ([GitHub][9])

**Finished-state vision:**
`chummer-hub-registry` is the standalone artifact catalog and publication system for Project Chummer: immutable artifacts, publication drafts, moderation, installs, compatibility graphs, runtime-bundle heads, and reusable style/template pack ownership.

### H0 - Contract canon and repo fill-out

Expand the design doc into a full repo design, roadmap, ADR set, and package publication discipline for `Chummer.Hub.Registry.Contracts`.
**Exit:** registry contracts are governed as a real package, not a seed.

### H1 - Artifact and bundle domain model

Implement the persistence model for artifacts, versions, ownership, compatibility metadata, runtime-bundle heads, install records, and head projections.
**Exit:** registry data no longer lives inside `run-services` persistence by default.

### H2 - Publication draft workflow

Add submission drafts, queueing, moderation state, revision notes, review events, and publish/delist/archive transitions.
**Exit:** publication becomes a first-class domain, not a loose collection of status flags.

### H3 - Install and compatibility engine

Implement install state, install-history records, compatibility projections, dependency graphs, runtime-bundle issuance, and head selection rules.
**Exit:** registry truth drives installability and compatibility instead of ad hoc service logic.

### H4 - Search, discovery, and review surfaces

Add search indexes, quality signals, ratings/reviews, moderation evidence, and ranking inputs.
**Exit:** Hub discovery can run on registry truth rather than stitched projections.

### H5 - Style/template/asset publication

Own reusable pack publication beyond rules/content artifacts: style packs, template packs, media-related reusable artifacts, preview metadata, and install-safe asset packages.
**Exit:** reusable ecosystem assets have a real publishing home.

### H6 - Federation, org ownership, and channels

Add org/team ownership, private/public channels, preview channels, promotion flows, and potential federation/replication hooks.
**Exit:** registry can support both community and curated/private ecosystems.

### H7 - Hardening and compliance

Finalize audit trails, moderation playbooks, retention rules, rollback, and immutable artifact integrity checks.
**Exit:** registry is production-safe for publication and installs.

### H8 - Vision complete

`chummer-hub-registry` is the finished Hub backbone: artifacts, versions, moderation, installs, compatibility, runtime-bundle heads, and reusable ecosystem content all live behind a clean dedicated boundary.

---

## `chummer-media-factory`

`chummer-media-factory` now exists publicly, but it is still almost entirely documentation and bootstrap: 2 commits, a README that explicitly calls it scaffold-stage, and a tiny design doc that covers only render-only contracts, job queue/dedupe, asset persistence, document/portrait/video pipelines, and signed access at a high level. The root currently shows docs/worklist/feedback but no real source tree yet. ([GitHub][10])

**Finished-state vision:**
`chummer-media-factory` is the render-execution plant for Chummer: document rendering, portrait generation, bounded video generation, asset manifests, previews, signed access, lifecycle/retention, and provider isolation - with zero campaign-truth or narrative-orchestration ownership.

### M0 - Repo fill and media contract canon

Create the actual source tree, publish `Chummer.Media.Contracts`, and split render-only DTOs out of `run-services`.
**Exit:** media execution vocabulary has a real home and the repo contains code, not only docs.

### M1 - Shared job and asset kernel

Implement the common render-job substrate: intake, idempotency, attempts, provider-run ledger, binary store abstraction, manifest store, previews, retention, pinning, and supersession.
**Exit:** all later media domains can ride one asset/job model.

### M2 - Deterministic document rendering

Ship packets, dossiers, memos, bulletins, PDFs, and previews from approved composition models and template/style references.
**Exit:** the first full asset family is split out of `run-services`.

### M3 - Portrait Forge

Implement grounded portrait generation, reroll lineage, preview generation, canonical selection bookkeeping, and cleanup policy.
**Exit:** character/NPC portrait execution has fully left `run-services`.

### M4 - Bounded video pipeline

Add route clips, NPC video messages, and optional news/recap video with preview-first behavior and hard cost controls.
**Exit:** Chummer has a controlled video pipeline rather than ad hoc provider calls.

### M5 - Template/style pack integration

Consume style packs and render templates as installable/publishable artifacts from `chummer-hub-registry`, with immutable template/style provenance in manifests.
**Exit:** media rendering becomes ecosystem-aware without owning publication.

### M6 - Run-services cutover

Replace direct render execution in `run-services` with orchestration-only calls into media-factory. Keep approvals, delivery, editorial decisions, and campaign meaning upstream.
**Exit:** media-factory is the only place where rendering actually runs.

### M7 - Scale, storage, and disaster recovery

Finalize object storage, cold retention, restore drills, cost guards, queue scaling, provider failover, and asset audit tooling.
**Exit:** the repo is safe to run in production.

### M8 - Vision complete

`chummer-media-factory` is the finished Chummer render plant: stable contracts, stable asset lifecycle, documents/portraits/videos, preview generation, signed access, and zero narrative or rules leakage.

---

## `chummer.run-services`

This repo is still the busiest and the noisiest. Its design doc still says it owns Hub registry, publication, runtime-bundle delivery, AI gateway, Coach, Spider, session relay, session memory, and creative asset generation orchestration; meanwhile the ownership matrix already says that after the split wave it must not own registry persistence or media rendering. The public root also shows both clean split candidates (`Chummer.Play.Contracts`, `Chummer.Run.Contracts`, `Chummer.Run.Registry`, `Chummer.Run.AI`) and a lot of older/legacy folders. ([GitHub][11])

**Finished-state vision:**
`chummer.run-services` is the hosted campaign-operations and AI-orchestration stack of Chummer: identity, portal, campaign/session coordination, play APIs, relay, approvals, memory, Coach/Director/Spider orchestration, delivery, notifications, and external-service coordination - but not registry persistence, not media execution, and not mechanics truth.

### R0 - Shrink-to-boundary reset

Write down the post-split mission clearly, move registry/media ownership out of the design doc, and start deleting or relocating legacy/non-owned code.
**Exit:** the repo's mission, ownership matrix, and source tree point in the same direction.

### R1 - Package-plane stabilization

Finalize `Chummer.Play.Contracts`, `Chummer.Run.Contracts`, and the boundary between service-facing composition/projection contracts and downstream execution contracts.
**Exit:** play and services communicate through package truth rather than mirrored or mixed DTO families.

### R2 - Identity, portal, and campaign core

Complete user identity, campaign roles, access scopes, portal shell, approval authz, and campaign/session containers.
**Exit:** hosted identity and campaign state stop being "scaffold plus future intent."

### R3 - Play APIs and session relay canon

Finalize session relay, play API surfaces, sync cursors, observation ingest, approvals over live ops, and play-facing projections for player/GM shells.
**Exit:** `chummer-play` can depend on stable hosted session APIs.

### R4 - Coach and skill-runtime foundation

Turn the AI gateway into a governed skill runtime: route policies, budget controls, evidence-grounded calls, approved tool access, conversation lineage, evaluation traces, and structured outputs.
**Exit:** Coach/EA capabilities are infrastructure, not prompt spaghetti.

### R5 - Spider, Director, and session memory

Build the GM operations plane: Spider card generation, Director suggestions, transcript ingestion, recap candidates, canonization workflows, approval flows, and memory projections.
**Exit:** live GM assistance becomes a durable hosted service rather than a UI-side trick.

### R6 - Registry and media orchestration-only mode

Migrate Hub registry persistence to `chummer-hub-registry` and rendering to `chummer-media-factory`; keep only orchestration, approvals, delivery, and business meaning here.
**Exit:** run-services stops being a monolith-in-disguise and becomes the true hosted coordinator.

### R7 - Notifications, docs/help, and delivery network

Complete outbound delivery, notification channels, inbox projections, docs/help endpoints, and player/GM distribution workflows.
**Exit:** hosted product surfaces can move information safely without each feature inventing delivery logic.

### R8 - Resilience, compliance, and scale

Harden telemetry, replay safety, queue behavior, rate limits, outage handling, audit history, and operational playbooks.
**Exit:** run-services is production-safe as a hosted control plane.

### R9 - Vision complete

`chummer.run-services` becomes the clean hosted campaign OS for Chummer: portal, identity, session coordination, approvals, Coach/EA/Spider orchestration, delivery, and memory - with no duplicate engine semantics and no residual registry/media execution ownership.

---

## `chummer5a` (legacy reference track)

The public profile still includes `chummer5a` as the old forked legacy repo, and the newer repos still describe legacy WinForms as a compatibility reference/regression oracle. That means it still needs a roadmap, but not a growth roadmap - an oracle/sunset roadmap. ([GitHub][1])

**Finished-state vision:**
`chummer5a` becomes a stable archival oracle for import/export, migration, regression fixtures, and rules-reference comparisons where appropriate - not an endlessly co-evolving second product.

### G0 - Freeze the role

Declare the repo's role explicitly: compatibility oracle, migration fixture source, regression corpus, and legacy-data reference.
**Exit:** nobody treats it as a second active product lane.

### G1 - Extract regression corpus

Build golden fixtures for characters, exports, upgrades, edge-case rules, and migration samples that can be consumed by `chummer-core-engine` tests.
**Exit:** legacy value becomes packageable/testable rather than tribal knowledge.

### G2 - Migration certification

Define what "good enough parity" means for import/export and upgrade, then certify the engine against that bar with durable fixtures.
**Exit:** migration confidence stops depending on manual comparison.

### G3 - Archive and document

Write archival docs, migration notes, unsupported-surface notes, and repo status rules.
**Exit:** maintainers and users know exactly what this repo is for.

### G4 - Vision complete

`chummer5a` is a frozen legacy oracle and archive, feeding regression and migration confidence into vNext without competing with it architecturally.

---

## What I would write into the design repo immediately

Add these as repo-specific roadmap files under `products/chummer/projects/`:

* `chummer-design.roadmap.md`
* `chummer-core-engine.roadmap.md`
* `chummer-presentation.roadmap.md`
* `chummer-play.roadmap.md`
* `chummer-ui-kit.roadmap.md`
* `chummer-hub-registry.roadmap.md`
* `chummer-media-factory.roadmap.md`
* `chummer.run-services.roadmap.md`
* `chummer5a.roadmap.md`

Then update these central files:

1. `products/chummer/README.md`
   Add `chummer-media-factory` to the active-repo list and link the roadmap directory. ([GitHub][3])

2. `products/chummer/PROGRAM_MILESTONES.yaml`
   Replace the current "coverage incomplete" posture with milestone groups that point to the per-repo roadmap docs. ([GitHub][12])

3. `products/chummer/ARCHITECTURE.md`
   Keep the current split order, but extend it with "post-split completion" so the program does not stop at extraction. ([GitHub][2])

4. `products/chummer/OWNERSHIP_MATRIX.md`
   Add `media-factory` explicitly and make the post-split obligations for `run-services` and `presentation` harder-edged. The current matrix already says `run-services` must not own registry persistence after split and must not own media rendering after split, and `presentation` must not own play shell or media job execution. ([GitHub][13])

The most important correction is this: the split wave is no longer the finish line. The finish line is a fully-purified, fully-packaged, fully-releaseable product where each repo ends in a stable completed mission. Right now the public graph shows the split wave has started, but the roadmaps need to carry it all the way through.

[1]: https://github.com/ArchonMegalon?tab=repositories "ArchonMegalon (Archon Megalon) / Repositories · GitHub"
[2]: https://raw.githubusercontent.com/ArchonMegalon/chummer-design/main/products/chummer/ARCHITECTURE.md "raw.githubusercontent.com"
[3]: https://raw.githubusercontent.com/ArchonMegalon/chummer-design/main/products/chummer/README.md "raw.githubusercontent.com"
[4]: https://raw.githubusercontent.com/ArchonMegalon/chummer-design/main/README.md "raw.githubusercontent.com"
[5]: https://raw.githubusercontent.com/ArchonMegalon/chummer-core-engine/main/chummer-core-engine.design.v2.md "raw.githubusercontent.com"
[6]: https://raw.githubusercontent.com/ArchonMegalon/chummer-presentation/main/README.md "raw.githubusercontent.com"
[7]: https://github.com/ArchonMegalon/chummer-play "GitHub - ArchonMegalon/chummer-play: Chummer mobile and play-mode frontend · GitHub"
[8]: https://github.com/ArchonMegalon/chummer-ui-kit "GitHub - ArchonMegalon/chummer-ui-kit: Shared design system and cross-head UI primitives for Project Chummer · GitHub"
[9]: https://github.com/ArchonMegalon/chummer-hub-registry "GitHub - ArchonMegalon/chummer-hub-registry: Artifact catalog and publication system for Project Chummer · GitHub"
[10]: https://github.com/ArchonMegalon/chummer-media-factory "GitHub - ArchonMegalon/chummer-media-factory · GitHub"
[11]: https://raw.githubusercontent.com/ArchonMegalon/chummer.run-services/main/chummer-run-services.design.v2.md "raw.githubusercontent.com"
[12]: https://raw.githubusercontent.com/ArchonMegalon/chummer-design/main/products/chummer/PROGRAM_MILESTONES.yaml "raw.githubusercontent.com"
[13]: https://raw.githubusercontent.com/ArchonMegalon/chummer-design/main/products/chummer/OWNERSHIP_MATRIX.md "raw.githubusercontent.com"
