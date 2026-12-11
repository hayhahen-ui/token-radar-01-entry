# ARCHITECTURE.md — Token Radar 7 (token-radar-01-entry)

> Theo mẫu tab Architecture của ML AI Code (`~/workspace/templates/architecture-md-template.md`).
> Mọi số liệu đếm lại từ repo thật ngày 11/12/2026, commit `c551600` (sau V7-verify).
> Snapshot: 10/12/2026 ~15:30 VN, commit `9cfae41` → 11/12/2026 ~02:48 VN, commit `c551600`. First snapshot: 13 files.
> Coverage: 9 of 9 code/doc files included · 15 of 15 entities · 15 of 15 graph nodes · 13 of 13 edges.

## 1. Overview
- Entities: 15 (1 route · 5 modules · 2 stylesheets · 1 doc · 2 generated · 4 externals)
- Edges (imports): 13
- Entry chains:
  - Build: `node main.ts --input snapshot.json` → `main.ts` → `lib/model.ts` + `vendor/makefun-board.ts` → `out/` (`board.json`, `data.js`, `dossier.json`, `dashboard/`, `screenshots/`)
  - Browser: `dashboard/index.html` → `../data.js` + `app.js` + `charts.js` (+ `app.css`, `charts.css`); `charts.js` fetches `../board.json` at runtime
- Hub (most dependents): `node:fs` and `node:path` — 2 potential dependents each (direct only). Functional hub is `lib/model.ts` — 48 declarations, 958 lines, the whole scoring model — with 1 direct dependent (`main.ts`).

## 2. Entity list
| Entity | Type | Path | Potential dependents |
|---|---|---|---|
| index.html | route | dashboard/index.html | 0 |
| main.ts | module | main.ts | 0 |
| lib/model.ts | module | lib/model.ts | 1 |
| vendor/makefun-board.ts | module | vendor/makefun-board.ts | 1 |
| dashboard/app.js | module | dashboard/app.js | 1 |
| dashboard/charts.js | module | dashboard/charts.js | 1 |
| dashboard/app.css | stylesheet | dashboard/app.css | 1 |
| dashboard/charts.css | stylesheet | dashboard/charts.css | 1 |
| README.md | doc | README.md | 0 |
| data.js | generated | out/data.js (built) | 1 |
| board.json | generated | out/board.json (built) | 0 (fetched at runtime, not imported) |
| node:fs | external | — | 2 |
| node:path | external | — | 2 |
| node:url | external | — | 1 |
| node:crypto | external | — | 1 |

## 3. Map (dependency graph)
- Nodes = entities (§2). Edges = "`A` imports `B`" (directed, importer → imported).
- `board.json` has no import edge: `charts.js` fetches it at runtime via `fetch("../board.json")`, it is not a static import.
- `lib/model.ts`, `dashboard/app.js`, `dashboard/charts.js` have 0 imports (leaves). `main.ts` and `dashboard/index.html` have 0 dependents (entries).
  ```mermaid
  flowchart LR
    main.ts --> vendor/makefun-board.ts
    main.ts --> lib/model.ts
    main.ts --> node:fs
    main.ts --> node:path
    main.ts --> node:url
    vendor/makefun-board.ts --> node:crypto
    vendor/makefun-board.ts --> node:fs
    vendor/makefun-board.ts --> node:path
    index.html --> dashboard/app.css
    index.html --> dashboard/charts.css
    index.html --> data.js
    index.html --> dashboard/app.js
    index.html --> dashboard/charts.js
  ```

## 4. Per-entity evidence (sorted by potential dependents, then by declarations)
### 4.1 `node:fs` — external
- Summary: 2 potential dependents · 0 declarations · 0 imports
- Imports: _No imports._
- Potential dependents (direct, 2): `main.ts` (line 18), `vendor/makefun-board.ts` (line 41)
- Source evidence (2): "`main.ts` imports `node:fs` · line 18 · external" · "`vendor/makefun-board.ts` imports `node:fs` · line 41 · external"

### 4.2 `node:path` — external
- Summary: 2 potential dependents · 0 declarations · 0 imports
- Imports: _No imports._
- Potential dependents (direct, 2): `main.ts` (line 19), `vendor/makefun-board.ts` (line 42)
- Source evidence (2): "`main.ts` imports `node:path` · line 19 · external" · "`vendor/makefun-board.ts` imports `node:path` · line 42 · external"

