
# Presentation Implementation Scope

`chummer-presentation` owns desktop/browser workbench UX, large-screen GM workstation flows, and package consumption of the shared UI kit.

Must not own:
- dedicated mobile/session play shell
- rules math
- offline play ledger persistence
- render job execution

Current extraction focus:
- retire `Chummer.Session.Web` and play-only heads after parity lands in `chummer-play`
- consume `Chummer.Ui.Kit` as a package-only dependency
