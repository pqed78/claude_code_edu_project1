# Step 1: csv-parsing

## 읽어야 할 파일

먼저 아래 파일들을 읽고 프로젝트의 아키텍처와 설계 의도를 파악하라:

- `/docs/ARCHITECTURE.md`
- `/docs/ADR.md` (특히 ADR-004, ADR-005)
- `/src/lib/config.ts`
- `/vitest.config.ts`, `/package.json`
- `/scripts/hooks/tdd-guard.sh`

이전 step에서 만들어진 코드를 꼼꼼히 읽고, 설계 의도를 이해한 뒤 작업하라.

## 작업

국내 은행·카드사 CSV를 읽어 표준 거래 목록으로 바꾸는 순수 함수를 만든다. 외부 API는 쓰지 않는다. 열 매핑(어느 열이 날짜·가맹점·금액인지)은 step 3에서 Claude가 만들어 주며, 이 step은 매핑을 **입력으로 받는다**.

TDD 훅 규칙: `src/` 아래 `.ts` 구현 파일을 만들기 전에 같은 폴더에 `<이름>.test.ts`를 먼저 작성하라. `src/types/`는 예외다. lib 테스트는 `// @vitest-environment node`로 실행한다.

### 1. 타입 — `src/types/transaction.ts`
```ts
export type Direction = "income" | "expense";

export interface Transaction {
  date: string;        // "YYYY-MM-DD"
  merchant: string;    // 공백 정리된 가맹점/적요
  amount: number;      // 원 단위 정수
  direction: Direction;
}

export interface ColumnMapping {
  headerRowIndex: number;   // 헤더 행 번호(0부터). 그 위의 행(제목, 조회기간 등)은 버린다
  dateIndex: number;
  merchantIndex: number;
  amount:
    | { kind: "single"; index: number; expenseSign: "positive" | "negative" }
    | { kind: "split"; withdrawalIndex: number; depositIndex: number };
}
```

### 2. 함수 — `src/lib/csv/` (파일 분리는 재량, 각 파일에 테스트)
```ts
decodeCsvBuffer(input: ArrayBuffer | Uint8Array): { text: string; encoding: "utf-8" | "euc-kr" }
parseCsv(text: string): string[][]
parseAmount(raw: string): number | null
parseDate(raw: string): string | null
validateMapping(rows: string[][], mapping: ColumnMapping): { ok: true } | { ok: false; reason: string }
normalizeRows(rows: string[][], mapping: ColumnMapping): { transactions: Transaction[]; skipped: number }
```

핵심 규칙:
- **decodeCsvBuffer**: UTF-8 BOM이 있으면 제거하고 UTF-8로 본다. BOM이 없으면 `new TextDecoder("utf-8", { fatal: true })`로 시도하고, 실패하면 `new TextDecoder("euc-kr")`로 디코딩한다.
- **parseCsv**: 따옴표로 감싼 필드, 필드 안의 쉼표·줄바꿈, `""` 이스케이프, CRLF/LF, 빈 줄 제거, 셀 앞뒤 공백 제거를 처리한다. 외부 CSV 라이브러리를 써도 되지만, 위 동작은 테스트로 보장한다.
- **parseAmount**: `"1,234"`, `"1,234원"`, `"₩1,234"`, `"-1,234"`, `"(1,234)"`(음수), `" 12 "`를 처리한다. 빈 문자열이나 숫자가 아니면 `null`. 결과는 정수다.
- **parseDate**: `2026-11-03`, `2026.11.03`, `2026/11/03`, `20261103`, `2026-11-03 14:22`(시간 무시), `2026.11.03.`을 `"2026-11-03"`으로 바꾼다. 실제로 없는 날짜(2026-02-30)나 해석 불가는 `null`.
- **normalizeRows**
  - `headerRowIndex` 다음 행부터 처리한다.
  - 날짜를 해석할 수 없거나 금액이 없는 행(합계 행, 빈 행)은 건너뛰고 `skipped`로 센다.
  - single 매핑에서 `expenseSign: "positive"`(카드 명세서)이면 양수는 지출이다. 음수는 취소·환불이므로 `direction: "expense"`, `amount`를 **음수**로 둔다. 같은 카테고리 지출에서 차감되게 하기 위해서다.
  - single 매핑에서 `expenseSign: "negative"`(은행 단일 금액 열)이면 음수는 지출(`amount`는 절댓값), 양수는 수입이다.
  - split 매핑(출금/입금 열)에서는 출금 값이 있으면 지출, 입금 값이 있으면 수입이다.
  - 가맹점 문자열은 연속 공백을 하나로 줄이고 앞뒤 공백을 제거한다.
- **validateMapping**: 인덱스가 헤더 열 개수 범위 안인지 확인한다. 헤더 다음 최대 20개 데이터 행 중 절반 이상이 날짜와 금액 모두 해석되지 않으면 `{ ok: false, reason }`을 반환한다.

### 3. 테스트 데이터
- 합성 데이터만 쓴다. 카드 명세서 형식(단일 금액, 취소 행 포함, 상단 제목 2줄)과 은행 형식(출금/입금 분리) 두 가지 이상.
- EUC-KR 테스트는 바이트 배열을 직접 쓰거나, devDependency로 `iconv-lite`를 설치해 테스트 안에서만 인코딩한다.

## Acceptance Criteria

```bash
npm run lint
npm run build
npm run test    # csv 관련 테스트 포함 전체 통과
```

## 검증 절차

1. 위 AC 커맨드를 실행한다.
2. 아키텍처 체크리스트를 확인한다:
   - ARCHITECTURE.md 디렉토리 구조를 따르는가? (`src/lib/csv/`, `src/types/`)
   - ADR 기술 스택을 벗어나지 않았는가?
   - CLAUDE.md CRITICAL 규칙을 위반하지 않았는가? (외부 API 호출 없음)
3. 결과에 따라 `phases/0-mvp/index.json`의 해당 step을 업데이트한다:
   - 성공 → `"status": "completed"`, `"summary": "산출물 한 줄 요약"` (export한 함수 이름과 파일 경로 포함)
   - 수정 3회 시도 후에도 실패 → `"status": "error"`, `"error_message": "구체적 에러 내용"`
   - 사용자 개입 필요 (API 키, 외부 인증, 수동 설정 등) → `"status": "blocked"`, `"blocked_reason": "구체적 사유"` 후 즉시 중단

## 금지사항

- 실제 은행·카드사 데이터나 실존 인물 이름을 테스트 데이터에 쓰지 마라. 이유: 개인정보.
- Claude API를 호출하거나 열 매핑을 추측하는 코드를 넣지 마라. 이유: 매핑은 step 3의 범위이고, 이 step은 매핑을 입력으로 받는다.
- 금액을 부동소수점으로 다루지 마라. 이유: 원 단위 정수여야 합계가 정확하다.
- 기존 테스트를 깨뜨리지 마라
