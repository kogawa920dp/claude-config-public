---
name: spec-driven-dev
description: "Spec-Driven Development workflow. Creates specs (requirements → design) in 2 stages with user approval before implementation. Triggers: 'この機能を仕様駆動で開発して', 'スペックを作成して', '/spec', '仕様を書いて', '要件から設計まで整理して', 'write a spec', 'spec-driven'. Best for large features and tasks where clear requirements/design matter."
---

# Spec-Driven Development Workflow

Clarify requirements, design, and tasks before implementation.

> **CLAUDE.md takes precedence**: If this skill conflicts with CLAUDE.md, CLAUDE.md wins. Notify the user when a conflict is found.

**Philosophy:** Simple > clever. Lean > comprehensive. Practical > theoretical.
Spec quality determines implementation quality. Over-specification leads to over-engineering.

## Workflow Overview

```
[Task] → Stage 1: Requirements → Stage 2: Design → Implementation
              ↓                       ↓
         requirements.md          design.md
              ↓                       ↓
         User approval            User approval
```

## Execution Steps

### 0. Prerequisites

1. **Issue confirmation**: Issue number is required. If the user hasn't specified one, ask for it.

```bash
gh issue view <number>
```

If the Issue itself doesn't exist or its body is empty, tell the user to create/flesh out the Issue with `/create-issue` first. **End the workflow here.**

2. **Slug generation**: From the Issue title, extract ASCII alphanumeric characters, convert to lowercase, replace separators with hyphens. Use this as `<slug>`.
   - Example: `"i18n: ハードコード文字列の多言語化"` → `i18n`
   - Example: `"Fix authentication bug in login"` → `fix-authentication-bug-in-login`
   - If no ASCII is extractable, use a short descriptive English word.

3. **Setup**: Create `.tmp/spec/<issue-number>-<slug>/` directory (e.g., `.tmp/spec/235-i18n/`).

   All spec artifacts for this Issue go inside this directory.

### 1. Stage 1: Requirements

**Principle: No code, interview-driven** — Define what to build and why. No implementation details.
Use AskUserQuestion to eliminate ambiguity before finalizing requirements.

#### Step 1-1: Initial Analysis

Analyze the user's request and codebase to identify:
- The core problem
- Unclear or ambiguous points (to resolve via interview)
- Relationship with existing implementation (CLAUDE.md, related code)

#### Step 1-2: User Interview (AskUserQuestion)

**If ambiguity remains, always confirm via AskUserQuestion before finalizing requirements.**

