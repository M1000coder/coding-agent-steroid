# 💻 Coding Agent Steroid

**Plan agent coding sessions like a tech lead.**

Built for developers pairing with coding agents: twelve calculators with real, standard formulas and live results, favourites, copyable summaries and JSON import/export — plus a local **Session log** board to track the real thing. One file, entirely in your browser: the number you need now, without another account or subscription.

![Coding Agent Steroid](assets/hero.svg)

## Proof it calculates, not decorates

Every tool is a named formula over the fields you see — no hidden constants, no invented scores. With the starting values:

- Session token budget: Context per turn = 45000, Turns = 30 → **1,350,000.00 tokens**
- Session cost: Session tokens (millions) = 1.35, Blended price per 1M (€) = 4 → **5.40 €**
- Tasks per day: Working minutes = 420, Minutes per task = 35 → **12.00 tasks**

The test suite re-runs all 12 formulas, checks each result is finite and moves when its inputs move, and verifies the app has no external requests:

```bash
node tests/test.js
```

## Try it in 30 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/coding-agent-steroid/

Pick a tool, type your numbers, read the result. Add entries to the Session log board; everything is remembered on this device only, and Export JSON backs it up.

## The 12 tools

- **Session token budget** (tokens)
- **Session cost** (€)
- **Tasks per day** (tasks)
- **Review load** (minutes)
- **First-pass success** (%)
- **Test coverage gain** (points)
- **Time saved per week** (hours)
- **Rework share** (%)
- **Parallel agents useful** (agents)
- **Context reset interval** (turns)
- **Bug escape rate** (%)
- **Cost per merged PR** (€)

## Honest limits

- Planning estimates only: this page calls no model and stores nothing online. Token counts, prices and speeds vary by provider and hardware — verify on the provider or your own machine before committing.
- Local-first means no shared multi-user sync and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load.
