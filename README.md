# brains

Trained strategy tables for Libre Poker — versioned, immutable artifacts
served over gh-pages. The play pages fetch brains from here; the site
repo stays lean and its history clean.

## The rules of this repo

- **Files are immutable.** A brain is published once under a versioned
  name (`strategy-<game>-<variant>-vN.json`) and never edited. Pages
  point at a new filename when a new brain ships — same philosophy as
  the site's `app.js?v=N` cache stamp.
- **Nothing ships without a duel.** Every table here was measured in the
  wardroom (`ab-nl.js`) against its predecessor before publication; the
  README of each version records the result.
- gh-pages serves these with `access-control-allow-origin: *` and gzip,
  so any page can fetch them cross-origin at roughly 1/6 the listed size.

## Table contract

A brain is a JSON document:

- `table` — infoset key → action probability row (the game's abstract
  action set at that node, in order).
- `edges` — equity bucket edges for the abstraction.
- `abstraction` — abstraction id (e.g. `hunl-ehs2-3size-v0`); a page
  must refuse a table whose abstraction it does not speak.
- `fallback` — play policy at infosets not in the table. `"call"` means
  check/call — never play uniform at unknown nodes; uniform folds free
  hands and spews all-ins, and costs ~23 bb/100 (measured).
- `iterations`, `infosets`, `pruned` — provenance.

## Published brains

### strategy-nl-slim5k-v1.json — HUNL, 46.7MB

Heads-up no-limit hold'em, abstraction `hunl-ehs2-3size-v0`
(SB=1 BB=2 STACK=200, actions fold/check-call/half-pot/pot/all-in,
raise caps 4/2/2/2 per street).

- Trained to **49,800,000 CFR iterations** (parallel burst-merge,
  4 workers × 250k × 48 overnight 2026-08-21).
- Pruned from the 502MB state by `prune-nl.js`: kept 1,255,611 infosets
  (visit mass ≥ 5,000 · 95.18% of total), actions under 2% zeroed,
  probabilities at 3 decimals, `fallback: "call"`.
- Measured (40,000-hand duels, wardroom abstract game):
  - **+248.3 bb/100** vs the previously deployed 1.8M-iter table
  - **+40.1 bb/100** vs its own unpruned 147MB source — pruning the
    noise rows and tail actions made it *stronger* (purification)
  - +27.3 bb/100 vs the 20k-cutoff slim variant (19MB) — the extra
    744k rows carry real strategy
