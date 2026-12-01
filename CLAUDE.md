# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project context

Starter project for a Claude Code course: a React expense/finance tracker that **intentionally** ships with a bug, poor UI, and messy code, to be fixed incrementally. Expect to refactor, not preserve, existing patterns.

## Commands

```bash
npm install        # required first; `vite` is not found otherwise
npm run dev        # Vite dev server at http://localhost:5173
npm run build      # production build to dist/
npm run preview    # serve the built dist/
npm run lint       # ESLint (flat config, eslint.config.js)
```

There is no test runner configured.

## Architecture

- React 19 + Vite 7, plain JavaScript (JSX), ES modules. No router, no state library, no backend or persistence. Data lives in memory and resets on reload.
- `src/main.jsx` mounts `<App />` in `StrictMode`.
- `src/App.jsx` is a single monolithic component holding everything: seeded transaction state, form state, filter state, derived totals (income/expenses/balance), the add-transaction form, the filters, and the transactions table. Styles are in `src/App.css` (component) and `src/index.css` (global).
- Transaction shape: `{ id, description, amount, type: "income" | "expense", category, date: "YYYY-MM-DD" }`. Categories are a hard-coded array inside `App`.

## Known issues (from reading the code)

- `amount` is stored as a **string** (both in seed data and from the form input), so the `reduce` totals concatenate strings instead of summing numbers.
- Seed data marks "Freelance Work" as `type: "expense"` with category `salary`.

## Lint notes

`no-unused-vars` ignores identifiers matching `^[A-Z_]`. The React Hooks and `react-refresh` (Vite) rule sets are enabled.
