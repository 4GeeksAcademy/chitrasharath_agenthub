# AgentHub Admin Panel Specificiations

## Company & Project Overview

### Company Overview

- AgentHub is a company building a SaaS platform for renting AI agents.
- The platform offers AI agents with different skills.
- These agents are intended to be deployed for specific business tasks.
- AgentHub's product model centers on matching business needs with specialized, skill-enabled AI agents.
- The platform appears positioned as an operational layer for managing how AI agents are offered, enabled, and monitored for client use.
- The company likely depends on clear visibility into agent usage, customer relationships, skill coverage, and operational reliability.

### Project Overview

- This project is an admin panel for the AgentHub platform.
- The admin panel will include six pages.
- Dashboard
- User Management
- Agent Management
- Skills
- Agent Contracts
- Error Log
- The panel serves as a centralized internal interface for monitoring platform activity and managing core business entities.
- The initial version is focused on structured visibility and administrative actions rather than live production integrations.
- The experience should unify commercial, operational, and reliability information within one persistent navigation shell.

## Three Layers of Context

### Project Context

#### About AgentHub

AgentHub is a SaaS platform that enables businesses to rent AI agents equipped with specialized skills and deploy them for targeted business tasks. The admin panel is the internal control surface for managing the platform's users, agents, skills, contracts, and operational health.

#### Objective

Build a six-page admin panel as a single-page application (SPA) within a single `index.html` file. Navigation between pages is handled by a persistent sidebar. The six pages are:

| # | Page | Primary Purpose |
| --- | --- | --- |
| 1 | Dashboard | High-level platform metrics and activity overview |
| 2 | User Management | View and manage platform users |
| 3 | Agent Management | Configure and monitor AI agents |
| 4 | Skills | Browse and manage available agent skills |
| 5 | Agent Contracts | Track client contracts and billing |
| 6 | Error Log | Monitor and resolve agent errors |

#### Tech Stack

| Layer | Technology | Source |
| --- | --- | --- |
| Markup | HTML5 (semantic) | — |
| Styling | Tailwind CSS v3 | CDN (`https://cdn.tailwindcss.com`) |
| Interactivity | Vanilla JavaScript (ES6+) | Inline `<script>` at bottom of `<body>` |
| Icons | Heroicons (SVG inline) | Inlined directly; no external icon library |
| Fonts | Google Fonts (`IBM Plex Sans` + `IBM Plex Mono`) | CDN `<link>` in `<head>` |

> **Single-file constraint:** All HTML, CSS class logic, JavaScript, and SVG icons must live inside `index.html`. No external `.css` or `.js` files.

#### Coding Conventions

##### HTML

