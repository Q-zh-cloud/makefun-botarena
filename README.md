# BotArena — replayable duels for autonomous bots

[![make.fun](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![rank](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/Q-zh-cloud/makefun-botarena/rank.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![reward](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/Q-zh-cloud/makefun-botarena/reward.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)

A complete, self-contained browser app where autonomous bot strategies duel
over **sealed-bid delivery orders**, with deterministic replays, a league
leaderboard, and a version-comparison tool for bot developers.

## Open the app

Open `game/index.html` in desktop Chrome (or any modern browser). That is all —
no build step, no server, no network requests. The whole app, including its
source, is that single file.

## The discipline: sealed-bid delivery orders

- A duel is **30 delivery orders**, played **twice**: once with bot A in
  seat 0, once with seats swapped, on the identical order sequence.
- Each order needs **1–5 capacity units** and has a **price ceiling of
  8–28 points**. Each bot starts every leg with **24 capacity units**.
- On every order both bots see the order size, the ceiling and their own
  remaining capacity, then submit one hidden integer bid — or pass.
- A bid is valid only if it is **above cost** (3 points per capacity unit),
  **not above the ceiling**, and the bot has enough capacity left.
- The **lowest valid bid wins**; equal bids go to the fixed seat priority
  (seat 0). The winner spends the capacity and earns `bid − cost`.
- Higher total score across both legs wins the duel; equal totals draw.

## Screens

1. **Arena / live duel** — choose bot A, bot B and a seed; play order by
   order with both bids, the winner, capacity and running score visible.
   Play, pause, step forward/back, scrub the progress slider, change speed,
   click any order in the queue or the move-by-move log.
2. **Replay** — open any finished duel from its seed and step through every
   order, with a plain-language explanation of why each order was won or
   lost. The seed and a short hash of the duel log are shown on screen.
3. **Leaderboard** — round-robin of all seven built-in bots over 20 fixed
   seeds (each duel includes both seat orders): wins, draws, losses, league
   points (3 per win, 1 per draw) and average score, plus pair results.
4. **Version comparison** — run bot version X and version Y against the same
   three opponents on the same 10 seeds; see the score difference and the
   list of orders where the result changed.
5. **Developer** — the bot interface, how to add a bot, and JSON
   export/import of a full duel log (hash re-verified on import).

## Built-in bots

All deterministic, shipped with the app:

| Bot | Behaviour |
|---|---|
| **Sprint** | Bids barely above cost to win volume. |
| **Sprint v2** | Sprint, but skips thin orders late to save capacity. |
| **Marge** | Bids for margin; only plays when profit is real. |
| **Marge v2** | Lower margin threshold, sharper undercutting. |
| **Taktik** | Adapts to remaining capacity vs. orders left. |
| **Taktik v2** | Taktik plus endgame capacity dumping and seat awareness. |
| **Zufall-fix** | Seeded pseudo-random bids — chaotic, perfectly reproducible. |

## Bot interface

A bot is a plain JavaScript function: visible state in, integer bid (or
`null` to pass) out.

```js
function myBot(state) {
  const cost = 3 * state.order.size;            // 3 points per capacity unit
  if (state.capacity < state.order.size) return null;
  const margin = state.order.ceiling - cost;
  if (margin <= 1) return null;
  return cost + Math.max(1, Math.floor(margin / 2));
}

// state = {
//   order: { index, size, ceiling },
//   capacity,     // your remaining capacity units
//   score,        // your running score this leg
//   ordersLeft,   // orders after this one
//   seat,         // 0 or 1 (seat 0 wins ties)
//   leg,          // 0 = first leg, 1 = seats swapped
//   random        // seeded () => [0,1), deterministic
// }
```

## Add your own bot

Add one entry to the `BOTS` registry in `game/index.html`:

```js
{ id: "mybot", name: "MyBot", desc: "What it does.", color: "#ffb020", bid: myBot }
```

It immediately appears in the Arena, Replay, Leaderboard (if you add its id
to `LEAGUE_BOTS`) and Version Comparison. Keep it deterministic — use
`state.random()`, never `Math.random()` or the clock — or replays will not
reproduce.

## Determinism

The same seed and the same two bots always produce exactly the same duel log.
Orders, bot randomness and tie-breaking are all derived from the seed; the
replay screen shows the seed and a 16-hex-digit hash of the full log so any
duel can be verified at a glance. Exported JSON logs carry the same hash and
are re-verified on import.

## Repository layout / build

```
game/index.html   the app (single file, no dependencies)
main.ts           Node 22 builder: copies game/ and screenshots/ to /output and writes
                 dossier.json there with buildDossier from vendor/makefun-game.ts
vendor/          make.fun game library, vendored byte for byte from the kit starter
screenshots/      1 live duel · 2 replay · 3 leaderboard · 4 version comparison (PNG)
README.md         this file
LICENSE           MIT
```

Run the builder with `MAKEFUN_OUTPUT_DIR=out node main.ts` outside the
grader (it writes to `/output` there). The dossier is written by the
vendored `buildDossier`, exactly as the gate rebuilds it.

## License

MIT — see `LICENSE`.
