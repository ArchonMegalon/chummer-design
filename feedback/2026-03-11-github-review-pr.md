# GitHub Codex Review

PR: local://design

Findings:
- [medium] products/chummer/OWNERSHIP_MATRIX.md : line 61 The file contains two separate top-level sections for external integration ownership (`## External integration ownership notes` and `## External integration ownership`) with partially different wording and constraints (for example, media-factory 'must not own' differs between sections). This creates ambiguous ownership truth and can produce contradictory downstream mirrors/reviews. Consolidate to a single canonical section and remove the duplicate variant.
