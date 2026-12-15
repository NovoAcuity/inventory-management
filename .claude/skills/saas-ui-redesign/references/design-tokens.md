# Design tokens

Put this block at the top of the unscoped global `<style>` in `client/src/App.vue`. Scoped styles
in views and components read these values with `var(--token)`.

```css
:root {
  /* Spacing: 4px base. Use only these steps for padding, margin and gap. */
  --space-1: 0.25rem;   /* 4px  - icon-to-text, tight inline gaps */
  --space-2: 0.5rem;    /* 8px  - inside badges, small control padding */
  --space-3: 0.75rem;   /* 12px - table cell padding, nav item padding */
  --space-4: 1rem;      /* 16px - default gap between related items */
  --space-5: 1.25rem;   /* 20px - card padding */
  --space-6: 1.5rem;    /* 24px - gap between cards, page side padding */
  --space-8: 2rem;      /* 32px - gap between page sections */
  --space-10: 2.5rem;   /* 40px - large section breaks */

  /* Type scale */
  --font-sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  --font-size-xs: 0.75rem;   /* table headers, badges, helper text */
  --font-size-sm: 0.875rem;  /* body text in tables and cards, nav items */
  --font-size-md: 1rem;      /* default body */
  --font-size-lg: 1.125rem;  /* card titles */
  --font-size-xl: 1.5rem;    /* section headings */
  --font-size-2xl: 1.875rem; /* page titles (matches the current .page-header h2) */
  --font-size-3xl: 2.25rem;  /* KPI values (matches the current .stat-value) */
  --font-weight-medium: 500;
  --font-weight-semibold: 600;
  --font-weight-bold: 700;

  /* Colour: design system from the root CLAUDE.md */
  --color-ink: #0f172a;        /* primary text, sidebar background */
  --color-muted: #64748b;      /* secondary text, labels */
  --color-text-secondary: #475569; /* table headers, body text one step lighter than ink */
  --color-border: #e2e8f0;     /* borders, dividers */
  --color-border-strong: #cbd5e1;  /* hovered card borders */
  --color-surface: #ffffff;    /* cards, top bar */
  --color-background: #f8fafc; /* page background */
  --color-hover: #f1f5f9;      /* row and item hover */
  --color-accent: #2563eb;     /* active nav item, focus ring, primary buttons */
  --color-accent-soft: #eff6ff;
  --color-accent-hover: #1d4ed8;
  --color-sidebar-text: #cbd5e1;
  --color-sidebar-hover: #1e293b;

  /* Status colours: text on soft background. These match the app's existing badge
     colours; if the Step 1 survey finds different values, use the survey's values. */
  --color-success: #065f46;  --color-success-soft: #d1fae5;
  --color-info: #1e40af;     --color-info-soft: #dbeafe;
  --color-warning: #92400e;  --color-warning-soft: #fed7aa;
  --color-danger: #991b1b;   --color-danger-soft: #fecaca;
  /* Brighter status colours used for KPI values (.stat-card variants) */
  --color-success-strong: #059669;
  --color-info-strong: #2563eb;
  --color-warning-strong: #ea580c;
  --color-danger-strong: #dc2626;
  --color-danger-border: #fecaca;
  --color-neutral: #3730a3;  --color-neutral-soft: #e0e7ff; /* "stable" badge (indigo) */

  /* Shape and depth */
  --radius-sm: 6px;    /* badges, inputs, buttons */
  --radius-md: 10px;   /* cards, nav items, dropdowns */
  --radius-lg: 14px;   /* modals */
  --radius-pill: 9999px; /* pill badges */
  --shadow-sm: 0 1px 2px rgba(15, 23, 42, 0.06);
  --shadow-md: 0 4px 12px rgba(15, 23, 42, 0.08);
  --shadow-lg: 0 12px 32px rgba(15, 23, 42, 0.16);  /* modals, open drawer */
  --focus-ring: 0 0 0 3px rgba(37, 99, 235, 0.35);

  /* Layout */
  --sidebar-width: 248px;
  --topbar-height: 64px;
  --content-max-width: 1440px;
  --breakpoint-drawer: 1024px; /* reference only: CSS media queries cannot read variables */

  /* Motion */
  --transition-fast: 150ms ease;
  --transition-base: 220ms ease;
}
```

## Rules of thumb

- **Tokens must not change the look on their own.** Step 2 is a no-visible-change step. If mapping a
  value to a token visibly changes a size or colour, keep the old value and report it rather than
  shrink headings or shift status colours silently.

- **Spacing**: pick the nearest step and never invent one in between. `1.125rem` becomes
  `--space-4` or `--space-5`, whichever looks right on screen.
- **Inside vs between**: card padding is `--space-5`. Gaps between cards are `--space-6`. Gaps
  between page sections are `--space-8`.
- **Colour**: use the tokens. A raw hex value left in a scoped style needs a stated reason, such as
  a chart series colour.
- **Charts**: leave the SVG chart geometry alone. Only their containers move to tokens.
- **Media queries**: write `1024px` directly. CSS variables do not work in media queries. The
  `--breakpoint-drawer` token only records the value.
