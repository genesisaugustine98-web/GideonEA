# Start here — GideonEA

1. Run `agent-pickup --brief`.
2. Read `STATUS.md` for current state and the next safe action.
3. Read the entry points below before editing.
4. If memory and code disagree, verify in the tree and fix `STATUS.md`.

## What this is

Self-contained MetaTrader 5 Expert Advisor: daily RSI mean-reversion on five FX pairs, no cloud, no API keys, sized by volatility with a disaster stop.

## Entry points

- `GideonEA.mq5` — the EA source
- `README.md` — strategy and install
- `EA_SETUP_GUIDE.md` — setup steps
- `CHANGELOG_v3.00.md` — history

## Verify / run

```bash
# none — see STATUS.md for why
```

## Source of truth

`docs/agent/STATUS.md` is the only current-state document. Verify it against the tree.

Keep this file short. It is a router, not a transcript.
