# Jeme'a — Project Management, Made Clear

A modern Kanban workspace for organizing projects, managing tasks, and keeping work moving.

Jeme'a brings boards, task management, sprint workflows, and workspace insights together in one interface. It combines familiar Kanban functionality with productivity features such as drag-and-drop task organization, checklists, custom labels, task discussions, keyboard shortcuts, and action history.

Built with **Next.js 16, React 19, and TypeScript**.

---

## Screenshots

### Landing Page — Light Mode
![Jeme'a Home Page](docs/screenshots/home-light.png)

### Command-Center Dashboard — Dark Mode
![Jeme'a Dashboard Dark Mode](docs/screenshots/dashboard-dark.png)

### Command-Center Dashboard — Light Mode
![Jeme'a Dashboard Light Mode](docs/screenshots/dashboard-light.png)

### Interactive Kanban Board — Dark Mode
![Jeme'a Kanban Board](docs/screenshots/board-dark.png)

### Plans & Feature Tiers
![Jeme'a Pricing & Feature Matrix](docs/screenshots/pricing-dark.png)

---

## Features

### Workspace & Kanban
- **Command-center dashboard** with KPI cards, workflow distribution, checklist progress, board templates, and a priority actions queue.
- **Drag-and-drop boards** to move tasks within and across columns.
- **Customizable boards** with editable themes and column titles.
- **Task filtering** by priority, label, and due date.
- **Subtasks and checklists** with completion counts.
- **Custom labels** with multiple tags per task.
- **Task comments** for keeping discussions alongside the work.
- **Undo supported actions** with a bounded history stack.

### Templates & Productivity
- Five predefined workflows: Standard Kanban, Agile Sprint, Bug Triage, Product Launch, and Content Calendar.
- Keyboard shortcuts for common actions and navigation.
- Light and dark themes, including a keyboard toggle.
- Plan-aware feature limits and a pricing comparison page.

## Plans

Jeme'a includes three configurable tiers. The limits are defined in `lib/plans.ts` and can be explored through the application's pricing page.

| Capability | Free | Pro | Enterprise |
|---|---:|---:|---:|
| Active boards | 1 | Unlimited | Unlimited |
| Checklists per task | Up to 3 | Unlimited | Unlimited |
| Custom labels | — | Up to 5 per board | Unlimited |
| Board templates | 1 | 3 | 5 |
| Task comments | — | Yes | Yes |
| Undo history | — | 1 step | 20 steps |
| Keyboard shortcuts | Basic | Advanced | Full navigation |

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `?` | Open the keyboard shortcuts reference |
| `T` | Toggle light/dark mode |
| `N` | Create a task or board |
| `F` | Open the filter panel |
| `Esc` | Close an open dialog |
| `Ctrl + Z` / `Cmd + Z` | Undo the last supported action |
| `L` | Manage custom labels |
| `1` – `3` | Filter by Low / Medium / High priority |
| `G` then `D` | Navigate to the dashboard |
| `G` then `P` | Navigate to plans and pricing |

Some shortcuts are available only on specific plans.

---

## Tech Stack

| Technology | Role |
|---|---|
| [Next.js 16](https://nextjs.org/) | Application framework and routing |
| [React 19](https://react.dev/) | User interface |
| [TypeScript](https://www.typescriptlang.org/) | Type safety |
| [Tailwind CSS v4](https://tailwindcss.com/) | Styling |
| [dnd-kit](https://dndkit.com/) | Drag-and-drop interactions |
| [Radix UI](https://www.radix-ui.com/) | Accessible UI primitives |
| [Lucide React](https://lucide.dev/) | Icons |
| [next-themes](https://github.com/pacocoursey/next-themes) | Theme management |
| [Supabase](https://supabase.com/) | Optional database integration |
| [Clerk](https://clerk.com/) | Optional authentication integration |

---

## Getting Started

### Prerequisites
- Node.js 20.9.0 or newer
- npm

### 1. Clone the repository

```bash
git clone https://github.com/bigchill273/jemea.git
cd jemea
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables (optional)

Jeme'a can run in local workspace mode without connecting external services. If you want to configure Clerk and Supabase, copy the example environment file:

```bash
cp .env.example .env.local
```

Then add your own credentials:

```env
# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=

# Supabase
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=
```

Never commit real credentials or your `.env.local` file.

### 4. Start the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run start` | Run the production server |
| `npm run lint` | Run ESLint |
| `npx tsx --test lib/features.test.ts` | Run the feature and utility tests |

---

## Project Structure

```text
.
├── app/
│   ├── (auth)/                 # Sign-in and sign-up routes
│   ├── boards/[id]/            # Individual Kanban board
│   ├── dashboard/              # Workspace dashboard
│   ├── pricing/                # Plans and feature comparison
│   └── page.tsx                # Public landing page
├── components/
│   ├── common/                 # Shared components
│   ├── layout/                 # Navigation and workspace shell
│   ├── page-partial/           # Landing page sections
│   ├── skeletons/              # Loading states
│   └── ui/                     # Reusable UI primitives
├── features/
│   ├── auth/                   # Authentication UI
│   ├── boards/                 # Boards, tasks, and board interactions
│   ├── dashboard/              # Dashboard and workspace logic
│   └── pricing/                # Pricing interface
├── lib/
│   ├── plans.ts                # Plan limits and feature definitions
│   ├── templates.ts            # Board templates
│   ├── services.ts             # Workspace data services
│   ├── board-history.ts        # Undo history
│   ├── workspace-metrics.ts    # Dashboard metrics
│   └── features.test.ts        # Unit tests
├── providers/                  # Application context providers
├── public/                     # Static assets
└── docs/
    └── screenshots/            # Screenshots used in this README
```

---

## Background, Attribution & Independent Work

Jeme'a is a **learning project derived from and inspired by** [Mshandev's Trello-Clone](https://github.com/Mshandev/Trello-Clone). The upstream project provided the starting point for exploring a Trello-style application built with Next.js, task boards, and drag-and-drop interactions.

This repository is not presented as an entirely original implementation. The work in this version includes independent changes and extensions, including:

- A redesigned Jeme'a product identity, landing page, and application presentation.
- A command-center dashboard with workflow and checklist metrics.
- Five board templates for different workflows.
- Expanded task organization with checklists, custom labels, and task comments.
- An undo-history system for supported board actions.
- Keyboard-first shortcuts and navigation.
- A plan-aware feature matrix and pricing experience.
- Light and dark theme support.
- A reorganized feature-oriented application structure and associated tests.

The upstream project and this implementation may differ in architecture and behavior. Please refer to the linked source repository for the original project. The items above describe the additions and changes made in this Jeme'a repository.

---

## Project Status

Jeme'a is a personal development project. Features and integrations may change as the project continues to evolve.

## Author

**Natty** — Full-Stack Developer & Computer Science Student

- GitHub: [@bigchill273](https://github.com/bigchill273)
- LinkedIn: [nate273](https://linkedin.com/in/nate273)
- Portfolio: [natnaelshumet.vercel.app](https://natnaelshumet.vercel.app)

---

## License

The MIT License in this repository applies to the original contributions made by the repository author. The upstream project and any third-party components remain subject to their respective rights and licenses. See [LICENSE](LICENSE) for details.

<p align="center">
  Built with care using Next.js, React, and TypeScript.
</p>
