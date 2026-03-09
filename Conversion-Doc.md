# 🔄 AgentBank ERP — React (Vite) → Next.js Conversion Document

> **Purpose**: This document is a comprehensive, agent-ready conversion guide for migrating the `agent-bank-erp` project from **React 18 + Vite + react-router-dom** to **Next.js 15 (App Router)**. It is designed for context engineering with **GitHub Copilot (Claude Opus 4.6)** in VS Code or the Copilot CLI.
>
> **Source Repo**: https://github.com/rhmunna143/agent-bank-erp

---

## Table of Contents

1. [Project Audit — Current Architecture](#1-project-audit--current-architecture)
2. [Target Architecture — Next.js 15 App Router](#2-target-architecture--nextjs-15-app-router)
3. [Conversion Phases](#3-conversion-phases)
4. [Phase 0 — Scaffold & Configuration](#4-phase-0--scaffold--configuration)
5. [Phase 1 — Core Infrastructure](#5-phase-1--core-infrastructure)
6. [Phase 2 — Authentication & Middleware](#6-phase-2--authentication--middleware)
7. [Phase 3 — Layout System](#7-phase-3--layout-system)
8. [Phase 4 — Page Migration](#8-phase-4--page-migration)
9. [Phase 5 — Components Migration](#9-phase-5--components-migration)
10. [Phase 6 — Services → Server Actions / Route Handlers](#10-phase-6--services--server-actions--route-handlers)
11. [Phase 7 — State Management](#11-phase-7--state-management)
12. [Phase 8 — Theming System](#12-phase-8--theming-system)
13. [Phase 9 — Utilities, Hooks & PDF](#13-phase-9--utilities-hooks--pdf)
14. [Phase 10 — Supabase Migrations & Scripts](#14-phase-10--supabase-migrations--scripts)
15. [Phase 11 — Environment Variables & Deployment](#15-phase-11--environment-variables--deployment)
16. [File-by-File Mapping Table](#16-file-by-file-mapping-table)
17. [Key Conversion Patterns (Copy-Paste Reference)](#17-key-conversion-patterns-copy-paste-reference)
18. [Testing Checklist](#18-testing-checklist)
19. [Copilot Agent Prompts](#19-copilot-agent-prompts)

---

## 1. Project Audit — Current Architecture

### Tech Stack (Current)

| Layer              | Technology                                       |
| ------------------ | ------------------------------------------------ |
| Framework          | React 18 (SPA) + Vite 5                          |
| Routing            | react-router-dom v6 (client-side)                |
| Styling            | Tailwind CSS 3.4 + shadcn/ui (Radix UI)         |
| State Management   | Zustand 5                                        |
| Forms              | React Hook Form 7 + Zod 4                        |
| Charts             | Recharts 3.7                                     |
| Backend / DB       | Supabase (PostgreSQL + Auth + RLS + RPC)         |
| PDF                | @react-pdf/renderer, jsPDF + jspdf-autotable     |
| Toasts             | react-hot-toast                                  |
| Deployment         | Vercel (SPA mode) + Netlify (alternate)          |

### Current Directory Structure

```
agent-bank-erp/
├── public/
├── scripts/
│   └── run-migration.mjs
├── src/
│   ├── App.jsx                 # Root component (BrowserRouter + AuthInit + ThemeInit)
│   ├── main.jsx                # ReactDOM.createRoot entry
│   ├── index.css               # Global CSS + Tailwind directives
│   ├── components/
│   │   ├── alerts/             # Alert dialog components
│   │   ├── charts/             # Recharts wrappers
│   │   ├── common/             # LoadingSpinner, etc.
│   │   ├── forms/              # Form components (deposit, withdrawal, etc.)
│   │   ├── layout/             # AppLayout, AuthLayout, Sidebar, Header
│   │   ├── reports/            # Report PDF components
│   │   ├── tables/             # Data table components
│   │   ├── transactions/       # Transaction-specific components
│   │   └── ui/                 # shadcn/ui primitives (button, dialog, etc.)
│   ├── hooks/                  # Custom React hooks
│   ├── lib/
│   │   └── utils.js            # cn() utility (clsx + tailwind-merge)
│   ├── pages/
│   │   ├── NotFoundPage.jsx
│   │   ├── accounts/           # MotherAccounts, HandCash, ProfitAccounts
│   │   ├── auth/               # Login, Register, ForgotPassword
│   │   ├── dashboard/          # DashboardPage
│   │   ├── expenses/           # ExpensesPage
│   │   ├── onboarding/         # CreateBankPage
│   │   ├── reports/            # ReportsPage
│   │   ├── settings/           # BankSettings, ThemeSettings, Profile
│   │   ├── transactions/       # CashIn, Deposit, Withdraw, TransactionHistory
│   │   └── users/              # UserManagementPage
│   ├── routes/
│   │   ├── AppRoutes.jsx       # Central route definitions (lazy loaded)
│   │   └── ProtectedRoute.jsx  # Auth guards (ProtectedRoute, PublicRoute, AdminRoute)
│   ├── services/
│   │   ├── supabaseClient.js   # Supabase client init (uses import.meta.env)
│   │   ├── authService.js      # Auth operations
│   │   ├── bankService.js      # Bank CRUD + expense categories
│   │   ├── transactionService.js # Deposit/Withdraw/CashIn/Expense RPCs
│   │   ├── motherAccountService.js
│   │   ├── handCashService.js
│   │   ├── expenseService.js
│   │   ├── dailyLogService.js
│   │   ├── reportService.js
│   │   ├── userService.js
│   │   └── backupService.js
│   ├── stores/
│   │   ├── authStore.js        # Zustand: user, session, profile
│   │   ├── bankStore.js        # Zustand: bank, userRole, expenseCategories
│   │   ├── themeStore.js       # Zustand: theme management
│   │   └── transactionStore.js # Zustand: recent transactions, refresh
│   ├── themes/
│   │   ├── index.js            # Theme registry
│   │   ├── defaultTheme.js     # Default Blue theme
│   │   └── bankAsiaTheme.js    # Bank Asia Green theme
│   └── utils/
│       ├── constants.js        # DEFAULT_EXPENSE_CATEGORIES, etc.
│       ├── currency.js         # Currency formatting helpers
│       ├── dateHelpers.js      # Date utility functions
│       ├── generateReportPdf.js # jsPDF report generation
│       ├── numberToWords.js    # Number to words conversion
│       └── validators.js       # Zod schemas
├── supabase/
│   ├── migration.sql           # Core schema (tables, RLS, RPCs)
│   ├── fix-rls-policies.sql    # RLS fixes + updated RPCs
│   ├── fix-deposit-and-profiles.sql
│   └── deploy-backup-functions.sql
├── .env.example
├── index.html                  # Vite SPA entry
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
├── vercel.json
├── netlify.toml
└── package.json
```

### Routes Map (from `AppRoutes.jsx`)

| Path                  | Component               | Auth    | Layout    |
| --------------------- | ----------------------- | ------- | --------- |
| `/login`              | LoginPage               | Public  | AuthLayout |
| `/register`           | RegisterPage            | Public  | AuthLayout |
| `/forgot-password`    | ForgotPasswordPage      | Public  | AuthLayout |
| `/create-bank`        | CreateBankPage          | Protected | None    |
| `/` (index)           | DashboardPage           | Protected | AppLayout |
| `/mother-accounts`    | MotherAccountsPage      | Protected | AppLayout |
| `/hand-cash`          | HandCashPage            | Protected | AppLayout |
| `/profit-accounts`    | ProfitAccountsPage      | Protected | AppLayout |
| `/cash-in`            | CashInPage              | Protected | AppLayout |
| `/deposit`            | DepositPage             | Protected | AppLayout |
| `/withdraw`           | WithdrawPage            | Protected | AppLayout |
| `/transactions`       | TransactionHistoryPage  | Protected | AppLayout |
| `/expenses`           | ExpensesPage            | Protected | AppLayout |
| `/reports`            | ReportsPage             | Protected | AppLayout |
| `/users`              | UserManagementPage      | Protected | AppLayout |
| `/settings`           | BankSettingsPage        | Protected | AppLayout |
| `/settings/theme`     | ThemeSettingsPage        | Protected | AppLayout |
| `/profile`            | ProfilePage             | Protected | AppLayout |
| `*`                   | NotFoundPage            | —       | —         |

---

## 2. Target Architecture — Next.js 15 App Router

### Tech Stack (Target)

| Layer              | Technology                                                 |
| ------------------ | ---------------------------------------------------------- |
| Framework          | Next.js 15 (App Router, `app/` directory)                  |
| Routing            | File-system routing (Next.js App Router)                   |
| Rendering          | Server Components by default, Client Components as needed  |
| Styling            | Tailwind CSS 4 (or keep 3.4) + shadcn/ui                  |
| State Management   | Zustand (client-only stores, wrapped in providers)         |
| Forms              | React Hook Form + Zod (unchanged, client components)       |
| Charts             | Recharts (client component only — `"use client"`)          |
| Backend / DB       | Supabase (unchanged — `@supabase/ssr` for Next.js)         |
| Auth               | Supabase Auth via `@supabase/ssr` + Next.js middleware      |
| PDF                | jsPDF + jspdf-autotable (client) / @react-pdf (client)     |
| Toasts             | react-hot-toast or `sonner` (client component)             |
| Deployment         | Vercel (SSR/Edge)                                          |

### Target Directory Structure

```
agent-bank-erp-next/
├── app/
│   ├── layout.jsx              # Root layout (html, body, providers, theme)
│   ├── globals.css             # Tailwind directives + custom CSS
│   ├── not-found.jsx           # 404 page
│   ├── loading.jsx             # Root loading UI
│   ├── (auth)/                 # Route group: public auth pages
│   │   ├── layout.jsx          # AuthLayout wrapper
│   │   ├── login/
│   │   │   └── page.jsx
│   │   ├── register/
│   │   │   └── page.jsx
│   │   └── forgot-password/
│   │       └── page.jsx
│   ├── (app)/                  # Route group: protected app pages
│   │   ├── layout.jsx          # AppLayout (sidebar + header)
│   │   ├── page.jsx            # Dashboard (index route)
│   │   ├── mother-accounts/
│   │   │   └── page.jsx
│   │   ├── hand-cash/
│   │   │   └── page.jsx
│   │   ├── profit-accounts/
│   │   │   └── page.jsx
│   │   ├── cash-in/
│   │   │   └── page.jsx
│   │   ├── deposit/
│   │   │   └── page.jsx
│   │   ├── withdraw/
│   │   │   └── page.jsx
│   │   ├── transactions/
│   │   │   └── page.jsx
│   │   ├── expenses/
│   │   │   └── page.jsx
│   │   ├── reports/
│   │   │   └── page.jsx
│   │   ├── users/
│   │   │   └── page.jsx
│   │   ├── settings/
│   │   │   ├── page.jsx        # Bank settings
│   │   │   └── theme/
│   │   │       └── page.jsx
│   │   └── profile/
│   │       └── page.jsx
│   ├── create-bank/
│   │   └── page.jsx            # Onboarding (protected, no AppLayout)
│   └── api/                    # Route handlers (if needed)
│       └── auth/
│           └── callback/
│               └── route.js    # Supabase auth callback
├── components/
│   ├── ui/                     # shadcn/ui (copied as-is)
│   ├── alerts/
│   ├── charts/                 # All must be "use client"
│   ├── common/
│   ├── forms/                  # All must be "use client"
│   ├── layout/                 # AppLayout, AuthLayout, Sidebar, Header
│   ├── reports/
│   ├── tables/
│   └── transactions/
├── hooks/                      # Custom hooks (all "use client")
├── lib/
│   ├── utils.js                # cn() helper
│   ├── supabase/
│   │   ├── client.js           # Browser Supabase client
│   │   ├── server.js           # Server Supabase client
│   │   └── middleware.js        # Middleware Supabase client
│   └── actions/                # Server Actions (optional)
│       ├── auth.js
│       ├── bank.js
│       └── transactions.js
├── services/                   # Supabase service modules (reused mostly as-is)
│   ├── authService.js
│   ├── bankService.js
│   ├── transactionService.js
│   ├── motherAccountService.js
│   ├── handCashService.js
│   ├── expenseService.js
│   ├── dailyLogService.js
│   ├── reportService.js
│   ├── userService.js
│   └── backupService.js
├── stores/                     # Zustand stores (unchanged, client-only)
│   ├── authStore.js
│   ├── bankStore.js
│   ├── themeStore.js
│   └── transactionStore.js
├── themes/                     # Theme definitions (unchanged)
│   ├── index.js
│   ├── defaultTheme.js
│   └── bankAsiaTheme.js
├── utils/                      # Utility functions (unchanged)
│   ├── constants.js
│   ├── currency.js
│   ├── dateHelpers.js
│   ├── generateReportPdf.js
│   ├── numberToWords.js
│   └── validators.js
├── providers/                  # React Context providers
│   ├── AuthProvider.jsx        # "use client" — initializes auth
│   ├── ThemeProvider.jsx       # "use client" — initializes theme
│   └── ToastProvider.jsx       # "use client" — Toaster component
├── middleware.js                # Next.js middleware (auth guard + session refresh)
├── supabase/                   # SQL migrations (unchanged)
│   ├── migration.sql
│   ├── fix-rls-policies.sql
│   ├── fix-deposit-and-profiles.sql
│   └── deploy-backup-functions.sql
├── scripts/
│   └── run-migration.mjs
├── public/
├── next.config.mjs
├── tailwind.config.js
├── postcss.config.js
├── jsconfig.json (or tsconfig.json)
├── .env.local
└── package.json
```

---

## 3. Conversion Phases

Execute these phases **in order**. Each phase is self-contained and produces a working (or partially working) state.

| Phase | Description                         | Effort |
| ----- | ----------------------------------- | ------ |
| 0     | Scaffold & Configuration            | Low    |
| 1     | Core Infrastructure (Supabase SSR)  | Medium |
| 2     | Authentication & Middleware         | High   |
| 3     | Layout System                       | Medium |
| 4     | Page Migration                      | High   |
| 5     | Components Migration                | Medium |
| 6     | Services → Client/Server split      | Medium |
| 7     | State Management                    | Low    |
| 8     | Theming System                      | Low    |
| 9     | Utilities, Hooks & PDF              | Low    |
| 10    | Supabase Migrations & Scripts       | Low    |
| 11    | Env Variables & Deployment          | Low    |

---

## 4. Phase 0 — Scaffold & Configuration

### Step 0.1: Create Next.js project

```bash
npx create-next-app@latest agent-bank-erp-next --js --app --tailwind --eslint --src-dir=false --import-alias="@/*" --no-turbopack
cd agent-bank-erp-next
```

### Step 0.2: Install all dependencies

```bash
# Core Supabase (SSR variant for Next.js)
npm install @supabase/supabase-js @supabase/ssr

# UI: Radix UI (shadcn primitives)
npm install @radix-ui/react-alert-dialog @radix-ui/react-avatar @radix-ui/react-checkbox \
  @radix-ui/react-dialog @radix-ui/react-dropdown-menu @radix-ui/react-label \
  @radix-ui/react-popover @radix-ui/react-radio-group @radix-ui/react-select \
  @radix-ui/react-separator @radix-ui/react-slot @radix-ui/react-switch \
  @radix-ui/react-tabs @radix-ui/react-toast @radix-ui/react-tooltip

# Forms & Validation
npm install react-hook-form @hookform/resolvers zod

# Charts
npm install recharts

# PDF
npm install @react-pdf/renderer jspdf jspdf-autotable

# State & Utilities
npm install zustand class-variance-authority clsx tailwind-merge
npm install date-fns lucide-react react-hot-toast file-saver
```

### Step 0.3: Configure `jsconfig.json`

```json name=jsconfig.json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./*"]
    }
  }
}
```

### Step 0.4: Configure `next.config.mjs`

```javascript name=next.config.mjs
/** @type {import('next').NextConfig} */
const nextConfig = {
  // Needed for @react-pdf/renderer
  webpack: (config) => {
    config.resolve.alias.canvas = false;
    return config;
  },
  experimental: {
    serverActions: {
      bodySizeLimit: '2mb',
    },
  },
};

export default nextConfig;
```

### Step 0.5: Copy `tailwind.config.js` and `postcss.config.js`

Copy these files directly from the source repo — they work the same in Next.js. Just update the `content` paths:

```javascript name=tailwind.config.js
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: [
    "./app/**/*.{js,jsx}",
    "./components/**/*.{js,jsx}",
    "./lib/**/*.{js,jsx}",
    "./providers/**/*.{js,jsx}",
  ],
  theme: {
    extend: {
      // Copy existing theme extensions from source tailwind.config.js
    },
  },
  plugins: [],
};
```

---

## 5. Phase 1 — Core Infrastructure

### Step 1.1: Supabase Client — Browser (Client Components)

```javascript name=lib/supabase/client.js
"use client";

import { createBrowserClient } from "@supabase/ssr";

export function createClient() {
  return createBrowserClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY
  );
}
```

### Step 1.2: Supabase Client — Server (Server Components / Route Handlers / Server Actions)

```javascript name=lib/supabase/server.js
import { createServerClient } from "@supabase/ssr";
import { cookies } from "next/headers";

export async function createClient() {
  const cookieStore = await cookies();

  return createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY,
    {
      cookies: {
        getAll() {
          return cookieStore.getAll();
        },
        setAll(cookiesToSet) {
          try {
            cookiesToSet.forEach(({ name, value, options }) =>
              cookieStore.set(name, value, options)
            );
          } catch {
            // Ignored in Server Components (read-only)
          }
        },
      },
    }
  );
}
```

### Step 1.3: Supabase Client — Middleware

```javascript name=lib/supabase/middleware.js
import { createServerClient } from "@supabase/ssr";
import { NextResponse } from "next/server";

export async function updateSession(request) {
  let supabaseResponse = NextResponse.next({ request });

  const supabase = createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY,
    {
      cookies: {
        getAll() {
          return request.cookies.getAll();
        },
        setAll(cookiesToSet) {
          cookiesToSet.forEach(({ name, value }) =>
            request.cookies.set(name, value)
          );
          supabaseResponse = NextResponse.next({ request });
          cookiesToSet.forEach(({ name, value, options }) =>
            supabaseResponse.cookies.set(name, value, options)
          );
        },
      },
    }
  );

  const {
    data: { user },
  } = await supabase.auth.getUser();

  // Public routes that don't require auth
  const publicPaths = ["/login", "/register", "/forgot-password"];
  const isPublicPath = publicPaths.some((path) =>
    request.nextUrl.pathname.startsWith(path)
  );

  // Redirect unauthenticated users to login
  if (!user && !isPublicPath) {
    const url = request.nextUrl.clone();
    url.pathname = "/login";
    return NextResponse.redirect(url);
  }

  // Redirect authenticated users away from auth pages
  if (user && isPublicPath) {
    const url = request.nextUrl.clone();
    url.pathname = "/";
    return NextResponse.redirect(url);
  }

  return supabaseResponse;
}
```

### Step 1.4: Backward-Compatible Service Client

To minimize changes in existing service files, create a compatibility wrapper:

```javascript name=services/supabaseClient.js
"use client";

import { createClient } from "@/lib/supabase/client";

// This provides backward compatibility with existing services
// All existing services use: import { supabase } from './supabaseClient';
export const supabase = createClient();
```

> **Important**: This client-side singleton works in client components only. For server-side operations, use `createClient()` from `lib/supabase/server.js`.

---

## 6. Phase 2 — Authentication & Middleware

### Step 2.1: Middleware

```javascript name=middleware.js
import { updateSession } from "@/lib/supabase/middleware";

export async function middleware(request) {
  return await updateSession(request);
}

export const config = {
  matcher: [
    /*
     * Match all request paths except:
     * - _next/static (static files)
     * - _next/image (image optimization)
     * - favicon.ico
     * - public folder assets
     */
    "/((?!_next/static|_next/image|favicon.ico|.*\\.(?:svg|png|jpg|jpeg|gif|webp)$).*)",
  ],
};
```

### Step 2.2: Auth Callback Route Handler

```javascript name=app/api/auth/callback/route.js
import { NextResponse } from "next/server";
import { createClient } from "@/lib/supabase/server";

export async function GET(request) {
  const { searchParams, origin } = new URL(request.url);
  const code = searchParams.get("code");
  const next = searchParams.get("next") ?? "/";

  if (code) {
    const supabase = await createClient();
    const { error } = await supabase.auth.exchangeCodeForSession(code);
    if (!error) {
      return NextResponse.redirect(`${origin}${next}`);
    }
  }

  return NextResponse.redirect(`${origin}/login?error=auth_callback_failed`);
}
```

### Step 2.3: Auth Provider (replaces ProtectedRoute/PublicRoute)

```jsx name=providers/AuthProvider.jsx
"use client";

import { useEffect } from "react";
import { useAuthStore } from "@/stores/authStore";

export function AuthProvider({ children }) {
  const { initialize, initialized } = useAuthStore();

  useEffect(() => {
    initialize();
  }, [initialize]);

  // Middleware handles redirects — this just initializes the client-side store
  return children;
}
```

> **Key change**: The `ProtectedRoute` / `PublicRoute` components from `src/routes/ProtectedRoute.jsx` are **replaced by Next.js middleware**. No more client-side redirect guards.

---

## 7. Phase 3 — Layout System

### Step 3.1: Root Layout

```jsx name=app/layout.jsx
import "@/app/globals.css";
import { AuthProvider } from "@/providers/AuthProvider";
import { ThemeProvider } from "@/providers/ThemeProvider";
import { ToastProvider } from "@/providers/ToastProvider";

export const metadata = {
  title: "AgentBank ERP",
  description: "Multi-tenant agent banking operations system",
};

export default function RootLayout({ children }) {
  return (
    <html lang="en" suppressHydrationWarning>
      <body>
        <AuthProvider>
          <ThemeProvider>
            {children}
            <ToastProvider />
          </ThemeProvider>
        </AuthProvider>
      </body>
    </html>
  );
}
```

### Step 3.2: Toast Provider

```jsx name=providers/ToastProvider.jsx
"use client";

import { Toaster } from "react-hot-toast";

export function ToastProvider() {
  return (
    <Toaster
      position="top-right"
      toastOptions={{
        duration: 3000,
        style: {
          background: "var(--color-surface)",
          color: "var(--color-text)",
          border: "1px solid var(--color-border)",
        },
      }}
    />
  );
}
```

### Step 3.3: Theme Provider

```jsx name=providers/ThemeProvider.jsx
"use client";

import { useEffect } from "react";
import { useThemeStore } from "@/stores/themeStore";

export function ThemeProvider({ children }) {
  const { theme, initTheme } = useThemeStore();

  useEffect(() => {
    initTheme(theme);
  }, []);

  return children;
}
```

### Step 3.4: Auth Route Group Layout

```jsx name=app/(auth)/layout.jsx
// This maps to the existing AuthLayout component
// Import and use the migrated AuthLayout component
import { AuthLayout } from "@/components/layout/AuthLayout";

export default function AuthGroupLayout({ children }) {
  return <AuthLayout>{children}</AuthLayout>;
}
```

> **Note**: The existing `AuthLayout` uses `<Outlet />` from react-router-dom. Replace `<Outlet />` with `{children}` prop.

### Step 3.5: App Route Group Layout

```jsx name=app/(app)/layout.jsx
// This maps to the existing AppLayout component
import { AppLayout } from "@/components/layout/AppLayout";

export default function AppGroupLayout({ children }) {
  return <AppLayout>{children}</AppLayout>;
}
```

> **Note**: The existing `AppLayout` uses `<Outlet />` from react-router-dom. Replace `<Outlet />` with `{children}` prop.

---

## 8. Phase 4 — Page Migration

### Conversion Pattern for Each Page

Every page component that uses hooks, state, or browser APIs must be a client component:

```jsx
// Before (Vite/React):
import { useState } from 'react';
export default function SomePage() { ... }

// After (Next.js):
"use client";
import { useState } from 'react';
export default function SomePage() { ... }
```

### Page File Mapping

| Source File                                          | Target File                              |
| ---------------------------------------------------- | ---------------------------------------- |
| `src/pages/auth/LoginPage.jsx`                       | `app/(auth)/login/page.jsx`              |
| `src/pages/auth/RegisterPage.jsx`                    | `app/(auth)/register/page.jsx`           |
| `src/pages/auth/ForgotPasswordPage.jsx`              | `app/(auth)/forgot-password/page.jsx`    |
| `src/pages/onboarding/CreateBankPage.jsx`            | `app/create-bank/page.jsx`               |
| `src/pages/dashboard/DashboardPage.jsx`              | `app/(app)/page.jsx`                     |
| `src/pages/accounts/MotherAccountsPage.jsx`          | `app/(app)/mother-accounts/page.jsx`     |
| `src/pages/accounts/HandCashPage.jsx`                | `app/(app)/hand-cash/page.jsx`           |
| `src/pages/accounts/ProfitAccountsPage.jsx`          | `app/(app)/profit-accounts/page.jsx`     |
| `src/pages/transactions/CashInPage.jsx`              | `app/(app)/cash-in/page.jsx`             |
| `src/pages/transactions/DepositPage.jsx`             | `app/(app)/deposit/page.jsx`             |
| `src/pages/transactions/WithdrawPage.jsx`            | `app/(app)/withdraw/page.jsx`            |
| `src/pages/transactions/TransactionHistoryPage.jsx`  | `app/(app)/transactions/page.jsx`        |
| `src/pages/expenses/ExpensesPage.jsx`                | `app/(app)/expenses/page.jsx`            |
| `src/pages/reports/ReportsPage.jsx`                  | `app/(app)/reports/page.jsx`             |
| `src/pages/users/UserManagementPage.jsx`             | `app/(app)/users/page.jsx`               |
| `src/pages/settings/BankSettingsPage.jsx`            | `app/(app)/settings/page.jsx`            |
| `src/pages/settings/ThemeSettingsPage.jsx`           | `app/(app)/settings/theme/page.jsx`      |
| `src/pages/settings/ProfilePage.jsx`                 | `app/(app)/profile/page.jsx`             |
| `src/pages/NotFoundPage.jsx`                         | `app/not-found.jsx`                      |

### Required Changes in EVERY Page

1. **Add `"use client";`** at the top (all pages use hooks/state)
2. **Remove `export default` if named differently** — Next.js pages must `export default`
3. **Replace `useNavigate()`** → `useRouter()` from `next/navigation`
4. **Replace `useLocation()`** → `usePathname()` from `next/navigation`
5. **Replace `useParams()`** → `useParams()` from `next/navigation` (same name, different import)
6. **Replace `useSearchParams()`** → `useSearchParams()` from `next/navigation`
7. **Replace `<Link to="...">`** → `<Link href="...">` from `next/link`
8. **Replace `<Navigate to="..." replace />`** → `redirect("/...")` from `next/navigation`

---

## 9. Phase 5 — Components Migration

### Rules for Component Migration

| Component Type   | Directive Needed  | Reason |
| ---------------- | ----------------- | ------ |
| `ui/*`           | `"use client"`    | Uses Radix UI (interactive) |
| `charts/*`       | `"use client"`    | Uses Recharts (browser-only) |
| `forms/*`        | `"use client"`    | Uses react-hook-form + state |
| `tables/*`       | `"use client"`    | Uses state, sorting, filtering |
| `alerts/*`       | `"use client"`    | Uses Radix AlertDialog |
| `transactions/*` | `"use client"`    | Uses state + forms |
| `reports/*`      | `"use client"`    | Uses @react-pdf (browser) |
| `common/*`       | Check each file   | LoadingSpinner can be server |
| `layout/*`       | `"use client"`    | Uses hooks, navigation, state |

### Layout Components — Critical Changes

#### `AppLayout.jsx`

```diff
- import { Outlet } from 'react-router-dom';
+ // No import needed — children prop is used

  export function AppLayout({ children }) {
    return (
      <div className="flex h-screen">
        <Sidebar />
        <div className="flex-1 flex flex-col">
          <Header />
-         <main><Outlet /></main>
+         <main>{children}</main>
        </div>
      </div>
    );
  }
```

#### `AuthLayout.jsx`

```diff
- import { Outlet } from 'react-router-dom';
+ // No import needed

  export function AuthLayout({ children }) {
    return (
      <div className="auth-container">
-       <Outlet />
+       {children}
      </div>
    );
  }
```

### All `<Link>` Component Changes

```diff
- import { Link } from 'react-router-dom';
+ import Link from 'next/link';

- <Link to="/dashboard">Dashboard</Link>
+ <Link href="/dashboard">Dashboard</Link>
```

---

## 10. Phase 6 — Services → Server Actions / Route Handlers

### Strategy: Keep Services as Client-Side (Minimal Change)

Since all existing services use the Supabase client with `import { supabase } from './supabaseClient'` and operate on the client side, **the simplest approach is to keep them as-is** and use them from `"use client"` components.

### Required Change in `supabaseClient.js`

```diff
- const supabaseUrl = import.meta.env.VITE_SUPABASE_URL;
- const supabaseAnonKey = import.meta.env.VITE_SUPABASE_ANON_KEY;
+ // In Next.js, client-side env vars use NEXT_PUBLIC_ prefix
+ // This file is now just a re-export — see lib/supabase/client.js
```

**New `services/supabaseClient.js`**:

```javascript name=services/supabaseClient.js
"use client";
import { createClient } from "@/lib/supabase/client";
export const supabase = createClient();
```

> **That's it.** All other service files (`authService.js`, `bankService.js`, `transactionService.js`, etc.) work unchanged because they import from this single file.

### Optional: Server Actions for Sensitive Operations

For operations that should not expose the anon key, you can create server actions:

```javascript name=lib/actions/auth.js
"use server";

import { createClient } from "@/lib/supabase/server";
import { redirect } from "next/navigation";

export async function signIn(formData) {
  const supabase = await createClient();
  const { error } = await supabase.auth.signInWithPassword({
    email: formData.get("email"),
    password: formData.get("password"),
  });

  if (error) {
    return { error: error.message };
  }

  redirect("/");
}

export async function signUp(formData) {
  const supabase = await createClient();
  const { error } = await supabase.auth.signUp({
    email: formData.get("email"),
    password: formData.get("password"),
    options: {
      data: { full_name: formData.get("fullName") },
    },
  });

  if (error) {
    return { error: error.message };
  }

  redirect("/login?message=Check your email to verify your account");
}

export async function signOut() {
  const supabase = await createClient();
  await supabase.auth.signOut();
  redirect("/login");
}
```

---

## 11. Phase 7 — State Management

### Zustand stores work as-is in Next.js

All Zustand stores are client-only. No changes needed to the store logic itself.

**Only change**: The `authStore.js` uses `authService` which references `window.location.origin` in `resetPassword`. Replace with:

```diff
// In authService.js resetPassword method:
- redirectTo: `${window.location.origin}/reset-password`,
+ redirectTo: `${typeof window !== 'undefined' ? window.location.origin : ''}/reset-password`,
```

### Zustand Hydration Safety (Optional)

For SSR safety, wrap store usage:

```jsx name=hooks/useStore.js
"use client";

import { useState, useEffect } from "react";

export function useStore(store, selector) {
  const storeValue = store(selector);
  const [value, setValue] = useState(undefined);

  useEffect(() => {
    setValue(storeValue);
  }, [storeValue]);

  return value;
}
```

---

## 12. Phase 8 — Theming System

### No changes needed

The themes directory (`themes/index.js`, `defaultTheme.js`, `bankAsiaTheme.js`) and `themeStore.js` work exactly the same.

The `ThemeProvider` component (Phase 3) handles initialization. The `document.documentElement.setAttribute()` call in `themeStore.js` works fine in client components.

---

## 13. Phase 9 — Utilities, Hooks & PDF

### Utils — Direct Copy

All files in `src/utils/` can be copied directly to `utils/`:

- `constants.js` — No changes
- `currency.js` — No changes
- `dateHelpers.js` — No changes
- `numberToWords.js` — No changes
- `validators.js` — No changes
- `generateReportPdf.js` — No changes (used in client components only)

### `lib/utils.js` — Direct Copy

```javascript name=lib/utils.js
import { clsx } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs) {
  return twMerge(clsx(inputs));
}
```

### Hooks — Add `"use client"` directive

Copy all hooks from `src/hooks/` to `hooks/` and add `"use client"` at the top of each file.

### PDF Generation

`generateReportPdf.js` uses `jspdf` which requires the browser. It's already only called from client components (ReportsPage), so no changes needed. Just ensure the calling component has `"use client"`.

---

## 14. Phase 10 — Supabase Migrations & Scripts

### Direct Copy

- `supabase/migration.sql` → `supabase/migration.sql`
- `supabase/fix-rls-policies.sql` → `supabase/fix-rls-policies.sql`
- `supabase/fix-deposit-and-profiles.sql` → `supabase/fix-deposit-and-profiles.sql`
- `supabase/deploy-backup-functions.sql` → `supabase/deploy-backup-functions.sql`
- `scripts/run-migration.mjs` → `scripts/run-migration.mjs`

**No changes needed.** The SQL migrations and Supabase schema are backend-only and framework-agnostic.

---

## 15. Phase 11 — Environment Variables & Deployment

### Environment Variables Rename

| Old (Vite)                  | New (Next.js)                        |
| --------------------------- | ------------------------------------ |
| `VITE_SUPABASE_URL`         | `NEXT_PUBLIC_SUPABASE_URL`           |
| `VITE_SUPABASE_ANON_KEY`    | `NEXT_PUBLIC_SUPABASE_ANON_KEY`      |
| `VITE_APP_NAME`             | `NEXT_PUBLIC_APP_NAME`               |
| `VITE_APP_VERSION`          | `NEXT_PUBLIC_APP_VERSION`            |
| `SUPABASE_ACCESS_TOKEN`     | `SUPABASE_ACCESS_TOKEN` (unchanged)  |

### New `.env.local`

```dotenv name=.env.local.example
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
NEXT_PUBLIC_APP_NAME=AgentBank ERP
NEXT_PUBLIC_APP_VERSION=2.0.0

# Server-only (no NEXT_PUBLIC_ prefix)
SUPABASE_ACCESS_TOKEN=your-access-token
```

### Global Search-Replace for Env Vars

In **all service files** and **any file** that references env vars:

```diff
- import.meta.env.VITE_SUPABASE_URL
+ process.env.NEXT_PUBLIC_SUPABASE_URL

- import.meta.env.VITE_SUPABASE_ANON_KEY
+ process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY

- import.meta.env.VITE_APP_NAME
+ process.env.NEXT_PUBLIC_APP_NAME
```

### Deployment — `vercel.json`

Delete `vercel.json` and `netlify.toml`. Next.js on Vercel needs **no configuration file** — it auto-detects the framework.

### Package.json Scripts

```json name=package.json (scripts section)
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "migrate": "node scripts/run-migration.mjs",
    "prebuild": "node scripts/run-migration.mjs"
  }
}
```

### Files to DELETE

- `index.html` — Not needed (Next.js generates HTML)
- `vite.config.js` — Replaced by `next.config.mjs`
- `vercel.json` — Not needed for Next.js on Vercel
- `netlify.toml` — Not needed
- `src/main.jsx` — Not needed (Next.js has its own entry)
- `src/App.jsx` — Logic moved to `app/layout.jsx` + providers
- `src/routes/AppRoutes.jsx` — Replaced by file-system routing
- `src/routes/ProtectedRoute.jsx` — Replaced by middleware

---

## 16. File-by-File Mapping Table

### Files to COPY (with `"use client"` added)

| Source                              | Destination                          | Changes |
| ----------------------------------- | ------------------------------------ | ------- |
| `src/components/ui/*`               | `components/ui/*`                    | Add `"use client"` to each |
| `src/components/alerts/*`           | `components/alerts/*`                | Add `"use client"` |
| `src/components/charts/*`           | `components/charts/*`                | Add `"use client"` |
| `src/components/common/*`           | `components/common/*`                | Check each — spinners may not need it |
| `src/components/forms/*`            | `components/forms/*`                 | Add `"use client"` |
| `src/components/reports/*`          | `components/reports/*`               | Add `"use client"` |
| `src/components/tables/*`           | `components/tables/*`                | Add `"use client"` |
| `src/components/transactions/*`     | `components/transactions/*`          | Add `"use client"` |
| `src/stores/*`                      | `stores/*`                           | No changes |
| `src/themes/*`                      | `themes/*`                           | No changes |
| `src/utils/*`                       | `utils/*`                            | No changes |
| `src/lib/utils.js`                  | `lib/utils.js`                       | No changes |
| `src/hooks/*`                       | `hooks/*`                            | Add `"use client"` |
| `src/index.css`                     | `app/globals.css`                    | No changes |
| `supabase/*`                        | `supabase/*`                         | No changes |
| `scripts/*`                         | `scripts/*`                          | No changes |
| `public/*`                          | `public/*`                           | No changes |

### Files to REWRITE

| Source                                  | Destination                         | Changes |
| --------------------------------------- | ----------------------------------- | ------- |
| `src/App.jsx`                           | `app/layout.jsx` + providers        | Complete rewrite |
| `src/main.jsx`                          | DELETE                              | — |
| `src/routes/AppRoutes.jsx`              | File-system routing (app/ dirs)     | Complete rewrite |
| `src/routes/ProtectedRoute.jsx`         | `middleware.js`                     | Complete rewrite |
| `src/services/supabaseClient.js`        | `lib/supabase/client.js` + `server.js` | Complete rewrite |
| `src/components/layout/AppLayout.jsx`   | `components/layout/AppLayout.jsx`   | `Outlet` → `children` |
| `src/components/layout/AuthLayout.jsx`  | `components/layout/AuthLayout.jsx`  | `Outlet` → `children` |

---

## 17. Key Conversion Patterns (Copy-Paste Reference)

### Pattern 1: Navigation

```diff
- import { useNavigate } from 'react-router-dom';
+ import { useRouter } from 'next/navigation';

- const navigate = useNavigate();
+ const router = useRouter();

- navigate('/dashboard');
+ router.push('/dashboard');

- navigate(-1);
+ router.back();

- navigate('/login', { replace: true });
+ router.replace('/login');
```

### Pattern 2: Current URL

```diff
- import { useLocation } from 'react-router-dom';
+ import { usePathname } from 'next/navigation';

- const location = useLocation();
- const currentPath = location.pathname;
+ const pathname = usePathname();
```

### Pattern 3: Links

```diff
- import { Link } from 'react-router-dom';
+ import Link from 'next/link';

- <Link to="/settings">Settings</Link>
+ <Link href="/settings">Settings</Link>
```

### Pattern 4: Programmatic Redirect (in server code)

```diff
- import { Navigate } from 'react-router-dom';
- return <Navigate to="/login" replace />;
+ import { redirect } from 'next/navigation';
+ redirect('/login');
```

### Pattern 5: Dynamic Imports / Code Splitting

```diff
// Not needed in Next.js — pages are automatically code-split
- const DashboardPage = lazy(() => import('@/pages/dashboard/DashboardPage'));
+ // Just use normal imports in page.jsx files
```

### Pattern 6: Environment Variables

```diff
- import.meta.env.VITE_SUPABASE_URL
+ process.env.NEXT_PUBLIC_SUPABASE_URL
```

---

## 18. Testing Checklist

After each phase, verify:

- [ ] **Phase 0**: `npm run dev` starts without errors
- [ ] **Phase 1**: Supabase client initializes (check console for connection)
- [ ] **Phase 2**: Unauthenticated access to `/` redirects to `/login`
- [ ] **Phase 2**: Authenticated access to `/login` redirects to `/`
- [ ] **Phase 3**: Layouts render correctly (sidebar, header visible)
- [ ] **Phase 4**: All pages render and are accessible
- [ ] **Phase 5**: Forms work (deposit, withdrawal, etc.)
- [ ] **Phase 5**: Charts render on dashboard
- [ ] **Phase 6**: Supabase operations work (CRUD, RPCs)
- [ ] **Phase 7**: Zustand stores persist state correctly
- [ ] **Phase 8**: Theme switching works
- [ ] **Phase 9**: PDF export works
- [ ] **Phase 11**: `npm run build` succeeds with no errors
- [ ] **Phase 11**: Production deployment on Vercel works

---

## 19. Copilot Agent Prompts

Use these prompts in order with **Copilot CLI** or **VS Code Copilot Chat** (Claude Opus 4.6):

### Prompt 0: Scaffold

```
Read Conversion-Doc.md (Phase 0). Create a new Next.js 15 project using App Router with 
JavaScript. Install all dependencies listed. Set up jsconfig.json, next.config.mjs, 
tailwind.config.js, and postcss.config.js as specified.
```

### Prompt 1: Supabase Infrastructure

```
Read Conversion-Doc.md (Phase 1). Create the three Supabase client files in lib/supabase/ 
(client.js, server.js, middleware.js) and the backward-compatible services/supabaseClient.js. 
Follow the exact code from the doc.
```

### Prompt 2: Auth & Middleware

```
Read Conversion-Doc.md (Phase 2). Create middleware.js at project root, 
app/api/auth/callback/route.js, and providers/AuthProvider.jsx. 
These replace the old ProtectedRoute/PublicRoute components.
```

### Prompt 3: Layouts

```
Read Conversion-Doc.md (Phase 3). Create app/layout.jsx (root layout), 
providers/ThemeProvider.jsx, providers/ToastProvider.jsx, 
app/(auth)/layout.jsx, and app/(app)/layout.jsx. 
Migrate src/components/layout/AppLayout.jsx and AuthLayout.jsx — 
replace Outlet with children prop and react-router-dom imports with next/navigation.
```

### Prompt 4: Migrate All Pages

```
Read Conversion-Doc.md (Phase 4). For each page listed in the File Mapping table, 
create the corresponding app/ directory page.jsx file. Copy the component code from the 
source, add "use client" directive, replace all react-router-dom imports 
(useNavigate→useRouter, useLocation→usePathname, Link to→Link href, Navigate→redirect). 
Do all 20 pages.
```

### Prompt 5: Migrate All Components

```
Read Conversion-Doc.md (Phase 5). Copy all component directories from src/components/ to 
components/. Add "use client" to every file that uses hooks, state, event handlers, or 
browser APIs. Replace any react-router-dom usage. Replace Outlet with children.
```

### Prompt 6: Services

```
Read Conversion-Doc.md (Phase 6). Update services/supabaseClient.js to use the new 
Next.js Supabase client. Replace all import.meta.env references with process.env in 
service files. Optionally create server actions in lib/actions/ for auth operations.
```

### Prompt 7: Stores, Themes, Utils

```
Read Conversion-Doc.md (Phases 7-9). Copy stores/, themes/, utils/, hooks/, and lib/utils.js. 
Add "use client" to hooks. Fix the window.location.origin issue in authService.js with a 
typeof window check. No other changes needed.
```

### Prompt 8: Finalize

```
Read Conversion-Doc.md (Phases 10-11). Copy supabase/ and scripts/ directories. 
Create .env.local.example with NEXT_PUBLIC_ prefixed vars. Update package.json scripts. 
Delete index.html, vite.config.js, vercel.json, netlify.toml, src/main.jsx, src/App.jsx, 
and src/routes/. Run npm run build and fix any errors.
```

---

## Summary of Critical Changes

| Area                  | Old (Vite + React Router)          | New (Next.js App Router)                |
| --------------------- | ---------------------------------- | --------------------------------------- |
| Entry Point           | `index.html` + `main.jsx`         | `app/layout.jsx`                        |
| Routing               | `react-router-dom` (AppRoutes.jsx) | File-system routing (`app/` dirs)       |
| Auth Guards           | `ProtectedRoute` component         | `middleware.js` + Supabase SSR          |
| Layout                | `<Outlet />`                       | `{children}` prop                       |
| Navigation            | `useNavigate()`                    | `useRouter()` from `next/navigation`    |
| Links                 | `<Link to="...">`                 | `<Link href="...">`                    |
| Env Vars              | `import.meta.env.VITE_*`          | `process.env.NEXT_PUBLIC_*`             |
| Supabase Client       | Single client (`createClient`)     | 3 clients (browser, server, middleware) |
| Code Splitting        | `React.lazy()` + `Suspense`       | Automatic per-page splitting            |
| Deployment Config     | `vercel.json` + `netlify.toml`     | None needed (auto-detected)             |

---

> **Estimated conversion time**: ~4-6 hours with Copilot agent assistance, following the phase-by-phase prompts above.