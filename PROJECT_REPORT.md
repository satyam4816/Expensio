# Expensio — Project Architecture, Tech Stack & Future Roadmap Report

**Project Name:** Expensio (*"Track Smart. Spend Wise."*)  
**Architecture Type:** Client-Side Single-Page Application (SPA) — Zero-Backend, Browser-First (`localStorage`)  
**Workspace Root:** `Expensio/`

---

## 1. Executive Summary

**Expensio** is a calm, botanical-themed personal finance and expense management web application. It allows users to track daily expenses and income, analyze spending trends with interactive charts, manage category budgets and savings goals, and customize preferences—all directly inside the browser without requiring a backend server or external database.

This report explains:
1. **What technologies, tools, and architecture were used** to build Expensio.
2. **Why each choice was made** (engineering and UX rationale).
3. **What more can be done next** (immediate hardening roadmap + long-term product upgrades).

---

## 2. What Was Used & Why (Tech Stack & Design Choices)

### A. Core Frontend & Build Tooling

| Technology / Package | Version | Where Used | Why It Was Chosen |
|---|---|---|---|
| **React** (`react`, `react-dom`) | `^18.2.0` | All pages, UI components, Context providers (`src/pages/`, `src/components/`) | Component-based architecture enables clean reusability (cards, modals, inputs, charts) and predictable state management across views. |
| **Vite** (`vite`, `@vitejs/plugin-react`) | `^5.1.6` / `^4.2.1` | Build & dev server (`vite.config.js`) | Provides near-instant Hot Module Replacement (HMR) during development and optimized, fast production bundles compared to legacy bundlers like Create React App/Webpack. |
| **React Router DOM** (`react-router-dom`) | `^6.22.3` | Routing (`src/App.jsx`, `src/main.jsx`) | Enables seamless client-side navigation between public pages (`/`, `/login`, `/signup`, `/forgot-password`) and workspace routes (`/app/*`) without full page reloads. |

### B. Styling, Design System & Visual Polish

| Technology / Tool | Version / Source | Where Used | Why It Was Chosen |
|---|---|---|---|
| **Tailwind CSS** (`tailwindcss`, `postcss`, `autoprefixer`) | `^3.4.19` | Utility styling across all `.jsx` files + `tailwind.config.js` | Speeds up responsive UI development (`360px` mobile to `1920px` widescreen) and keeps styles consistent via custom design tokens (`forest`, `cat`, `bg`, `surface`, `border`). |
| **CSS Custom Properties (Design Tokens)** | Native CSS | `src/styles/index.css` (`:root` and `html.dark`) | Allows instant switching between **Light**, **Dark**, and **System** themes (`ThemeContext.jsx`) with clean color contrast and zero component re-styling overhead. |
| **`clsx` & `tailwind-merge`** | `^2.1.0` / `^2.2.2` | `src/utils/cn.js` & UI primitives (`src/components/ui/`) | Safely combines conditional Tailwind classes and resolves conflicting utility classes cleanly (e.g., overriding button padding or badge colors). |
| **Google Fonts (`Inter` + `Lora`)** | CDN | `index.html`, `tailwind.config.js` | `Inter` delivers crisp legibility for financial numbers and tables, while `Lora` (serif) gives headings an editorial, calm, trustworthy feel. |
| **Custom Inline SVGs & Illustrations** | Custom React SVG | `Logo.jsx`, `LandscapeBanner.jsx`, `LeafBranch.jsx`, `WalletIllustration.jsx`, `DeskIllustration.jsx`, `LaptopMockup.jsx` | Inline SVGs render sharply at any screen resolution (Retina/4K), load instantaneously with zero extra HTTP image requests, and adapt smoothly to theme colors. |
| **Lucide React** (`lucide-react`) | `^0.359.0` | Sidebar, TopBar, category chips, forms, buttons | Lightweight, tree-shakeable icon library with uniform stroke weights matching the minimalist botanical aesthetic. |

### C. Data Visualization & State Persistence

| Technology / Mechanism | Version / Source | Where Used | Why It Was Chosen |
|---|---|---|---|
| **Recharts** (`recharts`) | `^2.12.3` | `Dashboard.jsx` (BarChart), `Insights.jsx` (AreaChart, PieChart Donut, Clustered BarChart), `Budget.jsx` (Category Donut), `Landing.jsx` (Preview Donut) | Built specifically for React with responsive containers (`ResponsiveContainer`), making charts automatically adapt across desktop, tablet, and mobile viewports. |
| **React Context API** | React built-in | `src/context/ThemeContext.jsx`, `src/context/AuthContext.jsx` | Ideal for lightweight global state (theme preference and active user session) without adding heavy external state libraries like Redux. |
| **Browser `localStorage`** | Web Storage API | `AuthContext.jsx`, `ThemeContext.jsx`, `AddExpense.jsx`, `Transactions.jsx`, `Budget.jsx` | Keeps Expensio 100% private and serverless—data persists on the user's browser across refreshes (`expensio:expenses`, `expensio:goals`, `expensio:user`, `expensio:theme`) with zero hosting/database cost. |

### D. Reliability, Deployment & QA Automation

| Tool / Feature | Where Used | Why It Was Chosen |
|---|---|---|
| **ErrorBoundary (`ErrorBoundary.jsx`) & 404 Page (`NotFound.jsx`)** | `src/App.jsx` | Prevents a blank white screen if an unexpected runtime error occurs or if a user visits an invalid URL. |
| **SPA Rewrite Config (`vercel.json`)** | Project root | Ensures refreshing or directly opening routes like `/app/transactions` or `/login` on Vercel serves `index.html` instead of returning a server 404. |
| **Headless Browser QA (`puppeteer-core`)** | `tests/qa-runner.mjs` | Automated end-to-end verification across real browser rendering, form interactions, console errors, and responsive layouts (`360px`, `768px`, `1280px`, `1920px`). |

