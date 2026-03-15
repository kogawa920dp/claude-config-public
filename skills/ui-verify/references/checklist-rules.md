# Checklist Rules Reference

Detailed rules for writing checklist items, assigning priority levels, and structuring the output.

## Priority Levels

Each verification item is tagged with a priority level:

| Level | Meaning | When to use |
|---|---|---|
| **High (必須)** | Must verify — breakage is likely or impact is user-visible | Direct UI changes, API response format changes affecting display, state shape changes |
| **Mid (推奨)** | Should verify — breakage is possible through indirect paths | Shared component consumers, backend logic changes that alter data passed to templates, CSS class renames |
| **Low (任意)** | Verify if time allows — breakage is unlikely but theoretically possible | Far-downstream consumers, edge cases, rare user paths, cosmetic-only concerns |

**Key decision rule for backend-only changes:** If a backend change alters the data shape, response format, error handling, or redirect behavior that the frontend consumes, tag it **High** even if no frontend file was touched. The frontend won't adapt automatically.

## Overall Recommendation

Before the checklist, provide an overall assessment:

| Label | Criteria |
|---|---|
| **確認不要** | Zero UI impact. Pure refactoring, test-only, docs-only, CLI-only, internal type changes with no route/template/JS/CSS changes AND no API response format changes |
| **軽微な確認のみ (Low)** | Very low risk. Cosmetic-only changes, comment changes in templates, changes to pages/flows the user rarely visits |
| **基本確認を推奨 (Mid)** | Moderate risk. Backend logic changes that could affect display, CSS changes to shared styles, indirect dependency changes |
| **確認必須 (High)** | High risk. Direct UI changes, API format changes, state management changes, template structure changes, JS behavior changes |

## Checklist Writing Rules

- `操作`: concrete browser action (click, type, navigate, submit, drag, etc.)
- `[ ]` items: observable result the human should see (text appears, element moves, redirect happens, etc.)
- **Every check item must include the reason** — why this check is needed, what code change causes the risk. The user needs to understand the causal chain (what changed → what could break → what to look for). Format: `**[Priority]** 期待動作 — 理由`
- Tag indirect-impact checks with `(間接影響)` so the user knows why it's included
- When one operation checks multiple things, list all expected results under one Step
- Priority tag `**[High/Mid/Low]**` goes at the start of each checklist item
- For 確認不要 and each "確認不要な領域" entry, also state the specific reason why no check is needed

## Formatting Adaptations

- If all items are High, skip the "しっかり確認するなら" section — everything goes under "最低限これだけは確認"
- If no High items exist (only Mid/Low), use "基本確認を推奨" as the section header instead of "最低限これだけは確認"
- If overall is Low, collapse everything into a single short section
- Step numbering is continuous across sections (don't restart at Step 1)
- Total steps should rarely exceed 5 — if more, reconsider flow design
