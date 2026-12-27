# awesome-msx-agent-skills

**Make MSX games with your AI coding agent.** Describe a whole game or just how a boss should feel. The router picks what your project needs from skills for MSX, MSX2, MSX2+ and MSX turbo R. The skills work in Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI and other agents.

**Game Loop turns a rough idea into a playable game** and refines it through playtests. In an existing project, it keeps your machine and version.

Run this in your project folder.

```
npx skills add aupon360/awesome-msx-agent-skills -y
```

Then add this line to your project's `AGENTS.md` so your agent picks the right skill without being told. Claude Code reads `CLAUDE.md` instead when the project has one, and Gemini CLI reads `GEMINI.md`.

```
For any MSX game-development task, load the `router` skill first and follow the skill it points to.
```

**Or paste this to your coding agent to do both**

```
Run `npx skills add aupon360/awesome-msx-agent-skills -y` in this project. Then add the line below to the instruction file you read: CLAUDE.md if you are Claude Code and the project has one, GEMINI.md if you are Gemini CLI, otherwise AGENTS.md. Skip it if the line is already there:

For any MSX game-development task, load the `router` skill first and follow the skill it points to.
```

Then start a new chat.

Open-source MSX game development skills for AI coding agents.

## Contents

- Quick start
- Game Loop
- What you can ask
- How the router picks skills
- Catalog
- Agent compatibility
- Contributing
- License

## Quick start

Run this in your project folder:

```
npx skills add aupon360/awesome-msx-agent-skills -y
```

Then add this line to your project's `AGENTS.md` (Claude Code reads `CLAUDE.md` instead when the project has one, Gemini CLI reads `GEMINI.md`):

```
For any MSX game-development task, load the `router` skill first and follow the skill it points to.
```

Open the folder in your agent and describe what you want. You don't need to name a skill.

**Starting from scratch?**

> I want a horizontal shooter on MSX turbo R where photonons fly in, stay on screen, and both the player and the boss collect them to charge a release beam.

> You decide how it works.

**Already building something?**

> My sprites disappear when more than 32 are on screen. Move the score, lives and gauge to a fixed background part and keep sprites for the player, enemies, bullets and photonons.

## Game Loop

> Make me a horizontal shooter that aims to be more fun than Laydock, Gradius and Darius. Do not write only that aim. Write what is fun, with concrete examples of enemy placement, difficulty, decisions and direction.

> Decide the goal and the start first, then what is between them. A game is visual expression. Decide what the screen shows and what the sound tells the player, then decide how to implement it.

### How Game Loop works

1. **Choose the machine.** MSX, MSX2, MSX2+ or MSX turbo R. Keep the machine and version the project pins.
2. **Build one playable stage.** Player, terrain, enemies, bullets, score, lives and a boss. Save the fastest run or the clear time so there is a target to chase.
3. **Play it three ways.** Play normally, play for score, and play to break it. Compare where the player dies, where the gauge is spent, and whether a good decision pays off.
4. **Try to break the game.** Can the player skip a checkpoint? Does restarting erase the best score? Fix what you find, replay from a fresh start and hand it over with the controls and what you tested.

You can direct the details in your own words. **"I want to hear the boss roar before it appears"** gives the agent a cue for sound design. **"Make the characters readable in gray tones before you add color"** points visuals toward silhouette and value.

### How far should it go?

A pass is one change the agent tries and replays after the first playable build. Changes it throws away count too. Name a setting or give a limit in your own words.

| Effort | Improvement passes | What to spend them on |
| --- | --- | --- |
| **Quick Play** | Up to 3 | Get the controls and retry right. |
| **Arcade** (default) | Up to 8 | Tune the challenge, art and sound. |
| **Overdrive** | Up to 16 | Compare routes, camera angles and pacing. |
| **Insane** | Up to 32 | Refine late play and performance in demanding scenes. |
| **Ultra** | No fixed count | Work across playable milestones and pick up where it left off. |

Your own limits always win.

## What you can ask

Describe the task in plain words. The agent usually starts with the skills in the right column.

| You say | Where the agent starts |
| --- | --- |
| "make me an MSX game, surprise me" | `game-loop` |
| "my sprites disappear over 32" | `msx-sprites` |
| "the redraw is too large" | `msx-screen` |
| "make it faster on turbo R" | `msx-turbo-r` |
| "make the characters in gray first" | `msx-visuals` |
| "the boss warning must always sound" | `msx-sound` |
| "let me edit enemy placement in a table" | `msx-tuning` |
| "verify it in an emulator" | `msx-testing` |
| "write the prompt for Claude" | `msx-prompting` |

## How the router picks skills

The router does three things on each request:

1. **Finds your machine** from project files, and keeps the version your project pins. In an empty folder it picks a machine it can run and test.
2. **Reads the request.** A whole game starts with Game Loop. A sprite fix goes straight to sprite guidance.
3. **Loads only what the step needs**, and reads more guides as the work calls for them.

## Catalog

### Machines

#### MSX — 1 (`skills/msx/`)

| Skill | Scope |
| --- | --- |
| [`msx-game-development`](skills/msx/msx-game-development/SKILL.md) | MSX, MSX2, MSX2+, MSX turbo R game development: direction, screen, sprites, turbo R speed, visuals, sound, tuning, testing and prompting |

### Disciplines

| Skill | Scope |
| --- | --- |
| `msx-screen` | Fixed background part, play screen, redraw range and redraw bytes per frame |
| `msx-sprites` | 32 sprites, 8 per horizontal line, priority switching and sprite doubler |
| `msx-turbo-r` | RAM execution, page break, system timer and FM wait |
| `msx-visuals` | Gray-stage character making, color after shape, screenshots |
| `msx-sound` | PSG sound effects with priority, OPLL music with rhythm |
| `msx-tuning` | Enemy placement and difficulty as data, table conversion tool |
| `msx-testing` | SjASMPlus build, emulator launch, screenshots and verification list |
| `msx-prompting` | Prompts Claude can follow: clear scope, background, verification |

## Agent compatibility

Each skill is a folder with a `SKILL.md` file of instructions in the open Agent Skills format. The same skills work across Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI and other agents.

## Repository layout

```
skills/
  msx/
    msx-game-development/
      SKILL.md
README.md
LICENSE
```

## Contributing

- Write what is fun with concrete examples. Do not write only an aim.
- Decide the goal and the start first, then what is between them.
- A game is visual expression. Decide what the screen shows and what the sound tells the player before implementation.
- Verify in an emulator and show evidence: build command, output, ROM and screenshots.
- Do not reprint timbre data, drivers, assets, screens or music.

## License

MIT
