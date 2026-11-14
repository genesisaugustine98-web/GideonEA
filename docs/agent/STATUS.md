# STATUS — current session handoff

Last updated: 2026-11-14
Commit: fbd94e7
Branch: main
Working tree: clean at scaffold time (verify with `git status --short`)
Updated by: opencode — agent memory scaffold bootstrap
Review rule: read this first, then verify it against the tree. Overwrite it before you finish.

## One-line state

The agent memory scaffold was added on top of `fbd94e7`. No product code
changed in this bootstrap; any claim below is a pointer, not a fresh test result.

## What is true now

- Repository purpose: Self-contained MetaTrader 5 Expert Advisor: daily RSI mean-reversion on five FX pairs, no cloud, no API keys, sized by volatility with a disaster stop.
- Entry points: `GideonEA.mq5` — the EA source; `README.md` — strategy and install; `EA_SETUP_GUIDE.md` — setup steps; `CHANGELOG_v3.00.md` — history.
- Current state authority: this file.

## In-flight work

None. The working tree was clean when the scaffold was committed.

## Verification recorded

- Scaffold is documentation only; no product tests were run during bootstrap.
- `MetaEditor: open GideonEA.mq5 and press F7 to compile` — not run (no CLI build; compile in MetaEditor).

## Open risks / blockers

- There is no command-line build; compile in MetaEditor (F7). Do not claim a compile/test passed unless you did it.

## Next safe action

1. Run the verify command(s) in `START_HERE.md` and confirm they pass on this commit.
2. Then make the scoped change and record the real result here.
