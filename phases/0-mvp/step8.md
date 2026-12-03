# Step 8: dashboard-ui

## 읽어야 할 파일

먼저 아래 파일들을 읽고 프로젝트의 아키텍처와 설계 의도를 파악하라:

- `/docs/PRD.md` (대시보드 기능)
- `/docs/UI_GUIDE.md` (색상, 숫자 표시, 막대, 표)
- `/docs/ARCHITECTURE.md` (읽기·쓰기 경로, 삭제 흐름, 상태 관리)
- `/src/lib/analysis/` (step 2), `/src/lib/quota.ts` (step 7)
- `/src/services/supabase/` (step 4)
- `/src/app/api/analyze/route.ts` (step 7 — 응답 코드 규약)
- `/src/app/dashboard/page.tsx` (step 5 임시 페이지)
- `/scripts/hooks/tdd-guard.sh`

이전 step에서 만들어진 코드를 꼼꼼히 읽고, 설계 의도를 이해한 뒤 작업하라.

## 작업

업로드, 업로드 목록, 분석 상세, 삭제 화면을 만든다. 차트 라이브러리는 쓰지 않는다. 막대는 HTML/CSS(div 너비 %)로 그린다(ADR-009).

TDD 훅 규칙: 컴포넌트와 `route.ts`, lib 파일마다 같은 폴더에 `<이름>.test.ts(x)`를 먼저 작성하라. `page.tsx`는 예외다.

### 1. 표시 형식 — `src/lib/format.ts`
```ts
formatKRW(amount: number): string        // 1234000 → "1,234,000원", 음수는 "-1,234원"
formatMonth(month: string): string       // "2026-11" → "2026년 11월"
formatPercent(share: number): string     // 0.234 → "23.4%"
```

### 2. 대시보드 — `src/app/dashboard/page.tsx` (Server Component, step 5 임시 페이지 교체)
- `getUser()`로 사용자를 확인한다(미들웨어와 별개로). 없으면 `/login`으로 리다이렉트.
- 상단: 제목, 사용자 이메일, 로그아웃 버튼(`POST /auth/signout`).
- 남은 횟수: `getSubscription` → `isActiveSubscription` → `countUsage(db, user.id, usageWindowStart(...))` → `remainingAnalyses`.
  - 구독 중: "구독 중 — 이번 달 분석 N회 남음"
  - 무료: "무료 분석 N회 남음"
- `UploadForm`, `UploadList`를 배치한다.

### 3. 컴포넌트 — `src/components/dashboard/`
- `UploadForm` (Client): `.csv` 파일 선택 → `fetch("/api/analyze", { method: "POST", body: FormData })`.
  - 분석 중: 버튼 비활성화 + "분석 중입니다. 파일 크기에 따라 1~2분 걸릴 수 있어요."
  - 성공: `router.push(\`/dashboard/${uploadId}\`)`
  - 402 `free_limit_reached`: `UpgradePrompt` 표시. 그 외 오류(402 `monthly_limit_reached` 포함): 응답의 `message`를 표시.
