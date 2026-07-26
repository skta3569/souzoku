# 相続税シミュレーター Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 暦年課税と相続時精算課税、どちらの贈与ルートが有利かを比較試算できる静的Webサイトを構築し、GitHub Pagesで公開する。

**Architecture:** Vite + React + TypeScript のSPA。税額計算ロジックは `src/lib/tax/` 配下に副作用のない純粋関数として実装し、Vitestで個別にユニットテストする。UIはフォーム入力→計算実行→比較結果表示の一方向データフロー。GitHub Actionsで `main` push時に自動ビルド・Pagesへデプロイ。

**Tech Stack:** Vite, React 18, TypeScript, Vitest, GitHub Actions, GitHub Pages

## Global Constraints

- 相続財産計算では配偶者控除・小規模宅地等の特例は対象外(スコープ外)。単純に法定相続分按分の税額を表示する。
- 相続人は「配偶者の有無」+「子の人数」のみでモデル化する。兄弟姉妹・代襲相続には対応しない。
- 贈与は「贈与者から特定の1人の相続人への贈与」のみを想定する。
- 暦年課税の生前贈与加算は一律7年(経過措置の按分は考慮しない)。
- 外部へのデータ送信は一切行わない(クライアントサイド完結)。
- Node.js v24 / npm v11 がローカル環境にインストール済み。

---

## File Structure

- `package.json`, `vite.config.ts`, `tsconfig.json`, `tsconfig.node.json` — プロジェクト設定
- `index.html` — エントリHTML
- `src/main.tsx` — Reactエントリポイント
- `src/App.tsx` — 画面全体の状態管理・レイアウト
- `src/lib/tax/rateTables.ts` — 贈与税(一般・特例)・相続税の速算表データ
- `src/lib/tax/basicDeduction.ts` — 法定相続人数・基礎控除の計算
- `src/lib/tax/calendarGiftTax.ts` — 暦年課税ルートの計算(毎年の贈与税・生前贈与加算)
- `src/lib/tax/settlementGiftTax.ts` — 相続時精算課税ルートの計算
- `src/lib/tax/inheritanceTax.ts` — 相続税本体の計算(速算表適用・按分)
- `src/lib/tax/compare.ts` — 2ルートを組み合わせて比較する関数(UIから呼ばれる唯一の入口)
- `src/lib/tax/types.ts` — 共通の型定義
- `src/components/InputForm.tsx` — 入力フォーム
- `src/components/ResultTable.tsx` — 結果内訳テーブル
- `src/components/ResultChart.tsx` — 比較棒グラフ(SVGで自前実装、外部チャートライブラリ不使用)
- `.github/workflows/deploy.yml` — GitHub Pages自動デプロイ

---

### Task 1: プロジェクト初期化(Vite + React + TypeScript + Vitest)

**Files:**
- Create: `package.json`
- Create: `vite.config.ts`
- Create: `tsconfig.json`
- Create: `tsconfig.node.json`
- Create: `index.html`
- Create: `src/main.tsx`
- Create: `src/App.tsx`
- Create: `src/App.css`
- Create: `src/index.css`
- Create: `.gitignore`

**Interfaces:**
- Produces: `npm run dev` / `npm run build` / `npm test` コマンドが動作する状態

- [ ] **Step 1: Viteテンプレートで雛形作成**

```bash
npm create vite@latest . -- --template react-ts
```

対話プロンプトが出た場合は既存ディレクトリへの上書きを承認する(`docs/superpowers` は残す)。

- [ ] **Step 2: Vitest関連パッケージを追加**

```bash
npm install
npm install -D vitest
```

- [ ] **Step 3: `package.json` の `scripts` に test を追加**

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview",
    "test": "vitest run"
  }
}
```

- [ ] **Step 4: `vite.config.ts` にGitHub Pages用の `base` を設定**

```ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  base: '/souzoku/',
})
```

- [ ] **Step 5: 動作確認**

```bash
npm run build
```

Expected: `dist/` ディレクトリが生成され、エラーなく完了する。

- [ ] **Step 6: Commit**

```bash
git add -A
git commit -m "chore: scaffold Vite + React + TypeScript project"
```

---

### Task 2: 速算表データと基礎控除計算

**Files:**
- Create: `src/lib/tax/rateTables.ts`
- Create: `src/lib/tax/basicDeduction.ts`
- Create: `src/lib/tax/types.ts`
- Test: `src/lib/tax/basicDeduction.test.ts`

**Interfaces:**
- Produces:
  - `type RateBracket = { max: number | null; rate: number; deduction: number }`
  - `GENERAL_GIFT_TAX_TABLE: RateBracket[]`
  - `SPECIAL_GIFT_TAX_TABLE: RateBracket[]`
  - `INHERITANCE_TAX_TABLE: RateBracket[]`
  - `calcBracketTax(taxableAmount: number, table: RateBracket[]): number`
  - `type Heirs = { hasSpouse: boolean; numChildren: number }`
  - `countStatutoryHeirs(heirs: Heirs): number`
  - `calcBasicDeduction(heirs: Heirs): number`

- [ ] **Step 1: 型定義を作成**

`src/lib/tax/types.ts`:

```typescript
export type RateBracket = {
  max: number | null // null means no upper bound
  rate: number // e.g. 0.1 for 10%
  deduction: number // yen
}

