# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

相続税シミュレーター(souzoku): 暦年課税と相続時精算課税、どちらの贈与ルートが有利かを比較試算するWebサイト。全計算はクライアントサイド完結(外部送信なし)。GitHub Pagesで静的サイトとして公開する。

**Current state:** ソースコードはまだ実装されていない。`docs/superpowers/` の設計書・実装計画のみが存在する状態。実装を始める際はこれらを起点にすること。

- [設計書](docs/superpowers/specs/2026-07-26-souzoku-tax-calculator-design.md)
- [実装計画](docs/superpowers/plans/2026-07-26-souzoku-tax-calculator.md)

実装計画の先頭には `REQUIRED SUB-SKILL: superpowers:subagent-driven-development` または `superpowers:executing-plans` を使ってタスクごとに実装するよう指示がある。

## Tech Stack (planned)

- Vite + React 18 + TypeScript
- Vitest(ユニットテスト)
- GitHub Actions による `main` push時の GitHub Pages 自動デプロイ
- Node.js v24 / npm v11

## Commands (once scaffolded)

```bash
npm install
npm run dev      # 開発サーバー
npm test         # Vitest
npm run build    # tsc -b && vite build
```

## Architecture (planned)

税額計算ロジックは副作用のない純粋関数として `src/lib/tax/` に分離し、UIから独立してVitestでユニットテスト可能にする。UIは「フォーム入力→計算実行→比較結果表示」の一方向データフロー。

- `src/lib/tax/rateTables.ts` — 贈与税(一般・特例)・相続税の速算表データ
- `src/lib/tax/basicDeduction.ts` — 法定相続人数・基礎控除の計算
- `src/lib/tax/calendarGiftTax.ts` — 暦年課税ルート(毎年の贈与税・生前贈与加算)
- `src/lib/tax/settlementGiftTax.ts` — 相続時精算課税ルート
- `src/lib/tax/inheritanceTax.ts` — 相続税本体の計算(速算表適用・法定相続分按分)
- `src/lib/tax/compare.ts` — 上記を組み合わせて2ルートを比較する関数。UIから呼ばれる唯一の入口
- `src/lib/tax/types.ts` — 共通の型定義
- `src/components/InputForm.tsx` / `ResultTable.tsx` / `ResultChart.tsx`(SVG自前実装、外部チャートライブラリ不使用)
- `src/App.tsx` — 画面全体の状態管理とレイアウト(`useState`/`useReducer`のみ、状態管理ライブラリ不使用)

### ドメイン上の制約(スコープ外の扱いに注意)

- 配偶者控除(税額軽減特例)・小規模宅地等の特例は対象外。単純に法定相続分按分の税額を表示する。
- 相続人は「配偶者の有無」+「子の人数」のみでモデル化。兄弟姉妹・代襲相続は非対応。
- 贈与は「贈与者から特定の1人の相続人への贈与」のみを想定(複数人への同時贈与は対象外)。
- 暦年課税の生前贈与加算は一律7年(経過措置による按分は考慮しない)。
- 計算結果は概算であり、法的助言ではない旨のディスクレーマーをUIに明記すること。

## Superpowers Skills

このリポジトリはクラウド上でのエージェント開発を前提としており、セッション開始時に `superpowers:using-superpowers` スキルを読み込むよう設定されている(SessionStart hookで自動注入)。作業前に関連するスキル(`brainstorming`, `systematic-debugging`, `test-driven-development`, `executing-plans`, `subagent-driven-development` など)を確認し、該当する場合は必ず使用すること。