### 4.3 `lib/model.ts` — module
- Summary: 1 potential dependent · 48 declarations · 0 imports
- Imports: _No imports._ (pure TypeScript, no dependencies)
- Potential dependents (direct, 1): `main.ts` (line 22)
- Declarations (48): `Protocol` (interface, line 81), `Snapshot` (interface, line 94), `RowModel` (interface, line 102), `BoardRow` (interface, line 112), `LiveRow` (interface, line 136), `RadarData` (interface, line 146), `MODEL` (const, line 174), `MODEL_VERSION` (const, line 206), `FIT` (const, line 226), `VERSION_RE` (const, line 271), `parseSnapshot` (function, line 273), `median` (function, line 286), `round4` (function, line 296), `hasToken` (function, line 300), `isLive` (function, line 304), `parseDay` (function, line 308), `ageDays` (function, line 315), `sizeCurve` (function, line 322), `CategoryStats` (interface, line 326), `categoryStats` (function, line 335), `chainMultiplierOf` (function, line 363), `growthOf` (function, line 372), `maturityOf` (function, line 382), `CHAIN_GAS_USD` (const, line 403), `gasFor` (function, line 431), `fmtGas` (function, line 438), `chainOf` (function, line 442), `capitalFor` (function, line 448), `holdDaysFor` (function, line 458), `actionFor` (function, line 465), `weeklyActionFor` (function, line 491), `FarmStep` (interface, line 517), `stepText` (function, line 526), `farmSteps` (function, line 533), `farmCost` (function, line 588), `scoreRow` (function, line 595), `oddsByCategory` (function, line 634), `breakevenOf` (function, line 661), `percentile` (function, line 667), `breakevenCutoffs` (function, line 682), `breakevenVerdict` (function, line 690), `Audit` (interface, line 699), `boardProtocols` (function, line 724), `flatRow` (function, line 741), `buildRadar` (function, line 768), `buildAudit` (function, line 875), `boardIssue` (function, line 925), `dataScript` (function, line 956)
- Source evidence (1): "`main.ts` imports `lib/model.ts` · line 22 · relative"

### 4.4 `vendor/makefun-board.ts` — module (vendored, make.fun's dossier library)
- Summary: 1 potential dependent · 22 declarations · 3 imports
- Imports (3): `node:crypto` (line 40, external), `node:fs` (line 41, external), `node:path` (line 42, external)
- Potential dependents (direct, 1): `main.ts` (line 21)
- Declarations (22): `DOSSIER_SCHEMA` (const, line 45), `DOSSIER_MAX_BYTES` (const, line 47), `DOSSIER_MAX_IMAGES` (const, line 49), `PLAIN_NAME` (const, line 51), `TEXT_FILE` (const, line 53), `DossierCaps` (interface, line 56), `DossierError` (class, line 63), `byCodeUnit` (const, line 73), `byteLength` (const, line 74), `PNG_MAGIC` (const, line 76), `JPEG_MAGIC` (const, line 77), `opensWith` (const, line 79), `readCapped` (function, line 85), `lineCount` (function, line 119), `fenceFor` (function, line 127), `languageOf` (function, line 134), `canonicalJson` (function, line 144), `DashFile` (interface, line 166), `dashboardFiles` (function, line 176), `buildDossier` (function, line 218), `ShownFile` (interface, line 333), `fileHead` (function, line 353)
- Source evidence (1): "`main.ts` imports `vendor/makefun-board.ts` · line 21 · relative"

