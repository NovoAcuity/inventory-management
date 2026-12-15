---
name: saas-ui-redesign
description: Redesign this Vue 3 inventory app's UI into a modern SaaS-style interface - a fixed vertical sidebar navigation on the left in place of the top nav bar, a design-token spacing scale applied consistently, and a polished professional finish. Use when asked to redesign or modernise the UI, give the app a SaaS look, add a sidebar or left navigation, move the nav to the left, make spacing consistent, or polish the frontend styling.
---

# SaaS UI Redesign

Turns the client in `client/src/` from a top-nav layout into a sidebar-led SaaS layout, and
replaces scattered hard-coded spacing with design tokens. Presentation only: behaviour, data,
filters, routes and i18n logic stay exactly as they are.

## Before you start

Read these, in this order:

1. `references/design-tokens.md` - the token set and when to use each token.
2. `references/sidebar-shell.md` - the target layout for `App.vue` and the new `AppSidebar.vue`.
3. `references/review-checklist.md` - what "done" means.

Then confirm both dev servers run (`http://localhost:3000`, `http://localhost:8001`). Start them
the way the root `CLAUDE.md` Quick Start says if they are not running.

## Guardrails

- **Delegate every `.vue` create or significant edit to the `vue-expert` agent.** This is a project
  rule. In each brief, give the agent: the one step to do, the files in scope, the token names to
  use, and the reference file to follow. Review its diff before moving on.
- **Presentation only.** Do not change API calls (`client/src/api.js`), composables' logic, filter
  behaviour, route paths, data, or anything in `server/`.
- **Match each file's existing script style; do not convert between styles.** `App.vue`, every view
  except `Reports.vue`, `FilterBar.vue` and `TasksModal.vue` use `export default { setup() { ... } }`.
  `Reports.vue` uses the Options API (`data()`, `methods`, `this.`): edit it in that style and never
  add `setup()` or refs to it. The other components,
  including `ProfileMenu.vue` and `LanguageSwitcher.vue`, use `<script setup>`. Write the new
  `AppSidebar.vue` in the `setup()` style that `client/CLAUDE.md` documents. Keep unique `v-for` keys.
- **Comment non-obvious layout logic**: drawer open/close state, grid breakpoints, sticky offsets.
- **No emojis in the UI.** Icons are inline SVG.
- **No new dependencies** (icon packs, UI kits, CSS frameworks) unless the user approves.
- **Keep the design system** from the root `CLAUDE.md`: slate/gray `#0f172a`, `#64748b`, `#e2e8f0`;
  status colours green/blue/yellow/red; CSS Grid for layouts; custom SVG charts.
- **One step at a time.** Finish, check and show each step before starting the next.

## Workflow

### Step 1 - Survey

- Read `client/src/App.vue` (shell markup and the unscoped global `<style>`), `client/src/main.js`
  (routes), and `FilterBar.vue`, `ProfileMenu.vue`, `LanguageSwitcher.vue` in `client/src/components/`.
- For each file in `client/src/views/` and `client/src/components/`, list hard-coded padding,
  margin, gap, border-radius, box-shadow and colour values. Note styles duplicated from the global
  sheet. For example, `Dashboard.vue` and `Inventory.vue` each redefine `.page-header` in scoped CSS.
- Note anything tied to the current header height. For example, `FilterBar.vue` uses
  `position: sticky; top: 70px`.
- Take "before" screenshots of all six routes (`/`, `/inventory`, `/orders`, `/spending`,
  `/demand`, `/reports`) at 1440px and 768px wide, using the Playwright MCP tools.
- Record the baseline. Note which routes already scroll sideways at 768px (in the trial run, all
  six did), and the console messages that appear before any change. Two are known: a 404 for
  `/api/tasks` and a Vue warning that `PurchaseOrderModal` cannot be resolved. Later checks
  compare against this baseline.
- Report what you found and wait for the user's go-ahead before changing files.

### Step 2 - Tokens

- Add the `:root` block from `references/design-tokens.md` at the top of the global `<style>` in
  `App.vue`.
- Switch the global classes in that same sheet to tokens: `.card`, `.stat-card`, `.badge`, tables,
  `.page-header`, `.loading` and `.error`.
- No layout change in this step. Screenshots should look the same or nearly the same.

### Step 3 - Sidebar shell

Follow `references/sidebar-shell.md`:

- Create `client/src/components/AppSidebar.vue`, with the brand at the top, the nav list in the
  middle, and `LanguageSwitcher` and `ProfileMenu` at the bottom.
- Restructure `App.vue` into a `sidebar | content` grid. Remove `header.top-nav`.
- The content column gets a sticky top bar holding `FilterBar`, plus a menu button on narrow screens.
  Page titles stay in each view's `.page-header`; do not repeat them in the top bar.
- Replace the manual `:class="{ active: $route.path === '...' }"` checks with `router-link`'s own
  active classes.
- Add the missing `nav.reports` key to `client/src/locales/en.js` and `ja.js`. The Reports link is
  currently a hard-coded string.
- Make the `ProfileMenu` and `LanguageSwitcher` dropdowns open upward, because they now sit at the
  bottom of the sidebar.
- Point `FilterBar`'s sticky offset at `--topbar-height` instead of `70px`.

### Step 4 - Spacing pass

Do one file per pass, in this order: Dashboard, Inventory, Orders, Spending, Demand, Reports, then
the modals in `components/`. In each file:

- Replace hard-coded spacing, radius and shadow values with tokens.
- Delete scoped rules that only repeat a global class. Check every view for these, not only the
  two named in Step 1.
- Fix the content that the narrower column breaks (see "Page content that breaks the narrower
  column" in `references/sidebar-shell.md`).
- Check that route at both widths before moving to the next file.
- A find-and-replace script may do the mechanical mapping, but every file it touched still gets
  read and checked by hand before you move on. In the trial run, the modals were changed by script
  and never reviewed.

### Step 5 - Polish

- Use the same page-header structure on every view: title, one-line description, actions on the right.
- Make all cards, tables and badges use the global classes and tokens.
- Add visible `:focus-visible` rings on every interactive element, including sidebar links, selects
  and buttons.
- Table rows that open a popup on click (for example the dashboard's Inventory Shortages rows) have
  no `tabindex`, so a keyboard cannot reach them. Fixing that needs a template change
  (`tabindex="0"` plus an Enter key handler). Ask the user before making it, because it goes beyond
  presentation.
- Add hover states with `--transition-fast`, and turn transitions off under
  `@media (prefers-reduced-motion: reduce)`.

### Step 6 - Review

Walk `references/review-checklist.md` route by route, at both widths, in English and Japanese.
Take "after" screenshots and show them next to the "before" set. Report every unchecked item
plainly. A step is not done while an item fails.
