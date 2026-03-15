---
name: feature-dev
description: "Feature development workflow. Runs the full cycle from Issue reference/creation through branch, implementation, commit, and PR creation. Triggers: 'I want to build ~', 'implement this feature', 'add ~', 'fix ~', 'create ~ feature', '～を実現したい', 'この機能を実装して', '〜を追加して', '〜を修正して', '〜機能を作って', etc."
---

# Feature Development Workflow

End-to-end workflow from Issue reference through PR creation for feature development.

> **CLAUDE.md takes precedence**: If this skill conflicts with CLAUDE.md, CLAUDE.md wins. Notify the user when a conflict is found.

## Workflow

### 1. Confirm Issue

Issue number is required. If the user hasn't specified one, ask for it.

**If the Issue itself doesn't exist or its body is empty**: Tell the user to create/flesh out the Issue with `/create-issue` first. **End the workflow here.**

**If the Issue has a body**, proceed:
1. Read the Issue body. Also read `.tmp/requirements.md` and `.tmp/design.md` if they exist
2. Explore the relevant parts of the current codebase
3. **Quick sanity check** — Flag if the Issue is clearly outdated, already resolved, or no longer applicable. Don't overthink this
4. **Treat the current codebase as the source of truth** — If the Issue describes code that has since changed, base your plan on the actual code
5. Present the implementation plan to the user, explicitly noting any deviations from the Issue. Update the Issue with `gh issue edit` if significant discrepancies were found and the user approves

### 2. Create Branch

> **Base branch alert**: Default base branch is `develop`. If `develop` does not exist or a different base is needed, confirm with the user: e.g., "ベースブランチが `develop` ではなく `<branch>` ですが問題ありませんか？"

Follow CLAUDE.md for branch naming conventions.

### 3. Evaluate Test Suite

Before starting implementation, understand the existing test landscape and decide on a testing strategy.

1. Read all test files related to the change target
2. Evaluate existing coverage and present the testing strategy to the user via AskUserQuestion:
   - Add tests → Step 4
   - Modify existing tests → Step 4
   - No tests needed → Step 5

### 4. Write/Modify Tests (RED)

- Follow the strategy from Step 3 to create or modify tests
- Match the style and granularity of existing tests
- Run tests and **confirm they fail** (RED state)

### 5. Implement (GREEN)

- Write the minimum code needed to make tests pass (KISS)
- Run tests and **confirm all pass** (GREEN state)
- Resolve any warnings (DeprecationWarning, etc.) as part of this step
- **Strict YAGNI**: Only implement what is needed now. No speculative parameters, extension points, or abstractions
- **Backward compatibility is not required by default**: Do not add deprecated wrappers or compatibility shims. Update callers directly instead. If the impact scope is unclear, ask the user

### 6. Refactor (REFACTOR)

- Clean up as needed (remove duplication, improve naming, etc.)
- **Non-trivial changes**: Review the implementation and ask "knowing everything I know now, is there a more elegant approach?" If the solution feels hacky, consider rewriting from scratch
- **Simple changes**: Skip this self-review to avoid over-engineering
- Confirm tests still pass
- Skip if unnecessary. No "while I'm here" improvements beyond the requested scope

### 7. Consistency Check

Verify that the implementation is consistent with existing codebase patterns.

1. Identify what was changed/added (UI component, API endpoint, utility function, etc.) and search the codebase for **functionally or visually similar** counterparts — not limited to the same directory or layer
2. Apply `/consistency-audit`'s Discover & Compare approach to extract differences between the implementation and its counterparts
3. If differences are found, present a comparison table to the user and ask for their judgment
4. If no differences are found, report briefly and move on

**This step is mandatory.** The search scope is "where similar implementations could exist", not "files near the change".

### 8. Document Sync Check

After implementation is complete, check whether existing documentation (`.tmp/requirements.md`, `.tmp/design.md`, README, CLAUDE.md, etc.) needs updating. If so, include the updates in the same commit.

### 9. Confirm with Requester

- List changed files and briefly explain each change
- Use the `/ui-verify` skill to analyze the diff and generate a UI/UX verification checklist. If changes have no observable UI impact, state so
- For non-UI changes (CLI, API, config), provide specific commands or requests to test
- Wait for the user's approval before proceeding

### 10. Lint & Format

Run the project's linter/formatter and include any fixes in the commit.

### 11. Commit

Write commit messages in **Japanese**. Follow CLAUDE.md for any additional conventions.
Format: `<type>: <description>` + `Fixes #<issue>`
Types: feat / fix / refactor / docs / style / test / chore

### 12. Create PR

Create a PR following CLAUDE.md language rules.
- Base branch from Step 2
- Include Summary (bullet points) + Test plan + `Fixes #<issue>`

### 13. Report Completion

Report the Issue URL and PR URL to the user.
