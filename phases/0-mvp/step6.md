# Step 6: landing-page

## 읽어야 할 파일

먼저 아래 파일들을 읽고 프로젝트의 아키텍처와 설계 의도를 파악하라:

- `/docs/PRD.md` (핵심 기능, 디자인)
- `/docs/UI_GUIDE.md` (색상, 컴포넌트, 레이아웃, 안티패턴 — 반드시 지킬 것)
- `/docs/ARCHITECTURE.md`
- `/src/lib/config.ts` (`FREE_ANALYSIS_LIMIT`, `SUBSCRIBER_MONTHLY_LIMIT`, `MONTHLY_PRICE_LABEL`)
- `/src/services/supabase/server.ts`
- `/src/app/page.tsx`, `/src/app/layout.tsx`
- `/scripts/hooks/tdd-guard.sh`

이전 step에서 만들어진 코드를 꼼꼼히 읽고, 설계 의도를 이해한 뒤 작업하라.

## 작업

다크 미니멀 랜딩 페이지를 만든다. 문구는 한국어다.

TDD 훅 규칙: 컴포넌트마다 같은 폴더에 `<이름>.test.tsx`를 먼저 작성하라. `page.tsx`는 예외다.

### 1. 페이지 — `src/app/page.tsx` (Server Component)
- `createServerSupabase()`로 `auth.getUser()`를 호출해 로그인 여부를 확인한다.
  - 로그인 상태: CTA 문구 "대시보드로 가기", 링크 `/dashboard`
  - 비로그인: CTA 문구 "무료로 분석해 보기", 링크 `/login`
- 아래 섹션을 순서대로 조립한다. 각 섹션은 `ctaHref`, `ctaLabel` 같은 props만 받는 표현 컴포넌트로 만든다.

### 2. 컴포넌트 — `src/components/landing/`
- `Hero`: 한 줄 가치 제안(예: "카드 명세서 CSV를 올리면, 돈이 어디로 가는지 바로 보여 드립니다"), 보조 설명 1~2줄, CTA 버튼. 좌측 정렬.
- `Features`: 분석 4가지(카테고리별 지출, 월별 추이, 정기결제·구독 찾기, AI 요약과 절약 제안)를 짧은 설명과 함께.
- `HowItWorks`: 3단계(은행·카드사 사이트에서 CSV 내려받기 → 업로드 → 결과 확인).
- `Pricing` (`id="pricing"`): 무료(분석 `FREE_ANALYSIS_LIMIT`회)와 월 구독(`MONTHLY_PRICE_LABEL`/월, 한 달에 분석 `SUBSCRIBER_MONTHLY_LIMIT`회) 두 칸. "무제한"이라고 쓰지 마라. 구독은 달러 결제이며 해외결제 가능한 카드가 필요하다고 작게 적는다. 이 step에서 구독 CTA는 로그인 여부에 따라 `/login` 또는 `/dashboard`로 보낸다(실제 결제 연결은 step 9).
- `PrivacyNote`: 데이터 처리를 사실대로 안내한다 — 원본 CSV와 분석 결과를 계정에 저장하고 본인만 볼 수 있으며, 언제든 삭제할 수 있다. 분석을 위해 거래 정보 일부가 Claude API로 전송된다.
- `Footer`: 서비스 이름, 저작권 한 줄.
- 테스트: 주요 문구가 렌더링되는지, CTA의 `href`가 props대로인지, 가격·무료 횟수·구독 월 횟수가 config 값과 일치하는지 확인한다.

### 3. 스타일
- UI_GUIDE의 값만 쓴다: 페이지 `#0a0a0a`, 카드 `#141414` + `border-neutral-800`, Primary 버튼 emerald, `max-w-5xl`, 좌측 정렬, 섹션 간 `space-y-10` 이상.
- 애니메이션은 fade-in만 허용한다.

## Acceptance Criteria

```bash
npm run lint
npm run build
npm run test
```

## 검증 절차

1. 위 AC 커맨드를 실행한다.
2. 아키텍처 체크리스트를 확인한다:
   - ARCHITECTURE.md 디렉토리 구조를 따르는가? (`src/components/landing/`)
   - ADR 기술 스택을 벗어나지 않았는가?
   - CLAUDE.md CRITICAL 규칙을 위반하지 않았는가?
   - UI_GUIDE 안티패턴(blur, gradient-text, 글로우, 보라/인디고, gradient orb, "Powered by AI" 배지)이 하나도 없는가? `grep -rnE "backdrop-blur|bg-clip-text|indigo|violet|purple|blur-3xl" src/` 결과가 비어 있어야 한다.
3. 결과에 따라 `phases/0-mvp/index.json`의 해당 step을 업데이트한다:
   - 성공 → `"status": "completed"`, `"summary": "산출물 한 줄 요약"`
   - 수정 3회 시도 후에도 실패 → `"status": "error"`, `"error_message": "구체적 에러 내용"`
   - 사용자 개입 필요 (API 키, 외부 인증, 수동 설정 등) → `"status": "blocked"`, `"blocked_reason": "구체적 사유"` 후 즉시 중단

## 금지사항

- 가짜 후기, 가짜 사용자 수, 실존 기업·은행 로고나 제휴 표시를 넣지 마라. 이유: 허위 표시이고 상표 문제가 생긴다.
- "은행 수준 보안", "100% 안전" 같은 검증되지 않은 보안 문구를 쓰지 마라. 이유: 사실이 아닌 보장이다.
- UI_GUIDE 안티패턴 표의 스타일을 쓰지 마라. 이유: 디자인 원칙 위반.
- 결제 연동 코드를 만들지 마라. 이유: step 9의 범위다.
- 기존 테스트를 깨뜨리지 마라