---

## 3. Application Structure Overview

```text
Expensio/
├── index.html                  # App entry HTML, Inter/Lora Google Fonts, favicon
├── vercel.json                 # SPA rewrite rules for clean refreshes on any route
├── tailwind.config.js          # Theme color tokens, fonts, shadows, border radii
├── vite.config.js              # Dev server (port 3000) & build configuration
├── tests/qa-runner.mjs         # Automated real-browser QA verification script
└── src/
    ├── App.jsx                 # ErrorBoundary, Providers, Public & /app/* routes
    ├── context/                # AuthContext.jsx, ThemeContext.jsx
    ├── data/categories.js      # Centralized categories, colors & Lucide icons
    ├── components/
    │   ├── ui/                 # Reusable Button, Card, Input, Select, Modal, Badge, Toast, Skeleton, etc.
    │   ├── layout/             # AppLayout, Sidebar, TopBar, BottomNav, Logo
    │   ├── landing/            # LaptopMockup
    │   ├── auth/               # DeskIllustration
    │   └── illustrations/      # LeafBranch, LandscapeBanner, WalletIllustration
    └── pages/
        ├── Landing.jsx         # Marketing homepage with FAQ, features & live chart preview
        ├── Login.jsx           # Split-screen sign in UI
        ├── Signup.jsx          # Split-screen registration UI with password checklist
        ├── ForgotPassword.jsx  # Password reset flow UI
        ├── Dashboard.jsx       # Overview banner, KPI cards, monthly chart & recent items
        ├── Transactions.jsx    # Filterable, paginated transaction ledger + modals
        ├── AddExpense.jsx      # Dedicated Expense/Income entry form with category chips
        ├── Insights.jsx        # Spending trend, category donut & income vs expense charts
        ├── Budget.jsx          # Savings goals cards & category monthly limit progress
        ├── Settings.jsx        # Profile edit, preferences, theme cards, JSON export & logout
        ├── NotFound.jsx        # Friendly 404 fallback page
        └── UIKit.jsx           # Component design system showcase
```

---

## 4. What More Can Be Done Next (Roadmap & Future Scope)

While the UI, routing, visual charts, theme switching, error boundaries, and core local persistence are working, here is what can be built next to make Expensio production-grade:

### Phase A — Immediate Browser-Only Upgrades (No Backend Needed)

1. **Real Client-Side Local Accounts & Security (Web Crypto API):**
   - Store registered users in `expensio:users` with per-user salted **SHA-256** password hashes via `crypto.subtle.digest` (never storing plain-text passwords).
   - Store active login sessions in `expensio:session` (`{ userId }`), enforce protected `/app/*` route guards with redirect-back support, and reject duplicate email signups or wrong passwords.
   - Isolate data per account (`expensio:expenses:{userId}`, `expensio:budget:{userId}`, `expensio:settings:{userId}`) so multiple accounts on the same browser never see each other's finances.
   - Allow direct on-device password reset on `/forgot-password` and password change/account deletion inside Settings.

2. **Full Dynamic Calculations & Budget Alerts:**
   - Wire `Dashboard.jsx` and `Insights.jsx` directly to the live stored transactions so totals, percentages, donut charts, and monthly comparison bars recalculate instantaneously whenever an expense is added, edited, or deleted.
   - Add a working **Month Selector** across Dashboard, Transactions, and Budgets to inspect historical months.
   - Implement dynamic **Budget Warning Toasts** when adding an expense pushes a category past **80%** (amber warning) or **100%** (red over-budget alert).

3. **Enhanced Transactions & Data Portability:**
   - Implement **Edit Expense** functionality directly inside `Transactions.jsx`, date-range filtering, column sorting (by date & amount), and **CSV Export** with proper comma/quote escaping (e.g., `expensio-2026-12.csv`).
   - Complete **JSON Import** in `Settings.jsx` with strict schema validation and corrupted-JSON error handling.
   - Format all amounts consistently using `Intl.NumberFormat('en-IN')` and support dynamic currency symbols selected in Settings.

4. **Performance, Accessibility & Anti-Flash Polish:**
   - Add an inline script in `index.html` to apply the `dark` class before React mounts (eliminating theme flash on load) plus SEO/Open Graph meta tags.
   - Use `React.lazy()` and `<Suspense>` with Skeleton fallbacks to code-split routes and reduce the ~807 kB main JS bundle size.
   - Upgrade `Modal.jsx` with full keyboard focus trapping, `Escape`-to-close support, and focus restoration.
   - Wrap all `localStorage` operations in safe `try/catch` helpers with user-friendly error toasts if storage quota is full or blocked.

### Phase B — Long-Term Feature Ideas (Optional Future Expansion)

- **PWA (Progressive Web App) & Offline Install:** Add a service worker and `manifest.json` so users can install Expensio on Android, iOS, or Desktop like a native app.
- **Recurring Expenses & Subscriptions:** Auto-reminder or auto-logging templates for rent, EMIs, SIPs, and OTT subscriptions.
- **Split Expenses / Shared Bills:** Quick calculator for splitting group dinners or trips with friends.
- **Receipt Attachment / OCR Scan:** Client-side upload/compression of bill photos into IndexedDB (which handles larger binary storage than `localStorage`).
- **Optional Encrypted Cloud Sync (Future Opt-in):** End-to-end encrypted sync or Google Drive backup while preserving local-first privacy.