- `UpgradePrompt`: "무료 분석을 모두 사용했습니다" + 구독 버튼. 버튼은 `<form action="/api/checkout" method="post">` (라우트는 step 9에서 만든다).
- `UploadList` (Client): 날짜, 파일명, 거래 수, 상태(분석 중/완료/실패), 상세 링크, 삭제 버튼. 삭제는 `confirm` 후 `DELETE /api/uploads/{id}` → `router.refresh()`. 삭제 확인 문구에 "삭제해도 사용 횟수는 돌아오지 않습니다"를 넣는다.
- 상세 화면용 (모두 Server Component로 충분하다. `"use client"`를 붙이지 마라):
  - `OverviewCards`: 총수입, 총지출, 순액, 기간 (UI_GUIDE "숫자 표시" 스타일)
  - `CategoryBars`: 카테고리별 지출 합계와 비중. 막대 너비 = `share * 100`%. 최대 카테고리만 emerald, 나머지 neutral (UI_GUIDE "막대")
  - `MonthlyBars`: 달마다 수입(#22c55e)·지출(#e5e5e5) 막대. 너비 = 값 / 표시 기간 최댓값 × 100%(최댓값 0이면 0%)
  - `RecurringList`: 정기결제 표(가맹점, 평균 금액, 횟수, 마지막 결제일). 없으면 "정기결제로 보이는 거래가 없습니다"
  - `AiSummaryCard`: headline, insights, savingTips. **React 텍스트로만 렌더링한다.**
- 막대 너비 계산은 표시 형식 변환이다. 금액·비중 자체는 `analyze()` 결과를 그대로 쓴다.
- 테스트: 문구·금액 형식·빈 상태 문구, 그리고 막대 `style.width` 값을 확인한다.

### 4. 상세 — `src/app/dashboard/[uploadId]/page.tsx` (Server Component)
- `getUser()`로 사용자를 확인한다. Next 15에서 `params`는 Promise다(`const { uploadId } = await params`).
- `getUploadDetail`로 업로드와 거래를 읽는다(사용자 세션, RLS). 없으면 `notFound()`.
- **숫자는 저장된 거래에서 `analyze()`로 다시 계산해 보여준다.** AI 요약만 `upload.summary`에서 읽는다. 숫자의 출처를 하나로 유지하기 위해서다.
- 상태가 `failed`면 실패 안내와 다시 업로드 링크를, `processing`이면 "분석 중" 안내를 보여준다.

### 5. 삭제 API — `src/app/api/uploads/[id]/route.ts`
- `DELETE`: `createServerSupabase()` → `getUser()`(없으면 401) → `softDeleteUpload(createAdminSupabase(), { uploadId: id, userId: user.id })` → false면 404, true면 204.
- 업로드 행은 지우지 않고 `deleted` 상태로 남긴다(사용 횟수 유지). 원본 파일·거래·요약은 지운다.
- `route.test.ts`로 401/404/204와, `softDeleteUpload`에 `getUser()`의 id가 넘어가는지 확인한다.

## Acceptance Criteria

```bash
npm run lint
npm run build
npm run test
```

## 검증 절차

1. 위 AC 커맨드를 실행한다.
2. 아키텍처 체크리스트를 확인한다:
   - ARCHITECTURE.md 디렉토리 구조를 따르는가? (`src/components/dashboard/`, `src/lib/format.ts`, `src/app/api/uploads/[id]/route.ts`)
   - ADR 기술 스택을 벗어나지 않았는가? (차트 라이브러리 없음)
   - CLAUDE.md CRITICAL 규칙을 위반하지 않았는가? (화면의 숫자는 lib에서 계산, 클라이언트에서 외부 API 직접 호출 없음, 삭제는 admin + `getUser()`의 id)
   - UI_GUIDE 안티패턴이 없는가? `grep -rnE "backdrop-blur|bg-clip-text|indigo|violet|purple|blur-3xl" src/` 결과가 비어 있어야 한다.
   - `grep -rn "dangerouslySetInnerHTML" src/` 결과가 비어 있어야 한다.
3. 결과에 따라 `phases/0-mvp/index.json`의 해당 step을 업데이트한다:
   - 성공 → `"status": "completed"`, `"summary": "산출물 한 줄 요약"`
   - 수정 3회 시도 후에도 실패 → `"status": "error"`, `"error_message": "구체적 에러 내용"`
   - 사용자 개입 필요 (API 키, 외부 인증, 수동 설정 등) → `"status": "blocked"`, `"blocked_reason": "구체적 사유"` 후 즉시 중단

## 금지사항

- 차트 라이브러리(Recharts 등)를 설치하지 마라. 이유: ADR-009. CSS 막대로 충분하다.
- `dangerouslySetInnerHTML`을 쓰거나 AI 요약을 마크다운→HTML로 변환하지 마라. 이유: Claude 출력은 사용자 CSV의 영향을 받으므로 XSS 통로가 된다.
- 클라이언트 컴포넌트에서 Supabase·Claude를 직접 호출해 데이터를 읽거나 분석하지 마라. 이유: CLAUDE.md CRITICAL 규칙. 데이터는 Server Component나 API 라우트를 거친다.
- 화면에 표시할 숫자를 컴포넌트 안에서 새로 계산하지 마라(표시 형식·막대 너비 변환은 제외). 이유: 숫자는 `src/lib/analysis` 한 곳에서 계산한다.
- 결제 로직을 만들지 마라. 이유: step 9의 범위다.
- 거래 전체 목록 표나 검색·필터 같은 요청받지 않은 기능을 추가하지 마라. 이유: MVP 범위.
- 기존 테스트를 깨뜨리지 마라
