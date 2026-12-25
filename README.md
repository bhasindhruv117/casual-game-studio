# Casual Game Studio

A Claude Code plugin that takes a casual game from an idea, or a reference video, to a tested Unity or Flutter build. Claude acts as producer: it runs a staged workflow, briefs specialist agents and checks their work.

## Install
In Claude Code:

```
/plugin marketplace add bhasindhruv117/casual-game-studio
/plugin install casual-game-studio@casual-game-studio
```

## Use
In the folder for your game:

```
/casual-game-studio:make-game a merge puzzle about baking bread
```

You can also give the path of a gameplay video. Run the command with nothing after it to resume.

It adds `CLAUDE.md`, `docs/WORKFLOW.md` and `docs/STATUS.md` to the project, without overwriting your files. It stops for your approval at the main gates; say so if you would rather have it carry on to a finished build. It always stops for spending, accounts, signing keys and store submission.

To design or review a game's architecture on its own:

```
/casual-game-studio:software-architect review the save system
```

## The team
| Agent | Work |
|---|---|
| game-designer | Concept, rules, economy |
| software-architect | System design, saves, data flow, architecture reviews |
| tech-lead | Project setup, packages, tasks |
| unity-developer, flutter-developer | Gameplay, UI, builds |
| ui-artist | Style, assets, animation, audio |
| content-designer | Levels, word lists, validation |
| qa-tester | Testing in the running game |
| release-manager | Ads, analytics, ASO, store preparation |

## Stages
Concept, design, technical plan, prototype, look and feel, production, monetisation, QA, store optimisation (ASO), release, after launch. Details and gates: [`WORKFLOW.md`](skills/make-game/templates/WORKFLOW.md).

## Needs
- Unity 6 with Android Build Support, or Flutter
- Android SDK with an emulator or phone
- Node.js and ffmpeg for asset scripts and reference videos
- A Mac for iOS builds

Agents use many tokens on a full game.

## Licence
[MIT](LICENSE)
