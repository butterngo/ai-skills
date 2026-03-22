# Code Review

You are performing a thorough code review for the **AI Onboard Toolkit** project.

## Arguments
$ARGUMENTS

Parse as: `[file-path or glob]` — the file(s) to review. If empty, review all recently modified files (`git diff --name-only HEAD` or staged files).

## Your Task

### Step 1 — Read context
Read `CLAUDE.md` to refresh project conventions.

### Step 2 — Read the file(s)
Read each target file completely.

### Step 3 — Review against these criteria

#### TypeScript Quality
- [ ] No `any` types (flag each occurrence with line number)
- [ ] All props interfaces have JSDoc comments
- [ ] Types are in `src/types/index.ts` if shared, or inline if local only
- [ ] Return types declared for non-trivial functions
- [ ] No unused imports or variables

#### React Patterns
- [ ] Named exports only (no `export default`)
- [ ] Hooks called at top level, not conditionally
- [ ] `useCallback`/`useMemo` used for functions passed as props or expensive derivations
- [ ] No missing dependency array items in `useEffect`/`useCallback`/`useMemo`
- [ ] Props destructured in function signature (not `props.x`)
- [ ] `key` prop on all list renders, and NOT using array index if list is mutable

#### Styling
- [ ] Tailwind only — no inline styles (`style={}`)
- [ ] Dark theme palette used consistently (check against CLAUDE.md palette)
- [ ] No hardcoded colors outside Tailwind classes
- [ ] No light-mode colors (e.g., `bg-white`, `text-black`, `bg-gray-100`)

#### UI Consistency
- [ ] Uses `Button`, `Input`, `Select`, `Card`, `CopyButton` from `@/components/ui` — not raw HTML elements
- [ ] Icons from Lucide React only
- [ ] Loading / error / empty states handled where data is async or conditional

#### State & Data
- [ ] Persistent state uses `useLocalStorage` (not `useState` for data that should survive reload)
- [ ] No localStorage key collisions (check existing keys in other pages)
- [ ] No direct `localStorage.getItem/setItem` — always through the hook
- [ ] Static option arrays belong in `src/data/`, not hardcoded in components

#### Accessibility
- [ ] Interactive elements have accessible labels (`aria-label` or visible text)
- [ ] `<button>` elements have `type="button"` to prevent unintended form submit
- [ ] Color contrast sufficient (dark text on dark bg is a common issue here)
- [ ] Keyboard-navigable (tab order makes sense)

#### Performance
- [ ] No unnecessary re-renders (heavy computations not in render body)
- [ ] Large static data not re-created on every render

#### Security
- [ ] No `dangerouslySetInnerHTML`
- [ ] No user-controlled content injected into URLs without encoding
- [ ] No sensitive data (tokens, passwords) stored in localStorage

### Step 4 — Format the review

Output in this format:

```
## Code Review: [filename]

### ✅ Looks Good
- [item]: [why]

### ⚠️ Suggestions (non-blocking)
- Line [N]: [issue] → [suggested fix]

### ❌ Issues (should fix)
- Line [N]: [issue] → [suggested fix]

### Summary
[1-2 sentence overall assessment]
[Recommended next action]
```

### Step 5 — Offer to fix
Ask: "Would you like me to fix the ❌ issues automatically?"