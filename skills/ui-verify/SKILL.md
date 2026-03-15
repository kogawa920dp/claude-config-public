---
name: ui-verify
description: "Analyze code diffs to generate minimal UI/UX verification checklists. Identifies direct and indirect impact areas from changed files, then produces step-optimized browser testing steps that cover maximum scope with minimum operations. Triggers: '/ui-verify', 'UI確認手順を出して', 'どの画面を確認すればいい？', 'ブラウザで何を確認すべき？', 'UIチェックリスト', 'what should I verify in the browser?', 'generate UI test steps'. Also invoke automatically before commits when changes affect user-visible behavior (integrate with commit-push Step 3 and feature-dev Step 9)."
---

# UI/UX Verification Checklist Generator

Analyze code diffs to produce minimal-step browser verification checklists covering all affected UI areas. A key part of this skill is generating ready-to-use dummy data (form inputs, structured payloads, boundary values, etc.) so that the person verifying never has to think about what to type.

## Workflow

### 1. Collect Changes and Determine Scope

#### 1a. Determine the base branch

> **Base branch alert**: The default base branch is `develop`. If the current repository does not have a `develop` branch, or if you need to diff against a different base, confirm with the user before proceeding: e.g., "ベースブランチが `develop` ではなく `<branch>` ですが問題ありませんか？"

```bash
git rev-parse --verify develop
```

If `develop` does not exist, stop and inform the user:

> `develop` ブランチが見つかりません。ベースブランチを指定してください。

Do not fall back to another branch. End the workflow here.

#### 1b. Gather both diff summaries

```bash
# Branch diff: all changes since diverging from base branch
git diff develop...HEAD --stat

# Working tree: uncommitted changes
git diff --stat
git diff --cached --stat
```

#### 1c. Present summary and ask user for scope

Show the user a summary of both diffs, then ask which scope to analyze:

> **ベースブランチからの変更**: X files changed, +Y, -Z
> **未コミットの変更**: N files

Use `AskUserQuestion` to ask:

- **ベースブランチからの全変更（ブランチ全体）** — ベースブランチから現在のHEADまでの全差分 + 未コミット分を対象にチェックリストを生成
- **未コミット分のみ（直近の作業分）** — ワーキングツリーとステージの差分のみを対象にチェックリストを生成

#### 1d. Collect the full diff for the selected scope

Based on the user's choice:

- **Entire branch**: `git diff develop...HEAD` + `git diff` + `git diff --cached`
- **Uncommitted only**: `git diff` + `git diff --cached`

**Note:** If the diff is already known from the current conversation context (e.g., you just wrote the code) AND the user selects "Uncommitted changes only", skip git commands and use the known changes directly.

### 2. Analyze Impact

For each changed file, determine its impact category and affected UI areas. See [references/impact-analysis.md](references/impact-analysis.md) for the full categorization rules.

**Quick classification:**

| Change type | Direct impact | Check for indirect impact |
|---|---|---|
| Route/endpoint handler | Page served by that route | Other pages calling the same endpoint via htmx/fetch |
| HTML template | Page using that template | Pages using the same partial/component |
| CSS file | All pages linking that stylesheet | Media query breakpoints, dark/light mode |
| JS module/function | Pages loading that script | Other scripts importing from it |
| Service/business logic | Endpoints calling that service | Other services sharing state or data |
| State/session/store | Pages reading that state | Cross-page state consistency |
| Model/schema | Forms and displays using that model | Validation, serialization, migration |
| Static assets (images, fonts) | Pages referencing those assets | Cache invalidation |

**Indirect impact detection — trace shared dependencies:**

1. For each changed function/class, grep for all callers/importers
2. For each changed template partial, grep for all include/extends/component references
3. For each changed CSS class, grep for all HTML/JS using that class
4. For each changed state key, grep for all readers/writers of that state

### 3. Generate Checklist

Apply step minimization strategies, then output the checklist. See [references/checklist-rules.md](references/checklist-rules.md) for priority levels, overall recommendation criteria, writing rules, and formatting adaptations.

**Step minimization rules:**

