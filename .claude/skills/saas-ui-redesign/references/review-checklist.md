# Review checklist

Check every item on every route (`/`, `/inventory`, `/orders`, `/spending`, `/demand`, `/reports`)
at **1440px** and **768px** wide, using the Playwright MCP tools against `http://localhost:3000`.
Report any item that fails. The redesign is not done while one fails.

## Layout

- [ ] At 1440px, the sidebar is visible on the left and the content sits beside it, with no overlap.
- [ ] At 768px, the sidebar is hidden. The menu button opens it as a drawer. The backdrop click,
      Escape and choosing a route each close it.
- [ ] Open the drawer at 768px, then widen the window to 1440px. The two-column layout holds and
      no backdrop is visible.
- [ ] At a short viewport (about 1280x600), the language switcher and profile menu stay on-screen
      and the nav links scroll.
- [ ] No top nav bar is left over (`header.top-nav` is gone).
- [ ] No horizontal scrollbar at either width.
- [ ] The top bar and filters stay pinned while the page scrolls, and nothing slides underneath
      them and stays visible.

## Navigation

- [ ] Exactly one sidebar item is highlighted, and it matches the current route. Overview is not
      highlighted on other routes.
- [ ] Every sidebar item navigates to its route.
- [ ] The active link carries `aria-current="page"`.
- [ ] Keyboard: Tab reaches every nav item, and a focus ring is visible on each.

## Behaviour unchanged

- [ ] Changing each filter (period, location, category, status) still changes the data shown on
      the views that use it.
- [ ] The language switch still works. In Japanese, sidebar labels fit without overflow and
      currency shows as JPY.
- [ ] The profile menu opens upward. "Profile details" and "Tasks" open their modals, and the
      modals close.
- [ ] Row clicks that opened detail popups (for example the dashboard's Inventory Shortages
      table) still open them.
- [ ] No new errors in the browser console. Compare with the "before" run, because the missing
      `/api/tasks` endpoint already logs errors before the redesign.

## Consistency

- [ ] Every view uses the same page-header structure and spacing.
- [ ] Cards, tables and badges look the same on every view.
- [ ] No hard-coded spacing, radius or shadow values are left in `client/src` styles. Search for
      `rem` and `px` in `padding`, `margin`, `gap`, `border-radius` and `box-shadow`; each one left
      over has a stated reason.
- [ ] No emojis in the UI.
- [ ] `@media (prefers-reduced-motion: reduce)` turns off the drawer and hover transitions.

## Evidence to show the user

- [ ] "Before" and "after" screenshots of each route at both widths, side by side.
- [ ] A list of the files changed, and anything deliberately left unchanged, with the reason.
