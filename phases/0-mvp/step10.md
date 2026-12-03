# Step 10: deploy-config

## 읽어야 할 파일

먼저 아래 파일들을 읽고 프로젝트의 아키텍처와 설계 의도를 파악하라:

- `/docs/ADR.md` (ADR-002, ADR-003, ADR-007)
- `/docs/ARCHITECTURE.md`
- `/.env.example`
- `/supabase/migrations/0001_init.sql`
- `/src/app/api/analyze/route.ts`, `/src/app/api/webhooks/polar/route.ts`, `/src/app/auth/callback/route.ts`
- `/src/services/` (환경변수를 읽는 곳 전부)
- `/package.json`
- `/scripts/hooks/tdd-guard.sh`

이전 step에서 만들어진 코드를 꼼꼼히 읽고, 설계 의도를 이해한 뒤 작업하라.

## 작업

Vercel 배포 설정과 배포 문서를 만든다. 실제 배포는 하지 않는다(사용자가 한다).

TDD 훅 규칙: 구현 파일마다 같은 폴더에 `<이름>.test.ts`를 먼저 작성하라.

### 1. 환경변수 검증 — `src/lib/env.ts`
```ts
getServerEnv(): {
  supabaseUrl: string; supabaseAnonKey: string; supabaseServiceRoleKey: string;
  polarAccessToken: string; polarWebhookSecret: string; polarProductId: string;
  polarServer: "sandbox" | "production"; siteUrl: string;
}
// 호출 시점에 검사한다. 빠진 변수가 있으면 빠진 이름을 모두 나열한 Error를 던진다.
// ANTHROPIC_API_KEY는 여기서 검사하지 않는다(SDK가 자격증명을 직접 찾는다).
```
- 모듈 최상위에서 검사하지 마라. **환경변수 없이 `npm run build`가 통과해야 한다.**
- 서비스 코드에서 `process.env`를 흩어서 읽던 곳 중 서버 비밀값(service role, Polar)은 `getServerEnv()`를 쓰도록 바꾸고, 기존 테스트가 계속 통과하게 한다.

### 2. Vercel 설정 — `vercel.json`
```json
{ "regions": ["icn1"] }
```
`/api/analyze`의 `maxDuration = 300`이 유지되는지 확인한다.

### 3. README.md (저장소 루트, 한국어)
다음 순서로 쓴다. 명령과 화면 메뉴 이름은 구체적으로 적는다.
1. 서비스 소개 (2~3줄)와 기술 스택
2. 로컬 개발
   - `npm install`, `.env.example`을 `.env.local`로 복사해 값 채우기, `npm run dev`
   - Claude 자격증명: `ant auth login`(Claude Console 계정 브라우저 로그인, 키 없이 SDK가 자동으로 읽음) 또는 `ANTHROPIC_API_KEY` 설정
3. Supabase 설정
   - 서울 리전으로 프로젝트 생성
   - `supabase/migrations/0001_init.sql`을 SQL Editor에서 실행(또는 Supabase CLI `supabase db push`)
   - Authentication → Providers에서 Google 활성화(Google Cloud OAuth 클라이언트 필요), Email 매직링크 활성화
   - Redirect URLs에 `http://localhost:3000/auth/callback`과 `https://<배포 도메인>/auth/callback` 추가
4. Polar 설정 (sandbox 먼저)
   - 월 구독 상품 생성(가격 $4.99) → product id를 `POLAR_PRODUCT_ID`에
   - Access token 발급 → `POLAR_ACCESS_TOKEN`
   - 웹훅 엔드포인트 `https://<배포 도메인>/api/webhooks/polar`, 구독 관련 이벤트 선택, secret → `POLAR_WEBHOOK_SECRET`
   - 실서비스 전환 시 `POLAR_SERVER=production`과 production 토큰·상품·웹훅으로 교체
5. Vercel 배포
   - GitHub 저장소 연결, 환경변수 전부 등록(`ANTHROPIC_API_KEY` 포함 — 배포 환경에서는 API 키가 필요하다), 배포
   - `NEXT_PUBLIC_SITE_URL`을 배포 도메인으로 설정
6. 배포 후 점검 체크리스트
   - 랜딩 → 로그인(구글, 매직링크) → 대시보드
   - 합성 카드명세서 CSV(EUC-KR) 업로드 → 4가지 분석 표시
   - 무료 3회 소진 → 402 안내 → sandbox 결제 → 웹훅 반영 → 추가 분석 가능
   - 다른 계정으로 로그인해 남의 업로드가 보이지 않는지(RLS)
   - 업로드 삭제 시 Storage 파일까지 지워지는지
7. 하네스 사용법: `python3 scripts/execute.py <phase>` 한 줄 안내

## Acceptance Criteria

```bash
npm run lint
npm run test
env -i PATH="$PATH" HOME="$HOME" npm run build   # 환경변수 없이 빌드 통과
test -f vercel.json && test -f README.md
! grep -rn "NEXT_PUBLIC_SUPABASE_SERVICE\|NEXT_PUBLIC_POLAR\|NEXT_PUBLIC_ANTHROPIC" src/ .env.example
```

## 검증 절차

1. 위 AC 커맨드를 실행한다.
2. 아키텍처 체크리스트를 확인한다:
   - ARCHITECTURE.md 디렉토리 구조를 따르는가? (`src/lib/env.ts`)
   - ADR 기술 스택을 벗어나지 않았는가? (Vercel icn1)
   - CLAUDE.md CRITICAL 규칙을 위반하지 않았는가? (비밀값에 `NEXT_PUBLIC_` 없음)
3. 결과에 따라 `phases/0-mvp/index.json`의 해당 step을 업데이트한다:
   - 성공 → `"status": "completed"`, `"summary": "산출물 한 줄 요약"`
   - 수정 3회 시도 후에도 실패 → `"status": "error"`, `"error_message": "구체적 에러 내용"`
   - 사용자 개입 필요 (API 키, 외부 인증, 수동 설정 등) → `"status": "blocked"`, `"blocked_reason": "구체적 사유"` 후 즉시 중단

## 금지사항

- `vercel deploy`, `vercel link`, `supabase db push` 등 실제 배포·원격 연결 명령을 실행하지 마라. 이유: 계정과 키가 없고, 배포는 사용자가 한다. 이것 때문에 blocked 처리하지 마라.
- 실제 키나 도메인 값을 파일에 쓰지 마라. 이유: 비밀값 유출. README에는 `<배포 도메인>` 같은 자리표시를 쓴다.
- 빌드 시점에 환경변수를 요구하는 코드를 넣지 마라. 이유: CI와 이 step의 AC가 키 없이 빌드한다.
- 기존 테스트를 깨뜨리지 마라
