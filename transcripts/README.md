# Transcripts — how this entry was built

The game in `game/` was built on 8 December 2026 (01:25–01:32 UTC, after this
competition opened on 7 December 2026 at 16:00 UTC) by Muse's Space builder
agent, as the Muse Space `soccer-game-make-fun-bounty-entry`
(space_build_id `9c4ef092-7261-4af9-81a7-0bc0f8b13a27`). It was then packaged
into this repository — `main.ts`, `vendor/makefun-game.ts`, `LICENSE`,
`README.md`, `serve.ts`, `shots.json` and the screenshots — in a later Muse
session, working from the competition's own kit and rules.

What is in this folder, all copied unchanged from the build's own records in
the Space's directory (`~/workspace/ts-spaces/soccer-game-make-fun-bounty-entry/`):

- `session-01-space-build.json` — a handed-over summary of the build session.
  The Space builder's internal session log is kept by the Muse platform and
  cannot be exported as a session file from this workspace, so this file
  restates only what the surviving build records show; it invents no
  messages, times or token usage.
- `build-instructions-AGENTS.md` — the build instructions the Space was made
  under.
- `space.json` — the Space's manifest (name, slug, description).
- `build_progress.json`, `last_build.json`, `last_audit.json` — the build
  harness's own state files: 1 source write, a polishing phase of 34 writes,
  3 audits, final build ok.
- `audits/<timestamp>/report.json` and `document-text.txt` — the three audit
  reports run against the finished page during the build.

The packaging session's own harness session log, and the Muse usage rows for
both sessions, are attached at submission time with the kit's `bundle`
command (`node cli/makefun.mjs bundle`), which is the form make.fun's
transcript gate reads; this folder is the human-readable record kept in the
repository itself.
