# Ledger — Finance Dashboard

A clean, interactive personal finance dashboard built as a single self-contained HTML file. No build tools, no server — just open and run.

---

## Quick Start

```bash
open index.html
```

---

## Features

### Dashboard Overview

- **Summary cards** — Total Balance, Monthly Income, Monthly Expenses, Savings Rate
- **Balance Trend** — running net balance line chart over 4 months
- **Spending Donut** — top 6 expense categories for the current month
- **Income vs Expenses Bar Chart** — side-by-side 4-month comparison
- **Recent Transactions** — last 5 entries at a glance

### Transactions

- Full ledger table with Date, Description, Category, Type, Amount
- **Search** by description or category keyword
- **Filter** by type (Income / Expense) and by category
- **Sort** by date or amount (ascending / descending)
- **Pagination** — 10 rows per page
- **Add / Edit / Delete** transactions (Admin only)
- **Export to CSV** — exports the currently filtered view

### Role-Based UI

- Switch between **Admin** and **Viewer** via the top-right dropdown
- `Viewer` — read-only; Add/Edit/Delete buttons and the Actions column are hidden
- `Admin` — full CRUD access
- Role is persisted to `localStorage` across refreshes

### Insights

- Highest spending category across all time
- June vs May expense delta (% change)
- Average monthly expense over tracked period
- June savings rate
- Stacked bar chart — top 5 expense categories per month
- Category breakdown with proportional progress bars

### UX Details

- **Dark / Light mode** toggle with instant chart re-render
- **Toast notifications** for all actions (add, edit, delete, export, role switch)
- **Empty state** for filtered results with no matches
- **Data persistence** — all transactions stored in `localStorage`; survive page refresh
- Responsive layout — collapses sidebar to a horizontal strip on small screens
- Accessible color contrast with distinct income (green) / expense (red) coloring

---

## Tech Stack

| Concern   | Approach                                       |
| --------- | ---------------------------------------------- |
| Framework | Vanilla JS (no framework)                      |
| Charts    | Chart.js 4.4 (CDN)                             |
| Fonts     | Google Fonts — Playfair Display, DM Mono, Syne |
| Styling   | Pure CSS with custom properties                |
| State     | In-memory JS object + `localStorage`           |
| Build     | None — single file                             |

---

## State Management

All state lives in three places:

```
transactions[]     — master array of transaction objects
role               — 'admin' | 'viewer' string
isLight            — boolean theme flag
```

`localStorage` keys:

- `ledger_txs` — JSON-serialised transactions array
- `ledger_role` — current role
- `ledger_light` — theme preference

Every mutation calls `save()` which writes to localStorage and refreshes badge counts. Charts are rebuilt on navigation or theme change.

---

## Data Shape

```js
{
  id:     string,   // unique ID (timestamp-based)
  date:   string,   // YYYY-MM-DD
  desc:   string,   // description
  amount: number,   // positive number
  type:   'income' | 'expense',
  cat:    string    // e.g. 'Food', 'Salary', 'Transport'
}
```

50 seed transactions spanning March–June 2024 are pre-loaded on first visit.

---

## Design Decisions

- **Single file** — zero setup friction; easy to share or embed
- **Serif display font (Playfair Display)** — gives the dashboard a premium editorial feel rather than a generic SaaS look
- **Monospace for numbers (DM Mono)** — digit alignment and financial readability
- **Gold accent** — distinguishes key figures without being garish
- **No framework** chosen intentionally to keep bundle size zero and demonstrate clean DOM manipulation patterns

---

## Assumptions

- Currency is Indian Rupee (₹); trivially changed by replacing `fmt()` helper
- "Current month" is hardcoded to June 2024 to match seed data; a production version would use `new Date()`
- Roles are frontend-only — no auth or API; suitable for demonstration per the brief
