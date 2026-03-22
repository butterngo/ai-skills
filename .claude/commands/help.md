# Help — Slash Command Reference

Display all available slash commands for this project with usage examples and descriptions.

## Arguments
$ARGUMENTS

Optional: `[command-name]` — show detailed help for a specific command (e.g. `/help discuss`).
If empty, show the full command reference.

---

## Your Task

### Step 1 — Detect available commands

List all `.md` files in `.claude/commands/` to discover every available command.

### Step 2 — Output

#### If `$ARGUMENTS` is empty — show the full reference:

Print this exactly, then append any commands discovered in Step 1 that are NOT already listed below (so new commands are always included automatically):

---

```
╔══════════════════════════════════════════════════════════╗
║          AI Onboard Toolkit — Slash Command Reference         ║
╚══════════════════════════════════════════════════════════╝

Type /help [command] for detailed usage of any command.

─────────────────────────────────────────────────────────────
 PLANNING & DISCUSSION
─────────────────────────────────────────────────────────────

  /discuss [requirement]
    Discuss a feature or challenge with an AI architect.
    Asks clarifying questions → proposes 2–3 solution options
    with pros/cons → breaks down into an actionable task list.
    Does NOT implement — stays in planning mode until you say so.

    Examples:
      /discuss add a dark/light theme toggle
      /discuss how should I handle API errors globally?
      /discuss I need a new onboarding phase in the reverse engineer page

─────────────────────────────────────────────────────────────
 CODE GENERATION
─────────────────────────────────────────────────────────────

  /component [ComponentName] [type] [description]
    Scaffold a new React component following all project conventions.
    Types: ui | layout | page | feature
    Puts the file in the right place, uses UI primitives, dark theme,
    named exports, TypeScript props with JSDoc. Shows integration steps.

    Examples:
      /component PhaseCard ui Card for displaying a discovery phase
      /component SettingsPage page User preferences
      /component ProgressBar ui Animated step progress indicator

─────────────────────────────────────────────────────────────
 CODE QUALITY
─────────────────────────────────────────────────────────────

  /review [file-path]
    Review a file against all project conventions.
    Checks: TypeScript quality, React patterns, Tailwind dark theme,
    UI primitive usage, state management, accessibility, performance,
    security. Outputs ✅ / ⚠️ / ❌ findings. Offers to auto-fix issues.

    Examples:
      /review src/pages/ReverseEngineerPage.tsx
      /review src/components/ui/index.tsx

  /test [file-path]
    Write Vitest + @testing-library/react tests for a component,
    hook, or pure function. Checks if Vitest is installed first and
    shows setup instructions if not. Covers happy path + error/edge cases.

    Examples:
      /test src/hooks/useLocalStorage.ts
      /test src/features/skills-generator/generators.ts
      /test src/components/ui/index.tsx

─────────────────────────────────────────────────────────────
 PROJECT HEALTH
─────────────────────────────────────────────────────────────

  /integration [scope]
    Verify integration health across the project.
    Scopes: routes | state | imports | ui | all (default: all)
    Checks: route/nav alignment, localStorage key collisions,
    @/ alias resolution, raw HTML vs UI primitives, icon library usage,
    TypeScript build, generator/type contract correctness.

    Examples:
      /integration
      /integration routes
      /integration state

  /track [area]
    Show feature completion status and open TODOs.
    Areas: features | quality | backlog | all (default: all)
    Reports: feature status table, test coverage, console.log/TODO
    occurrences, recommended next actions, and backlog ideas.

    Examples:
      /track
      /track features
      /track quality

─────────────────────────────────────────────────────────────
 GIT
─────────────────────────────────────────────────────────────

  /git [message]
    Create a Conventional Commit with the right type and scope.
    If no message given, analyzes staged/unstaged diff and suggests one.
    Valid types: feat | fix | refactor | style | test | docs | chore | perf
    Valid scopes: reverse-engineer | skills-gen | mcp | ui | layout |
                  types | data | hooks | build | config

    Examples:
      /git
      /git add Badge component to ui primitives
      /git feat(ui): add CopyButton animation on success

─────────────────────────────────────────────────────────────
 HELP
─────────────────────────────────────────────────────────────

  /help [command]
    Show this reference, or detailed help for a specific command.

    Examples:
      /help
      /help discuss
      /help component

─────────────────────────────────────────────────────────────
 WORKFLOW TIPS
─────────────────────────────────────────────────────────────

  Typical feature workflow:
    1. /discuss [what you want to build]   ← plan first
    2. /component [name] [type]            ← scaffold the file
    3. (implement the logic)
    4. /review [file]                      ← check conventions
    5. /test [file]                        ← write tests
    6. /integration                        ← verify nothing broke
    7. /git                                ← commit cleanly

  Typical bug-fix workflow:
    1. /review [file]                      ← find the issue
    2. (fix it)
    3. /test [file]                        ← confirm fix + prevent regression
    4. /git fix(scope): description

─────────────────────────────────────────────────────────────
```

---

#### If `$ARGUMENTS` is a command name — show focused help:

Find the matching `.claude/commands/[name].md` file, read it, and output:

```
/[command] — [title from the file]

WHAT IT DOES:
  [2–3 sentence plain-English description of what this command does
   and when you'd reach for it]

ARGUMENTS:
  [argument syntax and what each part means]

STEPS IT RUNS:
  [numbered list of what the command does internally — derived from
   the Step sections in the file]

EXAMPLES:
  /[command] [example 1]
  /[command] [example 2]
  /[command] [example 3]

OUTPUTS:
  [describe what the user will see at the end]

TIP:
  [one practical tip for getting the most out of this command]
```

If the command name is not found in `.claude/commands/`, say:
> "No command named '/[name]' found. Run /help to see all available commands."
