# Step 5: auth-flow

## 읽어야 할 파일

먼저 아래 파일들을 읽고 프로젝트의 아키텍처와 설계 의도를 파악하라:

- `/docs/ARCHITECTURE.md` (인증 데이터 흐름)
- `/docs/UI_GUIDE.md`
- `/src/services/supabase/server.ts`, `/src/services/supabase/browser.ts` (step 4 산출물)
- `/src/app/layout.tsx`
- `/scripts/hooks/tdd-guard.sh`

이전 step에서 만들어진 코드를 꼼꼼히 읽고, 설계 의도를 이해한 뒤 작업하라.

## 작업

구글 OAuth와 이메일 매직링크 로그인, `/dashboard` 보호, 로그아웃을 만든다. Supabase Auth를 쓴다.

TDD 훅 규칙: 구현 파일마다 같은 폴더에 `<이름>.test.ts(x)`를 먼저 작성하라. `page.tsx`, `layout.tsx`는 예외지만 `route.ts`, `middleware.ts`, 컴포넌트는 테스트가 필요하다.

### 1. 리다이렉트 판단 — `src/lib/auth/redirect.ts` (순수 함수)
```ts
resolveAuthRedirect(pathname: string, isLoggedIn: boolean): string | null
// /dashboard 또는 /dashboard/* 이고 비로그인 → "/login"
// /login 이고 로그인 상태 → "/dashboard"
// 그 외 → null
```
로그인 후 목적지는 항상 `/dashboard`다. `next` 같은 리다이렉트 파라미터는 만들지 않는다(ADR-009). 보호 영역이 대시보드 하나라 필요 없고, 오픈 리다이렉트 위험도 생기지 않는다.

### 2. 미들웨어 — `src/middleware.ts`
- `@supabase/ssr`의 미들웨어 세션 갱신 패턴으로 쿠키를 갱신하고 `auth.getUser()`로 로그인 여부를 판단한다. `getSession()`을 인증 판단에 쓰지 마라(쿠키 값을 검증 없이 믿게 된다).
- 미들웨어는 화면 이동 편의용이다. 각 API 라우트와 서버 페이지는 미들웨어와 상관없이 스스로 `getUser()`로 인증을 확인한다.
- `resolveAuthRedirect` 결과가 있으면 리다이렉트한다.
- `matcher`는 `/dashboard/:path*`와 `/login`으로 제한한다(정적 파일·API 제외).

### 3. 로그인
- `src/app/login/page.tsx`: 제목, 짧은 설명, `LoginForm`.
- `src/components/auth/LoginForm.tsx` (Client Component)
  - "Google로 계속하기": `supabase.auth.signInWithOAuth({ provider: "google", options: { redirectTo: \`${origin}/auth/callback\` } })`
  - 이메일 입력 + "로그인 링크 받기": `supabase.auth.signInWithOtp({ email, options: { emailRedirectTo: \`${origin}/auth/callback\` } })`. 성공하면 "메일함에서 로그인 링크를 눌러 주세요"를 표시한다.
  - 오류는 한국어로 표시한다. 전송 중에는 버튼을 비활성화한다.
  - 테스트: `createBrowserSupabase`를 mock해 버튼별로 올바른 메서드와 인자가 호출되는지, 성공·오류 문구가 보이는지 확인한다.

### 4. 콜백·로그아웃
- `src/app/auth/callback/route.ts` (GET): `code`가 있으면 `exchangeCodeForSession(code)` 후 `/dashboard`로 리다이렉트. 실패하거나 code가 없으면 `/login?error=auth`로 리다이렉트.
- `src/app/auth/signout/route.ts` (POST): `auth.signOut()` 후 `/`로 303 리다이렉트.
- 각 route에 `route.test.ts`를 둔다(server 클라이언트 mock).

### 5. 임시 대시보드
- `src/app/dashboard/page.tsx`: 로그인한 사용자 이메일과 로그아웃 버튼(`<form action="/auth/signout" method="post">`)만 보여주는 임시 페이지. 실제 대시보드는 step 8에서 만든다.

스타일은 UI_GUIDE를 따른다(카드, 버튼, 입력 필드 클래스).

## Acceptance Criteria

```bash
npm run lint
npm run build
npm run test
```

## 검증 절차

1. 위 AC 커맨드를 실행한다.
2. 아키텍처 체크리스트를 확인한다:
   - ARCHITECTURE.md 디렉토리 구조를 따르는가? (`src/lib/auth/`, `src/app/auth/*`, `src/components/auth/`, `src/middleware.ts`)
   - ADR 기술 스택을 벗어나지 않았는가? (Supabase Auth)
   - CLAUDE.md CRITICAL 규칙을 위반하지 않았는가?
3. 결과에 따라 `phases/0-mvp/index.json`의 해당 step을 업데이트한다:
   - 성공 → `"status": "completed"`, `"summary": "산출물 한 줄 요약"`
   - 수정 3회 시도 후에도 실패 → `"status": "error"`, `"error_message": "구체적 에러 내용"`
   - 사용자 개입 필요 (API 키, 외부 인증, 수동 설정 등) → `"status": "blocked"`, `"blocked_reason": "구체적 사유"` 후 즉시 중단

## 금지사항

- 요청 파라미터(`next`, `redirect` 등)로 리다이렉트 목적지를 정하지 마라. 이유: 오픈 리다이렉트 취약점, ADR-009(목적지는 항상 `/dashboard`).
- 서버에서 `getSession()`으로 로그인 여부를 판단하지 마라. 이유: 검증되지 않은 쿠키 값을 믿게 된다. `getUser()`를 쓴다.
- 토큰을 localStorage에 직접 저장하거나 쿠키를 수동으로 조작하지 마라. 이유: `@supabase/ssr`가 쿠키 세션을 관리한다.
- 인증 흐름에서 service role(관리자) 클라이언트를 쓰지 마라. 이유: RLS를 우회한다.
- 카카오 등 다른 로그인 수단을 추가하지 마라. 이유: MVP 제외 사항.
- 실제 Supabase에 연결해 로그인을 시험하지 마라. 이유: 프로젝트와 키가 없다. 이것 때문에 blocked 처리하지 마라.
- 기존 테스트를 깨뜨리지 마라
