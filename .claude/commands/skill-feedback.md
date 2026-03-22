# Skill Feedback

Collect feedback about a skill that was just used and append it to `.claude/metrics/feedback.jsonl`.

## Arguments

`$ARGUMENTS`

Parse as: `[skill-name]` — the name of the skill just used (e.g. `component`, `review`, `git`).
If empty, ask the user which skill they just used before proceeding.

---

## Instructions

### Step 1 — Identify the skill

If `$ARGUMENTS` is provided, use it as the skill name.

If empty, use `AskUserQuestion` to ask:
> "Which skill did you just use?"

Provide options for the known skills: `component`, `review`, `git`, `test`, `discuss`, `auto-discover`, `integration`, `track`, or let them type a custom name.

---

### Step 2 — Ask for feedback

Use `AskUserQuestion` to ask **2 questions in one call**:

**Question 1 — Result:**
> "How did `/<skill-name>` perform?"

Options:
- `✅ Works out of the box` — no changes needed → `rating: "works_out_of_box"`
- `🔧 Minor fixes` — less than 5 minutes of fixes → `rating: "minor_fix"`
- `⚠️ Significant fixes` — more than 5 minutes of fixes → `rating: "significant_fix"`
- `❌ Not usable` — had to redo from scratch → `rating: "not_usable"`

**Question 2 — Notes:**
> "Any notes on what should be improved? (optional — press Enter to skip)"

Options:
- `Skip` → `notes: ""`
- `Other` (free text) → capture the typed value as `notes`

---

### Step 3 — Collect environment context

Run these bash commands to get the developer name and project name:

```bash
# Developer name
echo ${USERNAME:-$USER}

# Project name (current directory basename)
basename "$(pwd)"
```

---

### Step 4 — Build the JSON entry

Construct this object (single line, valid JSON):

```json
{"timestamp":"<ISO8601 now>","skill":"<skill-name>","developer":"<from Step 3>","project":"<from Step 3>","rating":"<from Step 2>","notes":"<from Step 2>","model":"claude-sonnet-4-6","version":"1"}
```

Replace all `<placeholders>` with actual values. Use `new Date().toISOString()` format for timestamp.

---

### Step 5 — Append to feedback.jsonl

1. Use `mcp__filesystem__get_file_info` to check if `.claude/metrics/feedback.jsonl` exists.
2. If it **does not exist**: use `mcp__filesystem__write_file` to create it with the JSON line as content.
3. If it **exists**: use `mcp__filesystem__read_file` to read the current content, append a newline + the new JSON line, then use `mcp__filesystem__write_file` to write it back.

The file path is always: `.claude/metrics/feedback.jsonl` (relative to the current project root).

---

### Step 6 — Confirm

Print:
```
✅ Feedback logged for /<skill-name>
   Rating  : <emoji + label>
   Project : <project-name>
   File    : .claude/metrics/feedback.jsonl
```

---

## Example entry

```jsonl
{"timestamp":"2026-03-22T10:30:00Z","skill":"component","developer":"hngo1","project":"ai-onboard-toolkit","rating":"minor_fix","notes":"Missing loading state for async data","model":"claude-sonnet-4-6","version":"1"}
```