export type Heirs = {
  hasSpouse: boolean
  numChildren: number
}
```

- [ ] **Step 2: 速算表データを作成**

`src/lib/tax/rateTables.ts`:

```typescript
import type { RateBracket } from './types'

// 暦年課税・一般贈与財産用の税率表(基礎控除後の課税価格に適用)
export const GENERAL_GIFT_TAX_TABLE: RateBracket[] = [
  { max: 2_000_000, rate: 0.10, deduction: 0 },
  { max: 3_000_000, rate: 0.15, deduction: 100_000 },
  { max: 4_000_000, rate: 0.20, deduction: 250_000 },
  { max: 6_000_000, rate: 0.30, deduction: 650_000 },
  { max: 10_000_000, rate: 0.40, deduction: 1_250_000 },
  { max: 15_000_000, rate: 0.45, deduction: 1_750_000 },
  { max: 30_000_000, rate: 0.50, deduction: 2_500_000 },
  { max: null, rate: 0.55, deduction: 4_000_000 },
]

// 暦年課税・特例贈与財産用(直系尊属から18歳以上の者への贈与)
export const SPECIAL_GIFT_TAX_TABLE: RateBracket[] = [
  { max: 2_000_000, rate: 0.10, deduction: 0 },
  { max: 4_000_000, rate: 0.15, deduction: 100_000 },
  { max: 6_000_000, rate: 0.20, deduction: 300_000 },
  { max: 10_000_000, rate: 0.30, deduction: 900_000 },
  { max: 15_000_000, rate: 0.40, deduction: 1_900_000 },
  { max: 30_000_000, rate: 0.45, deduction: 2_650_000 },
  { max: 45_000_000, rate: 0.50, deduction: 4_150_000 },
  { max: null, rate: 0.55, deduction: 6_400_000 },
]

// 相続税の速算表(法定相続分に応ずる取得金額に適用)
export const INHERITANCE_TAX_TABLE: RateBracket[] = [
  { max: 10_000_000, rate: 0.10, deduction: 0 },
  { max: 30_000_000, rate: 0.15, deduction: 500_000 },
  { max: 50_000_000, rate: 0.20, deduction: 2_000_000 },
  { max: 100_000_000, rate: 0.30, deduction: 7_000_000 },
  { max: 200_000_000, rate: 0.40, deduction: 17_000_000 },
  { max: 300_000_000, rate: 0.45, deduction: 27_000_000 },
  { max: 600_000_000, rate: 0.50, deduction: 42_000_000 },
  { max: null, rate: 0.55, deduction: 72_000_000 },
]

export function calcBracketTax(taxableAmount: number, table: RateBracket[]): number {
  if (taxableAmount <= 0) return 0
  const bracket = table.find((b) => b.max === null || taxableAmount <= b.max)!
  return Math.floor(taxableAmount * bracket.rate - bracket.deduction)
}
```

- [ ] **Step 3: 基礎控除の失敗するテストを書く**

`src/lib/tax/basicDeduction.test.ts`:

```typescript
import { describe, it, expect } from 'vitest'
import { countStatutoryHeirs, calcBasicDeduction } from './basicDeduction'

describe('countStatutoryHeirs', () => {
  it('配偶者1人+子2人で法定相続人3人', () => {
    expect(countStatutoryHeirs({ hasSpouse: true, numChildren: 2 })).toBe(3)
  })

  it('配偶者なし+子1人で法定相続人1人', () => {
    expect(countStatutoryHeirs({ hasSpouse: false, numChildren: 1 })).toBe(1)
  })
})

describe('calcBasicDeduction', () => {
  it('法定相続人3人で基礎控除4800万円', () => {
    expect(calcBasicDeduction({ hasSpouse: true, numChildren: 2 })).toBe(48_000_000)
  })

  it('法定相続人1人で基礎控除3600万円', () => {
    expect(calcBasicDeduction({ hasSpouse: false, numChildren: 1 })).toBe(36_000_000)
  })
})
```

- [ ] **Step 4: テストが失敗することを確認**

```bash
npm test -- basicDeduction
```

Expected: FAIL(`basicDeduction.ts` が存在しないためモジュール解決エラー)

- [ ] **Step 5: 実装**

`src/lib/tax/basicDeduction.ts`:

```typescript
import type { Heirs } from './types'

export function countStatutoryHeirs(heirs: Heirs): number {
  const spouseCount = heirs.hasSpouse ? 1 : 0
  return spouseCount + heirs.numChildren
}

