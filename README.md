# Expensio — Track Smart. Spend Wise.

A calm, botanical personal finance and expense tracking web application built with React 18, Vite, and Tailwind CSS.

> **Privacy Notice:** All financial data, profile details, and preferences are stored 100% locally in your browser using `localStorage`. No external database, backend API, or cloud server is used.

---

## Features

- **Landing & Client-Side Auth UI:** Responsive landing page with live chart preview and FAQ accordion, plus Sign In, Sign Up, and Forgot Password screens (`localStorage` UI session).
- **Dashboard Overview:** Greeting banner, balance & spending summary cards, monthly spending bar chart, and recent transactions list.
- **Expense & Income Logging:** Dedicated entry form with category icon chips, payment method selection, instant toast feedback, and local persistence.
- **Transactions Ledger:** Filter by type (`All`, `Income`, `Expenses`), category, or payment method, pagination, and add/delete workflows.
- **Analytics & Insights:** Interactive Recharts visualizations (spending trend area chart, category breakdown donut, monthly income vs. expense comparison).
- **Goals & Budgets:** Savings goal tracker cards (with modal creation/deletion) and category spending limit progress bars.
- **Settings & Theming:** Persistent **Light**, **Dark**, and **System** theme modes, profile editing, notification toggles, JSON data export, and local data reset.
- **Resilient SPA Routing:** Includes `ErrorBoundary`, a `404 Not Found` fallback page, and `vercel.json` rewrite rules.

---

## Tech Stack

- **Frontend:** React 18, React Router v6
- **Build Tool:** Vite 5
- **Styling:** Tailwind CSS 3, CSS Custom Properties, `clsx`, `tailwind-merge`
- **Charts & Icons:** Recharts, Lucide React
- **Browser Storage:** `localStorage` (`expensio:expenses`, `expensio:goals`, `expensio:user`, `expensio:theme`)

---

## Getting Started

### Prerequisites

- Node.js (v18 or higher recommended)
- npm

### Installation

```bash
# Navigate to the project folder
cd Expensio

# Install dependencies
npm install
```

### Running in VS Code

1. Open the `Expensio` folder in **VS Code** (`File` -> `Open Folder...`).
2. Press **`F5`** (or select **Run Expensio in Chrome** / **Run Expensio in Edge** in the **Run and Debug** panel) to start the Vite dev server and launch the browser at `http://localhost:3000`.
3. Alternatively, use **Terminal -> Run Task...**:
   - `Start Expensio Dev Server`
   - `Build Expensio (Production)` (`Ctrl+Shift+B`)
   - `Preview Production Build`
   - `Install Dependencies`
   - `Run QA Browser Tests`
4. Workspace settings (`.vscode/settings.json`) configure **Command Prompt** as the default Windows terminal so `npm run dev` works without PowerShell `npm.ps1` execution-policy errors. If using PowerShell manually, run `npm.cmd run dev`.

### Running Locally (CLI)

```bash
# Start Vite development server (port 3000)
npm run dev

# On Windows PowerShell if script execution is restricted:
npm.cmd run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Building for Production

```bash
# Build optimized production bundle
npm run build

# Preview production build locally
npm run preview
```

---

## Routes

- **Public:** `/`, `/login`, `/signup`, `/forgot-password`
- **App Workspace:** `/app`, `/app/transactions`, `/app/add-expense`, `/app/insights`, `/app/budget`, `/app/settings`, `/app/ui-kit`
- **Fallback:** `*` renders the `NotFound` (`404`) page

---

## Documentation & QA

- See [PROJECT_REPORT.md](./PROJECT_REPORT.md) for a detailed breakdown of the tech stack, architectural decisions, and future roadmap.
- Run automated Chromium browser QA tests (while the dev server is running on port `3000`) via `node tests/qa-runner.mjs`.

---

## Deployment (Vercel / Netlify / Static Host)

A `vercel.json` configuration is included at the project root so refreshing on any SPA route works cleanly:

```json
{
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ]
}
```
