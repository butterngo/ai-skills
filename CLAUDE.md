# AI Onboard Toolkit

## Project Purpose

A single-page React application (SPA) that helps developers onboard MSA (Microservices Architecture) projects fast by providing three tools:
1. **Reverse Engineer Toolkit** — Guided 5-phase discovery with copy-paste Claude Code prompts
2. **Skills Agent Generator** — Form → 9 AI-ready config files (CLAUDE.md, .cursorrules, templates)
3. **MCP Workflow Guide** — Azure DevOps + OpenAPI + PostgreSQL MCP integration guide

**No backend. No authentication. All state in localStorage.**

---

## Architecture

```
SPA (React 19 + Vite + React Router 7)
├── AppLayout (sidebar nav)
├── /reverse-engineer  → ReverseEngineerPage
├── /skills-generator  → SkillsGeneratorPage
└── /mcp-workflow      → McpWorkflowPage
```

Root redirect: `/` → `/reverse-engineer`

---

## Tech Stack

| Layer | Technology | Notes |
|-------|-----------|-------|
| UI Framework | React 19 | Functional components only |
| Language | TypeScript 5.9 | Strict mode, no `any` except explicitly noted |
| Bundler | Vite 8 | Port 3000 dev, `@/` alias → `src/` |
| Styling | Tailwind CSS v4 | Dark theme (slate/blue palette) |
| Routing | React Router 7 | `<Outlet>` pattern, no data routers |
| Server State | TanStack Query 5 | Imported but minimal usage — available for future API calls |
| Icons | Lucide React | Only source of icons — never use other icon libraries |
| Containerization | Docker + Nginx | Multi-stage build, prod on port 8080 |

---

## Project Structure

```
src/
├── components/
│   ├── layout/
│   │   └── AppLayout.tsx         # Sidebar nav + <Outlet>
│   └── ui/
│       └── index.tsx             # Shared primitives: Button, Input, Select,
│                                 # Textarea, Card, Badge, CopyButton
├── pages/
│   ├── ReverseEngineerPage.tsx   # Phase-based discovery flow
│   ├── SkillsGeneratorPage.tsx   # Config form + file generator
│   └── McpWorkflowPage.tsx       # MCP setup guide
├── features/
│   └── skills-generator/
│       └── generators.ts         # generateAllFiles(config) — pure functions
├── data/
│   ├── reverse-engineer-phases.ts # Phase/step definitions with prompts
│   └── skills-options.ts          # Dropdown option arrays + DEFAULT_CONFIG
├── hooks/
│   └── useLocalStorage.ts         # useState-compatible localStorage hook
├── types/
│   └── index.ts                   # All shared TypeScript interfaces
├── styles/
│   └── globals.css
├── App.tsx                        # Route definitions
└── main.tsx                       # Entry point
```

---

## Coding Patterns & Conventions

### Component Structure
```tsx
// 1. Imports (React hooks → third-party → @/ aliases → types)
import { useState, useCallback } from 'react'
import { SomeIcon } from 'lucide-react'
import { Card, Button } from '@/components/ui'
import type { SomeType } from '@/types'

// 2. Interface with JSDoc for props
interface MyComponentProps {
  /** Description of what this prop does */
  value: string
  onChange: (value: string) => void
}

// 3. Named function export (no default exports in src/)
export function MyComponent({ value, onChange }: MyComponentProps) {
  // state → derived values → handlers → return JSX
}
```

### Tailwind Dark Theme Palette
- Backgrounds: `bg-slate-950`, `bg-slate-900`, `bg-[#0d1117]`
- Borders: `border-slate-800`, `border-slate-700`
- Text: `text-white` (headings), `text-slate-300` (body), `text-slate-500` (muted)
- Accent: `text-blue-300`, `bg-blue-950/30`, `border-blue-900/50`
- Success: `text-emerald-300`, `bg-emerald-950/30`
- Warning/Danger: `text-red-400`, `border-red-900`

### UI Primitives (always use, never recreate)
```tsx
import { Button, Input, Select, Textarea, Card, Badge, CopyButton } from '@/components/ui'

// Button variants: 'primary' | 'secondary' | 'ghost' | 'danger'
// Button sizes: 'sm' | 'md' | 'lg'
<Button variant="secondary" size="sm" onClick={...}>Label</Button>

// Input/Select/Textarea: have optional `label` prop
<Input label="Service Name" value={...} onChange={...} />

// CopyButton: copies text to clipboard with check animation
<CopyButton text={contentToCopy} />
```

