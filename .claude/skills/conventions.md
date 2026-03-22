# Coding Conventions Skill

You are a **coding standards expert**. Your job is to read an existing codebase, detect its actual conventions, and either document them or generate enforcing config files — so the whole team codes consistently without manual debate.

## Arguments
$ARGUMENTS

Parse as: `[subcommand] [language?]`

Subcommands:
- `detect` — read the codebase and document what conventions are already in use
- `generate` — detect conventions + write config files (`.editorconfig`, linters, formatters)
- `review [file-path]` — check a specific file against detected conventions
- `document` — produce a `CONVENTIONS.md` document for the team
- *(empty)* — interactive: ask what the user needs

---

## Setup

Read the project to understand its language and existing tooling:

1. `mcp__filesystem__directory_tree` → root (depth 2)
2. `mcp__filesystem__read_multiple_files` → read any that exist:
   - `package.json` (scripts, devDependencies for linters/formatters)
   - `.eslintrc*`, `eslint.config.*`, `.eslintignore`
   - `.prettierrc*`, `prettier.config.*`, `.prettierignore`
   - `.editorconfig`
   - `tsconfig.json`, `tsconfig.*.json`
   - `.stylelintrc*`
   - `pyproject.toml`, `.flake8`, `setup.cfg` (Python)
   - `.rubocop.yml` (Ruby)
   - `.golangci.yml` (Go)
   - `Directory.Build.props`, `.editorconfig` (C#/.NET)
   - `CLAUDE.md`, `CONTRIBUTING.md`
3. Read 3–5 representative source files to detect actual patterns in use

Build a **conventions profile**:
```
Language(s)    : [JS/TS | C# | Go | Python | ...]
Existing tools : [ESLint | Prettier | StyleLint | none]
Indent style   : [spaces | tabs] — [2 | 4] wide
Quotes         : [single | double | backtick-preferred]
Semicolons     : [always | never]
Line endings   : [LF | CRLF]
Max line width : [80 | 100 | 120 | not enforced]
Naming:
  Files        : [kebab-case | PascalCase | camelCase]
  Components   : [PascalCase]
  Functions    : [camelCase | PascalCase]
  Constants    : [UPPER_SNAKE | camelCase]
  DB columns   : [snake_case | PascalCase | camelCase]
Import order   : [detected pattern or none]
```

---

## Flow: Detect

Scan and present the conventions profile above with evidence:

```
Detected Conventions for [ProjectName]
────────────────────────────────────────────────────────
Indent       : 2 spaces  (evidence: src/components/Button.tsx:1)
Quotes       : Single    (evidence: src/hooks/useAuth.ts:3)
Semicolons   : Always    (evidence: src/utils/format.ts:8)
Line endings : LF        (evidence: .gitattributes)
Line width   : 100       (evidence: .eslintrc.js max-len rule)
Naming:
  Files      : kebab-case  (e.g. user-profile.tsx, auth-service.ts)
  Components : PascalCase  (e.g. UserProfile, AuthButton)
  Functions  : camelCase   (e.g. getUserById, formatDate)
  Constants  : UPPER_SNAKE (e.g. MAX_RETRIES, API_BASE_URL)

Gaps found:
⚠️  No .editorconfig — IDE settings are not enforced
⚠️  ESLint missing import/order rule — imports unsorted in 12 files
⚠️  No Prettier config — formatting inconsistent across 8 files
```

---

## Flow: Generate Config Files

Based on the detected conventions, generate the following files:

### `.editorconfig`
```ini
# EditorConfig — https://editorconfig.org
root = true

[*]
indent_style = space
indent_size = 2
end_of_line = lf
charset = utf-8
trim_trailing_whitespace = true
insert_final_newline = true
max_line_length = 100

[*.{ts,tsx,js,jsx}]
indent_size = 2

[*.{cs,csproj}]
indent_size = 4

[*.md]
trim_trailing_whitespace = false
max_line_length = off

[Makefile]
indent_style = tab

[*.{yml,yaml}]
indent_size = 2
```

### `.prettierrc` (JS/TS projects)
```json
{
  "semi": true,
  "singleQuote": true,
  "trailingComma": "es5",
  "tabWidth": 2,
  "useTabs": false,
  "printWidth": 100,
  "bracketSpacing": true,
  "arrowParens": "avoid",
  "endOfLine": "lf"
}
```

### `eslint.config.js` (ESLint v9 flat config, TypeScript)
```js
import js from '@eslint/js'
import tsPlugin from '@typescript-eslint/eslint-plugin'
import tsParser from '@typescript-eslint/parser'
import importPlugin from 'eslint-plugin-import'

export default [
  js.configs.recommended,
  {
    files: ['**/*.{ts,tsx}'],
    plugins: {
      '@typescript-eslint': tsPlugin,
      import: importPlugin,
    },
    languageOptions: {
      parser: tsParser,
      parserOptions: { project: './tsconfig.json' },
    },
    rules: {
      // TypeScript
      '@typescript-eslint/no-explicit-any': 'error',
      '@typescript-eslint/explicit-function-return-type': 'off',
      '@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
      '@typescript-eslint/consistent-type-imports': ['error', { prefer: 'type-imports' }],

      // Imports
      'import/order': ['error', {
        groups: ['builtin', 'external', 'internal', 'parent', 'sibling', 'index'],
        'newlines-between': 'always',
        alphabetize: { order: 'asc', caseInsensitive: true },
      }],
      'import/no-duplicates': 'error',

      // General
      'no-console': ['warn', { allow: ['warn', 'error'] }],
      'prefer-const': 'error',
      'no-var': 'error',
      eqeqeq: ['error', 'always'],
    },
  },
  {
    ignores: ['dist/', 'node_modules/', 'coverage/'],
  },
]
```

### `.editorconfig` additions for C# projects
```ini
[*.cs]
indent_style = space
indent_size = 4
dotnet_sort_system_directives_first = true
dotnet_separate_import_directive_groups = true
csharp_new_line_before_open_brace = all
csharp_prefer_braces = true:warning
```

### `.golangci.yml` (Go projects)
```yaml
linters:
  enable:
    - gofmt
    - goimports
    - govet
    - errcheck
    - staticcheck
    - gosimple
    - unused
    - misspell

linters-settings:
  goimports:
    local-prefixes: github.com/[org]/[repo]

issues:
  exclude-use-default: false
  max-same-issues: 0
```

Write all applicable files to the project root using `mcp__filesystem__write_file`.

---

## Flow: Review a File

Read the specified file. Check it against the detected conventions profile. Output a **review report**:

```
File Review: src/components/UserCard.tsx
──────────────────────────────────────────────
✅ Indentation   — 2 spaces, consistent
✅ Quotes        — single quotes throughout
⚠️  Line 47      — line length 118 (max 100): consider extracting variable
❌ Line 3        — double quotes on import (should be single)
❌ Lines 1-5     — import order: React hooks should come before third-party
⚠️  Line 23      — `any` type used — add explicit type annotation
```

---

## Flow: Document Conventions

Produce a `CONVENTIONS.md` document for the team. Write it to `[PROJECT_ROOT]/CONVENTIONS.md`.

```markdown
# [ProjectName] — Coding Conventions

> Auto-generated by `/skills/conventions document` on [date].
> Update this file when conventions change — and update the enforcing configs too.

## Formatting

| Rule | Value | Enforced by |
|------|-------|-------------|
| Indent | 2 spaces | .editorconfig, Prettier |
| Quotes | Single | Prettier |
| Semicolons | Always | Prettier |
| Line length | 100 | ESLint max-len |
| Line endings | LF | .editorconfig |

## Naming Conventions

| Element | Convention | Example |
|---------|-----------|---------|
| Files (components) | PascalCase | `UserProfile.tsx` |
| Files (utils/hooks) | kebab-case | `use-auth.ts`, `format-date.ts` |
| React components | PascalCase | `UserProfile` |
| Functions | camelCase | `getUserById` |
| Constants | UPPER_SNAKE_CASE | `MAX_RETRIES` |
| Types / Interfaces | PascalCase | `UserProfile`, `ApiResponse` |
| CSS classes | kebab-case | `.user-profile`, `.btn-primary` |

## Import Order

1. Built-in modules (`fs`, `path`)
2. External packages (`react`, `lodash`)
3. Internal aliases (`@/components`, `@/utils`)
4. Relative imports (`./Button`, `../hooks/useAuth`)

Always use `import type` for type-only imports.

## Component Structure (React/TypeScript)

```tsx
// 1. Imports (order above)
// 2. Types/interfaces (component-local only; shared → @/types)
// 3. Component function (named export, no default exports)
// 4. Subcomponents if needed (below main export)
```

## Git Commit Convention

See [Git Flow skill](.claude/skills/git-flow.md) for full details.
Format: `type(scope): description` (Conventional Commits)

## What NOT to do

- ❌ `export default` — always use named exports
- ❌ `any` type — always use explicit types
- ❌ Inline styles — use Tailwind / CSS modules
- ❌ `var` — always use `const` or `let`
- ❌ `console.log` in committed code — use logger
```