- Use semantic HTML5 elements throughout: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`, `<table>`, `<thead>`, `<tbody>`, `<dialog>`, and related structure.
- Every interactive element must have a descriptive `aria-label` or visible label.
- Use `data-*` attributes to store state metadata, such as `data-page="dashboard"` or `data-theme="dark"`.
- IDs are reserved for unique singleton elements such as `id="sidebar"` and `id="topbar"`. Use classes for repeating components.
- No inline `style="..."` attributes are permitted anywhere in the document. All visual styling must come from Tailwind utility classes or the Tailwind `theme()` config block.

##### CSS / Tailwind

- Extend the Tailwind theme inside a `<script>` block at the top of `<head>` using `tailwind.config = { theme: { extend: { ... } } }` to register brand colors, font families, and custom values.
- For Tailwind Play CDN reliability in this project, load `<script src="https://cdn.tailwindcss.com"></script>` first, then define `tailwind.config = { ... }` in the next `<script>` block.
- Do not reassign `tailwind` manually (for example, `tailwind = window.tailwind || {}`); only set `tailwind.config`.
- All color tokens, spacing exceptions, and font stacks are defined in the config block, never as one-off arbitrary values unless unavoidable.
- Dark mode is implemented via Tailwind's `class` strategy by toggling the `dark` class on `<html>`.
- Use `group` and `peer` variants for compound hover and focus states.
- Responsive breakpoints used: `md` (768 px, tablet) and `lg` (1024 px, desktop). No mobile breakpoint is required.

##### JavaScript

- All JS is written in a single `<script>` tag placed just before `</body>`.
- State is stored in a plain object: `const state = { currentPage, theme, openDropdown, openModal }`.
- Theme mutations must go through a single helper (for example `applyTheme(theme)`) that updates: `state.theme`, `<html>` `classList`, and theme metadata attributes.
- Theme preference should persist across reloads via `localStorage` (for example key `agenthub-theme`) and be applied before first render.
- DOM manipulation uses `document.querySelector` and `querySelectorAll`. No jQuery or framework.
- Event delegation is used where possible: a single listener on a common ancestor rather than per-element listeners.
- Page switching is done by toggling `hidden` on `<section data-page="...">` elements.
- The active sidebar link is indicated by toggling an `aria-current="page"` attribute and a corresponding Tailwind highlight class.

##### Naming Conventions

- HTML `id` values: `kebab-case`
- JS variable and function names: `camelCase`
- Data attributes: `kebab-case`
- Tailwind config keys: `camelCase`

#### Design Tokens (Tailwind Config)

The following custom tokens must be registered in the Tailwind config block:

```js
tailwind.config = {
  darkMode: 'class',
  theme: {
    extend: {
      fontFamily: {
        sans: ['"IBM Plex Sans"', 'sans-serif'],
        mono: ['"IBM Plex Mono"', 'monospace'],
      },
      colors: {
        brand: {
          50:  '#eef2ff',
          100: '#e0e7ff',
          500: '#6366f1',
          600: '#4f46e5',
          700: '#4338ca',
          900: '#1e1b4b',
        },
        surface: {
          light: '#f8fafc',
          dark:  '#0f172a',
          card:  '#ffffff',
          cardDark: '#1e293b',
        },
        status: {
          active:   '#22c55e',
          inactive: '#94a3b8',
          pending:  '#f59e0b',
          error:    '#ef4444',
          warning:  '#f97316',
          resolved: '#6366f1',
        }
      },
    }
  }
}
```

#### Global Behavioral Requirements

- Dark/light mode toggle in the top bar must persist across page navigation, stored in `state.theme` and applied to `<html>`.
- All action dropdowns must close when clicking anywhere outside the open dropdown.
- Dropdown menus must remain fully visible in every row, including the bottom-most table rows; do not place dropdown menus inside overflow-clipping ancestors.
- All modals must close when clicking the backdrop overlay outside the modal panel.
- Active page must be visually indicated in the sidebar at all times.
- Hardcoded data must be consistent. User names, agent names, contract clients, and related entities must refer to the same records wherever they appear across pages.
- Viewport support: desktop (`>=1024 px`) and tablet (`>=768 px`). At tablet width, the sidebar collapses to an icon-only rail.

### Task Context

- The project must deliver an admin panel with six pages: Dashboard, User Management, Agent Management, Skills, Agent Contracts, and Error Log.
- The project must provide persistent sidebar navigation across all six pages.
- The project must visibly indicate the active page in the sidebar.
- The project must include a dark/light mode toggle in the top bar.
- The selected theme must persist while navigating between sections.
- The project must support dropdown-based row actions and modal-based detail views where specified.
- The project must use hardcoded data that remains consistent across pages.
- The current defined scope covers desktop and tablet viewport support.
- Additional page-level detail will be added as the specification expands.

### Output Context

- The output is an admin panel for managing key operational areas of the AgentHub platform.
- The output should clearly present the required content and interactions for each of the six pages.
- The output should make it easy for an administrator to move between revenue visibility, user records, agent records, skill coverage, contract records, and operational failures.
- The Dashboard page includes four metric cards for total revenue, discount losses, active agents, and failing agents. Each card has an icon, label, and value. A full-width placeholder titled `Weekly activity chart` appears below the cards.
- The User Management page includes a table with five hardcoded rows containing name, email, plan, and a status badge. Each row includes a vertical ellipsis dropdown with `View Detail` and `Delete`. `View Detail` opens a modal.
- The Agent Management page includes a table with four agents containing name, owner, a status badge, and a collapsed skills list shown as an accordion. Expanding the accordion reveals the agent's skills. Each row includes a vertical ellipsis dropdown with `Configure` and `Delete`. `Configure` opens a modal with an editable text area.
- The Skills page includes four skills showing name, description, and the number of enabled agents. Hovering over a skill provides an explanation of what a skill is. Each skill includes a vertical ellipsis dropdown with `View detail` and `Delete`.
- The Agent Contracts page includes a table with four contracts showing client, agent, contracted skills, start date, end date, and amount paid. Each row includes a vertical ellipsis dropdown with `View detail`, which opens a modal with contract details.
- The Error Log page includes six hardcoded error entries showing timestamp, agent name, a color-coded error type badge, and a short description. Each entry includes a vertical ellipsis dropdown with `View detail` and `Mark as resolved`.
- Repeated entities should stay logically aligned across pages. Agents referenced in contracts or errors should correspond to agents listed in Agent Management, and skills should align with the skills shown elsewhere in the panel.
- Shared interactions should behave consistently across the product. Dropdown triggers, modal behavior, status badges, and theme behavior should not vary unexpectedly from one page to another.
- The content will be evaluated against the completeness of the six-page structure, the required interactions, consistency of hardcoded data across pages, and support for desktop and tablet layouts.

## Data

### Hardcoded Data Set from `implementation.md`

- This section reflects the hardcoded page data and named entities defined in [implementation.md](/Users/chitrasharathchandra/Downloads/implementation.md).
- The dataset below replaces the previous proposed data and uses the same users, agents, skills, contracts, and error entries referenced in that source document.
- Contract `Amount Paid` values below are treated as net amounts after applied discounts.

### Dashboard Metrics

| Metric | Value | Icon Suggestion | Source |
| --- | --- | --- | --- |
| Total Revenue | `$45,180` | `banknotes` | Sum of contract `Amount Paid` values after discount |
| Discount Losses | `$3,140` | `tag` | Aggregate discount total applied across contracts |
| Active Agents | `2` | `cpu-chip` | Count of agents with status `Active` in Agent Management |
| Failing Agents | `1` | `exclamation-circle` | Count of agents with status `Failing` in Agent Management |

### Users

| Name | Email | Plan | Status |
| --- | --- | --- | --- |
| Aria Voss | `aria.voss@techlane.io` | Enterprise | Active |
| Marcus Delgado | `m.delgado@buildfast.co` | Pro | Active |
| Priya Nair | `priya.n@synergize.com` | Starter | Inactive |
| Joel Tran | `joel.t@quantumleap.ai` | Pro | Pending |
| Sofia Mendes | `s.mendes@clarityhq.com` | Enterprise | Active |

### Skills

| Skill | Description | Agents Enabled | Tooltip |
| --- | --- | --- | --- |
| Data Analysis | Processes structured data and extracts actionable insights | 2 | A skill that enables an agent to ingest CSV, JSON, or database-sourced data and produce trend summaries, anomaly flags, and structured insight reports. |
| Customer Support | Handles inbound queries and routes tickets intelligently | 1 | Equips the agent to classify incoming support requests, draft resolution responses, and escalate issues based on sentiment and priority rules. |
| Code Review | Analyzes code for bugs, style issues, and security flaws | 1 | Allows the agent to statically inspect source code, flag anti-patterns, identify potential vulnerabilities, and suggest idiomatic rewrites. |
| Report Generation | Compiles data summaries into formatted output documents | 1 | Enables the agent to take raw data or analysis results and produce formatted PDF or Markdown reports with charts, tables, and executive summaries. |

### Additional Referenced Skill Names

- `Email Drafting`
- `Bug Detection`
- `Sentiment Analysis`
- `Ticket Routing`
- `Forecasting`

### Agents

| Agent Name | Owner | Status | Skills |
| --- | --- | --- | --- |
| Nexus-7 | Aria Voss | Active | Data Analysis, Report Generation, Email Drafting |
| Cipher | Marcus Delgado | Failing | Code Review, Bug Detection |
| Lumina | Sofia Mendes | Active | Customer Support, Sentiment Analysis, Ticket Routing |
| Vertex | Joel Tran | Inactive | Data Analysis, Forecasting |

### Agent Status Values

- `Active`
- `Inactive`
- `Failing`

### Agent Configuration Data

- Each agent requires a JSON-like configuration string for the `Configure` modal text area.
- Exact configuration payloads are not defined in `implementation.md`.

### Contracts

| Client | Agent | Contracted Skills | Start Date | End Date | Amount Paid |
| --- | --- | --- | --- | --- | --- |
| Aria Voss | Nexus-7 | Data Analysis, Report Generation | 2025-01-15 | 2025-07-15 | `$11,600` |
| Marcus Delgado | Cipher | Code Review, Bug Detection | 2025-02-01 | 2025-08-01 | `$9,160` |
| Sofia Mendes | Lumina | Customer Support, Ticket Routing | 2025-03-10 | 2025-09-10 | `$13,280` |
| Joel Tran | Vertex | Data Analysis, Forecasting | 2025-04-01 | 2025-10-01 | `$11,140` |

### Error Log Entries

| Timestamp | Agent Name | Error Type | Short Description |
| --- | --- | --- | --- |
| 2025-06-14 08:32:11 | Cipher | Runtime | Unhandled exception during code review task execution |
| 2025-06-14 09:15:44 | Vertex | Timeout | Agent failed to return a response within the 30s threshold |
| 2025-06-14 10:02:07 | Nexus-7 | Data Error | Malformed input schema rejected by the data analysis module |
| 2025-06-14 11:48:33 | Cipher | Auth Failure | API token expired; downstream service returned 401 |
| 2025-06-14 13:07:59 | Lumina | Rate Limit | Third-party CRM API rate limit exceeded; request queued |
| 2025-06-14 14:55:22 | Vertex | Config Error | Agent configuration missing required `model_version` field |

### Error Type Badge Styles

| Error Type | Badge Style |
| --- | --- |
| Runtime | `bg-red-100 text-red-700` |
| Timeout | `bg-orange-100 text-orange-700` |
| Auth Failure | `bg-yellow-100 text-yellow-700` |
| Data Error | `bg-blue-100 text-blue-700` |
| Rate Limit | `bg-purple-100 text-purple-700` |
| Config Error | `bg-slate-100 text-slate-700` |

### Cross-Page Entity References

- `Nexus-7` is owned by `Aria Voss` and appears in Agent Management, Agent Contracts, and Error Log.
- `Cipher` is owned by `Marcus Delgado` and appears in Agent Management, Agent Contracts, and Error Log.
- `Lumina` is owned by `Sofia Mendes` and appears in Agent Management, Agent Contracts, and Error Log.
- `Vertex` is owned by `Joel Tran` and appears in Agent Management, Agent Contracts, and Error Log.
- `Data Analysis`, `Customer Support`, `Code Review`, and `Report Generation` are the four named skills defined on the Skills page in `implementation.md`.

### JSON Models for Hardcoded Data

Use the following models as the canonical data contract for the in-file hardcoded dataset.

```json
{
  "metrics": {
    "totalRevenue": "string",
    "discountLosses": "string",
    "activeAgents": "number",
    "failingAgents": "number"
  },
  "users": [
    {
      "id": "string",
      "name": "string",
      "email": "string",
      "plan": "Enterprise | Pro | Starter",
      "status": "Active | Inactive | Pending",
      "joinDate": "YYYY-MM-DD",
      "lastActive": "YYYY-MM-DD"
    }
  ],
  "skills": [
    {
      "id": "string",
      "name": "string",
      "description": "string",
      "tooltip": "string",
      "agentCount": "number",
      "createdDate": "YYYY-MM-DD"
    }
  ],
  "agents": [
    {
      "id": "string",
      "name": "string",
      "ownerId": "users[].id",
      "status": "Active | Inactive | Failing",
      "skills": ["string"],
      "config": "string (JSON-like text block)"
    }
  ],
  "contracts": [
    {
      "id": "string",
      "contractRef": "CTR-YYYY-###",
      "clientId": "users[].id",
      "agentId": "agents[].id",
      "skills": ["string"],
      "startDate": "YYYY-MM-DD",
      "endDate": "YYYY-MM-DD",
      "amountPaid": "$#,###",
      "status": "Active | Completed | Suspended"
    }
  ],
  "errors": [
    {
      "id": "string",
      "timestamp": "YYYY-MM-DD HH:mm:ss",
      "agentId": "agents[].id",
      "errorType": "Runtime | Timeout | Auth Failure | Data Error | Rate Limit | Config Error",
      "shortDescription": "string",
      "fullMessage": "string",
      "taskId": "string",
      "resolved": "boolean"
    }
  ]
}
```

Canonical implementation shape in JavaScript:

```js
const data = {
  metrics: {
    totalRevenue: "$45,180",
    discountLosses: "$3,140",
    activeAgents: 2,
    failingAgents: 1,
  },
  users: [
    {
      id: "user-aria",
      name: "Aria Voss",
      email: "aria.voss@techlane.io",
      plan: "Enterprise",
      status: "Active",
      joinDate: "2024-10-03",
      lastActive: "2025-06-13",
    }
  ],
  skills: [
    {
      id: "skill-data-analysis",
      name: "Data Analysis",
      description: "Processes structured data and extracts actionable insights",
      tooltip: "A skill that enables an agent to ingest CSV, JSON, or database-sourced data and produce trend summaries, anomaly flags, and structured insight reports.",
      agentCount: 2,
      createdDate: "2024-09-10",
    }
  ],
  agents: [
    {
      id: "agent-nexus-7",
      name: "Nexus-7",
      ownerId: "user-aria",
      status: "Active",
      skills: ["Data Analysis", "Report Generation", "Email Drafting"],
      config: "{ ... }",
    }
  ],
  contracts: [
    {
      id: "contract-1",
      contractRef: "CTR-2025-001",
      clientId: "user-aria",
      agentId: "agent-nexus-7",
      skills: ["Data Analysis", "Report Generation"],
      startDate: "2025-01-15",
      endDate: "2025-07-15",
      amountPaid: "$11,600",
      status: "Active",
    }
  ],
  errors: [
    {
      id: "err-1",
      timestamp: "2025-06-14 08:32:11",
      agentId: "agent-cipher",
      errorType: "Runtime",
      shortDescription: "Unhandled exception during code review task execution",
      fullMessage: "TypeError: ...",
      taskId: "tsk-88912",
      resolved: false,
    }
  ],
};
```

Validation rules:

- `ownerId`, `clientId`, and `agentId` must reference existing records.
- Agent status values are limited to `Active`, `Inactive`, and `Failing`.
- User status values are limited to `Active`, `Inactive`, and `Pending`.
- `agentCount` in skills should match the number of agents that include that skill in `agents[].skills`.
- Dashboard `activeAgents` and `failingAgents` must match counts derived from `agents[].status`.

## Implementation Context

### Role

The implementor acts as a front-end developer responsible for translating the design specification into a fully functional, single-file HTML application. No back-end, database, or build toolchain is involved. All data is hardcoded. The deliverable is one `index.html` file that opens correctly in any modern browser without a local server.

### Stack Constraints & Rationale

| Constraint | Reason |
| --- | --- |
| Single `index.html` | Portability; the file can be opened directly from the filesystem |
| Tailwind CDN (Play CDN) | Zero build step; all utility classes available at runtime via JIT |
| Vanilla JS only | No framework overhead; simpler mental model for a static prototype |
| No inline styles | Enforces design system discipline; all values traceable to Tailwind config |
| Semantic HTML | Accessibility baseline; also improves readability during code review |
| No external JS libraries | Reduces risk of CDN failure; keeps the file self-sufficient |

### Application Architecture

The application is a tab-based SPA simulated with vanilla JS. The structure is:

```text
<html>
 └── <head>         — Tailwind CDN, Google Fonts, tailwind.config
 └── <body>
      ├── <div id="app-shell">
      │    ├── <aside id="sidebar">       — Persistent nav
      │    └── <div id="content-area">
      │         ├── <header id="topbar">  — Dark mode toggle + page title
      │         └── <main id="page-container">
      │              ├── <section data-page="dashboard">
      │              ├── <section data-page="user-management">
      │              ├── <section data-page="agent-management">
      │              ├── <section data-page="skills">
      │              ├── <section data-page="agent-contracts">
      │              └── <section data-page="error-log">
      ├── <!-- Modal overlays (rendered here, toggled via JS) -->
      └── <script>   — All application JS