Interview topics (ask what's relevant):
- **Scope**: What's included? What's excluded?
- **Use cases**: Concrete usage scenarios? Who uses it?
- **Behavior**: How should edge cases work? Expected error behavior?
- **Priority**: Must-have vs nice-to-have features
- **Constraints**: Performance, compatibility, technical limitations
- **Success criteria**: What defines "done"?

Interview rules:
- Limit to **1–4 questions** per AskUserQuestion call (too many is burdensome)
- Provide options to make answering easier
- Don't ask obvious questions (things readable from code or CLAUDE.md)
- Use **multiple rounds** as needed (don't try to ask everything at once)

#### Step 1-3: Create Requirements Document

Write `.tmp/spec/<issue>-<slug>/requirements.md` reflecting interview results.
- Template: see "Requirements Document Template" in [references/templates.md](references/templates.md)
- Clearly state what was confirmed via interview — no guesswork

#### Step 1-3b: Optional Investigation Artifacts

If the Issue requires upfront investigation before requirements can be written (e.g., auditing existing code, inventorying current state), generate `.tmp/spec/<issue>-<slug>/<artifact>.md`.

- Artifact type naming: `audit`, `research`, `analysis`, `inventory` etc.
- Create only when the investigation results are substantial enough to document separately
- Reference the artifact from the requirements doc

#### Step 1-4: User Approval

Present the requirements document to the user for approval.
- Alert if scope is too broad or ambiguous

### 2. Stage 2: Design

**Principle: Research required, resolve ambiguity via interview** — Research latest docs for external APIs/SDKs before designing.
If new ambiguity is found during design, confirm via AskUserQuestion and update the requirements doc.

#### Step 2-1: Verify Prerequisites

- Confirm `.tmp/spec/<issue>-<slug>/requirements.md` exists

#### Step 2-2: API/SDK Research (Required)

- **Use Context7 MCP if available**:
  1. `mcp__context7__resolve-library-id` to resolve library ID
  2. `mcp__context7__get-library-docs` to fetch latest official docs
- If Context7 is unavailable or doesn't find results, use WebSearch/WebFetch
- Check best practices and recommended patterns
- Consider whether existing libraries can solve the problem

#### Step 2-3: Design-Phase Interview (AskUserQuestion)

If ambiguity or decisions arise that weren't anticipated in requirements, **confirm via AskUserQuestion instead of guessing.**

Examples:
- Technical trade-off choices (approach A vs B)
- Edge case behavior not specified in requirements
- Performance vs implementation cost balance

**Update `.tmp/spec/<issue>-<slug>/requirements.md` with interview results.** The requirements doc should always reflect the latest agreed-upon decisions.

#### Step 2-4: Create `.tmp/spec/<issue>-<slug>/design.md`

- Template: see "Design Document Template" in [references/templates.md](references/templates.md)
- Design review criteria:
   - All requirements covered
   - YAGNI check: Too many components/interfaces? Single-caller abstractions? Extensibility *implemented* without consumers? Compatibility layers included?
   - REST API design: If endpoints are involved, follows RESTful principles (resource-oriented URLs, appropriate HTTP methods/status codes, consistent response structure)
   - Naming consistency: New file/function/class names align with existing codebase conventions. Include rename proposals in the design doc if inconsistencies are found
   - No code blocks: Use tables for data structures, tables + prose for component responsibilities, prose for design decisions
   - UI/UX verification scope: If the feature involves user-visible changes, include a verification checklist in the design doc — primary operations to test, side-effect scope from shared code, and areas that do not need checking. This feeds into `/feature-dev` Step 9

#### Step 2-5: Requirements × Design Consistency Check

After completing the design, cross-check `requirements.md` and `design.md` in the issue directory:
- **Gaps**: Are all requirements items covered in the design?
- **Scope creep**: Does the design include features or scope not in requirements?
- **Conflicts**: Any contradictions between requirements and design?

Fix any inconsistencies before proceeding.

#### Step 2-6: User Approval

Present both requirements and design documents to the user for approval.
- Alert if the design has become overly complex

### 3. Implementation Start

After specs are finalized, use the `/feature-dev` skill to begin implementation.
Hand off the requirements and design documents directly to `/feature-dev`.

## Key Principles

- **Get user approval at each stage** before proceeding
- **Simplicity first (KISS)** — Minimal design
- **Leverage existing tools** — Avoid reinventing the wheel
- **Scope management** — Alert if too broad or complex
- **No code (Stage 1)** — Requirements phase has no implementation details
- **Minimal code (Stage 2)** — Design docs capture decisions and rationale, not code. Use tables for data structures (field name, type, description), tables + prose for component responsibilities. No code blocks. State design decisions as standalone prose, not inline comments
- **Strict YAGNI** — Only include what's needed now. No "in the future..." or "optionally..."
- **Backward compatibility not required by default** — Don't design compatibility layers. Update existing callers instead
- **Over-engineering guardrails** — Alert when design includes:
  - Abstractions with only one caller
  - Disproportionately complex architecture for current requirements
  - Extension points or plugin mechanisms with no consumers
- **No "while I'm here" improvements** — Each stage stays within requirements scope
- **REST principles** — Design API endpoints following RESTful conventions (resource-oriented URLs, semantic HTTP methods, appropriate status codes)
- **Naming consistency** — New file/function/class names follow existing codebase conventions. If existing naming inconsistencies are found, propose renames (as a separate task)
