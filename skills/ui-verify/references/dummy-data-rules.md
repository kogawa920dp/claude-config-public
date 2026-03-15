# Dummy Data Rules Reference

Detailed formatting rules for inline dummy data within each Step.

## Placement

Dummy data is placed **inline within each Step**, immediately after the check items. This eliminates scrolling between checklist and data sections.

## Per-Step Formatting

- **Few inputs (1-3 single-line values)**: Place a simple table directly after the check items
- **Many inputs or structured data**: Wrap in `<details><summary>📋 テスト用データ</summary>` to keep the checklist scannable
- **Structured data (JSON/YAML/CSV)**: Place code blocks before the single-value table within the same Step
- **No input operations in a Step**: Omit dummy data entirely for that Step

## Formatting Rules

- Make the 用途 column specific enough to identify the target field at a glance (use "名前入力" / "メール入力", not just "入力値")
- Values that are reused across multiple Steps: repeat them in each Step where needed — do not force the user to scroll back to a previous Step
- Omit structured data blocks if the Step has no structured-input operations (but always include the single-value table when any input is required in that Step)
- Dummy data is mandatory for every Step that includes any input operation
