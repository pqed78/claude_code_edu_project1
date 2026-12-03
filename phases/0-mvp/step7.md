# Step 7: analyze-api

## 읽어야 할 파일

먼저 아래 파일들을 읽고 프로젝트의 아키텍처와 설계 의도를 파악하라:

- `/docs/ARCHITECTURE.md` (업로드·분석 데이터 흐름)
- `/docs/ADR.md` (ADR-004~007)
- `/src/lib/config.ts`
- `/src/lib/csv/` (step 1), `/src/lib/analysis/` (step 2)
- `/src/services/claude/` (step 3)
- `/src/services/supabase/` (step 4)
- `/src/types/`
- `/scripts/hooks/tdd-guard.sh`

이전 step에서 만들어진 코드를 꼼꼼히 읽고, 설계 의도를 이해한 뒤 작업하라.

## 작업

CSV 업로드를 받아 분석하고 저장하는 API를 만든다. 로직은 작게 나눠 각각 테스트한다.

TDD 훅 규칙: 구현 파일마다 같은 폴더에 `<이름>.test.ts`를 먼저 작성하라. `route.ts`도 `route.test.ts`가 필요하다.

### 1. 쿼터 — `src/lib/quota.ts` (순수 함수)
```ts
canAnalyze(input: { completedCount: number; subscriptionStatus: string | null }):
  { allowed: true } | { allowed: false; reason: "free_limit_reached" }
// 구독 상태 "active" 또는 "trialing"이면 항상 허용
// 아니면 completedCount < FREE_ANALYSIS_LIMIT 일 때만 허용
remainingFreeAnalyses(completedCount: number): number   // 0 미만이 되지 않음
```

### 2. 파일 검증 — `src/lib/upload-validation.ts` (순수 함수)
```ts
validateUploadFile(file: { name: string; size: number }):
  { ok: true } | { ok: false; message: string }   // 확장자 .csv(대소문자 무관), 0 < size <= MAX_FILE_BYTES
```
행 수 한도(`MAX_ROWS`)는 파싱 후 파이프라인에서 확인한다. 오류 문구는 한국어다.

### 3. 분석 파이프라인 — `src/services/analysis/pipeline.ts`
```ts
runAnalysisPipeline(claude: Anthropic, bytes: Uint8Array): Promise<{
  encoding: "utf-8" | "euc-kr";
  transactions: CategorizedTransaction[];  // is_recurring 표시용 정보는 detectRecurring 결과로 판단 가능해야 함
  result: AnalysisResult;
  summary: AiSummary;
  skipped: number;
}>
```
순서: `decodeCsvBuffer` → `parseCsv` → 데이터 행이 `MAX_ROWS` 초과면 `TooManyRowsError` → `inferColumnMapping(claude, rows.slice(0, 15))` → `normalizeRows` → 거래 0건이면 `NoTransactionsError` → `categorizeMerchants`(고유 가맹점) → `analyze` → `summarizeSpending(claude, result)`.
- DB와 Storage에 접근하지 않는다.
- 테스트: claude 서비스 함수들을 `vi.mock`하고 합성 CSV 바이트로 전체 흐름, 행 수 초과, 거래 0건을 확인한다.

### 4. 라우트 — `src/app/api/analyze/route.ts`
```ts
export const runtime = "nodejs";
export const maxDuration = 300;
export async function POST(request: Request): Promise<Response>
```
처리 순서:
1. `createServerSupabase()` → `auth.getUser()`. 없으면 401.
2. `countCompletedUploads` + `getSubscription` → `canAnalyze`. 불가하면 402 `{ code: "free_limit_reached", message }`.
3. `formData()`에서 `file`을 꺼내 `validateUploadFile`. 실패하면 400.
4. `createUpload` → `uploadRawCsv` → `runAnalysisPipeline(createClaudeClient(), bytes)`
5. `saveTransactions`(정기결제로 탐지된 가맹점의 거래는 `is_recurring: true`) → `saveAnalysis(summary)` → `completeUpload`
6. 200 `{ uploadId }`
- 오류 처리: 업로드 행을 만든 뒤 실패하면 `failUpload`를 호출한다. 응답 코드는 `TooManyRowsError`·`NoTransactionsError`·매핑 검증 실패(`ClaudeParseError`)는 400, `ClaudeRefusalError`는 422, 그 밖의 Claude·네트워크 오류는 502, 나머지는 500. 응답 본문은 `{ code, message }`이고, message는 사용자에게 보여줄 한국어 문장이다.
- 실패한 업로드는 무료 횟수에 포함되지 않는다(`status = 'done'`만 센다).
- 테스트(`route.test.ts`): supabase 서버 클라이언트, 저장소 함수, 파이프라인을 mock해서 401/402/400/200/422/502 경로와, 실패 시 `failUpload`가 호출되는지 확인한다.

## Acceptance Criteria

```bash
npm run lint
npm run build
npm run test
```

## 검증 절차

1. 위 AC 커맨드를 실행한다.
2. 아키텍처 체크리스트를 확인한다:
   - ARCHITECTURE.md 디렉토리 구조를 따르는가? (`src/lib/quota.ts`, `src/lib/upload-validation.ts`, `src/services/analysis/pipeline.ts`, `src/app/api/analyze/route.ts`)
   - ADR 기술 스택을 벗어나지 않았는가?
   - CLAUDE.md CRITICAL 규칙을 위반하지 않았는가? (숫자는 lib에서, Claude는 서버의 services/claude에서만, RLS 적용되는 사용자 세션 클라이언트 사용)
3. 결과에 따라 `phases/0-mvp/index.json`의 해당 step을 업데이트한다:
   - 성공 → `"status": "completed"`, `"summary": "산출물 한 줄 요약"` (응답 코드 규약 포함)
   - 수정 3회 시도 후에도 실패 → `"status": "error"`, `"error_message": "구체적 에러 내용"`
   - 사용자 개입 필요 (API 키, 외부 인증, 수동 설정 등) → `"status": "blocked"`, `"blocked_reason": "구체적 사유"` 후 즉시 중단

## 금지사항

- 이 라우트에서 service role(관리자) 클라이언트를 쓰지 마라. 이유: 사용자 세션 클라이언트로 RLS가 적용되어야 한다.
- 쿼터 확인을 클라이언트에만 두지 마라. 이유: 서버에서 확인하지 않으면 우회된다.
- CSV 내용, 가맹점, 금액을 로그(`console.log` 등)에 남기지 마라. 이유: 금융 개인정보.
- 전체 CSV를 Claude에 보내지 마라. 이유: ADR-004(헤더+샘플만), 비용.
- 실제 Claude·Supabase를 호출해 시험하지 마라. 이유: 키가 없다. 이것 때문에 blocked 처리하지 마라.
- 기존 테스트를 깨뜨리지 마라
