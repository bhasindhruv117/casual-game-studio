# Game Development Workflow

Stages run in order. A gate must pass before the next stage starts. **USER** gates need the user's approval; the Orchestrator checks the rest. If the user has asked for the finished game without stopping, record G0, G1, G3 and G4 as covered by that request and carry on. G8 and G9 always need the user.

| # | Stage | Lead (support) | Output | Gate |
|---|---|---|---|---|
| 0 | Concept and engine choice | game-designer (tech-lead) | `docs/CONCEPT.md`, one page | **G0 USER**: idea, engine and scope approved |
| 1 | Design | game-designer (ui-artist) | `docs/GDD.md` | **G1 USER**: rules have no gaps; MVP list frozen |
| 2 | Technical plan | software-architect, then tech-lead | `docs/ARCHITECTURE.md`, `docs/TECH.md`, task list, project skeleton | G2: design covers every MVP system; empty project builds and tests run |
| 3 | Prototype | engine developer | Core loop with placeholder art | **G3 USER**: user plays it. Fun, change, or stop |
| 4 | Look and feel | ui-artist | `docs/ART.md`, key screens, asset list | **G4 USER**: visual direction approved |
| 5 | Production | engine developer, content-designer, ui-artist | All MVP features, content, art, audio | G5: every MVP item works on a device or emulator |
| 6 | Monetisation and live services | engine developer (release-manager) | Ads, IAP, analytics, as chosen in the GDD | G6: test-mode ads and purchases work; events logged |
| 7 | QA and polish | qa-tester | `docs/QA.md` | G7: no open blocker or major bugs; budgets met |
| 8 | Store optimisation (ASO) | release-manager (ui-artist) | `docs/ASO.md`, `docs/store/` listing texts, icon, screenshots | **G8 USER**: name, listing and pictures approved |
| 9 | Release | release-manager | Signed AAB, completed store forms, privacy details | **G9 USER**: user approves and submits |
| 10 | After launch | release-manager, game-designer | Metrics review, listing tests, update plan | Returns to stage 1 for each update |

Stage 3 comes before art so that a weak core loop is found cheaply. If G3 fails twice, return to stage 0.

## Engine choice (stage 0)

| Choose Unity when the game has | Choose Flutter when the game has |
|---|---|
| Physics, 3D, or many moving objects | Mostly static screens: words, numbers, cards, quizzes |
| Heavy particles, shaders, or skeletal animation | Tap or drag input with simple transitions |
| Level scenes that benefit from a visual editor | App-like flows: lists, profiles, text entry |
| Existing Unity packages that cover much of the work | A need for small downloads and quick start-up |

If both fit, choose the one whose existing code covers more of the MVP. For Flutter games with a real-time loop, use Flame. Record the choice and its reason in `CONCEPT.md`.

## Emphasis by game type

| Type | Extra attention | Content approach |
|---|---|---|
| Word, trivia | Dictionary quality and licence, offensive-word filter, localisation | Generated, then validated |
| Match, block, sort puzzle | Solvability, difficulty curve, input feel | Generator plus solver |
| Hyper-casual, arcade | First 10 seconds, 60 fps, restart speed | Procedural with tuning values |
| Merge, idle | Economy simulation, offline progress, save safety | Spreadsheet-style data tables |
| Card, board | Rules accuracy, AI opponent, undo | Rules engine with unit tests |

## Production loop (stages 5 to 7)
Before the first task, software-architect reviews the prototype code against `docs/ARCHITECTURE.md`. Fix what would be costly to change later.

1. Orchestrator picks the next task in dependency order.
2. Developer builds it, with tests for game logic.
3. qa-tester checks it against the acceptance criteria in the running game.
4. Fix, recheck, then mark it done in `STATUS.md`.

## Definition of done
- Meets its acceptance criteria in the running game, not only in code.
- Logic tests pass; no console errors.
- Works at 16:9 and 20:9, and survives pause, resume and restart.
- Tuning values live in data or config, not in code.

## Store optimisation (stage 8)
Start early: check at stage 0 that the name is free and searchable, and collect keywords while the game is in production. Finish it at stage 8, when real screenshots exist.

1. **Research.** Study 5 to 10 competitors in the target country: title, short description, icon, screenshots, rating, downloads, and complaints in reviews. Record sources and dates.
2. **Keywords.** List search terms with their relevance and competition. Choose one or two main terms and up to ten supporting ones. Mark volumes as estimates unless they come from a keyword tool.
3. **Text.** Put the main term in the title and the short description, and use the terms naturally in the full description. Limits on Google Play: 30, 80 and 4,000 characters. On the App Store: name 30, subtitle 30, keyword field 100.
4. **Pictures.** The icon must be readable at small size and differ from its neighbours in search results. The first three screenshots show the core action and the main benefit, each with a short caption. Use real game screens.
5. **Languages.** Choose the first languages by market. Research keywords again for each one; do not translate them.
6. **Check.** Every claim is true in the build being released. No competitor names, copied text or art, ranking or price claims, or repeated keywords. Follow the current store metadata policy and label AI-made pictures where the store asks.
7. **Measure.** Write down what to test after launch: one change at a time through store listing experiments, starting with the icon or first screenshot. Ask for ratings after a good moment, never in return for a reward.

## Default budgets
60 fps on a mid-range Android phone, cold start under 4 s, download under 100 MB for Unity or 40 MB for Flutter. The GDD may override these.