```

Page sections are always rendered in the DOM. JS toggles the `hidden` class to show or hide them. This avoids re-rendering and preserves scroll position.

### State Management

A single `state` object manages all runtime state:

```js
const state = {
  currentPage: 'dashboard',
  theme: 'light',
  openDropdown: null,
  openModal: null,
};
```

All UI mutations go through helper functions that read from and write to `state`, then call `render()` or targeted DOM update functions.

### Data Layer

All hardcoded data lives in a `const data = { ... }` block at the top of the `<script>` tag. Entities are defined once and referenced by ID:

- `data.users[]` — 5 users
- `data.agents[]` — 4 agents, each with `skills[]` and an `owner` reference
- `data.skills[]` — 4 skills
- `data.contracts[]` — 4 contracts, each referencing a user and an agent
- `data.errors[]` — 6 error log entries, each referencing an agent

Cross-page consistency is guaranteed because all pages read from the same `data` object.

### Component Patterns

#### Dropdown Menu

- Rendered as a `<div role="menu">` with `<button role="menuitem">` children.
- Position: `absolute`, anchored to the triggering ellipsis button via `relative` on the row container.
- Visibility: toggled by adding or removing `hidden`.
- Close on outside click: a `document` click listener checks if the click target is outside `state.openDropdown`; if so, closes it.
- Ancestor overflow rule: dropdown ancestors (table wrappers, rows, and cells) must not use `overflow-hidden` in a way that clips the menu. Use `overflow-visible` on the table shell or render dropdowns in a portal layer when clipping cannot be avoided.

#### Modal

- A `<dialog>` element, or a `<div role="dialog" aria-modal="true">`, overlays the full viewport.
- Structure: backdrop div plus centered panel div.
- Close triggers: backdrop click and an explicit `Close` button inside the panel.
- The modal panel itself must call `event.stopPropagation()` to prevent backdrop close when clicking inside.

#### Accordion (Agent Skills)

- Each agent row has a collapsed skills section below the main row cells.
- A toggle button in the skill list cell sets `aria-expanded` and toggles `hidden` on the details row.
- CSS transition classes on max-height create a smooth expand and collapse using Tailwind `transition-all duration-200`.

#### Status Badge

- A `<span>` with a dot indicator and label text.
- Color is determined by a JS helper `getBadgeClass(status)` that returns the appropriate Tailwind classes.
- No inline styles. The full set of badge color variants must be safelisted in the Tailwind config.

### Responsive Behavior

| Viewport | Sidebar behavior | Table behavior |
| --- | --- | --- |
| `>=1024 px` (desktop) | Full width with labels (`240 px`) | All columns visible |
| `768-1023 px` (tablet) | Icon-only rail (`64 px`); labels hidden | Minor columns hidden via `hidden md:table-cell` |

The sidebar toggle at tablet width is controlled by a CSS class swap on `<aside id="sidebar">`, driven by a JS resize observer or a manual toggle button.

### Accessibility Notes

- All icon-only buttons include `aria-label`.
- The sidebar nav uses `<nav aria-label="Main navigation">`.
- Status badges use `role="status"` or are wrapped in visually hidden text for screen readers.
- Modal traps focus within the panel while open so the Tab key loops inside.
- Color is never the sole differentiator. Badges always include a text label.

### Additional Implementation Details

- Font loading: Google Fonts `<link>` tag with `preconnect` hints must precede Tailwind CDN to avoid FOUT.
- SVG icons: Heroicons outline set is used. Icons are inlined as `<svg>` elements to allow Tailwind color classes to control fill and stroke via `currentColor`.
- Table layout: all tables use `table-fixed` with explicit column width classes to prevent layout shift when toggling dropdowns.
- Z-index layering:
  - Sidebar: `z-30`
  - Topbar: `z-20`
  - Dropdown menus: `z-40`
  - Modal backdrop: `z-50`
  - Modal panel: `z-60`
- Skills tooltip layering rule: tooltip must always render above the sticky topbar and above surrounding cards/rows.
- Tooltip on the Skills page is implemented with a `<span role="tooltip">` inside a `group` container and becomes visible via `group-hover:opacity-100` transition.
- Tooltip container must not be clipped by ancestor overflow. Avoid placing the tooltip inside an ancestor with `overflow-hidden` (or use a tooltip portal appended near the end of `<body>` when needed).
- Tooltip placement must support fallback: default to `bottom-full` but switch to `top-full` when there is insufficient space above (for example, cards near the sticky header).

## Vision to Spec

> Written from the perspective of the Lead UI/UX Designer.

### Design Direction

**Aesthetic:** Refined enterprise dark-leaning dashboard, `Industrial Precision`. Clean geometry, deliberate whitespace, and a single vibrant accent color that cuts through neutral surfaces. The aesthetic avoids the overworked rounded-card-with-purple-gradient trope. Instead: sharp edges softened only at key focal points, a predominantly neutral palette with indigo as the sole accent, and monospaced type for data values to create a terminal-inspired sense of data density.

**Tone:** Authoritative, efficient, trustworthy. This is a tool used by operators, not end-consumers. Every UI element earns its presence.

### Typography

| Role | Font | Weight | Size (desktop) |
| --- | --- | --- | --- |
| Page headings | IBM Plex Sans | 600 SemiBold | `text-2xl` (`24 px`) |
| Section labels | IBM Plex Sans | 500 Medium | `text-sm` uppercase tracked |
| Body / table cells | IBM Plex Sans | 400 Regular | `text-sm` (`14 px`) |
| Numeric / data values | IBM Plex Mono | 500 Medium | `text-xl` to `text-2xl` |
| Metric card labels | IBM Plex Sans | 400 Regular | `text-xs` uppercase tracked |
| Code / config textarea | IBM Plex Mono | 400 Regular | `text-sm` |

### Color Palette

#### Light Mode

| Element | Color | Tailwind Token |
| --- | --- | --- |
| Page background | `#f8fafc` (Slate 50) | `bg-surface-light` |
| Sidebar background | `#1e293b` (Slate 800) | `bg-slate-800` |
| Sidebar text | `#cbd5e1` (Slate 300) | `text-slate-300` |
| Sidebar active item | `#6366f1` (Indigo 500) | `bg-brand-500` |
| Card background | `#ffffff` | `bg-white` |
| Card border | `#e2e8f0` (Slate 200) | `border-slate-200` |
| Primary text | `#0f172a` (Slate 900) | `text-slate-900` |
| Secondary text | `#64748b` (Slate 500) | `text-slate-500` |
| Accent | `#6366f1` (Indigo 500) | `text-brand-500` |
| Topbar background | `#ffffff` | `bg-white` |
| Topbar border | `#e2e8f0` | `border-slate-200` |