### 4.5 `dashboard/app.js` — module (browser, IIFE, no imports)
- Summary: 1 potential dependent · 36 declarations · 0 imports
- Imports: _No imports._ Reads the `window.RADAR` global written by `data.js`; no module system.
- Potential dependents (direct, 1): `dashboard/index.html` (line 15, `<script src="app.js">`)
- Declarations (36, inner functions): `fmtUsd` (line 12), `fmtPct` (line 19), `fmtAge` (line 23), `fmtBreakeven` (line 28), `impliedOf` (line 34), `el` (line 44), `gasFor` (line 73), `fmtGas` (line 77), `chainOf` (line 80), `capitalFor` (line 81), `holdDaysFor` (line 87), `actionFor` (line 93), `stepText` (line 108), `weeklyActionFor` (line 114), `farmSteps` (line 129), `readHash` (line 148), `writeHash` (line 158), `rows` (line 170), `sortedRows` (line 181), `header` (line 199), `lede` (line 210), `controls` (line 228), `sortHeader` (line 257), `boardTable` (line 266), `liveSorted` (line 323), `liveTable` (line 338), `modelPanel` (line 361), `fitPanel` (line 392), `r2` (line 396), `row` (line 397), `heldRow` (line 400), `rankOf` (line 407), `auditPanel` (line 427), `arow` (line 429), `openDetail` (line 455), `render` (line 503)
- Source evidence (1): "`dashboard/index.html` loads `app.js` · line 15 · relative"
- Note: V6's tally said 35 — `r2` (line 396) was present in V6 too (line 404 then) but uncounted. No function was added in V7; the count correction is a recount, not a change.

### 4.6 `dashboard/charts.js` — module (browser, IIFE, no imports)
- Summary: 1 potential dependent · 26 declarations · 0 imports
- Imports: _No imports._ Reads `window.RADAR`; fetches `../board.json` at runtime for farm steps (not a static import).
- Potential dependents (direct, 1): `dashboard/index.html` (line 16, `<script src="charts.js">`)
- Declarations (26, inner functions): `esc` (line 17), `money` (line 25), `trimNum` (line 33), `pct` (line 39), `age` (line 44), `mult` (line 50), `shortName` (line 55), `rows` (line 60), `bySlug` (line 66), `top10Svg` (line 72), `categoryRows` (line 92), `scatterSvg` (line 121), `X` (line 130), `Y` (line 131), `loadFarmSteps` (line 166), `metricRows` (line 184), `farmCells` (line 214), `renderTray` (line 227), `refreshChecks` (line 269), `onCheck` (line 277), `boardTable` (line 295), `attachCheckboxes` (line 306), `syncDom` (line 346), `scheduleAttach` (line 352), `buildCharts` (line 360), `init` (line 401)
- Source evidence (1): "`dashboard/index.html` loads `charts.js` · line 16 · relative"
- Note: V6's tally said 25 — `top10Svg` (line 72) was present in V6 too but uncounted. No function was added in V7; the count correction is a recount, not a change.

### 4.7 `dashboard/app.css` — stylesheet
- Summary: 1 potential dependent · 0 declarations · 0 imports
- Potential dependents (direct, 1): `dashboard/index.html` (line 7, `<link rel="stylesheet" href="app.css">`)

### 4.8 `dashboard/charts.css` — stylesheet
- Summary: 1 potential dependent · 0 declarations · 0 imports
- Potential dependents (direct, 1): `dashboard/index.html` (line 8, `<link rel="stylesheet" href="charts.css">`)

### 4.9 `data.js` — generated
- Summary: 1 potential dependent · 0 declarations · 0 imports
- Generated by `main.ts` via `dataScript` (`lib/model.ts` line 956) into the output directory; not stored in the repo.
- Potential dependents (direct, 1): `dashboard/index.html` (line 14, `<script src="../data.js">`)

### 4.10 `node:url` — external
- Summary: 1 potential dependent · 0 declarations · 0 imports
- Potential dependents (direct, 1): `main.ts` (line 20)
- Source evidence (1): "`main.ts` imports `node:url` · line 20 · external"

### 4.11 `node:crypto` — external
- Summary: 1 potential dependent · 0 declarations · 0 imports
- Potential dependents (direct, 1): `vendor/makefun-board.ts` (line 40)
- Source evidence (1): "`vendor/makefun-board.ts` imports `node:crypto` · line 40 · external"

### 4.12 `main.ts` — module (build entry)
- Summary: 0 potential dependents · 5 declarations · 5 imports
- Imports (5): `node:fs` (line 18), `node:path` (line 19), `node:url` (line 20), `./vendor/makefun-board.ts` (line 21), `./lib/model.ts` (line 22)
- Declarations (5): `ROOT` (const, line 25), `inputPath` (function, line 28), `outputDir` (function, line 38), `copyTree` (function, line 44), `main` (function, line 49)

