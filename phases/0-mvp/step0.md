# Step 0: project-setup

## 읽어야 할 파일

먼저 아래 파일들을 읽고 프로젝트의 아키텍처와 설계 의도를 파악하라:

- `/CLAUDE.md`
- `/docs/PRD.md`
- `/docs/ARCHITECTURE.md`
- `/docs/ADR.md`
- `/docs/UI_GUIDE.md`
- `/.gitignore`
- `/scripts/hooks/tdd-guard.sh` (Edit/Write 전에 실행되는 TDD 훅. `package.json`이 생기는 순간부터 동작한다)

이 저장소에는 아직 앱 코드가 없다. 하네스 문서와 스크립트만 있다.

## 작업

Next.js 앱의 뼈대와 테스트·린트 환경을 만든다. 기능은 만들지 않는다.

1. **Next.js 15 앱 구성** (저장소 루트에)
   - App Router, TypeScript strict, Tailwind CSS, ESLint, `src/` 디렉토리, import 별칭 `@/*` → `src/*`.
   - `next`는 15.x 중 15.2.3 이상으로 설치한다(`"next": "^15.2.3"`). 이유: 15.2.3 미만에는 미들웨어 인증 우회 취약점(CVE-2025-29927)이 있다.
   - 저장소 루트에는 이미 파일이 있다. `create-next-app`이 거부하면 임시 디렉토리에서 만든 뒤 필요한 파일만 옮기거나, 직접 구성하라. 방법은 재량이다.
2. **package.json 스크립트**
   - `dev`, `build`, `start`
   - `lint`: 비대화형으로 끝까지 실행되어야 한다. `next lint`가 대화형 설정을 요구하면 ESLint CLI(`eslint .`) + `eslint-config-next` flat config를 쓴다.
   - `test`: `vitest run`
3. **테스트 환경**
   - Vitest, `@testing-library/react`, `@testing-library/jest-dom`, `@testing-library/user-event`, jsdom.
   - `vitest.config.ts`: `@/` 별칭, 기본 environment `jsdom`, setup 파일에서 jest-dom matcher 등록. `src/lib/**` 테스트는 파일 상단 `// @vitest-environment node`로 node 환경에서 돌릴 수 있어야 한다.
   - 테스트 파일은 구현 파일과 같은 폴더에 `<이름>.test.ts(x)`로 둔다(TDD 훅 규칙).
4. **기본 화면**
   - `src/app/layout.tsx`: `<html lang="ko">`, body 배경 `#0a0a0a`, 기본 텍스트 `text-neutral-300`. 폰트는 시스템 폰트 스택이면 충분하다.
   - `src/app/page.tsx`: 서비스 이름 자리 제목 한 줄만 있는 임시 페이지. 랜딩은 step 6에서 만든다.
   - create-next-app 기본 예제 마크업, 이미지, 그라데이션 스타일은 지운다.
5. **상수 파일** — 테스트 먼저(`src/lib/config.test.ts`), 그다음 `src/lib/config.ts`:
   ```ts
   export const FREE_ANALYSIS_LIMIT = 3;          // 무료: 전체 기간 3회
   export const SUBSCRIBER_MONTHLY_LIMIT = 30;    // 구독자: 이번 달(달력 기준) 30회
   export const MAX_FILE_BYTES = 2 * 1024 * 1024;
   export const MAX_ROWS = 5000;
   export const CLAUDE_MODEL = "claude-opus-5-5";
   export const MONTHLY_PRICE_LABEL = "$4.99";
   ```
6. **환경변수 예시** `.env.example` (값은 비워 둔다):
   ```
   NEXT_PUBLIC_SITE_URL=http://localhost:3000
   NEXT_PUBLIC_SUPABASE_URL=
   NEXT_PUBLIC_SUPABASE_ANON_KEY=
   SUPABASE_SERVICE_ROLE_KEY=
   ANTHROPIC_API_KEY=
   POLAR_ACCESS_TOKEN=
   POLAR_WEBHOOK_SECRET=
   POLAR_PRODUCT_ID=
   POLAR_SERVER=sandbox
   ```
7. **.gitignore**: 기존 항목은 그대로 두고 `.env`, `.env*.local`, `.vercel`, `coverage/`를 추가한다. `.env.example`은 추적되어야 한다.

## Acceptance Criteria

```bash
npm install
npm run lint    # 에러 없음
npm run build   # 컴파일 에러 없음
npm run test    # 테스트 통과 (config.test.ts 포함)
```

## 검증 절차

1. 위 AC 커맨드를 실행한다.
2. 아키텍처 체크리스트를 확인한다:
   - ARCHITECTURE.md 디렉토리 구조를 따르는가? (`src/app`, `src/lib`)
   - ADR 기술 스택을 벗어나지 않았는가? (Next.js 15, TypeScript strict, Tailwind, Vitest)
   - CLAUDE.md CRITICAL 규칙을 위반하지 않았는가?
3. 결과에 따라 `phases/0-mvp/index.json`의 해당 step을 업데이트한다:
   - 성공 → `"status": "completed"`, `"summary": "산출물 한 줄 요약"` (설치한 주요 패키지 버전, lint 방식, vitest 설정 위치를 포함)
   - 수정 3회 시도 후에도 실패 → `"status": "error"`, `"error_message": "구체적 에러 내용"`
   - 사용자 개입 필요 (API 키, 외부 인증, 수동 설정 등) → `"status": "blocked"`, `"blocked_reason": "구체적 사유"` 후 즉시 중단

## 금지사항

- `CLAUDE.md`, `docs/`, `scripts/`, `phases/`, `.claude/`의 기존 파일을 지우거나 덮어쓰지 마라. 이유: 하네스 가드레일과 실행 스크립트다.
- Supabase, Anthropic, Polar 패키지를 지금 설치하지 마라. 이유: 각자 해당 step에서 설치한다.
- 랜딩·로그인·대시보드 화면을 만들지 마라. 이유: 이후 step의 범위다.
- `.env` 파일에 실제 값을 쓰거나 커밋하지 마라. 이유: 비밀값 유출.
- 기존 테스트를 깨뜨리지 마라
