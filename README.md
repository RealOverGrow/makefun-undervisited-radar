# Undervisited Radar — Rank the Next Roblox Breakout

[![make.fun · u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/RealOverGrow/makefun-undervisited-radar/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/RealOverGrow/makefun-undervisited-radar/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

A make.fun bounty entry: an offline program that reads one JSON snapshot
of Roblox game records and writes a ranked shortlist of the games under
25,000 total visits most likely to pass 100,000 visits within the
following 30 days.

## How to run

Requires Node.js 22 or later. No dependencies, no network.

```sh
node main.ts <snapshot.in> <answer.out>
# or, the way the grader runs it (reads /input/<id>.in, writes /output/<id>.out):
node main.ts
# or via stdin/stdout:
node main.ts < snapshot.in
```

The answer is JSON: `{"ranked": ["g123", ...]}`, at most 10 ids, best
pick first. An empty list is a real answer — it is what a week where
nothing breaks out scores on.

## Ranking approach

A breakout needs daily visits to keep compounding for weeks, so the
signal is the **recent growth slope** — the log-linear slope of daily
visits over the last 7 days — not the slope over the whole 14 days. A
launch spike in the first days inflates the full-window slope of games
that then go flat, which is the single-spike trap: those games are
filtered out by scoring the recent slope only, and by penalising
slopes above 0.30 log/day (a late spike that fades).

Each game gets a hand-built additive score:

- **Established games** (10+ days of history): recent slope in the
  0.08–0.30 log/day band scores highest, split into sub-bands
  (0.20–0.30 best); steady series (low day-to-day log noise) score
  higher; last-3-day level of 500–2,000 visits/day scores highest
  (too low can never reach 100k in 30 days, too high usually already
  peaked); favorites-per-visit ≥ 0.07 and sessions ≥ 16 minutes add
  points as staying-power signals; age 15–60 days adds a point, and
  games older than 60 days are heavily penalised (none broke out in
  the practice data); an accelerating slope adds a point.
- **New launches** (fewer than 10 nonzero days) are mostly a lottery,
  so they rank below established growers: score from launch-day level
  (log of mean nonzero daily visits), favorites, session length, and a
  small bonus while still in the first 4 days of the launch ramp.

## Week type and list length

The week type is read off the platform itself: the median slope across
all games in the snapshot. Viral weeks drift up, normal weeks are flat,
quiet weeks drift down, and weeks where nothing breaks out drift down
hardest. The list length adapts to it, because a wrong pick dilutes the
score more when few games break out:

| platform drift | list length |
| --- | --- |
| < −0.008 (nothing-like) | 0 — any pick scores 0 there |
| −0.008 to 0.005 (quiet) | 2 |
| 0.005 to 0.025 (normal) | 5 |
| > 0.025 (viral) | 10 |

Two guards sit behind the drift gate. If several games look genuinely
strong (score ≥ 9), the program still emits them even on a
nothing-looking week, in case a hidden week drifts a little further.
And a score floor filters out weak candidates: established games need
≥ 5.0 (real candidates score 6.5 or better on the practice snapshots),
launches need ≥ 0.5.

Only games under 25,000 total visits are ever emitted. The output is
fully deterministic — no randomness, no clock, no environment — so two
runs write identical bytes.

## Test results

Against the kit's public examples with the kit's own checker
(`examples/reference/checker/pack/main.ts`), bar 0.4 on the practice
snapshots and 1.0 on the sponsor's example:

| case | kind | score | result |
| --- | --- | --- | --- |
| ex1 | sponsor's example | 1.0000 | pass (exactly `["g114"]`) |
| p01 | quiet | 0.6131 | pass |
| p02 | quiet | 0.6131 | pass |
| p03 | quiet | 0.4693 | pass |
| p04 | normal | 0.5531 | pass |
| p05 | normal | 0.5531 | pass |
| p06 | normal | 0.3109 | fail |
| p07 | viral | 0.6471 | pass |
| p08 | viral | 0.7273 | pass |
| p09 | viral | 0.5193 | pass |
| p10 | nothing broke out | 1.0000 | pass (empty list) |
| p11 | nothing broke out | 1.0000 | pass (empty list) |
| p12 | nothing broke out | 1.0000 | pass (empty list) |

12 of 13 pass. p06 is the known hard case: three of its seven
breakouts are new launches or games whose snapshot signals are weak,
and no signal in the snapshot separates them from look-alikes that did
not break out.

Synthetic snapshots built to probe the traps the brief names:

| snapshot | behaviour |
| --- | --- |
| quiet week (2 growers, rest flat) | exactly the 2 growers |
| viral week (12 growers) | 10 picks, all growers |
| nothing week (all flat/declining) | empty list |
| single-spike trap (10× one-day spikes, then flat) | only the real grower |
| launch week (fresh 3-day launches + 1 grower) | grower first |
| eligibility (identical growers at 25,000 vs 24,999 visits) | only the 24,999 one |

Runtime is ~0.2 s per snapshot including Node.js startup, against the
2 s per-case cap.

## Files

- `main.ts` — the whole program (Node.js 22, TypeScript, stdlib only)
- `LICENSE` — MIT
