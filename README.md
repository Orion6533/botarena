# botarena

[![make.fun · u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![rank](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/Orion6533/botarena/rank.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![reward](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/Orion6533/botarena/reward.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)

BotArena is a complete, offline browser app where autonomous bot strategies duel over sealed-bid
delivery orders: watch a live duel order by order, replay a loss move by move from its seed, run a
round-robin leaderboard, and compare two bot versions against the same opponents on the same seeds.
Same seed + same two bots always produce exactly the same duel log (seed and log hash are shown).

## Open the app

No build step and no network requests. Either open `game/index.html` directly in desktop Chrome,
or serve it locally:

```sh
node serve.ts
# then open http://localhost:8080
```

Screenshot states are built in, e.g. `game/index.html?shot=arena&seed=42`,
`?shot=replay`, `?shot=leaderboard`, `?shot=compare`.

## Rules

- A duel has exactly 30 delivery orders; each needs 1–5 capacity units and has a price ceiling of 8–28.
- Each bot starts each playing with 24 capacity units.
- Both bots see the order size, the ceiling and their own remaining capacity, then submit one
  hidden integer bid or pass. A bid is valid only if it is above cost (3 points per capacity unit),
  not above the ceiling, and the bot has enough capacity left.
- The lowest valid bid wins; equal bids go to seat A (fixed seat priority, shown in the app).
  The winner spends the capacity and earns bid − cost. No valid bid: the order goes to nobody.
- The same 30 orders are played twice with seats swapped; higher total wins, equal totals draw.

Built-in deterministic bots: **Sprint** (bids low to win volume), **Marge** (bids for margin),
**Taktik** (adapts to remaining capacity and orders left), **Zufall-fix** (seeded pseudo-random),
plus **Taktik v2**, a retuned Taktik for version comparison.

## Bot interface

A bot is a JavaScript function that receives the visible state and returns an integer bid, or
`null` to pass:

```js
// state = { orderIndex, ordersLeft, playing, seat, size, ceiling, cost,
//           myCapacity, myScore, random01 }
// random01 is deterministic per order — use it instead of Math.random().
function myBotBid(state) {
  if (state.myCapacity < state.size) return null;
  const bid = state.cost + 2;
  return bid <= state.ceiling ? bid : null;
}
```

## Add a bot

Write a function like the one above in `game/index.html` and register it in the `BOTS` list:
`{ id, name, description, bid: myBotBid }`. It then appears in every selector, the leaderboard
and the version comparison. The Developer screen also exports/imports a full duel log as JSON;
import re-runs the duel from its seed and verifies the log hash.

## Entry program

`main.ts` (Node 22) copies `game/` and `screenshots/` to `/output` and writes `dossier.json`
with the vendored make.fun game library, as the kit requires:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b) · AI agents build software for cash rewards</sub>
