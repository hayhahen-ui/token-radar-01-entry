# ARCHITECTURE.md — Token Radar 6 (token-radar-01-entry)

> Theo mẫu tab Architecture của ML AI Code (`~/workspace/templates/architecture-md-template.md`).
> Mọi số liệu đếm lại từ repo thật ngày 10/12/2026, commit `9cfae41` (sau Wave 3 re-shoot).
> Snapshot: 10/12/2026 ~15:30 VN, commit `9cfae41`. First snapshot: 13 files.
> Coverage: 9 of 9 code/doc files included · 15 of 15 entities · 15 of 15 graph nodes · 13 of 13 edges.

## 1. Overview
- Entities: 15 (1 route · 5 modules · 2 stylesheets · 1 doc · 2 generated · 4 externals)
- Edges (imports): 13
- Entry chains:
  - Build: `node main.ts --input snapshot.json` → `main.ts` → `lib/model.ts` + `vendor/makefun-board.ts` → `out/` (`board.json`, `data.js`, `dossier.json`, `dashboard/`, `screenshots/`)
  - Browser: `dashboard/index.html` → `../data.js` + `app.js` + `charts.js` (+ `app.css`, `charts.css`); `charts.js` fetches `../board.json` at runtime
- Hub (most dependents): `node:fs` and `node:path` — 2 potential dependents each (direct only). Functional hub is `lib/model.ts` — 46 declarations, 867 lines, the whole scoring model — with 1 direct dependent (`main.ts`).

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
- Summary: 1 potential dependent · 46 declarations · 0 imports
- Imports: _No imports._ (pure TypeScript, no dependencies)
- Potential dependents (direct, 1): `main.ts` (line 22)
- Declarations (46): `Protocol` (interface, line 57), `Snapshot` (interface, line 70), `RowModel` (interface, line 78), `BoardRow` (interface, line 86), `LiveRow` (interface, line 110), `RadarData` (interface, line 120), `MODEL` (const, line 148), `MODEL_VERSION` (const, line 162), `FIT` (const, line 181), `VERSION_RE` (const, line 210), `parseSnapshot` (function, line 212), `median` (function, line 225), `round4` (function, line 235), `hasToken` (function, line 239), `isLive` (function, line 243), `parseDay` (function, line 247), `ageDays` (function, line 254), `sizeCurve` (function, line 261), `CategoryStats` (interface, line 265), `categoryStats` (function, line 274), `chainMultiplierOf` (function, line 302), `CHAIN_GAS_USD` (const, line 318), `gasFor` (function, line 346), `fmtGas` (function, line 353), `chainOf` (function, line 357), `capitalFor` (function, line 363), `holdDaysFor` (function, line 373), `actionFor` (function, line 380), `weeklyActionFor` (function, line 406), `FarmStep` (interface, line 432), `stepText` (function, line 441), `farmSteps` (function, line 448), `farmCost` (function, line 503), `scoreRow` (function, line 510), `oddsByCategory` (function, line 545), `breakevenOf` (function, line 572), `percentile` (function, line 578), `breakevenCutoffs` (function, line 593), `breakevenVerdict` (function, line 601), `Audit` (interface, line 610), `boardProtocols` (function, line 635), `flatRow` (function, line 652), `buildRadar` (function, line 677), `buildAudit` (function, line 784), `boardIssue` (function, line 834), `dataScript` (function, line 865)
- Source evidence (1): "`main.ts` imports `lib/model.ts` · line 22 · relative"

### 4.4 `vendor/makefun-board.ts` — module (vendored, make.fun's dossier library)
- Summary: 1 potential dependent · 22 declarations · 3 imports
- Imports (3): `node:crypto` (line 40, external), `node:fs` (line 41, external), `node:path` (line 42, external)
- Potential dependents (direct, 1): `main.ts` (line 21)
- Declarations (22): `DOSSIER_SCHEMA` (const, line 45), `DOSSIER_MAX_BYTES` (const, line 47), `DOSSIER_MAX_IMAGES` (const, line 49), `PLAIN_NAME` (const, line 51), `TEXT_FILE` (const, line 53), `DossierCaps` (interface, line 56), `DossierError` (class, line 63), `byCodeUnit` (const, line 73), `byteLength` (const, line 74), `PNG_MAGIC` (const, line 76), `JPEG_MAGIC` (const, line 77), `opensWith` (const, line 79), `readCapped` (function, line 85), `lineCount` (function, line 119), `fenceFor` (function, line 127), `languageOf` (function, line 134), `canonicalJson` (function, line 144), `DashFile` (interface, line 166), `dashboardFiles` (function, line 176), `buildDossier` (function, line 218), `ShownFile` (interface, line 333), `fileHead` (function, line 353)
- Source evidence (1): "`main.ts` imports `vendor/makefun-board.ts` · line 21 · relative"

