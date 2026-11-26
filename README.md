# Jeme'a

> **Jeme'a** (from the Amharic word for *team* or *crew*) is a modern Kanban & sprint workspace built with Next.js 16, React 19, TypeScript, Tailwind CSS v4, and `@dnd-kit`. It combines a command-center analytics dashboard, interactive drag-and-drop boards, checklists, custom labels, board templates, task comments, undo history, and keyboard-first shortcuts in synchronized Light and Dark modes.

---

## Features

### Workspace & Kanban Execution
- **Command-Center Dashboard**: Real-time KPI cards, **Workflow Pulse** stage distribution chart, **Checklist Progress** completion gauge, quick-launch **Board Templates**, and **Priority Actions** queue.
- **Drag-and-Drop Boards**: Reorder tasks within or across columns smoothly with `@dnd-kit`, customize board themes and column titles, and filter cards by priority, label, or due date.
- **Subtasks & Checklists**: Break deliverables into trackable checklist items with live completion counts on cards and inside the task drawer.
- **Custom Labels**: Create color-coded board labels, assign multiple tags per task, and filter boards around specific workstreams.
- **Board Templates**: Bootstrap boards from 5 pre-configured workflows:
  - **Standard Kanban** (`Free`)
  - **Agile Sprint** (`Pro`)
  - **Bug Triage** (`Pro`)
  - **Product Launch** (`Enterprise`)
  - **Content Calendar** (`Enterprise`)
- **Task Comments**: Persistent per-card discussion threads inside the task detail dialog.
- **Undo Last Action**: Bounded LIFO undo stack (`Ctrl+Z` / `Cmd+Z` or toolbar **Undo**) for card moves, task updates, and column changes.
- **Keyboard Shortcuts**: Navigate and operate boards without leaving the keyboard (`?` to open the live reference modal).
- **Light & Dark Themes**: Cool alabaster Light Mode and deep midnight navy Dark Mode powered by `next-themes` with instant `T` shortcut toggling.

---

## Subscription Tiers & Feature Matrix

Feature limits and capabilities scale across **Free**, **Pro**, and **Enterprise** plans (defined in [`lib/plans.ts`](lib/plans.ts) and switchable live from `/pricing`):

| Capability | Free (`$0/mo`) | Pro (`$9.99/mo`) | Enterprise (`$29.99/mo`) |
| :--- | :--- | :--- | :--- |
| **Active Boards** | 1 board | Unlimited | Unlimited |
| **Subtasks & Checklists** | Up to 3 per task | Unlimited | Unlimited |
| **Custom Labels** | Locked | Up to 5 per board | Unlimited |
| **Board Templates** | Standard Kanban (1) | Starter (3 templates) | All 5 templates |
| **Task Comments** | Locked | Enabled | Enabled |
| **Undo Last Action** | Locked | 1-step Undo (`Ctrl+Z`) | 20-step Undo history |
| **Keyboard Shortcuts** | Basic (`?`, `N`, `F`, `T`) | Full Board (`L`, `Ctrl+Z`, `1–3`) | Power Nav (`G+D`, `G+P`) |

---

## Keyboard Shortcuts

| Shortcut | Action | Minimum Plan |
| :--- | :--- | :--- |
| `?` | Open keyboard shortcuts reference | Free |
| `T` | Toggle Light / Dark mode | Free |
| `N` | Create new task (board) or board (dashboard) | Free |
| `F` | Open filter panel | Free |
| `Esc` | Close open dialog | Free |
| `Ctrl + Z` | Undo last board action | Pro |
| `L` | Manage custom board labels | Pro |
| `1` – `3` | Filter by Low / Medium / High priority | Pro |
| `G` then `D` | Jump to Dashboard | Enterprise |
| `G` then `P` | Jump to Plans & Pricing | Enterprise |

---

## Screenshots