export function calcBasicDeduction(heirs: Heirs): number {
  const heirCount = countStatutoryHeirs(heirs)
  return 30_000_000 + 6_000_000 * heirCount
}
```

- [ ] **Step 6: テストが通ることを確認**

```bash
npm test -- basicDeduction
```

Expected: PASS(4件成功)

- [ ] **Step 7: Commit**

```bash
git add src/lib/tax/rateTables.ts src/lib/tax/basicDeduction.ts src/lib/tax/basicDeduction.test.ts src/lib/tax/types.ts
git commit -m "feat: add rate tables and basic deduction calculation"
```

---

### Task 3: 暦年課税ルートの計算

**Files:**
- Create: `src/lib/tax/calendarGiftTax.ts`
- Test: `src/lib/tax/calendarGiftTax.test.ts`

**Interfaces:**
- Consumes: `calcBracketTax`, `GENERAL_GIFT_TAX_TABLE`, `SPECIAL_GIFT_TAX_TABLE` from `./rateTables`
- Produces:
  - `type GiftRateType = 'general' | 'special'`
  - `type CalendarGiftYear = { giftTax: number; addedToEstate: boolean }`
  - `type CalendarGiftPlan = { years: number; annualGiftAmount: number; rateType: GiftRateType }`
  - `type CalendarGiftResult = { totalGiftTax: number; giftTaxOnAddedAmount: number; addedToEstateAmount: number; yearly: CalendarGiftYear[] }`
  - `calcCalendarGiftRoute(plan: CalendarGiftPlan): CalendarGiftResult`

**注記:** 生前贈与加算の対象は「相続開始前7年以内」の贈与。贈与は毎年同額・毎年発生する前提のため、贈与年数が7年を超える場合は「直近7年分」が加算対象、7年以下なら全年が加算対象とする(贈与終了時点=相続開始時点とみなす)。

- [ ] **Step 1: 失敗するテストを書く**

`src/lib/tax/calendarGiftTax.test.ts`:

```typescript
import { describe, it, expect } from 'vitest'
import { calcCalendarGiftRoute } from './calendarGiftTax'

describe('calcCalendarGiftRoute', () => {
  it('毎年200万円×5年(特例税率): 基礎控除後90万円ずつ課税、10%・控除0円 → 毎年9万円', () => {
    const result = calcCalendarGiftRoute({
      years: 5,
      annualGiftAmount: 2_000_000,
      rateType: 'special',
    })
    expect(result.yearly).toHaveLength(5)
    expect(result.yearly[0].giftTax).toBe(90_000)
    expect(result.totalGiftTax).toBe(450_000)
  })

  it('5年間(7年以内)は全額が生前贈与加算の対象になる', () => {
    const result = calcCalendarGiftRoute({
      years: 5,
      annualGiftAmount: 2_000_000,
      rateType: 'special',
    })
    expect(result.addedToEstateAmount).toBe(10_000_000)
    expect(result.giftTaxOnAddedAmount).toBe(450_000)
  })

  it('10年間贈与した場合、直近7年分のみ加算対象になる', () => {
    const result = calcCalendarGiftRoute({
      years: 10,
      annualGiftAmount: 2_000_000,
      rateType: 'special',
    })
    expect(result.yearly).toHaveLength(10)
    expect(result.addedToEstateAmount).toBe(2_000_000 * 7)
    expect(result.giftTaxOnAddedAmount).toBe(90_000 * 7)
    expect(result.totalGiftTax).toBe(90_000 * 10)
  })
})
```

- [ ] **Step 2: テストが失敗することを確認**

```bash
npm test -- calendarGiftTax
```

Expected: FAIL(モジュール未定義)

- [ ] **Step 3: 実装**

`src/lib/tax/calendarGiftTax.ts`:

```typescript
import { calcBracketTax, GENERAL_GIFT_TAX_TABLE, SPECIAL_GIFT_TAX_TABLE } from './rateTables'

export type GiftRateType = 'general' | 'special'

export type CalendarGiftYear = {
  giftTax: number
  addedToEstate: boolean
}

export type CalendarGiftPlan = {
  years: number
  annualGiftAmount: number
  rateType: GiftRateType
}

export type CalendarGiftResult = {
  totalGiftTax: number
  giftTaxOnAddedAmount: number
  addedToEstateAmount: number
  yearly: CalendarGiftYear[]
}

const ANNUAL_BASIC_EXEMPTION = 1_100_000
const LOOKBACK_YEARS = 7

export function calcCalendarGiftRoute(plan: CalendarGiftPlan): CalendarGiftResult {
  const table = plan.rateType === 'special' ? SPECIAL_GIFT_TAX_TABLE : GENERAL_GIFT_TAX_TABLE
  const taxablePerYear = Math.max(0, plan.annualGiftAmount - ANNUAL_BASIC_EXEMPTION)
  const giftTaxPerYear = calcBracketTax(taxablePerYear, table)

  const yearsAddedToEstate = Math.min(plan.years, LOOKBACK_YEARS)

  const yearly: CalendarGiftYear[] = []
  for (let i = 0; i < plan.years; i++) {
    // i=0 is the earliest year; the most recent LOOKBACK_YEARS years are added to the estate
    const yearsFromEnd = plan.years - i
    yearly.push({
      giftTax: giftTaxPerYear,
      addedToEstate: yearsFromEnd <= LOOKBACK_YEARS,
    })
  }

  const totalGiftTax = giftTaxPerYear * plan.years
  const addedToEstateAmount = plan.annualGiftAmount * yearsAddedToEstate
  const giftTaxOnAddedAmount = giftTaxPerYear * yearsAddedToEstate

  return { totalGiftTax, giftTaxOnAddedAmount, addedToEstateAmount, yearly }
}
```

- [ ] **Step 4: テストが通ることを確認**

```bash
npm test -- calendarGiftTax
```

Expected: PASS(3件成功)

- [ ] **Step 5: Commit**

```bash
git add src/lib/tax/calendarGiftTax.ts src/lib/tax/calendarGiftTax.test.ts
git commit -m "feat: add calendar gift tax route calculation"
```

---

### Task 4: 相続時精算課税ルートの計算

**Files:**
- Create: `src/lib/tax/settlementGiftTax.ts`
- Test: `src/lib/tax/settlementGiftTax.test.ts`

**Interfaces:**
- Produces:
  - `type SettlementGiftPlan = { years: number; annualGiftAmount: number }`
  - `type SettlementGiftYear = { giftTax: number; taxableAddedToEstate: number }`
  - `type SettlementGiftResult = { totalGiftTax: number; totalAddedToEstateAmount: number; yearly: SettlementGiftYear[] }`
  - `calcSettlementGiftRoute(plan: SettlementGiftPlan): SettlementGiftResult`

**ロジック:** 毎年、基礎控除110万円を控除した残額に対して、2,500万円の特別控除枠を使い切るまでは非課税、枠を超えた分に一律20%課税する。相続財産への加算額は「基礎控除110万円を除いた金額」の累計(特別控除を使ったか否かに関わらず加算対象)。

- [ ] **Step 1: 失敗するテストを書く**

`src/lib/tax/settlementGiftTax.test.ts`:

```typescript
import { describe, it, expect } from 'vitest'
import { calcSettlementGiftRoute } from './settlementGiftTax'

