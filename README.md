# Claude Code Custom Skills

個人開発で使っている Claude Code のカスタムスキル群です。イシュー起票から実装・レビュー・品質維持まで、開発フロー全体をカバーします。

## 開発フローと対応するスキル

```
Issue → 要件・設計 → 実装 → レビュー・マージ → 品質維持 → Issue ...
```

| フェーズ | スキル | 概要 |
|:--|:--|:--|
| 1. イシュー | [`/create-issue`](skills/create-issue/) | GitHub Issue の作成・更新。ヒアリング形式で背景・目的を明文化 |
| 2. 要件・設計 | [`/spec-driven-dev`](skills/spec-driven-dev/) | 要件定義→設計の 2 段階で仕様書を作成 |
| | [`/multi-agent-review`](skills/multi-agent-review/) | Agent Teams による対立的レビューで設計を磨き込む |
| 3. 実装 | [`/feature-dev`](skills/feature-dev/) | Issue → ブランチ → テスト駆動実装 → コミット → PR を一気通貫 |
| | [`/kobito`](skills/kobito/) | 関連する複数 Issue を 1 ブランチ・1 PR で Agent Teams が協調実装 |
| | [`/ui-verify`](skills/ui-verify/) | コード差分から UI 確認チェックリストを生成 |
| 4. レビュー・マージ | [`/pr-workflow`](skills/pr-workflow/) | PR レビュー → テスト → スカッシュマージ → ブランチ削除 |
| 5. 品質維持 | [`/code-health`](skills/code-health/) | コードベースの健全性を診断し、改善点を Issue 化 |
| | [`/consistency-audit`](skills/consistency-audit/) | 同じ役割を持つ実装の差異・不整合を可視化 |

### 自律モード

| スキル | 概要 |
|:--|:--|
| [`/autopilot`](skills/autopilot/) | ゴールを示すだけで、上記フローから必要なスキルを自律的に選択・実行 |

### 補助スキル

| スキル | 概要 |
|:--|:--|
| [`/commit-push`](skills/commit-push/) | コミット・プッシュだけを軽量に実行（PR 作成なし） |
| [`/wai-wai`](skills/wai-wai/) | 6 キャラクターによるブレインストーミング |

## セットアップ

スキルだけを取り込む場合は、`skills/` ディレクトリを `~/.claude/skills/` にコピーしてください。

```bash
# 例: 特定のスキルだけコピー
cp -r skills/feature-dev ~/.claude/skills/
```