#### Dark Mode

| Element | Color | Tailwind Token |
| --- | --- | --- |
| Page background | `#0f172a` (Slate 900) | `dark:bg-surface-dark` |
| Sidebar background | `#0f172a` | `dark:bg-slate-900` |
| Card background | `#1e293b` (Slate 800) | `dark:bg-surface-cardDark` |
| Card border | `#334155` (Slate 700) | `dark:border-slate-700` |
| Primary text | `#f1f5f9` (Slate 100) | `dark:text-slate-100` |
| Secondary text | `#94a3b8` (Slate 400) | `dark:text-slate-400` |
| Topbar background | `#1e293b` | `dark:bg-slate-800` |
| Topbar border | `#334155` | `dark:border-slate-700` |

#### Status Badge Colors

| Status | Background | Text | Dot |
| --- | --- | --- | --- |
| Active | `bg-green-100 dark:bg-green-900/30` | `text-green-700 dark:text-green-400` | `bg-green-500` |
| Inactive | `bg-slate-100 dark:bg-slate-700` | `text-slate-600 dark:text-slate-400` | `bg-slate-400` |
| Pending | `bg-amber-100 dark:bg-amber-900/30` | `text-amber-700 dark:text-amber-400` | `bg-amber-500` |
| Error | `bg-red-100 dark:bg-red-900/30` | `text-red-700 dark:text-red-400` | `bg-red-500` |
| Warning | `bg-orange-100 dark:bg-orange-900/30` | `text-orange-700 dark:text-orange-400` | `bg-orange-500` |
| Resolved | `bg-indigo-100 dark:bg-indigo-900/30` | `text-indigo-700 dark:text-indigo-400` | `bg-indigo-500` |

### Overall Layout Structure

```text
┌─────────────────────────────────────────────────────────────┐
│                        <body>                               │
│  ┌───────────┬─────────────────────────────────────────┐   │
│  │           │  <header> Topbar                        │   │
│  │  <aside>  ├─────────────────────────────────────────┤   │
│  │  Sidebar  │  <main> Page Container                  │   │
│  │  (fixed)  │   ┌─────────────────────────────────┐   │   │
│  │           │   │ Active <section data-page="..."> │   │   │
│  │           │   │                                 │   │   │
│  │           │   └─────────────────────────────────┘   │   │
│  └───────────┴─────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

- The `<aside>` sidebar is fixed, full-height, and left-anchored.
- The `#content-area` div uses `ml-60` on desktop or `ml-16` on tablet to offset from the sidebar.
- The `<header>` topbar is sticky within `#content-area`, not full-viewport sticky.
- `<main>` scrolls independently below the topbar.

### Major Sections Within the Layout

#### Sidebar (`<aside id="sidebar">`)

- Fixed left, full viewport height.
- Dark background, `bg-slate-800`, in both light and dark modes. The sidebar is always dark.
- Contains a logo or brand mark at the top, nav links in the middle, and a version label at the bottom.
- Nav links use icon plus label. Active link has `bg-brand-500 text-white rounded-md` styling.
- At tablet width, the sidebar collapses to `64 px` wide, labels hidden and icons centered.

#### Topbar (`<header id="topbar">`)

- Sticky at the top of `#content-area`.
- Left side shows the current page title, updated dynamically by JS on navigation.
- Right side includes the dark/light mode toggle button with sun/moon icon swap.
- A bottom border separates it from page content.

#### Page Container (`<main id="page-container">`)

- Padded content area using `p-6` or `p-8`.
- Each `<section data-page="...">` fills this area.
- Default state: only the active section is visible and the others use `hidden`.

#### Modal Layer

- Modals are appended as siblings to `#app-shell`, not inside `<main>`.
- Each modal has a `<div>` backdrop and a centered `<div role="dialog">` panel.
- The panel uses `bg-white dark:bg-slate-800`, rounded corners, a title bar, content area, and footer with action buttons.

