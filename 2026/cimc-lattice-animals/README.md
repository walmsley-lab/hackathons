# CIMC Lattice Animals

**Event:** September 25, 2026  
**Challenge:** Coordinate units to form lattice shapes, sometimes relying on cells supplied by competing players.

This is a curated public snapshot of the event-day formation strategy, based on commit `af1be9560377fdb10f395fb970b39c56a9c1ea64` (2026-09-25 23:29:44 UTC). Original strategy and evidence files are byte-for-byte copies; see [source manifest](SOURCE_MANIFEST.json). The README and package scripts were adapted for this standalone public archive on December 23, 2026.

## Implementation

- Enumerate translated target shapes and assign distinct owned units.
- Retain completed formations, route around occupied cells, and replan each turn.
- Estimate how likely foreign cells are to remain occupied based on remaining turns and colour. This is a fitted heuristic, not proof of opponent intention.
- Record local decisions and analyze replay outcomes without assuming hidden opponent ownership.

The organizer's [LACK contest kit](https://github.com/cimcai/LACK) is a separate dependency; the engine and reference bots are not vendored here.

## Run locally

Requires Node.js 24 or newer; no npm dependencies.

```sh
npm test
# Replay the preserved local benchmark analysis (no connection to the game server)
npm run analyze -- --runs evidence/local-2026-09-25/replays \
  --traces evidence/local-2026-09-25/traces --me plan

# Optional: run a fresh offline benchmark using the organizer's kit.
# Use a disposable checkout: install/benchmark replaces its player.js.
git clone https://github.com/cimcai/LACK.git ../LACK
node scripts/benchmark.mjs ../LACK 5 --vs random --record
```

If the historical reference strategies remain available from the organizer, `npm run fetch:opponents` caches them locally; then `npm run bench:arena` and `npm run bench:clash` run against those bots. Changes to the upstream kit or reference bots may affect reproduction. These commands are examples, not verified compatibility with today's upstream kit.

## Event-day local evidence

The preserved [local evidence](evidence/) contains 12 games (six each against hive and greedy), 183 completed rounds, and a checksum manifest. The archive analysis reports 84.2% matched surviving units for our planner, 59.7% for hive and 42.6% for greedy in their respective games. This is a local bot benchmark, not a tournament ranking or live arena result. The timestamps do not establish one-to-one trace/replay pairings; the local traces lack a finish event.

During public-archive preparation, all 20 included unit tests passed, all 24 compressed evidence files matched their original manifest SHA-256 values, and offline analysis reproduced the event-day aggregate. The upstream live client was not connected or tested.

## Publication boundary

This selection excludes live-account/session tooling, service configuration, lockfiles, raw arena logs, raw historical arena traces, competitor identity analysis, and any private follow-up work. The local benchmark traces contain simulated units and reference bots. The public copy retains the fitted aggregate persistence table used by the event-day planner, without the raw games used to fit it. No new experiments or tournament outcomes are implied.
