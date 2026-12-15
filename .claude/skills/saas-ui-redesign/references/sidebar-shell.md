# Sidebar shell

The target layout for `client/src/App.vue` and the new `client/src/components/AppSidebar.vue`.

## App.vue outline

```html
<div class="app-shell" :class="{ 'drawer-open': sidebarOpen }">
  <AppSidebar :open="sidebarOpen" @close="sidebarOpen = false"
              @show-profile-details="showProfileDetails = true"
              @show-tasks="showTasks = true" />

  <!-- Rendered while the drawer is open; the CSS shows it only on narrow screens -->
  <div v-if="sidebarOpen" class="drawer-backdrop" @click="sidebarOpen = false"></div>

  <div class="app-content">
    <header class="app-topbar">
      <button class="menu-button" :aria-expanded="sidebarOpen" aria-controls="app-sidebar"
              @click="sidebarOpen = true">
        <!-- inline SVG menu icon, aria-hidden="true" -->
        <span class="visually-hidden">Open navigation</span>
      </button>
      <FilterBar />
    </header>
    <main class="main-content">
      <router-view />
    </main>
  </div>

  <ProfileDetailsModal ... />   <!-- unchanged -->
  <TasksModal ... />            <!-- unchanged -->
</div>
```

The task-loading logic (`loadTasks`, `addTask`, `deleteTask`, `toggleTask`) and the modal state stay
in `App.vue`, unchanged. `ProfileMenu`'s two events now come up through `AppSidebar`, which
re-emits them.

Add a `watch` on `$route` (through `useRoute()`) that sets `sidebarOpen = false`, so the drawer
closes after navigating. Comment why.

Add a second `watch` on `sidebarOpen` that, after `nextTick`, focuses the first `.nav-item` when it
opens and the menu button (template ref) when it closes.

`AppSidebar` declares `props: { open: Boolean }` and
`emits: ['close', 'show-profile-details', 'show-tasks']`.

## AppSidebar.vue outline

```html
<aside id="app-sidebar" class="sidebar" :class="{ open }">
  <div class="sidebar-brand">
    <span class="brand-name">{{ t('nav.companyName') }}</span>
    <span class="brand-subtitle">{{ t('nav.subtitle') }}</span>
  </div>

  <nav class="sidebar-nav" aria-label="Main">
    <router-link v-for="item in navItems" :key="item.path" :to="item.path"
                 class="nav-item" active-class="" exact-active-class="active">
      <svg class="nav-icon" aria-hidden="true" ...>...</svg>
      <span>{{ t(item.labelKey) }}</span>
    </router-link>
  </nav>

  <div class="sidebar-footer">
    <LanguageSwitcher />
    <ProfileMenu @show-profile-details="$emit('show-profile-details')"
                 @show-tasks="$emit('show-tasks')" />
  </div>
</aside>
```

- `navItems` is one array in `setup()`: `{ path, labelKey, icon }` for `/`, `/inventory`,
  `/orders`, `/spending`, `/demand` and `/reports`, using keys `nav.overview`, `nav.inventory`,
  `nav.orders`, `nav.finance`, `nav.demandForecast` and `nav.reports`.
- `exact-active-class` is required. Without it, `/` would also count as active on every other route.
  `router-link` sets `aria-current="page"` on the exact-active link by itself.
- Draw the icons as inline SVG: 20x20, `viewBox="0 0 24 24"`, `fill="none"`,
  `stroke="currentColor"`, `stroke-width="1.75"`, round caps and joins. Store the SVG path data in
  `navItems` and render it with `<path :d="...">`. Do not use `v-html`.
- Emit `close` when Escape is pressed while the drawer is open.

## Layout CSS