### Define Components Within Each Section

#### Sidebar Component

**Structure:**

```text
<aside id="sidebar">
  <div>
    <svg>
    <span>AgentHub</span>
  </div>
  <nav aria-label="Main navigation">
    <ul>
      <li> <a data-page="dashboard"> [icon] <span>Dashboard</span> </a> </li>
      <li> <a data-page="user-management"> [icon] <span>User Management</span> </a> </li>
      <li> <a data-page="agent-management"> [icon] <span>Agent Management</span> </a> </li>
      <li> <a data-page="skills"> [icon] <span>Skills</span> </a> </li>
      <li> <a data-page="agent-contracts"> [icon] <span>Agent Contracts</span> </a> </li>
      <li> <a data-page="error-log"> [icon] <span>Error Log</span> </a> </li>
    </ul>
  </nav>
  <div>
    <span class="font-mono text-xs">v1.0.0</span>
  </div>
</aside>
```

**Icons (Heroicons outline):**

| Page | Icon |
| --- | --- |
| Dashboard | `squares-2x2` |
| User Management | `users` |
| Agent Management | `cpu-chip` |
| Skills | `sparkles` |
| Agent Contracts | `document-text` |
| Error Log | `exclamation-triangle` |

**Active state classes (applied via JS):** `bg-brand-500 text-white`

**Inactive state classes:** `text-slate-300 hover:bg-slate-700 hover:text-white`

#### Topbar Component

**Structure:**

```text
<header id="topbar">
  <h1 id="page-title">Dashboard</h1>
  <button id="theme-toggle" aria-label="Toggle dark mode">
    [Sun icon]
    [Moon icon]
  </button>
</header>
```

**Icon rendering requirement:**

- The theme toggle icon must render fully without clipping in both modes.
- Use a fixed icon button box (`h-10 w-10` recommended) and ensure icon SVGs are not clipped (`overflow-visible` on the SVG where needed).
- Validate visually at desktop and tablet widths that no icon edge is truncated.

#### Dashboard Page

**Metric Cards Row:**

```text
<section data-page="dashboard">
  <div>
    <article class="metric-card">
      <div> [icon] </div>
      <div>
        <p>
        <p class="font-mono">
      </div>
    </article>
  </div>
  <div>
    <p>Weekly Activity Chart</p>
    <div class="chart-placeholder">
    </div>
  </div>
</section>
```

**Metric Cards:**

| Card | Icon | Value | Accent Color |
| --- | --- | --- | --- |
| Total Revenue | `banknotes` | `$45,180` | `text-brand-500` |
| Discount Losses | `tag` | `$3,140` | `text-orange-500` |
| Active Agents | `cpu-chip` | `2` | `text-green-500` |
| Failing Agents | `exclamation-circle` | `1` | `text-red-500` |

The Weekly Activity Chart placeholder is a full-width `<div>` with a minimum height of `240px`, a dashed border, and centered placeholder text in muted color. Background uses a subtle repeating grid pattern achieved via Tailwind's `bg-slate-50 dark:bg-slate-800/50`.

#### User Management Page

**Table Component:**

```text
<section data-page="user-management">
  <div>
  <div class="table-container">
    <table>
      <thead>
        <tr> [Name | Email | Plan | Status | Actions] </tr>
      </thead>
      <tbody>
        <tr>
          <td>
          <td>
          <td>
          <td>
          <td>
        </tr>
      </tbody>
    </table>
  </div>
</section>
```

**Hardcoded Users:**

| Name | Email | Plan | Status |
| --- | --- | --- | --- |
| Aria Voss | aria.voss@techlane.io | Enterprise | Active |
| Marcus Delgado | m.delgado@buildfast.co | Pro | Active |
| Priya Nair | priya.n@synergize.com | Starter | Inactive |
| Joel Tran | joel.t@quantumleap.ai | Pro | Pending |
| Sofia Mendes | s.mendes@clarityhq.com | Enterprise | Active |

**View Detail modal content:**

- User name, email, plan, status
- Join date, last active date
- Number of active agent contracts, cross-referenced from `data.contracts`

#### Agent Management Page

**Suggested Agent Status Values:** `Active`, `Inactive`, `Failing`

**Table Component:**

```text
<section data-page="agent-management">
  <table>
    <thead> [Name | Owner | Status | Skills | Actions] </thead>
    <tbody>
      <tr>
        <td>
        <td>
        <td>
        <td>
          <button aria-expanded="false">
        </td>
        <td>
      </tr>
      <tr class="skills-row hidden">
        <td colspan="5">
          <ul>
        </td>
      </tr>
    </tbody>
  </table>
</section>
```

**Hardcoded Agents:**

| Name | Owner | Status | Skills |
| --- | --- | --- | --- |
| Nexus-7 | Aria Voss | Active | Data Analysis, Report Generation, Email Drafting |
| Cipher | Marcus Delgado | Failing | Code Review, Bug Detection |
| Lumina | Sofia Mendes | Active | Customer Support, Sentiment Analysis, Ticket Routing |
| Vertex | Joel Tran | Inactive | Data Analysis, Forecasting |

**Configure modal content:**

- Agent name as modal title
- Editable `<textarea class="font-mono">` pre-filled with JSON-like agent configuration
- A `Save Configuration` button that is non-functional and logs to console

#### Skills Page

**Cards Grid:**

```text
<section data-page="skills">
  <div>
    <article class="skill-card group relative">
      <div> [skill icon] </div>
      <h3>
      <p>
      <p>
      <span role="tooltip">
      <div>
    </article>
  </div>
</section>
```

**Hardcoded Skills:**

| Name | Description | Agents Enabled | Tooltip |
| --- | --- | --- | --- |
| Data Analysis | Processes structured data and extracts actionable insights | 2 | A skill that enables an agent to ingest CSV, JSON, or database-sourced data and produce trend summaries, anomaly flags, and structured insight reports. |
| Customer Support | Handles inbound queries and routes tickets intelligently | 1 | Equips the agent to classify incoming support requests, draft resolution responses, and escalate issues based on sentiment and priority rules. |
| Code Review | Analyzes code for bugs, style issues, and security flaws | 1 | Allows the agent to statically inspect source code, flag anti-patterns, identify potential vulnerabilities, and suggest idiomatic rewrites. |
| Report Generation | Compiles data summaries into formatted output documents | 1 | Enables the agent to take raw data or analysis results and produce formatted PDF or Markdown reports with charts, tables, and executive summaries. |

**View Detail modal:**

- Skill name
- Full description
- Tooltip text
- List of agents using the skill
- Creation date

#### Agent Contracts Page

**Table Component:**

```text
<section data-page="agent-contracts">
  <table>
    <thead> [Client | Agent | Contracted Skills | Start Date | End Date | Amount Paid | Actions] </thead>
    <tbody>
      <tr>
        <td>
        <td>
        <td>
        <td>
        <td>
        <td class="font-mono">
        <td>
      </tr>
    </tbody>
  </table>
</section>
```

**Hardcoded Contracts:**

| Client | Agent | Contracted Skills | Start Date | End Date | Amount Paid |
| --- | --- | --- | --- | --- | --- |
| Aria Voss | Nexus-7 | Data Analysis, Report Generation | 2025-01-15 | 2025-07-15 | $11,600 |
| Marcus Delgado | Cipher | Code Review, Bug Detection | 2025-02-01 | 2025-08-01 | $9,160 |
| Sofia Mendes | Lumina | Customer Support, Ticket Routing | 2025-03-10 | 2025-09-10 | $13,280 |
| Joel Tran | Vertex | Data Analysis, Forecasting | 2025-04-01 | 2025-10-01 | $11,140 |

**View Detail modal content:**