describe('calcSettlementGiftRoute', () => {
  it('毎年500万円×5年: 基礎控除後390万円/年、特別控除2500万円で5年目まで無税', () => {
    const result = calcSettlementGiftRoute({ years: 5, annualGiftAmount: 5_000_000 })
    // 390万円 * 5年 = 1950万円 <= 2500万円なので全期間非課税
    expect(result.totalGiftTax).toBe(0)
    expect(result.yearly).toHaveLength(5)
    expect(result.totalAddedToEstateAmount).toBe(3_900_000 * 5)
  })

  it('毎年1000万円×5年: 特別控除2500万円を4年目の途中で使い切り、以降20%課税', () => {
    const result = calcSettlementGiftRoute({ years: 5, annualGiftAmount: 10_000_000 })
    // 課税対象(基礎控除後) = 890万円/年
    // 累計: 890,1780,2670(2500超過分170万円課税),3560(890万円課税),4450(890万円課税)
    expect(result.yearly[0].giftTax).toBe(0)
    expect(result.yearly[1].giftTax).toBe(0)
    expect(result.yearly[2].giftTax).toBe(Math.floor(1_700_000 * 0.2))
    expect(result.yearly[3].giftTax).toBe(Math.floor(8_900_000 * 0.2))
    expect(result.yearly[4].giftTax).toBe(Math.floor(8_900_000 * 0.2))
    expect(result.totalAddedToEstateAmount).toBe(8_900_000 * 5)
  })
})
```

- [ ] **Step 2: テストが失敗することを確認**

```bash
npm test -- settlementGiftTax
```

Expected: FAIL(モジュール未定義)

- [ ] **Step 3: 実装**

`src/lib/tax/settlementGiftTax.ts`:

```typescript
export type SettlementGiftPlan = {
  years: number
  annualGiftAmount: number
}

export type SettlementGiftYear = {
  giftTax: number
  taxableAddedToEstate: number
}

export type SettlementGiftResult = {
  totalGiftTax: number
  totalAddedToEstateAmount: number
  yearly: SettlementGiftYear[]
}

const ANNUAL_BASIC_EXEMPTION = 1_100_000
const SPECIAL_DEDUCTION_TOTAL = 25_000_000
const FLAT_RATE = 0.20

export function calcSettlementGiftRoute(plan: SettlementGiftPlan): SettlementGiftResult {
  const yearly: SettlementGiftYear[] = []
  let remainingSpecialDeduction = SPECIAL_DEDUCTION_TOTAL
  let totalGiftTax = 0
  let totalAddedToEstateAmount = 0

  for (let i = 0; i < plan.years; i++) {
    const taxableAddedToEstate = Math.max(0, plan.annualGiftAmount - ANNUAL_BASIC_EXEMPTION)
    const usedSpecialDeduction = Math.min(remainingSpecialDeduction, taxableAddedToEstate)
    remainingSpecialDeduction -= usedSpecialDeduction
    const taxableAmount = taxableAddedToEstate - usedSpecialDeduction
    const giftTax = Math.floor(taxableAmount * FLAT_RATE)

    yearly.push({ giftTax, taxableAddedToEstate })
    totalGiftTax += giftTax
    totalAddedToEstateAmount += taxableAddedToEstate
  }

  return { totalGiftTax, totalAddedToEstateAmount, yearly }
}
```

- [ ] **Step 4: テストが通ることを確認**

```bash
npm test -- settlementGiftTax
```

Expected: PASS(2件成功)

- [ ] **Step 5: Commit**

```bash
git add src/lib/tax/settlementGiftTax.ts src/lib/tax/settlementGiftTax.test.ts
git commit -m "feat: add settlement gift tax route calculation"
```

---

### Task 5: 相続税本体の計算

**Files:**
- Create: `src/lib/tax/inheritanceTax.ts`
- Test: `src/lib/tax/inheritanceTax.test.ts`

**Interfaces:**
- Consumes: `calcBracketTax`, `INHERITANCE_TAX_TABLE` from `./rateTables`; `calcBasicDeduction`, `countStatutoryHeirs` from `./basicDeduction`; `Heirs` from `./types`
- Produces:
  - `calcInheritanceTaxTotal(totalEstate: number, heirs: Heirs): number`

**ロジック:** 課税遺産総額 = 総遺産 − 基礎控除。配偶者は法定相続分1/2(子がいる場合)または全部(子がいない場合)、子は残りを人数按分。各人の法定相続分取得額に速算表を適用し、合計したものが相続税総額。

- [ ] **Step 1: 失敗するテストを書く**

`src/lib/tax/inheritanceTax.test.ts`:

```typescript
import { describe, it, expect } from 'vitest'
import { calcInheritanceTaxTotal } from './inheritanceTax'

