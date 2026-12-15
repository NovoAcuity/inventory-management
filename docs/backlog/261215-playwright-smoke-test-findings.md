---
date: 2026-12-15
source: Playwright MCP click-through of all six nav tabs (localhost:3000, API localhost:8001)
base_commit: 5d17bf1
status: open
items: [BL-001, BL-002, BL-003, BL-004, BL-005, BL-006, BL-007]
---

# Playwright smoke-test findings

All six tabs (Overview, Inventory, Orders, Finance, Demand Forecast,
Reports) loaded and rendered data. Four defects surfaced during the run
(BL-001 to BL-004). Three more items (BL-005 to BL-007) record scanner
warnings accepted before the PR push; see "Accepted scanner warnings".
Line numbers are as of `base_commit`; re-check before editing.

## How to reproduce all four

```bash
cd server && uv run python main.py      # API on 8001
cd client && npm run dev                # UI on 3000
```

Then open <http://localhost:3000>, read the browser console, and visit each
tab. Overview triggers BL-003 and BL-004; Demand Forecast shows BL-001;
Reports triggers BL-002.

## BL-001 Double plus sign on Demand Forecast trend cards

- **Status:** open
- **Likelihood:** Certain. All three rising products show it.
- **Impact:** Cosmetic. Every visitor to the tab sees `++50.0%`; the table
  below the cards is correct.
- **Where:** `client/src/views/Demand.vue:23` prefixes a literal `+`, and
  `getChangePercent` at `client/src/views/Demand.vue:173` already returns
  `+N` for positive values.
- **Fix:** drop the literal `+` on line 23. Lines 42, 61 and 95 already
  call `getChangePercent` without a prefix.
- **Done when:** the Increasing Demand card reads `+50.0%`,
  `+20.0%`, `+18.8%`, and the Stable and table values are unchanged.

## BL-002 Reports page floods the console with debug logs

- **Status:** open
- **Likelihood:** Certain. About 90 messages on one visit.
- **Impact:** Not visible to users. Buries real errors when debugging.
- **Where:** 13 `console.log` calls in `client/src/views/Reports.vue`,
  lines 145 to 256. The per-call ones in the number formatter (215), the
  month formatter (243) and the bar-height helper (256) fire once per
  value per render.
- **Fix:** remove the debug logs. Keep the error path at line 172 but move
  it to `console.error`.
- **Done when:** opening Reports logs nothing on success.

## BL-003 Task list request fails on every page load

- **Status:** open
- **Likelihood:** Certain. `GET /api/tasks` returns 404 on first load.
- **Impact:** The app shell loads tasks on mount
  (`client/src/App.vue:89`, `:149`) and gets nothing, so the tasks popup
  only shows the mock tasks merged in at `client/src/App.vue:85`. Create,
  delete and toggle calls in `client/src/api.js:77` to `:93` hit the same
  missing route.
- **Where:** `server/main.py` defines no `/api/tasks` route.
- **Fix:** decide first whether tasks are in scope. If yes, add list,
  create, delete and toggle routes with a Pydantic model and seed data in
  `server/data/`, plus tests in `tests/backend/` via the backend-api-test
  skill. If no, remove the calls from `api.js` and `App.vue`.
- **Done when:** no 404 for `/api/tasks` in the network log on page load.

## BL-004 Purchase order popup is missing

- **Status:** open
- **Likelihood:** Highly likely to break "Create PO". The component warning
  fires on every Overview load; the button itself was not clicked.
- **Impact:** "Create PO" and "View PO" on the shortages table probably do
  nothing.
- **Where:** `client/src/views/Dashboard.vue:289` renders
  `PurchaseOrderModal`, but it is neither imported nor registered
  (`client/src/views/Dashboard.vue:305` to `:313`). No file of that name
  exists on any branch. `client/src/api.js:97` and `:103` call
  `/api/purchase-orders`, which `server/main.py` does not define, although
  `server/data/purchase_orders.json` exists.
- **Related:** the backend sends `has_purchase_order`
  (`server/main.py:102`, `:178`), while the frontend reads and writes
  `purchase_order_id` (`client/src/views/Dashboard.vue:213`, `:669`).
- **Fix:** build the popup component (vue-expert subagent), add the two
  purchase-order routes, and settle on one field name.
- **Done when:** no component warning on Overview; clicking "Create PO"
  opens the popup and the new order shows as linked on the shortage row.

## Accepted scanner warnings

The first full Semgrep scan before the PR push flagged four warnings that
predate this branch. The operator ruled on 2026-12-15 to accept them for
now: each carries an inline `nosemgrep` marker with a reason, and each is
tracked below. Remove the marker when the item is done.

## BL-005 No install delay for new package versions

- **Status:** open (accepted for now)
- **Likelihood:** Occasional. Needs a malicious or broken release to land
  within days of an install.
- **Impact:** A fresh install could pull a just-published bad package.
- **Where:** `client/.npmrc` (rule
  `npm-missing-minimum-release-age`) and the `[tool.uv]` table in
  `server/pyproject.toml` (rule `uv-missing-dependency-cooldown`).
- **Fix:** add `min-release-age = 7` to `client/.npmrc` and
  `exclude-newer = "7 days"` under `[tool.uv]`. Check that the installed
  npm and uv versions support both settings first.
- **Done when:** both markers are removed and the scan stays clean.

## BL-006 Server accepts calls from any website

- **Status:** open (accepted for now)
- **Likelihood:** Contrived for the local demo. It needs a website written
  to target this demo's port, visited while the demo runs.
- **Impact:** Such a site could read the demo's mock data. Grows serious
  only if the app adds login or real data, or deploys publicly.
- **Where:** `allow_origins=["*"]` in the CORS middleware in
  `server/main.py` (rule `wildcard-cors`).
- **Fix:** allow only `http://localhost:3000`, read from an environment
  variable so a deployment can set its own.
- **Done when:** the marker is removed and the UI still loads data.

## BL-007 Translation lookup flagged as object tampering

- **Status:** open (false positive, accepted)
- **Likelihood:** Contrived. The lookup in
  `client/src/composables/useI18n.js` only reads from the bundled
  translation tables and never writes to an object, so no prototype can be
  altered.
- **Impact:** None today.
- **Where:** the two lookup loops in `t()` (rule
  `prototype-pollution-loop`).
- **Fix:** none needed. Revisit only if the lookup ever assigns into an
  object built from user input.
- **Done when:** the lookup changes, or the rule stops flagging it.