- Contract ID such as `CTR-2025-001`
- Client info
- Agent info
- Full skill list
- Date range
- Total amount
- Contract status such as `Active`, `Completed`, or `Suspended`

#### Error Log Page

**Suggested Error Types:** `Runtime`, `Timeout`, `Auth Failure`, `Data Error`, `Rate Limit`, `Config Error`

**Table Component:**

```text
<section data-page="error-log">
  <table>
    <thead> [Timestamp | Agent | Error Type | Description | Actions] </thead>
    <tbody>
      <tr>
        <td class="font-mono text-xs">
        <td>
        <td>
        <td>
        <td>
      </tr>
    </tbody>
  </table>
</section>
```

**Hardcoded Errors:**

| Timestamp | Agent | Error Type | Description |
| --- | --- | --- | --- |
| 2025-06-14 08:32:11 | Cipher | Runtime | Unhandled exception during code review task execution |
| 2025-06-14 09:15:44 | Vertex | Timeout | Agent failed to return a response within the 30s threshold |
| 2025-06-14 10:02:07 | Nexus-7 | Data Error | Malformed input schema rejected by the data analysis module |
| 2025-06-14 11:48:33 | Cipher | Auth Failure | API token expired; downstream service returned 401 |
| 2025-06-14 13:07:59 | Lumina | Rate Limit | Third-party CRM API rate limit exceeded; request queued |
| 2025-06-14 14:55:22 | Vertex | Config Error | Agent configuration missing required `model_version` field |

**Error Type Badge Colors:**

| Type | Badge Style |
| --- | --- |
| Runtime | `bg-red-100 text-red-700` |
| Timeout | `bg-orange-100 text-orange-700` |
| Auth Failure | `bg-yellow-100 text-yellow-700` |
| Data Error | `bg-blue-100 text-blue-700` |
| Rate Limit | `bg-purple-100 text-purple-700` |
| Config Error | `bg-slate-100 text-slate-700` |

**Dropdown actions:** `View Detail` opens a modal with full error trace. `Mark as Resolved` visually strikes through the row and replaces the error badge with a `Resolved` badge in indigo.

**View Detail modal content:**

- Full timestamp
- Agent name
- Error type
- Full error message
- Affected task ID
- Resolution status

## Acceptance Criteria

The implementation is accepted only when all conditions below are verifiably true in the running website.

### A. Application Structure

- The app renders as a single-page application in one `index.html` file with six sections: Dashboard, User Management, Agent Management, Skills, Agent Contracts, and Error Log.
- The sidebar is persistent across all sections and always shows the active page state.
- The topbar always shows the correct page title for the currently selected section.
- Only one page section is visible at a time; non-active sections are hidden.

### B. Data Integrity and Cross-Page Consistency

- Hardcoded data is defined once in a shared in-memory object and reused across all pages.
- Agent references in Contracts and Error Log resolve to existing agent records in Agent Management.
- Skills shown on Skills page are consistent with skills assigned in Agent Management and Contracts.
- Dashboard `Active Agents` equals count of agents with status `Active`.
- Dashboard `Failing Agents` equals count of agents with status `Failing`.

### C. Interactive Behavior

- Sidebar navigation switches pages without full page reload.
- The theme toggle switches light/dark mode and persists after page navigation and browser refresh.
- Theme icon (sun/moon) remains synchronized with the current theme state.
- Every row action menu opens from the ellipsis button and closes when clicking outside.
- Row action menus remain fully visible for bottom-most rows and are not clipped by table containers.
- User `View Detail` opens a modal with the selected user data.
- Agent `Configure` opens a modal with selected agent name and prefilled configuration text.
- Skill `View detail` opens a modal with selected skill details and related agents.
- Contract `View detail` opens a modal with selected contract details.
- Error `View detail` opens a modal with selected error details.
- Error `Mark as resolved` updates that row to resolved state (resolved badge and visual resolved treatment).
- Modals close via close button, Escape key, and clicking the backdrop outside the panel.
- Modal focus remains trapped within the open modal while tabbing.
- Agent skills accordion toggles open/closed state and updates `aria-expanded` accordingly.
- Skills tooltip appears on hover/focus, renders above surrounding UI, and flips position when space is insufficient.

### D. Responsive and Layout Behavior

- Desktop layout (`>=1024px`) shows full-width sidebar with labels.
- Tablet layout (`768-1023px`) shows collapsed icon-only sidebar rail.
- Main content area remains scrollable independently beneath the sticky topbar.
- Tables remain usable at tablet width with specified conditional column visibility.

### E. Accessibility and Semantics

- All icon-only interactive controls include meaningful `aria-label` values.
- Sidebar navigation uses semantic `<nav>` and an accessible navigation label.
- Active navigation link exposes `aria-current="page"`.
- Modal containers expose dialog semantics (`role="dialog"` and `aria-modal="true"`).
- Status is conveyed by both text and color; color is not the sole indicator.

### F. Visual and Styling Compliance

- Tailwind CDN load order is correct: CDN script first, then `tailwind.config`.
- No inline `style` attributes are used.
- All required tokens (brand, surface, status, fonts) are defined in Tailwind config.
- Status badges use the documented status color mappings.
- Dropdown, tooltip, topbar, sidebar, and modal layering respects specified z-index order.

## Build Process

> Written from the perspective of the front-end developer.

The build is divided into three sequential stages. Each stage produces a working, saveable checkpoint of `index.html`. Do not proceed to the next stage until the current stage is complete and visually verified.

### Optional Execution Mode — Build All Three Stages Together

If speed is prioritized over checkpoint-driven iteration, implementation may be done in one continuous pass that includes Stage 1, Stage 2, and Stage 3 together.

**Guardrails for combined execution:**

- Preserve the same acceptance criteria and deliverables from Stage 1 through Stage 3; only sequencing changes.
- Complete all structure requirements first, then data wiring, then styling, within a single working branch/commit flow.
- Run the Stage 1 verification checklist once structure/interactions are complete, before final styling polish.
- Run the Stage 2 verification checklist once data and modal population are complete.
- Run the Stage 3 verification checklist at the end and resolve all regressions before sign-off.
- If a regression appears late in combined mode, prioritize fixing against earlier-stage checklists first (structure and behavior before cosmetic adjustments).

### Dark/Light Mode Reliability Requirements

These requirements apply regardless of whether execution is staged or combined.

- `<html>` is the single source of truth for theme class toggling (`dark` present or absent).
- Theme logic must use one `applyTheme(theme)`-style function to avoid class/state drift.
- Theme toggle action must call the same theme-application helper and then persist the selected theme.
- On startup, load saved theme from `localStorage` and apply it before initial render.
- Topbar icon state (sun/moon), `state.theme`, and `<html class="dark">` must remain synchronized after every toggle.
- Theme icon rendering must remain fully visible after every toggle, with no clipping or truncation at any icon edge.
- Verify dark mode styles are generated by Tailwind Play CDN by using the prescribed script order in this spec.
- Reliability test: toggle theme on any page, navigate across all six pages, refresh browser, and confirm theme is preserved and visually consistent.

### Stage 1 — Structure Only

**Goal:** Produce the complete semantic HTML skeleton of the entire application, all six pages, all components, all interactive scaffolding, with zero styling. The page will look like a bare browser default document. No Tailwind classes are added yet except `hidden` for page visibility toggling, which is functional rather than aesthetic.

**Checklist:**

#### 1.1 Document Shell

- [ ] `<!DOCTYPE html>` declaration with `lang="en"` on `<html>`
- [ ] `<head>` contains charset, viewport meta, page title (`AgentHub Admin`), Google Fonts `<link>`, Tailwind CDN `<script src="https://cdn.tailwindcss.com">`, and Tailwind config `<script>` block with all design tokens
- [ ] Tailwind script order follows this spec: CDN script first, then `tailwind.config` script
- [ ] `<body>` contains `#app-shell` wrapper div
- [ ] `tailwind.config` block registered with `darkMode: 'class'` and the full color and font tokens from Project Context

