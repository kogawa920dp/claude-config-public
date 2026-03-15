---
name: code-health
description: "Systematically analyze a codebase to find areas where simplicity, maintainability, or project conventions can be improved, then create GitHub issues for approved findings. Use when the user wants to: (1) audit code quality and find refactoring opportunities, (2) check CLAUDE.md compliance, (3) reduce code bloat or over-abstraction, (4) improve codebase maintainability. Triggers: 'コードを診断して', 'コード健全性チェック', 'コードの改善点を見つけて', 'リファクタリングポイントを洗い出して', '/code-health', 'codebase audit', 'code health check'."
---

# Code Health

Analyze a codebase for simplicity, maintainability, and convention adherence. Present findings for user approval, then create GitHub issues.

> **CLAUDE.md takes precedence**: If this skill conflicts with CLAUDE.md, CLAUDE.md wins. Notify the user when a conflict is found.

**Philosophy:** Simple > clever. Lean > comprehensive. Practical > theoretical. Don't flag things just because they *could* be different — flag things that actively hurt maintainability or violate project conventions.

## Workflow

1. **Gather context** — Read CLAUDE.md and understand project rules
2. **Scan codebase** — Explore structure, read key files
3. **Analyze** — Apply criteria from [analysis-criteria.md](references/analysis-criteria.md)
4. **Present findings** — Show numbered list with severity
5. **User selects** — User chooses which to create as issues
6. **Create issues** — Use `gh issue create` for approved items

## Step 1: Gather Context

Read all CLAUDE.md files in the project to extract:
- Architecture decisions and boundaries
- Type system rules
- Technology constraints
- Naming conventions
- Testing requirements

Also check for `.claude/` directory, `pyproject.toml`, and other config files that define project conventions.

If the user specified a target directory or file list, note the scope. Otherwise, default to the full project.

## Step 2: Scan Codebase

Use Glob and Grep to build a map of the codebase:
- List all source files (exclude `node_modules/`, `.venv/`, `__pycache__/`, etc.)
- Identify the main modules/packages
- Check file sizes to find potentially bloated files
- Read key files to understand patterns in use

For targeted scans, focus on the user-specified scope but still read CLAUDE.md for context.

## Step 3: Analyze

Read [analysis-criteria.md](references/analysis-criteria.md) for the full checklist. Apply each category:

1. **Bloat & Over-Engineering (YAGNI)** — Premature abstractions, speculative features, unnecessary wrappers
2. **Duplication & Consolidation (DRY)** — Repeated patterns worth unifying
3. **Responsibility & Cohesion (SRP)** — Modules/classes doing too much
4. **Dead Code & Unused Dependencies** — Code serving no purpose
5. **Naming & Readability** — Names that obscure intent
6. **Test Quality** — Fragile, unclear, or tautological tests
7. **Inconsistency** — Mixed patterns within the codebase
8. **API Design (RESTful Principles)** — Non-RESTful URLs, wrong HTTP methods, inconsistent response structures
9. **CLAUDE.md Compliance** — Violations of project-specific rules

**Critical:** Verify each finding by reading the actual code. Never flag something based on a filename or grep hit alone.

**Avoid false positives:** If something looks unusual but works well in context, skip it. The goal is actionable improvements, not a style guide enforcement report.

**Backward-compatibility code:** Proactively flag code that exists solely for backward compatibility (deprecated wrappers, re-exports under old names, unused compatibility shims, etc.). Backward compatibility is **not required by default**. When proposing removal, ask the user: "Do you need to maintain backward compatibility for this?"

## Step 4: Present Findings

Display findings as a numbered table:

```
| # | Severity | Category | Summary | Files |
|---|----------|----------|---------|-------|
| 1 | high | Bloat | FooManager wraps Bar with no added logic | src/foo.py |
| 2 | medium | Duplication | Error handling repeated in 3 endpoints | src/api/*.py |
| 3 | low | Naming | `proc_data` unclear — suggest `process_user_data` | src/utils.py |
```

After the table, provide a brief explanation for each finding (2-3 sentences: what the problem is, why it matters, suggested approach).

Ask the user: "Create issues for which items? (e.g., '1,2,3' or 'all' or 'all high/medium')"

## Step 5: Suggest Issue Breakdown

Based on the user's approved findings, suggest how to group them into Issues. Follow the granularity guidelines in [analysis-criteria.md](references/analysis-criteria.md):

- **Group related findings** that should be refactored together into a single issue (e.g., same pattern across multiple files, tightly coupled changes)
- **Split large findings** that touch too many files or mix unrelated concerns
- **Cover all approved items** — every approved finding must appear in a suggested issue. Do not silently omit items

For each suggested issue, present:
- **Title**: `<type>: <summary>` (e.g., `refactor: FooManager の不要なラッパーを除去`)
- **Notes**: 2-3 sentences covering what to change and why
- **Affected files**: List of files
- **Scope**: small / medium / large

The user can then use `/create-issue` to create the actual Issues based on these suggestions.