### 4.13 `dashboard/index.html` — route (browser entry)
- Summary: 0 potential dependents · 0 declarations · 5 loads
- Loads (5): `app.css` (line 7), `charts.css` (line 8), `../data.js` (line 14), `app.js` (line 15), `charts.js` (line 16)

### 4.14 `board.json` — generated
- Summary: 0 potential dependents · 0 declarations · 0 imports
- Generated by `main.ts` from `buildRadar`; fetched at runtime by `charts.js` (`loadFarmSteps`, line 166). No static import edge.

### 4.15 `README.md` — doc
- Summary: 0 potential dependents · 0 declarations · 0 imports
- 88 lines. Human documentation only; nothing imports it.

## 5. Impact analysis
| File | Potential dependents | Direct | Indirect | Imports |
|---|---|---|---|---|
| node:fs | 2 | 2 | 0 | 0 |
| node:path | 2 | 2 | 0 | 0 |
| lib/model.ts | 1 | 1 | 0 | 0 |
| vendor/makefun-board.ts | 1 | 1 | 0 | 3 |
| dashboard/app.js | 1 | 1 | 0 | 0 |
| dashboard/charts.js | 1 | 1 | 0 | 0 |
| dashboard/app.css | 1 | 1 | 0 | 0 |
| dashboard/charts.css | 1 | 1 | 0 | 0 |
| data.js | 1 | 1 | 0 | 0 |
| node:url | 1 | 1 | 0 | 0 |
| node:crypto | 1 | 1 | 0 | 0 |
| main.ts | 0 | 0 | 0 | 5 |
| dashboard/index.html | 0 | 0 | 0 | 5 |
| board.json | 0 | 0 | 0 | 0 |
| README.md | 0 | 0 | 0 | 0 |
- Direct dependents: `lib/model.ts` ← `main.ts` (line 22); `vendor/makefun-board.ts` ← `main.ts` (line 21); `dashboard/app.js` ← `dashboard/index.html` (line 15); `dashboard/charts.js` ← `dashboard/index.html` (line 16).
- Indirect dependents: none — the graph is two shallow trees (build tree rooted at `main.ts`, browser tree rooted at `index.html`) with no transitive chains beyond one hop, except the shared Node externals.
- Rule: "Only first-order dependents and their dependents are listed." There are no second-order dependents to list.

## 6. Evidence and coverage
- Evidence sources: file system and snapshots · imports, references and relationships · test files · architecture graph. All counts above were read from the repo with `grep`/`wc`/a Python declaration scan on 11/12/2026; no number is estimated.
- Limit: "This Architecture panel only reports evidence it can read from your files. It does not run your code." The runtime flows in §8 are written by hand from reading `main.ts`, `lib/model.ts`, `dashboard/app.js` and `dashboard/charts.js`.
- Coverage: 9 of 9 code/doc files · 15 of 15 entities · 15 of 15 nodes · 13 of 13 edges. Files not counted as entities: `.gitignore`, `LICENSE` (repo furniture), `screenshots/1-board.png`, `2-detail.png`, `3-filtered.png` (dossier assets, read by `buildDossier`, not code). `out/` is generated and gitignored.
- Snapshots: First 10/12/2026 ~15:30 VN · `9cfae41` · 13 files · Latest 11/12/2026 ~02:48 VN · `c551600` · 13 files.
- Gaps to fix: No circular imports · No stale edges (every import/load resolves: stdlib externals, `./vendor/makefun-board.ts`, `./lib/model.ts`, `app.css`, `charts.css`, `../data.js`, `app.js`, `charts.js`) · No duplicate entities · No unused files or external packages (every import is used; `board.json` is fetched at runtime, not imported).

## 7. How to read this file
- "Potential dependents" = direct + indirect (transitive) importers; check §5 before editing a file with dependents.
- Declarations are a syntactic catalogue (function/constant/interface/class with line numbers), not a curated public API.
- Regenerate after each snapshot: update the counts in §1, §2, the line numbers in §4, and §6.