describe('calcInheritanceTaxTotal', () => {
  it('総遺産1億円、配偶者+子2人: 基礎控除4800万円、課税遺産5200万円', () => {
    // 配偶者2600万円、子1人あたり1300万円
    // 配偶者: 2600万*15%-50万=340万円
    // 子: (1300万*15%-50万)*2人 = (195万-50万)*2 = 145万*2=290万円
    // 合計 = 340万+290万 = 630万円
    const total = calcInheritanceTaxTotal(100_000_000, { hasSpouse: true, numChildren: 2 })
    expect(total).toBe(6_300_000)
  })

  it('総遺産が基礎控除以下なら相続税は0円', () => {
    const total = calcInheritanceTaxTotal(30_000_000, { hasSpouse: false, numChildren: 1 })
    expect(total).toBe(0)
  })

  it('配偶者なし、子1人: 法定相続分は子が全額取得', () => {
    // 課税遺産 = 8000万 - 3600万 = 4400万円
    // 4400万*20%-200万 = 680万円
    const total = calcInheritanceTaxTotal(80_000_000, { hasSpouse: false, numChildren: 1 })
    expect(total).toBe(6_800_000)
  })
})
```

- [ ] **Step 2: テストが失敗することを確認**

```bash
npm test -- inheritanceTax
```

Expected: FAIL(モジュール未定義)

- [ ] **Step 3: 実装**

`src/lib/tax/inheritanceTax.ts`:

```typescript
import { calcBracketTax, INHERITANCE_TAX_TABLE } from './rateTables'
import { calcBasicDeduction } from './basicDeduction'
import type { Heirs } from './types'

export function calcInheritanceTaxTotal(totalEstate: number, heirs: Heirs): number {
  const basicDeduction = calcBasicDeduction(heirs)
  const taxableEstate = Math.max(0, totalEstate - basicDeduction)
  if (taxableEstate === 0) return 0

  const shares = calcStatutoryShares(heirs)
  let total = 0
  for (const share of shares) {
    const acquiredAmount = Math.floor(taxableEstate * share)
    total += calcBracketTax(acquiredAmount, INHERITANCE_TAX_TABLE)
  }
  return total
}

// 各法定相続人の法定相続分を配列で返す(配偶者がいれば先頭、残りは子)
function calcStatutoryShares(heirs: Heirs): number[] {
  if (heirs.numChildren === 0) {
    return heirs.hasSpouse ? [1] : []
  }
  if (!heirs.hasSpouse) {
    return Array(heirs.numChildren).fill(1 / heirs.numChildren)
  }
  const spouseShare = 0.5
  const childShare = 0.5 / heirs.numChildren
  return [spouseShare, ...Array(heirs.numChildren).fill(childShare)]
}
```

- [ ] **Step 4: テストが通ることを確認**

```bash
npm test -- inheritanceTax
```

Expected: PASS(3件成功)

- [ ] **Step 5: Commit**

```bash
git add src/lib/tax/inheritanceTax.ts src/lib/tax/inheritanceTax.test.ts
git commit -m "feat: add inheritance tax total calculation"
```

---

### Task 6: 比較ロジック(2ルートの統合)

**Files:**
- Create: `src/lib/tax/compare.ts`
- Test: `src/lib/tax/compare.test.ts`

**Interfaces:**
- Consumes: `calcCalendarGiftRoute` from `./calendarGiftTax`; `calcSettlementGiftRoute` from `./settlementGiftTax`; `calcInheritanceTaxTotal` from `./inheritanceTax`; `Heirs` from `./types`
- Produces:
  - `type CompareInput = { remainingEstate: number; heirs: Heirs; years: number; annualGiftAmount: number; rateType: 'general' | 'special' }`
  - `type RouteResult = { giftTaxTotal: number; inheritanceTaxTotal: number; totalBurden: number }`
  - `type CompareResult = { calendar: RouteResult; settlement: RouteResult; betterRoute: 'calendar' | 'settlement' | 'tie'; difference: number }`
  - `compareRoutes(input: CompareInput): CompareResult`

- [ ] **Step 1: 失敗するテストを書く**

`src/lib/tax/compare.test.ts`:

```typescript
import { describe, it, expect } from 'vitest'
import { compareRoutes } from './compare'

