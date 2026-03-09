
# Play Implementation Scope

`chummer-play` owns the player and GM play-mode shell, offline ledger/cache, sync client behavior, and installable play/mobile UX.

Must not own:
- builder/workbench UX
- rules math or runtime fingerprint generation
- provider secrets
- publication or moderation workflows

Current extraction focus:
- replace scaffolded session/bootstrap clients with real play API seams
- consume only `Chummer.Engine.Contracts`, `Chummer.Play.Contracts`, and `Chummer.Ui.Kit`
