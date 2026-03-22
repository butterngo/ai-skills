# Integration Check

You are verifying the integration health of the **AI Onboard Toolkit** project.

## Arguments
$ARGUMENTS

Optional: `[scope]` — one of `routes`, `state`, `imports`, `ui`, `all` (default: `all`)

## Your Task

Run through each relevant check below based on the scope.

---

### Check 1: Routes (`routes` or `all`)

Read `src/App.tsx` and verify:
- [ ] All pages imported and used as `<Route element={<PageComponent />}>`
- [ ] Root `/` redirects to a valid route
- [ ] All `NAV_ITEMS` in `AppLayout.tsx` have corresponding routes
- [ ] No route references a component that doesn't exist

Cross-check `src/components/layout/AppLayout.tsx` NAV_ITEMS against App.tsx routes.

---

### Check 2: localStorage State (`state` or `all`)

Grep for `useLocalStorage` and `localStorage` across `src/`:
- [ ] No duplicate localStorage keys across pages
- [ ] All `useLocalStorage` calls pass a proper TypeScript generic type
- [ ] Default values match the TypeScript interface shape
- [ ] No raw `localStorage.getItem/setItem` calls outside the hook

List all active localStorage keys:
```
Key: 'skills-config'  → SkillsConfig  → SkillsGeneratorPage
[add others found]
```

---

### Check 3: Imports (`imports` or `all`)

Check for common import issues:
- [ ] No circular imports (A imports B imports A)
- [ ] All `@/` alias imports resolve to existing files
- [ ] No imports from `../../../` (deep relative paths — use `@/` instead)
- [ ] `@/components/ui` barrel exports all UI primitives actually used across pages
- [ ] `@/types` exports all interfaces used in more than one file

Run a spot-check:
```bash
# Grep for deep relative imports
grep -r "from '\.\.\/\.\.\/" src/
# Grep for missing ui exports
grep -r "from '@/components/ui'" src/ | grep -v "index.tsx"
```

---

### Check 4: UI Consistency (`ui` or `all`)

Check that no raw HTML elements are used in place of UI primitives:
- [ ] No `<button` outside `src/components/ui/index.tsx`
- [ ] No `<input` outside `src/components/ui/index.tsx`
- [ ] No `<select` outside `src/components/ui/index.tsx`
- [ ] No `<textarea` outside `src/components/ui/index.tsx`

Check icon library consistency:
- [ ] No imports from `@heroicons`, `react-icons`, `@mui/icons-material`, etc.
- [ ] All icon imports from `lucide-react`

---

### Check 5: Data/Generator Integration (`all`)

Read `src/features/skills-generator/generators.ts` and verify:
- [ ] `generateAllFiles` covers all 9 expected output files
- [ ] Each generator function uses `SkillsConfig` fields that actually exist in `src/types/index.ts`
- [ ] `DEFAULT_CONFIG` in `src/data/skills-options.ts` satisfies the full `SkillsConfig` interface (no missing fields)

---

### Check 6: TypeScript Build (`all`)

Report: "Run `npm run build` to get the full TypeScript diagnostics."

Then read `tsconfig.app.json` and verify:
- [ ] `strict: true` or equivalent flags enabled
- [ ] `paths` alias configured to match `vite.config.ts` alias
- [ ] `noUnusedLocals` and `noUnusedParameters` enabled (good practice to add)

---

### Output Format

```
## Integration Report

### ✅ Passing
- [check]: [details]

### ⚠️ Warnings
- [check]: [details] — [recommended action]

### ❌ Failures
- [check]: [details] — [fix required]

### Recommended Actions
1. [priority 1]
2. [priority 2]
```