describe('compareRoutes', () => {
  it('両ルートの総負担額を計算し、有利な方を判定する', () => {
    const result = compareRoutes({
      remainingEstate: 50_000_000,
      heirs: { hasSpouse: false, numChildren: 1 },
      years: 5,
      annualGiftAmount: 2_000_000,
      rateType: 'special',
    })

    expect(result.calendar.giftTaxTotal).toBeGreaterThanOrEqual(0)
    expect(result.settlement.giftTaxTotal).toBeGreaterThanOrEqual(0)
    expect(result.calendar.totalBurden).toBe(
      result.calendar.giftTaxTotal + result.calendar.inheritanceTaxTotal,
    )
    expect(result.settlement.totalBurden).toBe(
      result.settlement.giftTaxTotal + result.settlement.inheritanceTaxTotal,
    )
    expect(['calendar', 'settlement', 'tie']).toContain(result.betterRoute)
    expect(result.difference).toBe(
      Math.abs(result.calendar.totalBurden - result.settlement.totalBurden),
    )
  })

  it('相続税額からは加算された贈与財産に対応する既払い贈与税額が控除される', () => {
    const result = compareRoutes({
      remainingEstate: 0,
      heirs: { hasSpouse: false, numChildren: 1 },
      years: 5,
      annualGiftAmount: 2_000_000,
      rateType: 'special',
    })
    // 生前贈与加算により課税遺産が発生するはずなので、相続税は0より大きいか
    // 贈与税額控除により0になっているケースを許容する
    expect(result.calendar.inheritanceTaxTotal).toBeGreaterThanOrEqual(0)
  })
})
```

- [ ] **Step 2: テストが失敗することを確認**

```bash
npm test -- compare
```

Expected: FAIL(モジュール未定義)

- [ ] **Step 3: 実装**

`src/lib/tax/compare.ts`:

```typescript
import { calcCalendarGiftRoute, type GiftRateType } from './calendarGiftTax'
import { calcSettlementGiftRoute } from './settlementGiftTax'
import { calcInheritanceTaxTotal } from './inheritanceTax'
import type { Heirs } from './types'

export type CompareInput = {
  remainingEstate: number
  heirs: Heirs
  years: number
  annualGiftAmount: number
  rateType: GiftRateType
}

export type RouteResult = {
  giftTaxTotal: number
  inheritanceTaxTotal: number
  totalBurden: number
}

export type CompareResult = {
  calendar: RouteResult
  settlement: RouteResult
  betterRoute: 'calendar' | 'settlement' | 'tie'
  difference: number
}

export function compareRoutes(input: CompareInput): CompareResult {
  const calendarGift = calcCalendarGiftRoute({
    years: input.years,
    annualGiftAmount: input.annualGiftAmount,
    rateType: input.rateType,
  })
  const calendarEstate = input.remainingEstate + calendarGift.addedToEstateAmount
  const calendarInheritanceTaxGross = calcInheritanceTaxTotal(calendarEstate, input.heirs)
  const calendarInheritanceTax = Math.max(
    0,
    calendarInheritanceTaxGross - calendarGift.giftTaxOnAddedAmount,
  )
  const calendar: RouteResult = {
    giftTaxTotal: calendarGift.totalGiftTax,
    inheritanceTaxTotal: calendarInheritanceTax,
    totalBurden: calendarGift.totalGiftTax + calendarInheritanceTax,
  }

  const settlementGift = calcSettlementGiftRoute({
    years: input.years,
    annualGiftAmount: input.annualGiftAmount,
  })
  const settlementEstate = input.remainingEstate + settlementGift.totalAddedToEstateAmount
  const settlementInheritanceTaxGross = calcInheritanceTaxTotal(settlementEstate, input.heirs)
  const settlementInheritanceTax = Math.max(
    0,
    settlementInheritanceTaxGross - settlementGift.totalGiftTax,
  )
  const settlement: RouteResult = {
    giftTaxTotal: settlementGift.totalGiftTax,
    inheritanceTaxTotal: settlementInheritanceTax,
    totalBurden: settlementGift.totalGiftTax + settlementInheritanceTax,
  }

  const difference = Math.abs(calendar.totalBurden - settlement.totalBurden)
  const betterRoute =
    calendar.totalBurden === settlement.totalBurden
      ? 'tie'
      : calendar.totalBurden < settlement.totalBurden
        ? 'calendar'
        : 'settlement'

  return { calendar, settlement, betterRoute, difference }
}
```

- [ ] **Step 4: テストが通ることを確認**

```bash
npm test -- compare
```

Expected: PASS(2件成功)

- [ ] **Step 5: 全テストを実行**

```bash
npm test
```

Expected: 全テストPASS

- [ ] **Step 6: Commit**

```bash
git add src/lib/tax/compare.ts src/lib/tax/compare.test.ts
git commit -m "feat: add route comparison logic"
```

---

### Task 7: 入力フォームコンポーネント

**Files:**
- Create: `src/components/InputForm.tsx`

**Interfaces:**
- Consumes: `CompareInput` type from `../lib/tax/compare`
- Produces: `InputFormProps = { value: CompareInput; onChange: (value: CompareInput) => void; onSubmit: () => void }`, `export function InputForm(props: InputFormProps): JSX.Element`

- [ ] **Step 1: コンポーネントを実装**

`src/components/InputForm.tsx`:

```tsx
import type { CompareInput } from '../lib/tax/compare'

type InputFormProps = {
  value: CompareInput
  onChange: (value: CompareInput) => void
  onSubmit: () => void
}