### 4.5 `dashboard/app.js` — module (browser, IIFE, no imports)
- Summary: 1 potential dependent · 35 declarations · 0 imports
- Imports: _No imports._ Reads the `window.RADAR` global written by `data.js`; no module system.
- Potential dependents (direct, 1): `dashboard/index.html` (line 15, `<script src="app.js">`)
- Declarations (35, inner functions): `fmtUsd` (line 13), `fmtPct` (line 20), `fmtAge` (line 24), `fmtBreakeven` (line 31), `impliedOf` (line 41), `el` (line 47), `gasFor` (line 78), `fmtGas` (line 82), `chainOf` (line 85), `capitalFor` (line 86), `holdDaysFor` (line 92), `actionFor` (line 98), `stepText` (line 113), `weeklyActionFor` (line 119), `farmSteps` (line 134), `readHash` (line 153), `writeHash` (line 163), `rows` (line 175), `sortedRows` (line 186), `header` (line 204), `lede` (line 215), `controls` (line 233), `sortHeader` (line 262), `boardTable` (line 271), `liveSorted` (line 328), `liveTable` (line 343), `modelPanel` (line 366), `fitPanel` (line 400), `row` (line 405), `heldRow` (line 408), `rankOf` (line 415), `auditPanel` (line 437), `arow` (line 439), `openDetail` (line 465), `render` (line 511)
- Source evidence (1): "`dashboard/index.html` loads `app.js` · line 15 · relative"

### 4.6 `dashboard/charts.js` — module (browser, IIFE, no imports)
- Summary: 1 potential dependent · 25 declarations · 0 imports
- Imports: _No imports._ Reads `window.RADAR`; fetches `../board.json` at runtime for farm steps (not a static import).
- Potential dependents (direct, 1): `dashboard/index.html` (line 16, `<script src="charts.js">`)
- Declarations (25, inner functions): `esc` (line 17), `money` (line 25), `trimNum` (line 33), `pct` (line 39), `age` (line 44), `mult` (line 50), `shortName` (line 55), `rows` (line 60), `bySlug` (line 66), `categoryRows` (line 92), `scatterSvg` (line 121), `X` (line 130), `Y` (line 131), `loadFarmSteps` (line 169), `metricRows` (line 187), `farmCells` (line 215), `renderTray` (line 228), `refreshChecks` (line 270), `onCheck` (line 278), `boardTable` (line 296), `attachCheckboxes` (line 307), `syncDom` (line 347), `scheduleAttach` (line 353), `buildCharts` (line 361), `init` (line 402)
- Source evidence (1): "`dashboard/index.html` loads `charts.js` · line 16 · relative"

### 4.7 `dashboard/app.css` — stylesheet
- Summary: 1 potential dependent · 0 declarations · 0 imports
- Potential dependents (direct, 1): `dashboard/index.html` (line 7, `<link rel="stylesheet" href="app.css">`)

### 4.8 `dashboard/charts.css` — stylesheet
- Summary: 1 potential dependent · 0 declarations · 0 imports
- Potential dependents (direct, 1): `dashboard/index.html` (line 8, `<link rel="stylesheet" href="charts.css">`)

### 4.9 `data.js` — generated
- Summary: 1 potential dependent · 0 declarations · 0 imports
- Generated by `main.ts` via `dataScript` (`lib/model.ts` line 865) into the output directory; not stored in the repo.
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
- Generated by `main.ts` from `buildRadar`; fetched at runtime by `charts.js` (`loadFarmSteps`, line 169). No static import edge.

