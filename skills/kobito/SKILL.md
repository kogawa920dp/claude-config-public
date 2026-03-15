---
name: kobito
description: "関連する複数の Issue を1ブランチでまとめて実装し、1つの PR を作成する。Agent Teams が同一ブランチ上で協調して作業する。明示的に '/kobito' で呼び出して使う。自動発動しない。"
---

# Kobito

関連する複数の Issue を1つのブランチで実装し、1つの PR にまとめる。Agent Teams が **同一ブランチ・同一ワーキングツリー** 上で協調作業する。

> **CLAUDE.md takes precedence**: If this skill conflicts with CLAUDE.md, CLAUDE.md wins. Notify the user when a conflict is found.

## リードの原則

- **オーケストレーターに徹する**: 詳細調査・実装はメンバーに委譲し、自身のコンテキストウィンドウを節約する
- **独自判断を持つ**: メンバーの報告を鵜呑みにせず、計画の整合性をリードが判断する

## ワークフロー

### 1. Issue 確認

- Issue 番号のリストを受け取る（未指定なら確認）
- `gh issue view` で各 Issue の存在・本文を確認
- 本文が空なら `/create-issue` を案内して終了

### 2. 調査・計画

Explore サブエージェントで影響範囲・依存関係・共通ファイルを調査させる。

調査結果をもとにリードが実装計画（メンバー分担・実装順序・協調ポイント）を立てる。ユーザー承認は不要で、そのまま実装に進む。

### 3. ブランチ作成

ベースブランチのデフォルトは `develop`（存在しなければユーザーに確認）。CLAUDE.md の命名規則に従い、複数 Issue をまとめた名前にする。

例: `feat/373-374-seed-metadata`

### 4. Agent Teams で実装

TeamCreate → 各 Issue のメンバーを起動（plan mode）。

メンバーへの指示の要点:
- 同一ブランチ・同一ワーキングツリーで作業している旨
- 担当範囲と協調ポイント（共通ファイルの棲み分け等）
- `/feature-dev` に準じた実装（ただし PR 作成はスキップ、Issue 単位でコミット）
- 完了後 SendMessage で報告

リードは plan approval で計画を審査し、実装中は監視・問題対応を行う。依存関係がある Issue は先行完了後に後続を起動する。

### 5. 統合確認

全メンバー完了後、テスト実行・Lint & Format で全体の整合性を確認する。問題があれば修正用サブエージェントを起動。

### 6. PR 作成・報告

`/commit-push` でプッシュし、PR を作成する。PR body には全対象 Issue を `Fixes #<number>` で列挙する。

TeamDelete でチームリソースを削除し、結果をユーザーに報告。
