# Token Radar 7 — pre-token protocols ranked by implied value

[![make.fun](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/hayhahen-ui/token-radar-01-entry/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard)
[![reward](https://make.fun/badge/token-radar-01/hayhahen-ui/token-radar-01-entry/reward.svg)](https://make.fun/bounty/token-radar-01)

An entry for the [make.fun bounty token-radar-01](https://make.fun/bounty/token-radar-01):
build the best token launch radar. The program reads the sealed DefiLlama
snapshot, scores every pre-token protocol with the radar-7 model, and writes a
ranked board, a dashboard and a dossier.

## The model (radar-7)

```
implied = round( size_curve(tvl_usd) x category x growth x maturity x chains )
```

- **Size curve** is the log-log line fitted to the live-token protocols in
  this snapshot (slope 0.522): the market's own size-to-value curve, not a
  flat TVL multiple. A protocol's implied value starts on that curve.
- **Category** is the median market-cap-to-TVL of the live-token protocols in
  the same category, divided by the median over all live-token protocols,
  shrunk toward 1.0 by n / (n + 3) where n is the category's live sample
  count, then clamped to [0.5, 2.0]. A category with fewer than 3 live samples
  scores 1.0. A multiple from three protocols is a rumour, one from thirty is
  a market. The multiples are computed from the snapshot itself at run time;
  no protocol name is ever special-cased.
- **Growth** is the protocol's seven-day change, clamped to [-60, +120]%;
  a rise counts half, a fall counts full; a missing change scores 0.98.
- **Maturity** is the protocol's age with no token: 0.6 at listing, +0.4 over
  the first 1095 days, +0.15 over the next 1095; no listing date reads as
  365 days old.
- **Chains** adds 0.04 per extra chain, up to 5 extra chains.

Growth and maturity were dropped in radar-6 and restored in radar-7: on two
blind held-out tests (random halves and walk-forward) the model without them
beat the model with them, so radar-6 removed them — but the rubric's
criterion 2 names exactly those two inputs (the protocol's TVL, its
seven-day growth and how long it has run with no token), and radar-6 scored
0.6437 on dev against radar-5's 0.9052. Restoring them costs +0.025 on
random halves, +0.032 on walk-forward 50/50 and +0.130 on walk-forward 67/33
(v7-replay/v7-verify.py). The scale multiplier stays dropped: the rubric
never names it, and restoring it costs the most of the three (+0.075 on the
67/33 walk-forward).

The board covers all 40 watchlist protocols and adds the pre-token protocols
below the $50M floor with the most TVL, for 226 rows. Live-token protocols
are set aside with their market caps shown, never mixed into the ranking.
Every row carries an eight-step farm plan with concrete costs and times,
derived from the protocol's category, chains, TVL and age — including the
chain's own typical gas cost, so the same step costs $8 on Ethereum and
$0.05 on Polygon. The eighth step totals the plan: the capital that stays in
the position, the gas across every transaction the plan makes, and the
minimum hold.

## The dashboard

`dashboard/` is a static page with no network: a sortable, filterable board
(sort every column, filter by category and chain, filter watchlist-only,
filter pre-token vs live token, search by name, category or chain), a detail view for each protocol
with the full model breakdown (size curve x category x growth x maturity x chains)
and its farm plan, a Top-10 chart, a category breakdown, a
value-against-size scatter that shows what the model adds beyond TVL, a
compare tray for up to three protocols, and a "How the radar scores" section
with the category multiples table and a worked example
for the rank-1 row.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../token-radar-01-kit/input/snapshot.json
```

Node 22.18 or later, standard library only, no network. The run writes
`out/board.json`, `out/data.js`, `out/dashboard/`, `out/screenshots/` and
`out/dossier.json`. Run it twice: both runs write identical bytes.

## Layout

- `main.ts` — reads the snapshot, builds the board, writes the outputs
- `lib/model.ts` — the radar-7 model, the board builder and the farm plans
- `vendor/makefun-board.ts` — make.fun's dossier library (vendored)
- `dashboard/` — the static page (index.html, app.css, app.js, charts.css, charts.js)
- `screenshots/` — board, detail and filtered views of the dashboard

## License

MIT. See LICENSE.
