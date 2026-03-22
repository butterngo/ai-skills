# Git Workflow

You are helping commit code in the **AI Onboard Toolkit** project following Conventional Commits.

## Arguments
$ARGUMENTS

Parse as: `[commit message or description]`
- If a full conventional commit message is provided (e.g. `feat(ui): add Badge component`), use it directly
- If a plain description is provided, infer the type and scope
- If empty, analyze staged/unstaged changes and suggest a message

## Conventional Commit Format

```
<type>(<scope>): <short description>

[optional body]

[optional footer]
Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
```

### Valid Types
| Type | When to use |
|------|-------------|
| `feat` | New feature or page |
| `fix` | Bug fix |
| `refactor` | Code restructure without behavior change |
| `style` | Tailwind/CSS changes only |
| `test` | Adding or updating tests |
| `docs` | CLAUDE.md, README, comments |
| `chore` | Config, build, dependencies |
| `perf` | Performance improvement |

### Valid Scopes for This Project
| Scope | What it covers |
|-------|---------------|
| `reverse-engineer` | ReverseEngineerPage, reverse-engineer-phases.ts |
| `skills-gen` | SkillsGeneratorPage, generators.ts, skills-options.ts |
| `mcp` | McpWorkflowPage, .mcp.json |
| `ui` | src/components/ui/index.tsx |
| `layout` | AppLayout, routing |
| `types` | src/types/index.ts |
| `data` | src/data/ files |
| `hooks` | src/hooks/ |
| `build` | vite.config.ts, tsconfig, Dockerfile, package.json |
| `config` | CLAUDE.md, .claude/, ESLint, .gitignore |

## Your Task

### Step 1 — Assess current state
Run these in sequence:
```bash
git status
git diff --staged
git diff
```

If nothing is staged, show what's unstaged and ask which files to include.

### Step 2 — Determine commit message

If `$ARGUMENTS` is provided, validate it follows the format above. If not, analyze the diff to determine:
- What changed (new file, modified logic, style update, etc.)
- Which scope fits best
- Whether it's a `feat`, `fix`, `chore`, etc.

### Step 3 — Stage files (if needed)

Only stage files relevant to the change described. Be specific — never use `git add .` blindly.

Warn before staging:
- `.env` or `*.env` files
- `dist/` or `node_modules/` (should not exist)
- Large binary files

### Step 4 — Create the commit

```bash
git commit -m "$(cat <<'EOF'
<type>(<scope>): <description>

<body if needed>

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
EOF
)"
```

### Step 5 — Show next steps

After committing:
```
✅ Committed: <message>

Next steps:
- Push:   git push origin <branch>
- PR:     gh pr create --title "..." --body "..."
- Check:  git log --oneline -5
```

Ask if the user wants to push or create a PR.