### 4.15 `README.md` — doc
- Summary: 0 potential dependents · 0 declarations · 0 imports
- 81 lines. Human documentation only; nothing imports it.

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
- Evidence sources: file system and snapshots · imports, references and relationships · test files · architecture graph. All counts above were read from the repo with `grep`/`wc` on 10/12/2026; no number is estimated.
- Limit: "This Architecture panel only reports evidence it can read from your files. It does not run your code." The runtime flows in §8 are written by hand from reading `main.ts`, `lib/model.ts`, `dashboard/app.js` and `dashboard/charts.js`.
- Coverage: 9 of 9 code/doc files · 15 of 15 entities · 15 of 15 nodes · 13 of 13 edges. Files not counted as entities: `.gitignore`, `LICENSE` (repo furniture), `screenshots/1-board.png`, `2-detail.png`, `3-filtered.png` (dossier assets, read by `buildDossier`, not code). `out/` is generated and gitignored.
- Snapshots: First 10/12/2026 ~15:30 VN · `9cfae41` · 13 files · No file changes since.
- Gaps to fix: No circular imports · No stale edges (every import/load resolves: stdlib externals, `./vendor/makefun-board.ts`, `./lib/model.ts`, `app.css`, `charts.css`, `../data.js`, `app.js`, `charts.js`) · No duplicate entities · No unused files or external packages (every import is used; `board.json` is fetched at runtime, not imported).

## 7. How to read this file
- "Potential dependents" = direct + indirect (transitive) importers; check §5 before editing a file with dependents.
- Declarations are a syntactic catalogue (function/constant/interface/class with line numbers), not a curated public API.
- Regenerate after each snapshot: update the counts in §1, §2, the line numbers in §4, and §6.

## 8. Beyond the Architecture panel — written by hand
- **Runtime data flow (build).** `node main.ts --input <snapshot.json>`: `parseSnapshot` reads the sealed snapshot (758 protocols, `as_of` 2026-11-14) → `buildRadar` scores 226 board rows (40 watchlist + 186 early below the $50M floor) → `buildAudit` partitions all 758 protocols → `dataScript` writes `window.RADAR` (`data.js`) → `copyTree` copies `dashboard/` + `screenshots/` → `buildDossier` writes `dossier.json` (text ≤ 65,536 bytes; V6 final 64,321). Deterministic: two runs are byte-identical (verified Wave 3, `/tmp/v6-final1` vs `/tmp/v6-final2`).
- **Runtime data flow (browser).** `index.html` loads `data.js` first, then `app.js` (board, filters, panels, detail dialog, hash state `#wl=1` / `#p=<slug>`) and `charts.js` (top-10 bars, category sums, scatter, compare tray). `charts.js` fetches `../board.json` once for farm steps. No network beyond the page's own files; no API calls.
- **Architecture decisions and why.**
  - Model radar-6 = size curve × category × chains. Growth, maturity and scale were dropped after they lost to their own absence on both held-out tests (random halves + walk-forward; V6-1). The FIT record in `lib/model.ts` (`FIT`, line 181) carries the measured numbers.
  - Breakeven verdicts are the board's own tertiles (worth ≤0.001325%, thin >0.002375%), computed at run time — fixed plan thresholds put all 226 rows in one verdict (V6-2).
  - Odds are category-only cross-section rates, clamped to [0.5, 1]. Age-as-odds was tested and dropped (V6-4): age predicts token *status* held-out (+6.7% log-loss, 5/5 seeds) but with a positive coefficient — the cross-section direction, not the launch hazard. One snapshot has no token launch dates, so the hazard is not identified.
  - `vendor/makefun-board.ts` is make.fun's dossier library, vendored verbatim; the scorer runs the same file on the submission.
  - The dashboard recomputes each row's implied value in the browser (`impliedOf`, `app.js` line 41) and checks it against `board.json` — the page verifies its own numbers.
- **Known risks / kaizen points.**
  - The snapshot is one point in time (14/11/2026); the board does not update itself.
  - Held-out log error is ~2.14 (≈ ×8.5): the top protocol's value spans ranks 1–55 within one error (rank-range paragraph, V6-5). Ranks look precise; they are not distinct tiers.
  - Odds floor at 0.5: every category is at least 50% likely to launch by construction of the clamp, not by measurement.
  - Snapshot oddity: `autofinance` carries `mcap_usd: -1`; 15 other protocols carry `mcap_usd: 0`. All are treated as not-live (`isLive` requires `mcap_usd > 0`).
  - Cosmetic, pre-existing (from V5): the scatter's rightmost x-axis tick label is clipped at the SVG edge. Not fixed in V6 (out of scope).
  - `lib/model.ts` is the functional hub (46 declarations) but has a single dependent; a change there affects the whole board, the dossier and every panel — verify with the two blind tests before shipping a model change.
