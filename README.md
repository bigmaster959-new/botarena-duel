# BotArena — a replayable duel arena for autonomous bots

[![make.fun](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![rank](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/bigmaster959-new/botarena-duel/rank.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![reward](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/bigmaster959-new/botarena-duel/reward.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)

A complete, offline browser app: two bot strategies bid sealed on
30 delivery orders (size 1–5, ceiling 8–28, cost 3/unit, capacity 24
each). A bid is valid only above cost, at most the ceiling, with
capacity to spare; the lowest valid bid wins, ties go to fixed
seat-A priority, and the winner earns bid minus cost. The same order
sequence is played twice with seats swapped and fresh capacity; the
higher total wins, equal totals draw. No valid bid: nobody gets it.

## Open it

Serve `game/` with any static server and open it in desktop Chrome
(no build step, no network requests):

```sh
python3 -m http.server -d game 8080   # then http://localhost:8080
```

Entry program: `MAKEFUN_OUTPUT_DIR=out node main.ts` copies `game/`
and `screenshots/` to the output and writes `dossier.json`.

## Screens

Arena (pick bots + seed, play/pause/step/scrub, bids, winner,
capacity and running score), Replay (recomputed from the seed,
step all 60 orders with why each was won/lost, seed + log hash in
large type), Leaderboard (round-robin, both seat orders, W/D/L,
3/1/0 league points, average score), Version comparison (X vs Y
against the same three opponents on the same seeds, difference and
every order whose winner changed), Developer (interface, JSON
export/import with hash verification).

Determinism: same seed + same bots always produce the same log;
the seed and short log hash are shown on Arena and Replay.

Built-in bots: Sprint (low, volume), Marge (margin), Taktik
(capacity-aware), Zufall-fix (seeded pseudo-random), plus Marge-v2
for version comparison. All deterministic.

## Bot interface / add a bot

A bot is `bid(state) -> integer | null` (null = pass), where
`state = {order:{n,size,ceiling}, capacity, score, ordersLeft,
seat, seed, rng}`. Add an entry to `BOTS` in `game/index.html`
(`{desc, bid}`) and it appears in every picker; add its name to
`BOT_NAMES` to put it in the league.

Referral code: `3y5654gr`