### Landing Page (Light Mode)
![Jeme'a Home Page](docs/screenshots/home-light.png)

### Command-Center Dashboard (Dark Mode)
![Jeme'a Dashboard Dark Mode](docs/screenshots/dashboard-dark.png)

### Command-Center Dashboard (Light Mode)
![Jeme'a Dashboard Light Mode](docs/screenshots/dashboard-light.png)

### Interactive Kanban Board (Dark Mode)
![Jeme'a Kanban Board](docs/screenshots/board-dark.png)

### Plans & Feature Tiers
![Jeme'a Pricing & Feature Matrix](docs/screenshots/pricing-dark.png)

---

## Project File Structure

```text
.
├── app/
│   ├── (auth)/
│   │   ├── sign-in/[[...sign-in]]/page.tsx   # Sign-in route
│   │   └── sign-up/[[...sign-up]]/page.tsx   # Sign-up route
│   ├── boards/[id]/page.tsx                  # Interactive Kanban board page
│   ├── dashboard/
│   │   ├── layout.tsx                        # Plan context wrapper for dashboard
│   │   └── page.tsx                          # Command-center dashboard page
│   ├── pricing/page.tsx                      # Subscription tiers & comparison matrix
│   ├── apple-icon.png                        # Jeme'a Apple touch icon (180x180)
│   ├── favicon.ico                           # Jeme'a multi-resolution favicon
│   ├── icon.png                              # Jeme'a app icon (64x64)
│   ├── globals.css                           # Tailwind v4 & Light/Dark design tokens
│   ├── layout.tsx                            # Root metadata, fonts, and providers
│   ├── not-found.tsx                         # Custom 404 route
│   └── page.tsx                              # Public landing page
├── components/
│   ├── common/
│   │   ├── BaseDialog.tsx                    # Reusable Radix dialog wrapper
│   │   ├── Error.tsx                         # Error state display
│   │   ├── JemeaLogo.tsx                     # Brand emblem & Jeme'a wordmark
│   │   ├── KeyboardShortcutsDialog.tsx       # Plan-aware shortcuts reference modal
│   │   └── ThemeToggle.tsx                   # Light / Dark mode switcher
│   ├── layout/
│   │   ├── Footer.tsx                        # Public footer
│   │   ├── Navbar.tsx                        # Top navigation bar
│   │   └── WorkspaceShell.tsx                # Sidebar + header command shell & hotkeys
│   ├── page-partial/
│   │   ├── home/                             # Landing hero, features, pricing, CTA
│   │   └── not-found/                        # 404 view partial
│   ├── skeletons/                            # Loading skeletons for boards & stats
│   └── ui/                                   # Base UI primitives (button, card, dialog, etc.)
├── docs/
│   └── screenshots/                          # App screenshots referenced in README
├── features/
│   ├── auth/components/                      # AuthForm, Login, SignUp views
│   ├── boards/
│   │   ├── components/                       # Board, Columns, SortableTask, TaskDetailDialog,
│   │   │                                     # ManageLabelsDialog, FilterDialog, CRUD dialogs
│   │   ├── constants/                        # Color & priority constants
│   │   ├── hooks/useBoard.ts                 # Board state, DnD, labels, checklists, undo
│   │   └── utils/                            # Priority badge & column helpers
│   ├── dashboard/
│   │   ├── components/                       # Dashboard, StatsSection, BoardsSection,
│   │   │                                     # CreateBoardDialog, UpgradeDialog, FilterDialog
│   │   ├── contexts/PlanContext.tsx          # Active plan state & capability checks
│   │   └── hooks/                            # useBoards & usePlan hooks
│   └── pricing/components/Pricing.tsx        # Interactive plan switcher & feature matrix
├── lib/
│   ├── board-history.ts                      # Bounded LIFO undo history stack
│   ├── features.test.ts                      # Unit tests for plans, templates, undo, metrics
│   ├── plans.ts                              # Free / Pro / Enterprise limits & helpers
│   ├── services.ts                           # Local workspace store & board/task data service
│   ├── supabase/                             # Data models & Supabase server helper
│   ├── templates.ts                          # 5 pre-built board templates
│   ├── utils.ts                              # Classname merge utility
│   └── workspace-metrics.ts                  # Dashboard KPI, pulse, and checklist aggregators
├── providers/
│   ├── AuthProvider.tsx                      # Local session & plan state provider
│   ├── SupabaseProvider.tsx                  # Workspace data context provider
│   └── ThemeProvider.tsx                     # next-themes Light/Dark theme provider
├── public/
│   └── favicon.ico                           # Public favicon fallback matching Jeme'a logo
├── .env.example                              # Optional Clerk & Supabase environment variables
├── next.config.ts                            # Next.js configuration
├── package.json                              # Scripts & dependencies
└── tsconfig.json                             # TypeScript configuration
```

---

## Tech Stack

- **Framework**: [Next.js 16](https://nextjs.org/) (App Router, Turbopack) & [React 19](https://react.dev/)
- **Language**: [TypeScript 5](https://www.typescriptlang.org/)
- **Styling**: [Tailwind CSS v4](https://tailwindcss.com/) & `tw-animate-css`
- **Drag & Drop**: [`@dnd-kit/core`](https://dndkit.com/) & `@dnd-kit/sortable`
- **UI Primitives & Icons**: [Radix UI](https://www.radix-ui.com/), [Lucide React](https://lucide.dev/), and [`next-themes`](https://github.com/pacocoursey/next-themes)
- **Auth & Persistence**: Local browser workspace persistence out of the box, with optional [Clerk](https://clerk.com/) and [Supabase](https://supabase.com/) configuration

---

## Run Locally

### Prerequisites
- **Node.js** `20.9.0` or newer

### 1. Install dependencies

```bash
npm install
```

### 2. Configure environment variables (optional)

Jeme'a runs immediately in local workspace mode with pre-seeded demo boards, subtasks, labels, comments, and live plan switching. If you connect external Clerk/Supabase services, copy `.env.example` to `.env.local`:

```bash
cp .env.example .env.local
```

```env
# Clerk Authentication (optional - mocked locally if unset)
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=

# Supabase Database (optional - mocked locally if unset)
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=
```

### 3. Start the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start the Next.js development server on port `3000` |
| `npm run build` | Build the production bundle with Turbopack |
| `npm run start` | Start the production server |
| `npm run lint` | Run ESLint across the codebase |
| `npx tsx --test lib/features.test.ts` | Run unit tests for plans, templates, undo stack, and dashboard metrics |