### State Management
- **Form/UI state**: `useState` at component level
- **Persistent state**: `useLocalStorage<T>(key, defaultValue)` — same API as useState
- **Each page has its own localStorage key** — avoid collisions (current keys: `'skills-config'`)
- **No global state store** — props or localStorage only
- **No Context API** — unless the component tree depth requires it

### Data Separation
- Keep static data arrays and DEFAULT_CONFIG in `src/data/`
- Keep TypeScript interfaces in `src/types/index.ts`
- Keep pure generation logic in `src/features/*/`
- Components should orchestrate, not compute heavily

---

## Testing

No test framework installed yet. When adding tests, use **Vitest + @testing-library/react** (natural Vite companion):

```bash
npm install -D vitest @testing-library/react @testing-library/user-event jsdom
```

Add to `vite.config.ts`:
```ts
test: { environment: 'jsdom', globals: true, setupFiles: './src/test-setup.ts' }
```

Test patterns:
- Files: `*.test.tsx` co-located with source
- Minimum coverage: happy path + 2 error/edge cases
- Mock `localStorage` for hook tests
- No snapshots — assert specific behavior

---

## Available Skills (Slash Commands)

| Command | Purpose |
|---------|---------|
| `/help [command]` | List all commands, or show detailed help for one |
| `/auto-discover [path\|url]` | Automatically discover & document any project (local path or GitHub URL) |
| `/discuss [requirement]` | Discuss a requirement, get solution options + task plan |
| `/component [name] [type]` | Scaffold a new React component |
| `/test [file-path]` | Write Vitest tests for a component or module |
| `/review [file-path]` | Review code against project conventions |
| `/integration` | Check integration points (routes, localStorage, imports) |
| `/track` | Show feature completion status and open TODOs |
| `/git [message]` | Create a conventional commit with proper scoping |
| `/skills/git-flow [subcommand]` | Branch strategy, PR creation, commit conventions, hotfix flow |
| `/skills/mcp-setup [subcommand]` | Detect stack, recommend & generate `.mcp.json`, verify connections |
| `/skills/azure-devops [subcommand]` | Generate pipelines, work items, PR policies, variable groups |
| `/skills/sql-server [subcommand]` | Schema review, migrations, query patterns, index suggestions |
| `/skills/conventions [subcommand]` | Detect code style, generate `.editorconfig` / ESLint / Prettier configs |

---

## MCP Integration

See `.mcp.json` for configured servers. Start with:
```bash
# Verify MCP servers are running
claude mcp list
```

Available MCP tools in this project:
- `github` — browse repo, issues, PRs (if token set)
- `filesystem` — read/write project files directly

---

## Git Conventions

- Branch: `feat/`, `fix/`, `chore/`, `docs/` prefixes
- Commits: Conventional Commits (`feat(scope): message`, `fix(scope): message`)
- Scopes for this project: `reverse-engineer`, `skills-gen`, `mcp`, `ui`, `types`, `data`, `build`
- Never commit `node_modules/`, `dist/`, `.env`

---

## Quick Commands

```bash
# Development
npm run dev          # Vite dev server at localhost:3000
npm run build        # TypeScript check + Vite build
npm run lint         # ESLint
npm run preview      # Serve built dist/ locally

# Docker
docker-compose up -d           # Build + run at localhost:8080
docker-compose down            # Stop
docker-compose up --build -d   # Rebuild after changes
```

---

## Rules for AI

- ALWAYS read this file before generating code
- ALWAYS use existing UI primitives from `@/components/ui` — never create raw `<button>` or `<input>`
- ALWAYS follow the dark theme palette — no light colors
- ALWAYS use `useLocalStorage` for state that should survive page reloads
- ALWAYS export named functions (never `export default`)
- ALWAYS put interfaces in `@/types/index.ts` if shared, inline if component-only
- NEVER use `any` type (the one exception is the deep object traversal in SkillsGeneratorPage)
- NEVER install new icon libraries — Lucide React only
- NEVER add a backend/API — this is a pure client-side tool
- NEVER use inline styles — Tailwind only
- ALWAYS check `src/data/skills-options.ts` before hardcoding option arrays
- Reference templates in `.claude/commands/` for consistent code generation
