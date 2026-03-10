
# Worklist Queue

Purpose: queue actionable design-repo work in a format Fleet can materialize directly.

## Status Keys
- `queued`
- `in_progress`
- `blocked`
- `done`

## Queue
| ID | Status | Priority | Task | Owner | Notes |
|---|---|---|---|---|---|
| WL-D001 | done | P1 | Establish the design repo as the Chummer front door and document the sync workflow into code repos. | agent | Front-door and sync workflow are now documented in the root README, product README, architecture, and sync rules. |
| WL-D002 | queued | P1 | Publish the current Chummer ownership matrix, blockers, and milestone truth from fleet state into canonical design docs. | agent | Keep product truth current as repo splits land. |
| WL-D003 | done | P1 | Add review-guidance templates for core, presentation, run-services, play, ui-kit, and hub-registry. | agent | Review templates now exist for each target repo and the run-services mirror points at its repo-matched template. |
| WL-D004 | queued | P1 | Define sync manifest and publish rules for mirroring approved design into `.codex-design/` inside code repos. | agent | Mirror product, repo-scope, and review context into each affected repo. |
| WL-D005 | done | P2 | Add ADRs for contract-plane canon, play split ownership, ui-kit split, and hub-registry split. | agent | ADR index plus four accepted ADRs now capture the split rationale and package ownership canon. |