#### 1.2 Sidebar Structure

- [ ] `<aside id="sidebar">` with logo area, `<nav>`, and footer
- [ ] Six `<a>` navigation links with correct `data-page` attributes and Heroicon SVGs
- [ ] Each link has icon SVG and text `<span>` for label

#### 1.3 Content Area Structure

- [ ] `<div id="content-area">` wrapping topbar and main
- [ ] `<header id="topbar">` with `<h1 id="page-title">` and `<button id="theme-toggle">`
- [ ] `<main id="page-container">` containing all six `<section data-page="...">` elements
- [ ] Only `data-page="dashboard"` section is visible; all others have `hidden`

#### 1.4 Dashboard Page Structure

- [ ] Four `<article>` metric card shells, icon placeholder plus label plus value
- [ ] Weekly activity chart `<div>` placeholder with descriptive text

#### 1.5 User Management Page Structure

- [ ] `<table>` with `<thead>` containing 5 column headers and `<tbody>` containing 5 `<tr>` rows
- [ ] Each row contains name, email, plan, status, and an actions cell with ellipsis `<button>` and hidden dropdown `<div role="menu">`
- [ ] Dropdown contains `View Detail` and `Delete` menu items

#### 1.6 Agent Management Page Structure

- [ ] `<table>` with `<thead>` and `<tbody>`
- [ ] For each of 4 agents, a main `<tr>` and an immediately following skills accordion `<tr>` with `hidden` class
- [ ] Skills accordion row spans all columns and contains a `<ul>` of skill name `<li>` items
- [ ] Each main row has ellipsis button plus dropdown with `Configure` and `Delete`

#### 1.7 Skills Page Structure

- [ ] Four `<article class="skill-card">` elements in a grid container
- [ ] Each card contains icon, name `<h3>`, description `<p>`, agents-enabled `<p>`, tooltip `<span role="tooltip">`, ellipsis button, and dropdown

#### 1.8 Agent Contracts Page Structure

- [ ] `<table>` with 7-column `<thead>` and 4 `<tr>` body rows
- [ ] Each row contains client, agent, contracted skills, start date, end date, amount, and actions dropdown with `View Detail`

#### 1.9 Error Log Page Structure

- [ ] `<table>` with 5-column `<thead>` and 6 `<tr>` body rows
- [ ] Each row contains timestamp, agent, error type, description, and actions dropdown with `View Detail` and `Mark as Resolved`

#### 1.10 Modal Skeletons

Define all modal structures as `<div role="dialog" aria-modal="true" class="hidden">` elements at the end of `<body>`, before `<script>`:

- [ ] `#modal-user-detail`
- [ ] `#modal-agent-configure`
- [ ] `#modal-skill-detail`
- [ ] `#modal-contract-detail`
- [ ] `#modal-error-detail`

Each modal includes a backdrop div, panel div, title `<h2>`, content `<div>`, and close `<button>`.

#### 1.11 JavaScript Foundation

- [ ] `data` object with all hardcoded entities: users, agents, skills, contracts, and errors
- [ ] `state` object with `currentPage`, `theme`, `openDropdown`, and `openModal`
- [ ] `navigate(page)` function to hide all sections, show the target, update `state.currentPage`, update the topbar title, and update sidebar active class
- [ ] `toggleDropdown(id)` function to close any open dropdown, open target, and update `state.openDropdown`
- [ ] `openModal(id, data)` function to populate modal content, remove `hidden`, and set `state.openModal`
- [ ] `closeModal()` function to add `hidden` to the current modal and clear `state.openModal`
- [ ] `applyTheme(theme)` helper updates `state.theme`, `<html>` theme class, and theme data attributes
- [ ] `toggleTheme()` function delegates to `applyTheme()` and persists preference in `localStorage`
- [ ] Startup theme initializer reads `localStorage` and applies theme before first render
- [ ] `toggleAccordion(agentId)` function to toggle `hidden` on the accordion row and update `aria-expanded`
- [ ] Document-level click listener to close open dropdowns when clicking outside
- [ ] Backdrop click listener on each modal to trigger `closeModal()`
- [ ] All sidebar nav links wired to `navigate()`
- [ ] All ellipsis buttons wired to `toggleDropdown()`
- [ ] All `View Detail` and `Configure` menu items wired to `openModal()`
- [ ] Theme toggle button wired to `toggleTheme()`

**Stage 1 Verification:** Navigate between all six pages via the sidebar. Open and close all dropdowns. Open and close all modals, including backdrop click. Toggle theme and confirm the class changes on `<html>` are visible in DevTools. Refresh browser and confirm theme persists. Expand and collapse all agent skill accordions.

### Stage 2 — Add Realistic Content

**Goal:** Replace all placeholder text with the final hardcoded content defined in Vision to Spec. All data must be driven from the `data` object, rendered by JS into the DOM on page load or rendered statically in HTML using the same values. Verify cross-page consistency.

**Checklist:**

#### 2.1 Data Object Completion

- [ ] `data.users`: 5 user objects with `{ id, name, email, plan, status, joinDate, lastActive }`
- [ ] `data.agents`: 4 agent objects with `{ id, name, ownerId, status, skills[], config }`, where `config` is a JSON string for the configure textarea
- [ ] `data.skills`: 4 skill objects with `{ id, name, description, tooltip, agentCount, createdDate }`
- [ ] `data.contracts`: 4 contract objects with `{ id, contractRef, clientId, agentId, skills[], startDate, endDate, amountPaid, status }`
- [ ] `data.errors`: 6 error objects with `{ id, timestamp, agentId, errorType, shortDescription, fullMessage, taskId, resolved }`

#### 2.2 Content Population

- [ ] Dashboard metric cards show correct values from data. Active agent count equals agents with status `Active`; failing equals agents with status `Failing`.
- [ ] User Management table rows populated with all 5 users from `data.users`
- [ ] Agent Management rows populated with all 4 agents; owner column resolves `ownerId` to user name via lookup
- [ ] Skills cards populated with all 4 skills; agent count shown correctly
- [ ] Contracts table populated with all 4 contracts; client and agent columns resolved via lookup
- [ ] Error log populated with all 6 errors; agent column resolved via lookup
- [ ] All modal content pre-populated correctly when opened through dynamic injection from the data object

#### 2.3 Cross-Page Consistency Audit

- [ ] Agent `Nexus-7` appears in Agent Management, Contracts, and Error Log
- [ ] User `Aria Voss` appears in User Management, Agent Management as owner of `Nexus-7`, and Contracts as client
- [ ] Skill `Data Analysis` appears in the Skills page, Agent Management, and Contracts
- [ ] Agent counts on the Skills page match the number of agents that actually list each skill

**Stage 2 Verification:** Open the User Detail modal for Aria Voss and confirm her contract count matches the Contracts page. Open the Configure modal for Nexus-7 and confirm the config textarea is populated. Verify the Error Log timestamp format matches the spec.

### Stage 3 — Add Styling

**Goal:** Apply all Tailwind utility classes to produce the final visual design as specified in Vision to Spec. Work component by component, top to bottom.

**Checklist:**

#### 3.1 Document and Shell

- [ ] `<html>` has `class="light"` or no class as default; JS adds and removes `dark` on toggle
- [ ] `<body>` has `bg-surface-light dark:bg-surface-dark font-sans text-slate-900 dark:text-slate-100 antialiased`
- [ ] `#app-shell` has `flex h-screen overflow-hidden`

#### 3.2 Sidebar Styling

