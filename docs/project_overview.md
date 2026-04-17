# Project Overview

## コンセプト
結婚する人もしない人も、大切な人への感謝や誠意を自分たちらしく形にできるプロダクト。
「箱（結婚式）」ではなく「関係性を周囲にプレゼンする行為」を支援する。

## MVP スコープ
Cocoro Letter（手紙・カード生成 + デザイン + PDF出力）の拡張版。
結婚式の有無を問わず使える「感謝を形にする」ツールとして先行リリース。
その後、招待状・席札・サンキューカード等のブライダル特化機能を追加。

## ターゲット（2層）
- **Layer 1**: 式を挙げる新郎新婦 — 思いを込めたいが準備工数が取れない
- **Layer 2**: 自立婚・事実婚カップル — 周囲への関係性プレゼン手段がない

## 技術スタック（予定）
- Frontend: Next.js 14 / TypeScript / Tailwind CSS
- AI: Anthropic API（claude-sonnet-4-6）
- 印刷連携: ラクスル API（将来）
- Auth: Firebase Auth（Google）
- Deploy: Vercel

## ディレクトリ構成（予定）
```
bridal-card/
├── docs/
│   ├── project_overview.md   ← このファイル
│   ├── personas.md           ← ペルソナ設計（作成中）
│   ├── pain_research.md      ← ペイン調査（作成中）
│   └── mvp_spec.md           ← MVP仕様書（作成中）
├── src/
└── ...
```

## 吸収するもの
- Cocoro Letter の文章生成ロジック（buildPrompt, gas_proxy.gs）
- Firebase Auth 認証基盤
- デザインテーマ（便箋・カードデザイン）

---
*作成: 2026-04-17*
