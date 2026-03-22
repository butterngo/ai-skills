# Create React Component

You are creating a new React component for the **AI Onboard Toolkit** project.

## Arguments
$ARGUMENTS

Parse the arguments as: `[ComponentName] [type: ui|layout|page|feature] [brief description]`
- If type is omitted, infer from the name (e.g. `Page` suffix → page, else → ui)
- If description is omitted, infer from the name

## Your Task

### Step 1 — Read context
Read `CLAUDE.md` and the most relevant existing component for reference:
- For `ui` type: read `src/components/ui/index.tsx`
- For `layout` type: read `src/components/layout/AppLayout.tsx`
- For `page` type: read the smallest existing page (e.g. check `src/pages/`)
- For `feature` type: read `src/features/skills-generator/generators.ts`

### Step 2 — Plan placement
Determine where the file goes:
| Type | Path |
|------|------|
| `ui` | `src/components/ui/index.tsx` (add to existing file) |
| `layout` | `src/components/layout/[ComponentName].tsx` |
| `page` | `src/pages/[ComponentName]Page.tsx` |
| `feature` | `src/features/[feature-name]/[ComponentName].tsx` |

### Step 3 — Generate the component

Follow these rules strictly:
1. **Named export only** — `export function ComponentName(...)`
2. **Props interface** with JSDoc comments above the component
3. **TypeScript** — no `any`, all props typed
4. **Tailwind only** — use dark theme palette from CLAUDE.md
5. **Use existing UI primitives** from `@/components/ui` (Button, Input, Select, Card, etc.)
6. **Lucide React** for any icons — check what's already imported in similar files
7. **useState/useCallback** for local state; **useLocalStorage** for persistent state
8. Include loading, error, and empty states where the component fetches or displays data

### Step 4 — Show integration steps
After generating the component, show:
- How to import and use it (example snippet)
- If it's a `page` type: the route to add in `src/App.tsx`
- If it's a `ui` type added to `index.tsx`: the export line to verify

### Step 5 — Checklist
Print this checklist:
```
COMPONENT CHECKLIST:
- [ ] Props interface with JSDoc
- [ ] Named export (no default)
- [ ] No `any` types
- [ ] Tailwind dark theme only
- [ ] Loading/error/empty states (if data-driven)
- [ ] Uses existing UI primitives
- [ ] Test file created (run /test [file-path])
```