# Design: awesome-msx-agent-skills as a game development studio

## Principle

Design first. Implementation second.

A game is visual expression. Decide what the screen shows and what the sound tells the player, then decide how to implement it.

Do not write only an aim such as "more fun than Laydock, Gradius and Darius". Write what is fun, with concrete examples of enemy placement, difficulty, decisions and direction.

Decide the goal and the start first, then what is between them.

## Studio roles

| Role | Skill | Responsibility |
| --- | --- | --- |
| Router | `router` | Find the machine, read the request, load only what the step needs |
| Director | `game-loop` | Turn a rough idea into a playable game and refine it through playtests |
| Direction | `msx-direction` | Goal, start, between, direction, decisions, difficulty |
| Screen | `msx-screen` | Fixed background part, play screen, redraw range and bytes |
| Sprites | `msx-sprites` | 32 sprites, 8 per line, priority, doubler |
| Turbo R | `msx-turbo-r` | RAM execution, page break, system timer, FM wait |
| Visuals | `msx-visuals` | Gray-stage character making, color after shape |
| Sound | `msx-sound` | PSG effects with priority, OPLL music with rhythm |
| Tuning | `msx-tuning` | Enemy placement and difficulty as data |
| Testing | `msx-testing` | Build, emulator, screenshots, verification list |
| Prompting | `msx-prompting` | Prompts Claude can follow |

## Workflow

Spark → Direction → Plan → Review → Slice → Handoff → Build → Feel → Playability → Test → Ship → Reflect

1. Spark: rough idea, fragile fragment.
2. Direction: goal, start, between, what the screen shows, what the sound tells.
3. Plan: small tasks, exact files, verification.
4. Review: design review before code.
5. Slice: one playable stage.
6. Handoff: prompt for Claude, clear scope, background, verification.
7. Build: implement one task, test first.
8. Feel: gray stage, color, sound priority, warning and roar.
9. Playability: play normally, play for score, play to break it.
10. Test: emulator, screenshots, redraw bytes, sprite count.
11. Ship: development diary, trial cartridge image, Booth.
12. Reflect: what was fun, what was not, next pass.

## Acceptance

- Playable, not only a demo.
- Goal and start are decided. Between them is terrain, enemy placement, difficulty and direction.
- Screen shows the decision. Sound tells the situation.
- Sprites fit in 32. Redraw fits the target.
- Build command, output, ROM and screenshots are shown as evidence.
- Implemented, unverified, known bugs and unimplemented are listed separately.
