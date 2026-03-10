# chummer-design

Canonical cross-repo design front door for Project Chummer.

Start here for:
- product vision and current architecture
- repo ownership and dependency boundaries
- current group blockers and milestone truth
- contract canon and migration phases
- review-guidance templates that Fleet mirrors into code repos

## Front door rule
- Approved cross-repo design becomes canonical in this repo first.
- Code repos consume approved mirrored subsets under local `.codex-design/` paths.
- Workers and GitHub review should read the local mirror for repo work, then trace back here for canon when needed.

## Repo map
- `products/chummer/README.md`: program entry point
- `products/chummer/VISION.md`: product and release direction
- `products/chummer/ARCHITECTURE.md`: current repo graph and seam rules
- `products/chummer/PROGRAM_MILESTONES.yaml`: active group milestone source
- `products/chummer/CONTRACT_SETS.yaml`: current contract canon registry
- `products/chummer/GROUP_BLOCKERS.md`: current group blockers
- `products/chummer/OWNERSHIP_MATRIX.md`: repo authority map
- `products/chummer/adrs/*.md`: accepted architecture decisions for split and contract canon
- `products/chummer/review/*.md`: review-guidance templates for code repos
- `products/chummer/sync/*.yaml`: Fleet mirror rules and publish manifest

## Workflow
1. Designers, architects, program managers, contract stewards, and auditors update this repo.
2. Approved design changes become canonical here.
3. Fleet publishes only the affected subset into each code repo under `.codex-design/product`, `.codex-design/repo`, and `.codex-design/review`.
4. Repo-local mirrors become the worker and GitHub review entry point for implementation decisions.
5. Auditor checks drift between central canon, repo-local mirrors, and code.
- `products/chummer/projects/*.md`: repo-specific implementation scopes mirrored into code repos
