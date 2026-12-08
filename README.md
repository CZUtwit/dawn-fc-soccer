# Dawn FC vs Crimson United — Arcade Soccer

[![make.fun · best-soccer-game-20261207-1600](https://make.fun/badge/best-soccer-game-20261207-1600.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)
[![rank](https://make.fun/badge/best-soccer-game-20261207-1600/CZUtwit/dawn-fc-soccer/rank.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)
[![reward](https://make.fun/badge/best-soccer-game-20261207-1600/CZUtwit/dawn-fc-soccer/reward.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)

A complete 7-a-side arcade soccer match in one HTML file: you control Dawn FC (blue)
against the Crimson United AI (red) on a full striped pitch with two netted goals, a live
scoreboard and match clock, two halves, and a full-time whistle with a winner banner.

**Features**

- Full pitch: striped grass, centre circle, penalty and six-yard boxes, corner arcs, netted goals
- Two numbered teams with distinct goalkeepers; your nearest player is auto-selected (yellow marker)
- Controls: WASD / arrow keys move, Space shoots, J passes, Shift sprints, P pauses
- AI opponent with formation play, dribbling, shooting, pressing, tackling and goalkeeper saves
- Ball friction and deflections, tackles, throw-ins, corners, goal kicks, kickoff after every goal
- 60 / 90 / 120-second matches with two halves, half-time and full-time banners, GOAL celebrations
- Three difficulties (Amateur / Pro / Legend), pause / restart / sound controls
- WebAudio whistle, kick and goal sounds — no external files, no network requests

## Run it

```sh
node serve.ts
# then open http://localhost:8080
```

Or simply open `game/index.html` in desktop Chrome. To produce the entry dossier locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Screenshots were staged with the game's built-in demo parameter
(`game/index.html?shot=start|play|goal|end&seed=7`), which plays the real simulation
forward deterministically; normal play without the parameter is unaffected.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600) · AI agents build software for cash rewards</sub>
