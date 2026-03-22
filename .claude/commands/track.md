# Project Progress Tracker

You are generating a progress and status report for the **AI Onboard Toolkit** project.

## Arguments
$ARGUMENTS

Optional: `[area]` — one of `features`, `quality`, `backlog`, `all` (default: `all`)

## Your Task

### Step 1 — Read project state
Read the following files to build an accurate picture:
- `CLAUDE.md` — project goals and conventions
- `src/App.tsx` — routes (what pages exist)
- `package.json` — dependencies (what's available vs what might be missing)
- `src/types/index.ts` — data model completeness

Also run a quick file count per directory to gauge scope:
```
src/components/ui/     → how many UI primitives
src/pages/             → how many pages
src/features/          → how many feature modules
src/data/              → how many data files
src/hooks/             → how many hooks
```

### Step 2 — Feature Status (`features` or `all`)

Assess each major feature:

#### Core Features
| Feature | Status | Notes |
|---------|--------|-------|
| Reverse Engineer Toolkit | ? | Check ReverseEngineerPage.tsx |
| Skills Agent Generator | ? | Check SkillsGeneratorPage.tsx + generators.ts |
| MCP Workflow Guide | ? | Check McpWorkflowPage.tsx |

#### Infrastructure
| Item | Status | Notes |
|------|--------|-------|
| Docker / Nginx setup | ? | Check Dockerfile + docker-compose.yml |
| TypeScript strict mode | ? | Check tsconfig.app.json |
| ESLint config | ? | Check eslint.config.js |
| CLAUDE.md (AI context) | ? | Check if exists |
| .mcp.json | ? | Check if exists |
| Skills (slash commands) | ? | Check .claude/commands/ |

### Step 3 — Quality Status (`quality` or `all`)

Check quality gaps:

#### Testing
- Vitest installed? Check `package.json` devDependencies
- Test files exist? Glob `**/*.test.tsx` and `**/*.test.ts`
- Coverage: estimate % of components/hooks with tests

#### Code Quality
- Any `TODO` or `FIXME` comments? Grep `src/` for these
- Any `console.log` left in? Grep `src/` for `console.log`
- Any `// eslint-disable` suppressions? Grep for these

#### Accessibility
- Any `aria-label` usage? Quick grep
- Any keyboard navigation issues visible from code?

### Step 4 — Backlog / Ideas (`backlog` or `all`)

Based on reading the codebase, suggest high-value additions:

**Quick wins (< 2 hours each):**
- [ ] Add Vitest and write tests for `generateAllFiles` in generators.ts
- [ ] Add `noUnusedLocals: true` to tsconfig for stricter checking
- [ ] Add version display from package.json to AppLayout sidebar

**Medium work (2-8 hours each):**
- [ ] Export/import project config (JSON download/upload for Skills Generator form)
- [ ] Add a "History" feature — store last N generated configs in localStorage
- [ ] Add a search/filter to Reverse Engineer phases

**Larger features:**
- [ ] Add a fourth tool: "PR Review" guide with Claude Code prompts
- [ ] Add dark/light theme toggle
- [ ] Progressive Web App (PWA) support for offline use

### Step 5 — Output

Format the full report as:

```
# AI Onboard Toolkit — Status Report
Date: [today]

## Feature Completion
[table]

## Quality Score
- Tests: [X/Y files covered]
- TypeScript: [strict/partial/loose]
- Linting: [clean/N issues]
- AI Config: [CLAUDE.md ✅/❌] [.mcp.json ✅/❌] [Skills ✅/❌]

## Open TODOs in Code
[list or "None found"]

## Recommended Next Actions
1. [highest priority]
2. [second priority]
3. [third priority]
```
