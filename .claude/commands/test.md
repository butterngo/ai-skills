# Write Tests

You are writing **Vitest + @testing-library/react** tests for the **AI Onboard Toolkit** project.

## Arguments
$ARGUMENTS

Parse as: `[file-path]` — the source file to test (e.g. `src/components/ui/index.tsx` or `src/hooks/useLocalStorage.ts`)

## Your Task

### Step 1 — Check if Vitest is installed
Run a quick check for `vitest` in `package.json` devDependencies.

**If NOT installed**, show the user this setup block first:
```bash
npm install -D vitest @testing-library/react @testing-library/user-event jsdom @testing-library/jest-dom
```

Then add to `vite.config.ts` inside `defineConfig`:
```ts
test: {
  environment: 'jsdom',
  globals: true,
  setupFiles: './src/test-setup.ts',
}
```

And create `src/test-setup.ts`:
```ts
import '@testing-library/jest-dom'
```

And add to `package.json` scripts:
```json
"test": "vitest",
"test:ui": "vitest --ui",
"test:coverage": "vitest run --coverage"
```

### Step 2 — Read the source file
Read the target file carefully. Identify:
- What the module exports (components, functions, hooks)
- What props/params it accepts
- What side effects it has (localStorage, clipboard, navigation)
- What UI states it renders (loading, error, empty, data)

### Step 3 — Write the test file
Place test file at: `[source-path-without-extension].test.tsx` (or `.test.ts` for non-JSX)

Follow these patterns:

#### For React Components:
```tsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { describe, it, expect, vi, beforeEach } from 'vitest'
import { MemoryRouter } from 'react-router-dom'  // wrap if component uses routing
import { ComponentName } from './ComponentName'

describe('ComponentName', () => {
  it('renders with required props', () => {
    render(<ComponentName prop="value" />)
    expect(screen.getByText('...')).toBeInTheDocument()
  })

  it('handles user interaction', async () => {
    const user = userEvent.setup()
    const onChange = vi.fn()
    render(<ComponentName onChange={onChange} />)
    await user.click(screen.getByRole('button', { name: '...' }))
    expect(onChange).toHaveBeenCalledWith(...)
  })

  it('shows empty state when no data', () => { ... })
  it('shows loading state', () => { ... })
  it('shows error state', () => { ... })
})
```

#### For Custom Hooks:
```ts
import { renderHook, act } from '@testing-library/react'
import { describe, it, expect, beforeEach } from 'vitest'

// Mock localStorage for useLocalStorage tests
const localStorageMock = (() => {
  let store: Record<string, string> = {}
  return {
    getItem: (key: string) => store[key] ?? null,
    setItem: (key: string, value: string) => { store[key] = value },
    clear: () => { store = {} },
  }
})()

Object.defineProperty(window, 'localStorage', { value: localStorageMock })
```

#### For Pure Functions (generators, etc.):
```ts
import { describe, it, expect } from 'vitest'
import { functionName } from './module'

describe('functionName', () => {
  it('returns expected output for valid input', () => {
    expect(functionName(input)).toEqual(expected)
  })
  it('handles edge case: empty input', () => { ... })
  it('handles edge case: missing optional fields', () => { ... })
})
```

### Step 4 — Coverage summary
After writing tests, list:
```
TEST COVERAGE SUMMARY:
- Happy path: [list what's covered]
- Error cases: [list what's covered]
- Edge cases: [list what's covered]
- NOT covered (future): [list gaps]
```

### Step 5 — Run instructions
```bash
npm test                         # watch mode
npm run test:coverage            # one-time with coverage report
npx vitest run [test-file-path]  # run just this file
```