```css
/* Wide screens: sidebar is a fixed column, content scrolls beside it */
.app-shell {
  display: grid;
  grid-template-columns: var(--sidebar-width) 1fr;
  min-height: 100vh;
  background: var(--color-background);
}
.sidebar {
  position: sticky; top: 0; height: 100vh;
  display: flex; flex-direction: column;
  background: var(--color-ink); color: var(--color-sidebar-text);
  padding: var(--space-6) var(--space-4);
}
/* The nav region scrolls on short viewports so the footer (language switcher, profile menu)
   stays on-screen. Scroll here, not on .sidebar, so the footer's upward dropdowns are not clipped. */
.sidebar-nav {
  flex: 1; min-height: 0; overflow-y: auto;
  display: flex; flex-direction: column; gap: var(--space-1); margin-top: var(--space-8);
}
.nav-item {
  display: flex; align-items: center; gap: var(--space-3);
  padding: var(--space-3); border-radius: var(--radius-md);
  color: var(--color-sidebar-text); font-size: var(--font-size-sm); text-decoration: none;
  transition: background var(--transition-fast), color var(--transition-fast);
}
.nav-item:hover { background: var(--color-sidebar-hover); color: #fff; }
.nav-item.active { background: var(--color-accent); color: #fff; }
.nav-item:focus-visible { outline: none; box-shadow: var(--focus-ring); }

.app-topbar {
  position: sticky; top: 0; z-index: 90;
  min-height: var(--topbar-height);
  display: flex; align-items: center; gap: var(--space-4);
  background: var(--color-surface); border-bottom: 1px solid var(--color-border);
  padding: 0 var(--space-6);
}
.menu-button { display: none; }
/* sidebarOpen can stay true after the window widens past the breakpoint. Hide the backdrop at
   wide widths so it never becomes an in-flow grid item that breaks the two-column layout. */
.drawer-backdrop { display: none; }
.main-content { max-width: var(--content-max-width); margin: 0 auto; padding: var(--space-6); width: 100%; }

/* Grid children default to min-width: auto, so a wide table or chart would widen the whole page */
.app-content, .main-content { min-width: 0; }

/* Narrow screens: the sidebar becomes an off-canvas drawer */
@media (max-width: 1024px) {
  .app-shell { grid-template-columns: minmax(0, 1fr); }
  .sidebar {
    position: fixed; inset: 0 auto 0 0; width: var(--sidebar-width); z-index: 200;
    transform: translateX(-100%);
    /* visibility: hidden keeps the closed drawer's links out of the Tab order;
       the delay lets the slide-out animation finish first */
    visibility: hidden;
    transition: transform var(--transition-base), visibility 0s linear var(--transition-base);
  }
  .sidebar.open {
    transform: translateX(0); visibility: visible; box-shadow: var(--shadow-lg);
    transition: transform var(--transition-base), visibility 0s;
  }
  .drawer-backdrop {
    display: block; position: fixed; inset: 0; background: rgba(15, 23, 42, 0.4); z-index: 150;
  }
  .menu-button { display: inline-flex; }
}
```

`FilterBar`'s `.filters-bar` stops being sticky on its own (drop `position: sticky; top: 70px`,
its background and its border), because the top bar around it is already sticky. Give it
`flex: 1; min-width: 0`, remove the `.filters-container` max-width and side padding, and let
`.filters-grid` wrap, so the top bar grows taller on narrow screens instead of overflowing.

## Page content that breaks the narrower column

The content column is about 250px narrower than before. Expect to fix, in Step 4:

- Dashboard KPI row: set `.kpi-grid` to 5 columns, dropping to 3, 2 and 1 at narrower widths, so the
  five cards do not wrap 4 + 1.
- Dashboard chart grid: `minmax(0, 1fr)` columns and `min-width: 0` on `.chart-card`.
- Reports bar chart: fixed-width bars overflow at 768px. Let the chart scroll inside its card
  (`overflow-x: auto` on the container); never clip it.

## Dropdowns at the bottom of the sidebar

`ProfileMenu.vue` and `LanguageSwitcher.vue` position their menus with `top: calc(100% + 0.5rem)`,
so they open downward. At the bottom of the sidebar they would open off-screen. Change both to
`bottom: calc(100% + var(--space-2)); left: 0;`, and check that `right: 0` no longer clips them. Also
restyle their trigger buttons for the dark sidebar background.

## Accessibility

- `<nav aria-label="Main">` around the links.
- The menu button carries `aria-expanded` and `aria-controls="app-sidebar"`, plus a visually-hidden
  label.
- Focus moves into the drawer when it opens, and back to the menu button when it closes.
- The text and background colour pairs in the sidebar meet a 4.5:1 contrast ratio. `#cbd5e1` on
  `#0f172a` does.