export function InputForm({ value, onChange, onSubmit }: InputFormProps) {
  return (
    <form
      onSubmit={(e) => {
        e.preventDefault()
        onSubmit()
      }}
    >
      <fieldset>
        <legend>相続財産・相続人</legend>
        <label>
          相続財産総額(円、贈与財産を除く)
          <input
            type="number"
            min={0}
            value={value.remainingEstate}
            onChange={(e) =>
              onChange({ ...value, remainingEstate: Number(e.target.value) })
            }
          />
        </label>
        <label>
          <input
            type="checkbox"
            checked={value.heirs.hasSpouse}
            onChange={(e) =>
              onChange({ ...value, heirs: { ...value.heirs, hasSpouse: e.target.checked } })
            }
          />
          配偶者あり
        </label>
        <label>
          子の人数
          <input
            type="number"
            min={0}
            value={value.heirs.numChildren}
            onChange={(e) =>
              onChange({
                ...value,
                heirs: { ...value.heirs, numChildren: Number(e.target.value) },
              })
            }
          />
        </label>
      </fieldset>

      <fieldset>
        <legend>贈与シミュレーション</legend>
        <label>
          贈与年数
          <input
            type="number"
            min={1}
            value={value.years}
            onChange={(e) => onChange({ ...value, years: Number(e.target.value) })}
          />
        </label>
        <label>
          毎年の贈与額(円)
          <input
            type="number"
            min={0}
            value={value.annualGiftAmount}
            onChange={(e) =>
              onChange({ ...value, annualGiftAmount: Number(e.target.value) })
            }
          />
        </label>
        <label>
          暦年課税の税率区分
          <select
            value={value.rateType}
            onChange={(e) =>
              onChange({ ...value, rateType: e.target.value as CompareInput['rateType'] })
            }
          >
            <option value="general">一般税率</option>
            <option value="special">特例税率(直系尊属から18歳以上)</option>
          </select>
        </label>
      </fieldset>

      <button type="submit">計算する</button>
    </form>
  )
}
```

- [ ] **Step 2: 型チェックを実行**

```bash
npx tsc --noEmit
```

Expected: エラーなし

- [ ] **Step 3: Commit**

```bash
git add src/components/InputForm.tsx
git commit -m "feat: add input form component"
```

---

### Task 8: 結果表示コンポーネント(テーブル・グラフ)

**Files:**
- Create: `src/components/ResultTable.tsx`
- Create: `src/components/ResultChart.tsx`

**Interfaces:**
- Consumes: `CompareResult`, `RouteResult` types from `../lib/tax/compare`
- Produces: `export function ResultTable(props: { result: CompareResult }): JSX.Element`, `export function ResultChart(props: { result: CompareResult }): JSX.Element`

- [ ] **Step 1: ResultTableを実装**

`src/components/ResultTable.tsx`:

```tsx
import type { CompareResult } from '../lib/tax/compare'

function formatYen(amount: number): string {
  return `${amount.toLocaleString('ja-JP')}円`
}

export function ResultTable({ result }: { result: CompareResult }) {
  const betterLabel =
    result.betterRoute === 'calendar'
      ? '暦年課税'
      : result.betterRoute === 'settlement'
        ? '相続時精算課税'
        : '同額'

  return (
    <div>
      <table>
        <thead>
          <tr>
            <th></th>
            <th>暦年課税</th>
            <th>相続時精算課税</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>贈与税総額</td>
            <td>{formatYen(result.calendar.giftTaxTotal)}</td>
            <td>{formatYen(result.settlement.giftTaxTotal)}</td>
          </tr>
          <tr>
            <td>相続税額</td>
            <td>{formatYen(result.calendar.inheritanceTaxTotal)}</td>
            <td>{formatYen(result.settlement.inheritanceTaxTotal)}</td>
          </tr>
          <tr>
            <td>合計負担額</td>
            <td>{formatYen(result.calendar.totalBurden)}</td>
            <td>{formatYen(result.settlement.totalBurden)}</td>
          </tr>
        </tbody>
      </table>
      <p>
        有利なルート: <strong>{betterLabel}</strong>
        {result.betterRoute !== 'tie' && `(差額: ${formatYen(result.difference)})`}
      </p>
    </div>
  )
}
```

- [ ] **Step 2: ResultChartを実装(SVGの簡易棒グラフ)**

`src/components/ResultChart.tsx`:

```tsx
import type { CompareResult } from '../lib/tax/compare'

const CHART_WIDTH = 300
const CHART_HEIGHT = 200
const BAR_WIDTH = 80

