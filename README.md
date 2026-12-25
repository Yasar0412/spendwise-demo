# Spendwise — Public Demo

A clean, responsive personal-finance dashboard for tracking everyday money. Try the interface with fictional sample data—no account or setup required.

<p align="center">
  <a href="https://yasar0412.github.io/spendwise-demo/"><strong>🚀 Open the Live Demo</strong></a>
</p>

> **Demo mode:** This is a showcase only. It uses fictional sample data and saves changes in your browser. Please do not enter real personal or financial information.

## Features

- **Dashboard & insights** — review income, expenses, balances, and spending trends.
- **Transactions** — add, edit, delete, search, and filter income and expenses.
- **Budgets** — monitor category budgets and spending progress.
- **Loan & EMI tracker** — review loan details and repayment progress.
- **Net worth** — view a consolidated snapshot of assets and investments.
- **Savings goals** — track progress toward savings targets.
- **Responsive layout** — use the dashboard on desktop and mobile.
- **Local demo data** — changes persist in the current browser and can be restored with **Reset demo data**.

## Tech stack

- HTML (`index.html`)
- CSS (`styles.css`)
- Vanilla JavaScript (`app.js`)
- Browser `localStorage`
- GitHub Pages for static hosting

## Project structure

```text
spendwise-demo/
├── index.html   # Page structure
├── styles.css   # Layout, responsive styles, and visual design
├── app.js       # Demo data, UI interactions, and browser storage
├── README.md
└── .nojekyll
```

The code is separated into focused files for easier reading and maintenance. The application remains a static vanilla JavaScript demo; it does not use React or Next.js.

This demo is intentionally a static, browser-only version. It does not require a backend, database, login, API keys, environment variables, or a build step.

## Run locally

Clone the repository and serve its root directory with any static HTTP server:

```bash
git clone https://github.com/Yasar0412/spendwise-demo.git
cd spendwise-demo
```

Then open the served local URL in your browser. You can also open `index.html` directly, although using a local static server is recommended.

## Privacy & safety

- No login or backend API is used.
- No production Spendwise database or credentials are included.
- Demo changes are stored in the browser's `localStorage` only.
- Use **Reset demo data** to restore the original fictional sample data.
- Do not enter real personal or financial information.

## Deployment

The public demo is hosted with GitHub Pages:

**https://yasar0412.github.io/spendwise-demo/**

The repository's root `index.html` is the entry point. No build command or server-side configuration is needed.

## About the project

Spendwise is a personal finance tracker concept designed to bring transactions, budgets, loans, investments, net worth, and savings goals into one place.

This repository is a separate public showcase. The original production application and its backend are not part of this demo.