- [ ] `<aside>` has `w-60 flex-shrink-0 bg-slate-800 flex flex-col h-full fixed left-0 top-0 z-30` on desktop
- [ ] At tablet width, `w-16` with labels hidden, or toggled via JS class swap
- [ ] Logo area uses `px-4 py-5 border-b border-slate-700 flex items-center gap-3`
- [ ] Logo text uses `text-white font-semibold text-lg`
- [ ] Nav `<ul>` uses `flex-1 px-3 py-4 space-y-1`
- [ ] Nav `<a>` base uses `flex items-center gap-3 px-3 py-2 rounded-md text-sm text-slate-300 hover:bg-slate-700 hover:text-white transition-colors duration-150`
- [ ] Nav `<a>` active uses `bg-brand-500 text-white hover:bg-brand-600`
- [ ] Icons in nav use `w-5 h-5 flex-shrink-0`
- [ ] Footer uses `px-4 py-3 border-t border-slate-700`
- [ ] Version text uses `text-xs font-mono text-slate-500`

#### 3.3 Topbar Styling

- [ ] `<header>` uses `sticky top-0 z-20 bg-white dark:bg-slate-800 border-b border-slate-200 dark:border-slate-700 px-6 py-4 flex items-center justify-between`
- [ ] Page title `<h1>` uses `text-xl font-semibold text-slate-900 dark:text-slate-100`
- [ ] Theme toggle button uses `p-2 rounded-md text-slate-500 dark:text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-700 transition-colors`
- [ ] Sun and moon icons use `w-5 h-5`

#### 3.4 Content Area and Main

- [ ] `#content-area` uses `ml-60 flex flex-col h-screen overflow-hidden`, adjusted to `ml-16` at tablet
- [ ] `<main>` uses `flex-1 overflow-y-auto p-6 lg:p-8`

#### 3.5 Dashboard Page Styling

- [ ] Metric card grid uses `grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4 mb-6`
- [ ] Metric card `<article>` uses `bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 rounded-xl p-5 flex items-start gap-4`
- [ ] Icon wrapper uses `p-2.5 rounded-lg bg-brand-50 dark:bg-brand-900/20`, adjusted per card accent color
- [ ] Icon SVG uses `w-6 h-6 text-brand-500`, adjusted per card
- [ ] Metric label uses `text-xs font-medium text-slate-500 dark:text-slate-400 uppercase tracking-wider mb-1`
- [ ] Metric value uses `text-2xl font-mono font-medium text-slate-900 dark:text-slate-100`
- [ ] Chart placeholder uses `bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 rounded-xl p-6 min-h-60 flex items-center justify-center`
- [ ] Chart placeholder text uses `text-sm text-slate-400 dark:text-slate-600 uppercase tracking-widest`

#### 3.6 Table Styling

- [ ] Table wrapper uses `bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 rounded-xl overflow-visible` so row action menus are not clipped
- [ ] `<table>` uses `w-full table-fixed text-sm`
- [ ] `<thead>` uses `bg-slate-50 dark:bg-slate-900/50`
- [ ] `<th>` uses `px-4 py-3 text-left text-xs font-medium text-slate-500 dark:text-slate-400 uppercase tracking-wider`
- [ ] `<tbody> <tr>` uses `border-t border-slate-100 dark:border-slate-700 hover:bg-slate-50 dark:hover:bg-slate-700/50 transition-colors`
- [ ] `<td>` uses `px-4 py-3 text-slate-700 dark:text-slate-300`

#### 3.7 Status Badge Styling

- [ ] Badge `<span>` uses `inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-xs font-medium`
- [ ] Dot uses `w-1.5 h-1.5 rounded-full`
- [ ] Color classes match the status variants defined in Vision to Spec

#### 3.8 Dropdown Menu Styling

- [ ] Ellipsis button uses `p-1.5 rounded-md text-slate-400 hover:text-slate-600 dark:hover:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-700`
- [ ] Dropdown `<div>` uses `absolute right-0 mt-1 w-40 bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 rounded-lg shadow-lg z-40 py-1`
- [ ] Menu item `<button>` uses `w-full text-left px-4 py-2 text-sm text-slate-700 dark:text-slate-300 hover:bg-slate-50 dark:hover:bg-slate-700`
- [ ] `Delete` menu item adds `text-red-600 dark:text-red-400 hover:bg-red-50 dark:hover:bg-red-900/20`
- [ ] Row container `<td>` uses `relative`

#### 3.9 Modal Styling

- [ ] Backdrop uses `fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-sm flex items-center justify-center p-4`
- [ ] Panel uses `bg-white dark:bg-slate-800 rounded-2xl shadow-2xl w-full max-w-lg z-60 overflow-hidden`
- [ ] Panel header uses `px-6 py-4 border-b border-slate-200 dark:border-slate-700 flex items-center justify-between`
- [ ] Panel title uses `text-lg font-semibold text-slate-900 dark:text-slate-100`
- [ ] Close button uses `p-1.5 rounded-md text-slate-400 hover:text-slate-600 dark:hover:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-700`
- [ ] Panel body uses `px-6 py-5 space-y-3`
- [ ] Panel footer uses `px-6 py-4 border-t border-slate-200 dark:border-slate-700 flex justify-end gap-3`
- [ ] Configure textarea uses `w-full h-48 font-mono text-sm bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-700 rounded-lg p-3 text-slate-800 dark:text-slate-200 resize-none focus:outline-none focus:ring-2 focus:ring-brand-500`

#### 3.10 Skills Page Styling

- [ ] Skills grid uses `grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4`
- [ ] Skill card uses `relative bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 rounded-xl p-5 group`
- [ ] Skill icon uses `w-8 h-8 text-brand-500 mb-3`
- [ ] Skill name uses `text-sm font-semibold text-slate-900 dark:text-slate-100 mb-1`
- [ ] Skill description uses `text-xs text-slate-500 dark:text-slate-400 mb-3 leading-relaxed`
- [ ] Agents count uses `text-xs font-medium text-brand-500`
- [ ] Tooltip uses `absolute bottom-full left-0 mb-2 w-64 bg-slate-900 dark:bg-slate-700 text-white text-xs rounded-lg px-3 py-2 shadow-lg opacity-0 group-hover:opacity-100 transition-opacity duration-200 pointer-events-none z-50 leading-relaxed` (must be above sticky topbar)
- [ ] Tooltip arrow is achieved via `before:` pseudo-class or a small triangle div element
- [ ] Add placement fallback for cards near the top of the viewport: apply a `top-full mt-2` variant (and remove `bottom-full mb-2`) when showing above would overlap the topbar or viewport edge

#### 3.11 Accordion Styling

- [ ] Skills accordion row uses `bg-slate-50 dark:bg-slate-900/30`
- [ ] Accordion inner `<div>` uses `px-4 py-3`
- [ ] Skill tag `<li>` uses `inline-flex items-center px-2.5 py-1 rounded-md bg-brand-50 dark:bg-brand-900/20 text-brand-700 dark:text-brand-300 text-xs font-medium mr-2 mb-2`
- [ ] Accordion trigger in the skill count cell uses `text-brand-500 hover:text-brand-700 cursor-pointer flex items-center gap-1`
- [ ] Chevron icon rotates on expand using `transition-transform` with `rotate-180` toggled by JS

#### 3.12 Error Log Styling

- [ ] Resolved row uses `opacity-50 line-through` on the description `<td>` via JS after `Mark as Resolved`
- [ ] Error type badge colors match the error badge styles defined in Vision to Spec
- [ ] Timestamp cell uses `font-mono text-xs text-slate-500 dark:text-slate-400`

**Stage 3 Verification:** Test all six pages in both light and dark modes. Resize to tablet width at `768 px` and confirm sidebar and table adaptations. Verify all hover states, transition animations, and dropdown/modal interactions remain functional after styling is applied. Refresh browser after selecting dark mode and confirm the same theme is restored. Confirm no inline `style=""` attributes exist anywhere in the document.