1. **Page grouping**: Gather all checks for the same page into one navigation step
2. **Flow chaining**: Design user flows that naturally pass through multiple affected areas (e.g., "create -> edit -> delete" covers three operations in one flow)
3. **Piggyback verification**: While testing the primary change, also verify shared components visible on the same page (navigation, sidebar, modals, toasts)
4. **State transition coverage**: Use a single scenario that moves through multiple states (empty -> filled -> saved -> error -> recovered)
5. **Batch unrelated checks**: When two unrelated areas share a page, verify both during the same page visit

**If changes have no observable UI impact** (pure refactoring, test-only, docs-only, CLI-only, internal type changes), output:

> UI/UX確認は不要です。理由: [specific reason, e.g., "内部リファクタリングのみで、ルート・テンプレート・JS・CSSに変更なし"]

### 4. Generate Inline Dummy Data for Each Step

For each Step in the checklist, generate dummy data inline — placed immediately after the check items within the same Step. See [references/dummy-data-rules.md](references/dummy-data-rules.md) for formatting rules. **The biggest bottleneck in manual verification is deciding what to type into each field — this step eliminates that entirely. This step is NOT optional — always produce dummy data whenever a Step contains any operation that requires user input.**

**Procedure — walk through every Step systematically:**

1. **Enumerate inputs per Step**: For each Step in the checklist, list every input the user needs to provide (form fields, search boxes, file uploads, dropdowns, toggles, API payloads, console commands, etc.). Do not skip any Step.
2. **Generate values for each input**: For each input identified above, produce a concrete, realistic dummy value ready to copy-paste. Every single field must have a corresponding value — no gaps allowed.
3. **Add error/boundary variants**: For each check item that tests error cases or boundary conditions, generate the specific abnormal value needed (e.g., a string exceeding max length, an invalid email, a negative number, an empty submission).
4. **Add structured payloads**: If any Step requires JSON, YAML, CSV, or other structured input (API request bodies, config files, import data, etc.), generate the complete payload — not just a skeleton but with all required fields filled in.
5. **Add utility commands**: Include any console commands, curl invocations, or scripts that the user would need to run during verification.
6. **Place data inline**: Insert the generated data directly after the check items in the corresponding Step. For Steps with no inputs, omit the data section. Values reused across Steps should be repeated — do not require scrolling back.

**Self-check before outputting**: Walk through the checklist one more time and confirm that every "Operation" that involves typing, pasting, uploading, or selecting has a matching dummy value **within that Step**. If any input is missing, add it.

**Target data types:**
- Form input values (name, email, password, phone number, address, etc.)
- Search queries for testing (normal results, empty results, special characters)
- Boundary values (max length strings, 0, negative numbers, empty strings)
- Structured data such as YAML / JSON / CSV — always provide complete, valid payloads
- Console commands (localStorage operations, direct API calls, etc.)

**Note:** URLs are already shown in each Step's header, so omit them here by default. Only include URLs when they contain special query parameters or other details that don't fit in the Step header.

Skip this step entirely when no UI impact is detected.

### 5. Format and Output

Assemble the checklist with inline dummy data into the final output following [references/output-format.md](references/output-format.md). This reference defines the Step template (operations + check items + inline dummy data) and overall structure.

### 6. Review

Before presenting the output, review Steps 3–5 against these checks:

1. **Checklist completeness**: Does every affected UI area from Step 2 have at least one check item? Are there any impact areas that were identified but not covered?
2. **Priority accuracy**: Re-check each item's priority against [references/checklist-rules.md](references/checklist-rules.md). Are backend-only changes that alter response shape tagged High?
3. **Dummy data coverage**: Walk through every Step's "Operation" — does every input field have a matching inline dummy value within that Step? Any gaps?
4. **Step efficiency**: Could any Steps be merged by page grouping or flow chaining? Are there more than 5 Steps? If so, reconsider the flow design.

Fix any issues found before outputting.

## Integration with Other Skills

This skill is designed to be invoked:

1. **Standalone**: User explicitly calls `/ui-verify`
2. **From commit-push**: When UI-affecting changes are detected, generate the checklist instead of a generic reminder
3. **From feature-dev**: Use this skill's analysis as the "UI/UX verification guidance"
4. **From pr-workflow**: During PR review, generate the checklist for UI-affecting changes

When invoked from another skill's workflow, output the checklist inline and wait for user confirmation before proceeding.
