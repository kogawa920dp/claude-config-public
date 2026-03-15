---
name: pr-workflow
description: "PR review, merge, and branch cleanup workflow. Triggers: 'PRをレビューして', 'マージして', 'ブランチを整理して', 'review this PR', 'merge it', 'clean up branches'. Reviews for code quality, tests, security, and CLAUDE.md compliance, then runs tests, squash merges, and deletes branches."
---

# PR Workflow

Workflow for PR review, merge, and branch management.

> **CLAUDE.md takes precedence**: If this skill conflicts with CLAUDE.md, CLAUDE.md wins. Notify the user when a conflict is found.

## Review Workflow

### 1. Fetch PR Information

```bash
gh pr view --json number,title,body,additions,deletions,files,commits,baseRefName,headRefName,mergeable
gh pr diff
```

### 2. Review Criteria

1. **Code quality** — Readability, naming, duplication (DRY), complexity
2. **YAGNI** — No unnecessary features, parameters, or abstractions beyond current requirements. Flag single-caller abstractions, unused extension points, and "might need later" code. Keep solutions simple (KISS)
3. **API design (RESTful)** — If the PR includes API endpoint changes: resource-oriented URLs (nouns, not verbs), correct HTTP methods, appropriate status codes, consistent response structure, consistent naming/pluralization across endpoints
4. **Test coverage** — Whether tests were added, impact on existing tests. Test helpers should not be more complex than the tests themselves
5. **Security** — Hardcoded credentials, vulnerabilities
6. **Documentation consistency** — If the PR changes behavior, APIs, or configuration: are related docs (README, API docs, design specs in `.tmp/`, CLAUDE.md) updated accordingly? Flag missing doc updates when implementation changes documented behavior
7. **Project-specific rules** — CLAUDE.md compliance, branch naming, commit messages

### 3. Report Review Results

Report issues with specific line numbers.

## Pre-Merge Testing

Run available tests before merging.

### 1. Automated Tests

> **Note:** The command below is an example for a Python (uv + pytest) project. Use the test runner appropriate for your project as defined in CLAUDE.md.

```bash
uv run python -m pytest tests/ -v
```

### 2. Execute PR Test Plan

If the PR body contains a test plan, execute actionable items:

- CLI command verification (`--help`, `--list-*`, etc.)
- `--preview` mode output verification
- Basic functionality checks for new features

### 3. UI/UX Verification

Use the `/ui-verify` skill to analyze the PR diff and generate a UI/UX verification checklist.

- If changes affect user-visible behavior → follow the `/ui-verify` workflow and include the checklist in the test report
- If changes have no observable UI impact → state that UI/UX verification is not needed and why

Include UI/UX verification results in the test report.

### 4. Report Test Results

Report test results in table format. Proceed to merge if all tests pass.

## Merge Workflow

### 1. Pre-Merge Checks

```bash
gh pr checks
gh pr view --json mergeable
```

### 2. Squash Merge

```bash
gh pr merge --squash --delete-branch
```

### 3. Sync Local Branches

> **Base branch alert**: The default integration branch is `develop`. If the PR's base branch is not `develop`, confirm with the user before syncing: e.g., "マージ先が `develop` ではなく `<branch>` ですが、そちらに sync して問題ありませんか？"

```bash
git checkout develop && git pull
git fetch --prune
```

## Branch Cleanup

```bash
# Delete merged local branches
git branch --merged develop | grep -v -E "main|develop" | xargs git branch -d
```