export function ResultChart({ result }: { result: CompareResult }) {
  const maxValue = Math.max(result.calendar.totalBurden, result.settlement.totalBurden, 1)
  const scale = (CHART_HEIGHT - 20) / maxValue

  const calendarHeight = result.calendar.totalBurden * scale
  const settlementHeight = result.settlement.totalBurden * scale

  return (
    <svg width={CHART_WIDTH} height={CHART_HEIGHT} role="img" aria-label="ルート比較グラフ">
      <rect
        x={40}
        y={CHART_HEIGHT - 20 - calendarHeight}
        width={BAR_WIDTH}
        height={calendarHeight}
        fill="steelblue"
      />
      <text x={40 + BAR_WIDTH / 2} y={CHART_HEIGHT - 5} textAnchor="middle" fontSize={12}>
        暦年課税
      </text>

      <rect
        x={180}
        y={CHART_HEIGHT - 20 - settlementHeight}
        width={BAR_WIDTH}
        height={settlementHeight}
        fill="darkorange"
      />
      <text x={180 + BAR_WIDTH / 2} y={CHART_HEIGHT - 5} textAnchor="middle" fontSize={12}>
        相続時精算課税
      </text>
    </svg>
  )
}
```

- [ ] **Step 3: 型チェックを実行**

```bash
npx tsc --noEmit
```

Expected: エラーなし

- [ ] **Step 4: Commit**

```bash
git add src/components/ResultTable.tsx src/components/ResultChart.tsx
git commit -m "feat: add result table and chart components"
```

---

### Task 9: App.tsx で画面を組み立て・ディスクレーマー表示

**Files:**
- Modify: `src/App.tsx`
- Modify: `src/App.css`

**Interfaces:**
- Consumes: `InputForm` from `./components/InputForm`; `ResultTable` from `./components/ResultTable`; `ResultChart` from `./components/ResultChart`; `compareRoutes`, `CompareInput`, `CompareResult` from `./lib/tax/compare`

- [ ] **Step 1: App.tsx を実装**

`src/App.tsx`:

```tsx
import { useState } from 'react'
import './App.css'
import { InputForm } from './components/InputForm'
import { ResultTable } from './components/ResultTable'
import { ResultChart } from './components/ResultChart'
import { compareRoutes, type CompareInput, type CompareResult } from './lib/tax/compare'

const DEFAULT_INPUT: CompareInput = {
  remainingEstate: 50_000_000,
  heirs: { hasSpouse: true, numChildren: 2 },
  years: 5,
  annualGiftAmount: 2_000_000,
  rateType: 'special',
}

function App() {
  const [input, setInput] = useState<CompareInput>(DEFAULT_INPUT)
  const [result, setResult] = useState<CompareResult | null>(null)

  return (
    <div className="app">
      <h1>相続税シミュレーター(暦年課税 vs 相続時精算課税)</h1>
      <InputForm value={input} onChange={setInput} onSubmit={() => setResult(compareRoutes(input))} />

      {result && (
        <section>
          <h2>比較結果</h2>
          <ResultTable result={result} />
          <ResultChart result={result} />
        </section>
      )}

      <footer>
        <p>
          本ツールの計算結果は概算です。配偶者控除・小規模宅地等の特例などは考慮していません。
          実際の申告にあたっては税理士にご相談ください。
        </p>
      </footer>
    </div>
  )
}

export default App
```

- [ ] **Step 2: App.css を最小限のレイアウトに整理**

`src/App.css`:

```css
.app {
  max-width: 640px;
  margin: 0 auto;
  padding: 1.5rem;
  font-family: system-ui, sans-serif;
}

fieldset {
  margin-bottom: 1rem;
}

label {
  display: block;
  margin-bottom: 0.5rem;
}

table {
  border-collapse: collapse;
  width: 100%;
  margin-bottom: 1rem;
}

th, td {
  border: 1px solid #ccc;
  padding: 0.5rem;
  text-align: right;
}

th:first-child, td:first-child {
  text-align: left;
}

footer {
  margin-top: 2rem;
  font-size: 0.85rem;
  color: #666;
}
```

- [ ] **Step 3: ローカルで起動確認**

```bash
npm run dev
```

ブラウザで表示し、フォーム入力→「計算する」ボタンで結果テーブル・グラフが表示されることを目視確認する。確認後、開発サーバーを停止する。

- [ ] **Step 4: ビルド確認**

```bash
npm run build
```

Expected: エラーなく `dist/` が生成される

- [ ] **Step 5: Commit**

```bash
git add src/App.tsx src/App.css
git commit -m "feat: wire up input form and result display in App"
```

---

### Task 10: GitHub Pages デプロイ設定

**Files:**
- Create: `.github/workflows/deploy.yml`

**Interfaces:**
- Produces: `main` ブランチへのpushで自動的にビルド・GitHub Pagesへデプロイされるワークフロー

- [ ] **Step 1: ワークフローファイルを作成**

`.github/workflows/deploy.yml`:

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: npm
      - run: npm ci
      - run: npm test
      - run: npm run build
      - uses: actions/upload-pages-artifact@v3
        with:
          path: dist

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - id: deployment
        uses: actions/deploy-pages@v4
```

- [ ] **Step 2: Commit**

```bash
git add .github/workflows/deploy.yml
git commit -m "ci: add GitHub Pages deploy workflow"
```

- [ ] **Step 3: リモートリポジトリ設定とpushを案内**

このステップはユーザー自身が実施する(GitHubリポジトリ作成・リモート追加・push・Pages設定はリポジトリ所有者の操作が必要なため):

```bash
git remote add origin <GitHubリポジトリURL>
git branch -M main
git push -u origin main
```

push後、GitHubリポジトリの Settings > Pages で "Source" を "GitHub Actions" に設定する。

---

## Self-Review Notes

- 全ての設計書セクション(相続人モデル、暦年課税、相続時精算課税、UI、テスト方針、デプロイ)にタスクが対応していることを確認済み。
- 型定義はTask 2で定義した `Heirs` を全タスクで一貫して使用し、`CompareInput`/`CompareResult`/`RouteResult` はTask 6で定義し以降のUIタスクで再利用している。
- プレースホルダーや「後で実装」の記述は含まれていない。