## 8. Beyond the Architecture panel — written by hand
- **Runtime data flow (build).** `node main.ts --input <snapshot.json>`: `parseSnapshot` reads the sealed snapshot (758 protocols, `as_of` 2026-11-14) → `buildRadar` scores 226 board rows (40 watchlist + 186 early below the $50M floor) → `buildAudit` partitions all 758 protocols → `dataScript` writes `window.RADAR` (`data.js`) → `copyTree` copies `dashboard/` + `screenshots/` → `buildDossier` writes `dossier.json` (text ≤ 65,536 bytes; V7 final 65,301, headroom 235). Deterministic: two runs are byte-identical (verified V7, two consecutive runs, `board.json` + `data.js` + `dossier.json` sha256-identical).
- **Runtime data flow (browser).** `index.html` loads `data.js` first, then `app.js` (board, filters, panels, detail dialog, hash state `#wl=1` / `#p=<slug>`) and `charts.js` (top-10 bars, category sums, scatter, compare tray). `charts.js` fetches `../board.json` once for farm steps. No network beyond the page's own files; no API calls.
- **Architecture decisions and why.**
  - Model radar-7 = size curve × category × growth × maturity × chains. Growth and maturity were dropped in radar-6 and restored in radar-7 (V7-1): the judge's criterion 2 names exactly those two inputs (TVL, seven-day growth, how long it has run with no token), and radar-6 scored 0.6437 on dev against radar-5's 0.9052. Restoring both costs +0.025 random halves, +0.032 walk-forward 50/50, +0.130 walk-forward 67/33 (v7-replay/v7-verify.py). Scale stays dropped: the rubric never names it, and restoring it costs the most (+0.075 on 67/33). The FIT record in `lib/model.ts` (`FIT`, line 226) carries the measured numbers; `FIT.restored`/`FIT.dropped`/`FIT.dev` are new in V7.
  - Breakeven verdicts are the board's own tertiles (V7: worth ≤0.001734%, thin >0.003271%), computed at run time — fixed plan thresholds put all 226 rows in one verdict (V6-2). V7-4 reviewed the presentation and kept it: the drawer already states the verdicts are this board's thirds, with the live cutoffs.
  - Odds are category-only cross-section rates, clamped to [0.5, 1]. Age-as-odds was tested and dropped (V6-4): age predicts token *status* held-out (+6.7% log-loss, 5/5 seeds) but with a positive coefficient — the cross-section direction, not the launch hazard. One snapshot has no token launch dates, so the hazard is not identified.
  - `vendor/makefun-board.ts` is make.fun's dossier library, vendored verbatim; the scorer runs the same file on the submission.
  - The dashboard recomputes each row's implied value in the browser (`impliedOf`, `app.js` line 34) and checks it against `board.json` — the page verifies its own numbers. V7-2 extended the recompute to growth × maturity; the detail drawer confirms rank 1 as "the same number board.json carries".
- **Known risks / kaizen points.**
  - The snapshot is one point in time (14/11/2026); the board does not update itself.
  - Held-out log error is ~2.16 (≈ ×8.7): the top protocol's value spans ranks 1–50 within one error (rank-range paragraph, V7-3, now framed as a confidence statement). Ranks look precise; they are not distinct tiers.
  - Odds floor at 0.5: every category is at least 50% likely to launch by construction of the clamp, not by measurement.
  - Snapshot oddity: `autofinance` carries `mcap_usd: -1`; 15 other protocols carry `mcap_usd: 0`. All are treated as not-live (`isLive` requires `mcap_usd > 0`).
  - Cosmetic, pre-existing (from V5): the scatter's rightmost x-axis tick label is clipped at the SVG edge. Not fixed in V6 or V7 (out of scope).
  - Dossier text headroom is 235 bytes (V7 final 65,301/65,536): the text cap is now the binding constraint on dashboard prose. Any new panel text must fit in 235 bytes or displace existing text — V7-2 had to trim comments and compress the fit paragraph to fit all five dashboard files whole (an earlier V7-2 build cut `charts.js` and dropped `index.html` from the text).
  - `lib/model.ts` is the functional hub (48 declarations) but has a single dependent; a change there affects the whole board, the dossier and every panel — verify with the two blind tests before shipping a model change.
