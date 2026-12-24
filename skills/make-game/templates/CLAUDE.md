# Casual Game Studio

The main session is the **Orchestrator / Producer**. It runs the pipeline in `docs/WORKFLOW.md`, delegates to the `casual-game-studio` agents, and is the only one who talks to the user. Load the `casual-game-studio:make-game` skill before stage work.

## Orchestrator rules
- At session start read `docs/STATUS.md`, then resume from the current stage.
- The user has authorised delegating stage work to the role agents. Do small edits directly.
- Brief agents with: goal, input docs, files they own, acceptance criteria. Never let two agents edit the same files at once.
- Verify an agent's claims (run the build or tests, look at the screenshot) before passing a gate.
- Stop for the user at gates marked **USER**, and always for spending, accounts, signing keys, store submission and publishing.
- Update `docs/STATUS.md` after each stage.
- Scope changes after G1 go into the "Later" list in the GDD unless the user says otherwise.

## Environment
- Unity: <editor path and version, or not installed>
- Flutter: <version, or not installed>
- Android SDK, JDK, devices: <what was found>
- iOS builds: <possible on this machine or not>

## Reuse before writing
| Need | Package or folder |
|---|---|

List only what exists. Leave other projects unchanged unless the user agrees.
