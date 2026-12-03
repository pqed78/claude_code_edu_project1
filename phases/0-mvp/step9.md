# Step 9: polar-billing

## 읽어야 할 파일

먼저 아래 파일들을 읽고 프로젝트의 아키텍처와 설계 의도를 파악하라:

- `/docs/ARCHITECTURE.md` (결제 데이터 흐름)
- `/docs/ADR.md` (ADR-003)
- `/CLAUDE.md` (웹훅 CRITICAL 규칙)
- `/.env.example` (`POLAR_ACCESS_TOKEN`, `POLAR_WEBHOOK_SECRET`, `POLAR_PRODUCT_ID`, `POLAR_SERVER`)
- `/src/services/supabase/` (특히 `createAdminSupabase`, `recordWebhookEvent`, `upsertSubscription`, `getSubscription`)
- `/src/lib/quota.ts`, `/src/app/api/analyze/route.ts`
- `/src/components/landing/Pricing.tsx`, `/src/components/dashboard/UpgradePrompt.tsx`, `/src/app/dashboard/page.tsx`
- `/scripts/hooks/tdd-guard.sh`

이전 step에서 만들어진 코드를 꼼꼼히 읽고, 설계 의도를 이해한 뒤 작업하라.

## 작업

Polar 월 구독 결제(checkout), 구독 관리(고객 포털), 웹훅 처리를 만든다. 기본은 sandbox 환경이다.

TDD 훅 규칙: 구현 파일과 `route.ts`마다 같은 폴더에 `<이름>.test.ts`를 먼저 작성하라.

### 1. 패키지와 API 확인
- `npm install @polar-sh/sdk`
- Polar SDK의 정확한 메서드 이름·인자는 **설치된 패키지의 타입 정의와 공식 문서(https://polar.sh/docs)로 확인한 뒤** 쓴다. 기억이나 추측으로 메서드 이름을 쓰지 마라. 아래는 동작 요구사항이다.

### 2. 서비스 — `src/services/polar/`
```ts
createPolarClient(): Polar
// POLAR_ACCESS_TOKEN, server: POLAR_SERVER ("sandbox" | "production", 기본 "sandbox")

createCheckoutUrl(polar: Polar, input: {
  productId: string; userId: string; email: string; successUrl: string;
}): Promise<string>
// 구독 상품 checkout 세션을 만들고 URL을 반환. Supabase user id를 Polar 고객의 external id로 연결한다.

createPortalUrl(polar: Polar, input: { userId: string }): Promise<string>
// external id로 고객 포털(구독 관리) URL을 반환

verifyPolarWebhook(rawBody: string, headers: Headers, secret: string): unknown
// SDK가 제공하는 웹훅 검증 함수로 서명을 검증하고 이벤트 객체를 반환. 실패하면 WebhookSignatureError를 던진다.

mapSubscriptionEvent(event: unknown): SubscriptionRow | null
// subscription.created / updated / active / canceled / revoked 이벤트를 SubscriptionRow로 변환.
// user_id는 고객 external id에서 꺼낸다. 다른 이벤트나 external id가 없으면 null.
```
- `mapSubscriptionEvent`는 순수 함수로 만들고 이벤트 종류별로 테스트한다.

### 3. 라우트
- `src/app/api/checkout/route.ts` (POST)
  - 비로그인이면 `/login?next=/dashboard`로 303.
  - 이미 활성 구독이면 `/dashboard`로 303.
  - 아니면 `createCheckoutUrl(...)` 후 그 URL로 303. `successUrl`은 `${NEXT_PUBLIC_SITE_URL}/dashboard?checkout=success`.
- `src/app/api/portal/route.ts` (POST): 로그인 확인 후 `createPortalUrl` URL로 303.
- `src/app/api/webhooks/polar/route.ts` (POST)
  1. `await request.text()`로 **원문 본문**을 읽는다(JSON으로 먼저 파싱하지 마라 — 서명 검증이 깨진다).
  2. `verifyPolarWebhook` 실패 → 403.
  3. 멱등 키는 웹훅 메시지 id(Standard Webhooks `webhook-id` 헤더)다. `recordWebhookEvent(admin, id)`가 false면 이미 처리한 이벤트이므로 바로 200.
  4. `mapSubscriptionEvent` 결과가 있으면 `upsertSubscription(admin, row)`.
  5. 200.
  - `createAdminSupabase()`(service role)는 이 웹훅에서만 쓴다.
- 각 route에 `route.test.ts`: polar 서비스와 supabase를 mock해서 checkout 리다이렉트, 서명 실패 403, 중복 이벤트에서 upsert 미호출, 정상 이벤트에서 upsert 호출을 확인한다.

### 4. 화면 연결
- `Pricing`: 구독 CTA를 로그인 상태면 `<form action="/api/checkout" method="post">` 버튼, 비로그인이면 `/login?next=/dashboard` 링크로 바꾼다.
- `UpgradePrompt`: 이미 `/api/checkout` form이면 그대로 둔다.
- 대시보드: 구독 중이면 "구독 관리" 버튼(`POST /api/portal`)을 보여준다. `?checkout=success`면 "결제가 완료되었습니다. 구독 반영까지 잠시 걸릴 수 있어요."를 한 번 보여준다.
- `/api/analyze`의 쿼터 확인이 `getSubscription` 결과의 status를 쓰는지 확인한다(step 7에서 구현됨).

## Acceptance Criteria

```bash
npm run lint
npm run build
npm run test
```

## 검증 절차

1. 위 AC 커맨드를 실행한다.
2. 아키텍처 체크리스트를 확인한다:
   - ARCHITECTURE.md 디렉토리 구조를 따르는가? (`src/services/polar/`, `src/app/api/checkout|portal|webhooks/polar`)
   - ADR 기술 스택을 벗어나지 않았는가? (Polar)
   - CLAUDE.md CRITICAL 규칙을 위반하지 않았는가? (서명 검증 후 처리, 이벤트 id 멱등, service role은 서버 웹훅에서만)
3. 결과에 따라 `phases/0-mvp/index.json`의 해당 step을 업데이트한다:
   - 성공 → `"status": "completed"`, `"summary": "산출물 한 줄 요약"` (사용한 Polar SDK 메서드 이름 포함)
   - 수정 3회 시도 후에도 실패 → `"status": "error"`, `"error_message": "구체적 에러 내용"`
   - 사용자 개입 필요 (API 키, 외부 인증, 수동 설정 등) → `"status": "blocked"`, `"blocked_reason": "구체적 사유"` 후 즉시 중단

## 금지사항

- 웹훅 서명 검증을 직접 HMAC으로 구현하거나 건너뛰지 마라. 이유: SDK 검증 함수가 표준 방식을 처리한다. 검증 없이 처리하면 누구나 구독을 활성화할 수 있다.
- checkout 성공 리다이렉트(`?checkout=success`)만 보고 구독을 활성화하지 마라. 이유: URL은 위조할 수 있다. 구독 상태는 웹훅으로만 바꾼다.
- 카드 정보를 우리 서버로 받거나 저장하지 마라. 이유: 결제는 Polar checkout 페이지에서만 일어난다.
- 실제 Polar API를 호출해 시험하지 마라. 이유: 토큰이 없다. 이것 때문에 blocked 처리하지 마라.
- 기존 테스트를 깨뜨리지 마라
