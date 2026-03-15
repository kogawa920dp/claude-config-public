---
name: create-issue
description: "GitHub Issue creation and update skill with structured templates. Creates new issues or updates/fleshes out existing issues, focused on Why (background) and What (goal), without implementation details (How). Triggers: 'イシューを作って', 'Issue作成', 'バグ報告', 'この問題をイシューにして', '#42のイシューに対応したい', '#42を整理して', '/create-issue', 'create an issue', 'file an issue', 'report a bug'. Also called from other skills."
---

# Create / Update Issue

Create or update GitHub Issues using a structured template. Focus on Why (background) and What (goal) — never include How (implementation details).

> **CLAUDE.md takes precedence**: If this skill conflicts with CLAUDE.md, CLAUDE.md wins. Notify the user when a conflict is found.

## Principles

- **Why + What only**: Clarify the background and objective. Never describe specific implementation approaches
- **Keep it concise**: Detailed specifications belong in `/spec-driven-dev`. Issues should be limited to problem statements and directional goals
- **Unified template**: Use the same structure regardless of type (feature / bug / chore). The nature of the issue is expressed naturally through how the "背景" section is written

## Workflow

### 1. Determine New or Existing

Determine from the user's request whether to create a new issue or flesh out an existing one.

- **New**: 「イシューを作って」「この問題をイシューにして」 etc.
- **Existing**: 「#42 に対応したい」「#42 を整理して」 etc. — any mention of an issue number

For existing issues, first review the current content:

```bash
gh issue view <number>
```

### 2. Understand the Situation

Based on the user's request (plus existing issue content if applicable), clarify:

- **What is happening / what is missing** (current problem or motivation)
- **What should the desired state be** (goal)
- If anything is ambiguous, confirm via AskUserQuestion

**Additional investigation for bugs**: Beyond interviewing the user (reproduction steps, expected behavior, etc.), do a light investigation of related code to form a hypothesis about the cause. A deep dive is not needed, but if you find a lead like "this area looks suspicious," include it in the 背景 section.

### 3. Check Labels

```bash
gh label list
```

Review existing repository labels and select appropriate ones.

### 4. Create / Update Issue

**New issue:** Create with `gh issue create`.

**Fleshing out existing:** Update title and body with `gh issue edit <number>`.
- Add a type prefix to the title if missing
- Improve the title wording if a better phrasing emerges while writing the body

**Title:** Follow CLAUDE.md language and naming conventions. Use prefixes: `feat:` / `fix:` / `refactor:` / `chore:` etc.

**Body template:**

```markdown
## 背景

[現状の問題・動機・経緯を書く]
[バグなら: 何が起きているか、再現条件、期待される動作と実際の動作]
[機能なら: なぜこれが必要か、どういう場面で困っているか]

## ゴール

[何が実現されればこのイシューは完了か]
[ユーザー視点で、達成したい状態を書く]

## 受け入れ条件（任意）

- [ ] [具体的な完了基準があれば箇条書きで記載]
- [ ] [spec-driven-dev で詳細化する場合は省略してよい]

## スコープ（任意）

- 対象: [このイシューで扱う範囲]
- 対象外: [このイシューでは扱わない範囲]
```

**Template usage guide:**

- The "背景" section should naturally include information appropriate to the issue type:
  - Bug: reproduction conditions, expected vs actual behavior
  - Feature: motivation, user pain points
  - Refactoring: problems with the current code
- Write "ゴール" from the user's perspective — what needs to be achieved. Do not mention implementation approaches
- "受け入れ条件" is optional. Include only when there are clear completion criteria. May be omitted if details will be refined via `/spec-driven-dev`
- "スコープ" is optional. Explicitly state what is in and out of scope to clarify the issue's boundaries. Especially useful for drawing lines against adjacent features or "while we're at it" temptations
- Never include How (implementation means). Do not write things like 「〜を使って実装する」 or 「〜のライブラリで」

### 5. Report Result

Report the created issue's URL to the user.
