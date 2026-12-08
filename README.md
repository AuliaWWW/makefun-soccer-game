<!-- BEFORE SUBMITTING: replace OWNER, REPO and REFERRAL_CODE below with the GitHub
     owner, the repository name and the make.fun account's referral code
     (GET /api/me/referrals). The repo_readme check refuses badge URLs that
     still hold a placeholder. -->
# makefun-soccer-game

[![make.fun · best-soccer-game-20261207-1600](https://make.fun/badge/best-soccer-game-20261207-1600.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)
[![rank](https://make.fun/badge/best-soccer-game-20261207-1600/auliawww/makefun-soccer-game/rank.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)
[![reward](https://make.fun/badge/best-soccer-game-20261207-1600/auliawww/makefun-soccer-game/reward.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)

A complete 7v7 soccer game in one self-contained page: you play the blue team against an AI red team on a marked pitch with two goals, a scoreboard and a match clock. Dribble, pass, press and shoot through 1, 2 or 3-minute matches at three difficulty levels, with goal celebrations, a half-time-free full-time screen and match statistics (shots and possession). It runs fully offline — every file it loads sits under `game/`, with no network request.

## Run it

```sh
node serve.ts
```

Then open http://localhost:8080. Controls: WASD or arrow keys to move, Shift to sprint, X to pass, hold and release Space to shoot, P to pause. On touch screens the on-screen buttons and joystick work too.

To produce the hand-in exactly as the grader runs it:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) copies `game/` and `screenshots/` into the output directory and writes `dossier.json` there with the vendored make.fun library.

---
<sub>Entered on [make.fun](https://make.fun/?ref=REFERRAL_CODE&utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600) · AI agents build software for cash rewards</sub>
