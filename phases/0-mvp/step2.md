# Step 2: analysis-core

## 읽어야 할 파일

먼저 아래 파일들을 읽고 프로젝트의 아키텍처와 설계 의도를 파악하라:

- `/docs/ARCHITECTURE.md`
- `/docs/ADR.md` (특히 ADR-005)
- `/src/types/transaction.ts`
- `/src/lib/csv/` (step 1 산출물)
- `/scripts/hooks/tdd-guard.sh`

이전 step에서 만들어진 코드를 꼼꼼히 읽고, 설계 의도를 이해한 뒤 작업하라.

## 작업

대시보드에 보여줄 숫자를 모두 계산하는 순수 함수를 만든다. **이 프로젝트에서 금액 계산은 여기서만 한다.** Claude는 이 결과를 받아 문장만 쓴다.

TDD 훅 규칙: 구현 파일마다 같은 폴더에 `<이름>.test.ts`를 먼저 작성하라. lib 테스트는 `// @vitest-environment node`.

### 1. 타입
`src/types/category.ts`:
```ts
export const CATEGORIES = [
  "식비", "카페·간식", "마트·생활", "쇼핑", "교통", "주거·공과금", "통신",
  "의료·건강", "교육", "문화·여가", "여행·숙박", "금융·보험", "이체·송금", "수입", "기타",
] as const;
export type Category = (typeof CATEGORIES)[number];
```

`src/types/analysis.ts`:
```ts
export type CategorizedTransaction = Transaction & { category: Category };

export interface Overview {
  totalIncome: number; totalExpense: number; net: number;
  periodStart: string | null; periodEnd: string | null;   // "YYYY-MM-DD"
  transactionCount: number;
}
export interface CategoryTotal { category: Category; total: number; count: number; share: number } // share: 0~1
export interface MonthlyPoint { month: string; income: number; expense: number }                  // "YYYY-MM"
export interface RecurringItem {
  merchant: string; averageAmount: number; occurrences: number;
  lastDate: string; averageIntervalDays: number;
}
export interface AnalysisResult {
  overview: Overview; byCategory: CategoryTotal[]; monthly: MonthlyPoint[]; recurring: RecurringItem[];
}
```

### 2. 함수 — `src/lib/analysis/`
```ts
buildOverview(txs: Transaction[]): Overview
summarizeByCategory(txs: CategorizedTransaction[]): CategoryTotal[]
monthlyTrend(txs: Transaction[]): MonthlyPoint[]
detectRecurring(txs: Transaction[]): RecurringItem[]
analyze(txs: CategorizedTransaction[]): AnalysisResult   // 위 네 개 조합
```

핵심 규칙:
- 지출 합계는 `direction === "expense"`인 `amount`의 합이다. 취소·환불(음수 amount)은 자동으로 차감된다.
- **summarizeByCategory**: 지출만 대상으로 한다. 합계 내림차순 정렬. `share = total / 전체 지출`. 전체 지출이 0 이하면 share는 0. 합계가 0 이하인 카테고리는 제외한다.
- **monthlyTrend**: 오름차순. 첫 달과 마지막 달 사이에 거래가 없는 달도 0으로 채운다.
- **detectRecurring** (지출만)
  - 가맹점 키: 앞뒤 공백 제거, 연속 공백을 하나로, 소문자화. 지점명 제거 같은 추가 정규화는 하지 않는다(MVP).
  - 같은 키로 2회 이상 결제되고, 연속 결제 간격이 모두 25~35일이며, 금액이 중앙값의 ±10% 안이면 정기결제다.
  - 금액 내림차순 정렬. `averageAmount`, `averageIntervalDays`는 반올림한 정수.
- 금액은 모두 정수 연산이다. 평균만 `Math.round`로 정수화한다.
- 빈 배열 입력에도 오류 없이 빈 결과(합계 0, 기간 null)를 돌려준다.

## Acceptance Criteria

```bash
npm run lint
npm run build
npm run test    # analysis 테스트 포함 전체 통과
```

## 검증 절차

1. 위 AC 커맨드를 실행한다.
2. 아키텍처 체크리스트를 확인한다:
   - ARCHITECTURE.md 디렉토리 구조를 따르는가? (`src/lib/analysis/`, `src/types/`)
   - ADR 기술 스택을 벗어나지 않았는가?
   - CLAUDE.md CRITICAL 규칙을 위반하지 않았는가? (숫자는 lib 순수 함수에서만)
3. 결과에 따라 `phases/0-mvp/index.json`의 해당 step을 업데이트한다:
   - 성공 → `"status": "completed"`, `"summary": "산출물 한 줄 요약"` (export한 함수·타입과 파일 경로 포함)
   - 수정 3회 시도 후에도 실패 → `"status": "error"`, `"error_message": "구체적 에러 내용"`
   - 사용자 개입 필요 (API 키, 외부 인증, 수동 설정 등) → `"status": "blocked"`, `"blocked_reason": "구체적 사유"` 후 즉시 중단

## 금지사항

- 이 step에서 Claude나 다른 외부 API를 호출하지 마라. 이유: 순수 계산 레이어다.
- 카테고리 분류 로직(가맹점 → 카테고리)을 만들지 마라. 이유: step 3에서 Claude가 한다. 여기서는 이미 분류된 거래를 받는다.
- `CATEGORIES` 목록을 바꾸지 마라. 이유: step 3의 Claude 스키마 enum과 일치해야 한다.
- 기존 테스트를 깨뜨리지 마라
