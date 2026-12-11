# Token Radar 6 — pre-token protocols ranked by implied value

[![make.fun](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/hayhahen-ui/token-radar-01-entry/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard)
[![reward](https://make.fun/badge/token-radar-01/hayhahen-ui/token-radar-01-entry/reward.svg)](https://make.fun/bounty/token-radar-01)

An entry for the [make.fun bounty token-radar-01](https://make.fun/bounty/token-radar-01):
build the best token launch radar. The program reads the sealed DefiLlama
snapshot, scores every pre-token protocol with the radar-6 model, and writes a
ranked board, a dashboard and a dossier.

## The model (radar-6)

```
implied = round( size_curve(tvl_usd) x category x chains )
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
- **Chains** adds 0.04 per extra chain, up to 5 extra chains.

Growth, maturity and scale multipliers were dropped in radar-6: on two blind
held-out tests (random halves and walk-forward) the model without them beat
the model with them, so they were removed rather than kept as decoration.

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
with the full model breakdown (size curve x category x chains)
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
- `lib/model.ts` — the radar-6 model, the board builder and the farm plans
- `vendor/makefun-board.ts` — make.fun's dossier library (vendored)
- `dashboard/` — the static page (index.html, app.css, app.js, charts.css, charts.js)
- `screenshots/` — board, detail and filtered views of the dashboard

## License

MIT. See LICENSE.
