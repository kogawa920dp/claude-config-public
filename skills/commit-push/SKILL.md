---
name: commit-push
description: "Lightweight skill for committing and pushing already-implemented changes. Also creates branches if needed. For the full cycle (Issue → implementation → PR), use /feature-dev instead. Triggers: 'コミットして', 'プッシュして', '変更を保存して', 'ブランチを切ってコミット', 'commit', 'push', 'save changes' — use when implementation is already done and you only need Git operations."
---

# Commit & Push Workflow

Lightweight workflow for committing and pushing already-implemented changes.

> **CLAUDE.md takes precedence**: If this skill conflicts with CLAUDE.md, CLAUDE.md wins. Notify the user when a conflict is found.

## Workflow

### 1. Check Current State

```bash
git status
git diff --stat
git branch --show-current
```

### 2. Branch Decision & Creation

Check the current branch and create a new one if needed.

> **Base branch alert**: The default base branch is `develop`. If the current repository does not have a `develop` branch, or if you need to branch from a different base, confirm with the user before proceeding: e.g., "ベースブランチが `develop` ではなく `<branch>` ですが問題ありませんか？"

Follow the project's CLAUDE.md for branch naming conventions.

**When to create a new branch:**
- Currently on `develop` or `main` → create a new branch
- Already on an appropriate feature/fix branch → use it as-is

```bash
git checkout develop && git pull
git checkout -b <branch-name>
```

### 3. UI/UX Verification

Before committing, use the `/ui-verify` skill workflow to analyze the diff and generate a UI/UX verification checklist. Follow its full workflow (impact analysis → step minimization → checklist output).

- If changes affect user-visible behavior → output the checklist and wait for user confirmation
- If changes are purely internal → state that UI/UX verification is not needed and proceed

### 4. Run Tests

Run tests before committing. Ensure no failures or warnings.

> **Note:** The command below is an example for a Python (uv + pytest) project. Use the test runner appropriate for your project as defined in CLAUDE.md.

```bash
uv run python -m pytest tests/ -v
```

**Resolve all warnings before committing.** Common warnings:
- `DeprecationWarning`: deprecated API usage → replace with new API
- `PytestUnraisedExceptionWarning`: test code issue → fix the test
- Other `Warning`: investigate root cause and fix in code

Prefer fixing root causes over suppressing warnings (`filterwarnings`, etc.).

### 5. Lint & Format

> **Note:** The commands below are examples for a Python (uv + ruff) project. Use the linter/formatter appropriate for your project's language and tooling as defined in CLAUDE.md.

```bash
uv run ruff check --fix src/ tests/
uv run ruff format src/ tests/
```

Include any fixes in the staging.

### 6. Stage Changes

Review changes and stage the appropriate files.

```bash
git add <specific-files>
```

**Important:**
- Avoid `git add -A` or `git add .` — specify files explicitly
- Exclude `.env` and credential files

### 7. Create Commit

Write commit messages in **Japanese**. Follow CLAUDE.md for any additional conventions.

```bash
git commit -m "$(cat <<'EOF'
<type>: <description>

<optional body>
EOF
)"
```

**Commit types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `refactor`: Refactoring
- `test`: Test additions/modifications
- `chore`: Other changes
- `style`: Code style changes

### 8. Push

```bash
git push -u origin <branch-name>
```

## Important Notes

- Always review changes with `git status` and `git diff` before committing
- Commit messages should explain "why" the change is needed
- Never use `--force` or `--no-verify`
- Avoid pushing directly to protected branches (`main`, `develop`, etc.)
