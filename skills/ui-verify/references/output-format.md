# Output Format Templates

Pure templates for the final output. Adapt freely — omit sections that don't apply, add sections if needed.

## Checklist Template

Each Step contains: operations, check items, and inline dummy data (if that Step requires any user input). This keeps everything needed for a Step in one place — no scrolling to a separate section.

```markdown
## UI/UX 確認チェックリスト

**総合判定: [確認必須 (High) / 基本確認を推奨 (Mid) / 軽微な確認のみ (Low) / 確認不要]**

### 変更サマリー
- [1-2 sentence summary of what changed and why]

---

### 最低限これだけは確認 (High items only)
> 時間がなくてもここだけは見てください。

**Step 1: [ページ名 or フロー名]** (URL: /path/to/page)
操作: [concrete browser action to perform]
- [ ] **[High]** [期待動作] — [変更X がこの表示に影響するため]
- [ ] **[High]** [期待動作] — [APIレスポンスのキーYを変更したため、テンプレートで正しく表示されるか確認]

<details><summary>テスト用データ</summary>

| 用途 | テキスト |
|---|---|
| 名前入力 | `テスト太郎` |
| メール入力 | `test@example.com` |

</details>

---

### しっかり確認するなら (Mid + Low items)
> 上記に加え、以下も確認するとより安心です。

**Step 2: [ページ名 or フロー名]** (URL: /path/to/page)
操作: [action]
- [ ] **[Mid]** (間接影響) [期待動作] — [共有コンポーネントZがこのページでも使われているため]
- [ ] **[Low]** [期待動作] — [デフォルト値の変更が初期表示に影響する可能性があるため]

テスト用 JSON:
```json
{
  "name": "テスト太郎",
  "email": "test@example.com"
}
`` `

| 用途 | テキスト |
|---|---|
| 検索（正常系） | `テスト商品` |
| 検索（空結果） | `zzzxxxyyy存在しない` |

### 確認不要な領域
- [ページ名]: [理由]
```

### Inline Dummy Data Rules

- Place dummy data **immediately after** the check items within the same Step
- For Steps with few inputs (1-3 single-line values): use a simple table directly, no `<details>` wrapper needed
- For Steps with many inputs or structured data (JSON/YAML/CSV): use `<details><summary>📋 テスト用データ</summary>` to keep the checklist scannable while keeping data accessible with one click
- Structured data (JSON, YAML, CSV code blocks) goes before the single-value table within the same Step
- If a Step has no input operations, omit the dummy data section entirely for that Step
- Values that are reused across multiple Steps: repeat them in each Step where needed — do not force the user to scroll back

## When Overall is 確認不要

```markdown
## UI/UX 確認チェックリスト

**総合判定: 確認不要**

理由: [specific reason, e.g., "内部リファクタリングのみで、ルート・テンプレート・JS・CSSに変更なし。APIレスポンス形式にも変更なし。"]
```
