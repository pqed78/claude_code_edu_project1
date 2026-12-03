# 프로젝트: claude_code_edu_project1 (CSV 지출 분석 SaaS)

한국 개인 사용자가 은행·카드사 CSV를 올리면 Claude API로 거래를 분석해 대시보드로 보여주는 SaaS의 MVP.

## 기술 스택
- Next.js 15 (App Router) — 화면과 API를 한 앱에서 처리
- TypeScript strict mode
- Tailwind CSS
- Supabase (Auth + Postgres + Storage) — `@supabase/ssr`, `@supabase/supabase-js`
- Claude API — `@anthropic-ai/sdk`, 모델 `claude-opus-5-5`
- Polar (월 구독 결제, 달러)
- Vitest + Testing Library (테스트). 차트는 라이브러리 없이 HTML/CSS 막대로 그린다
- 배포: Vercel (함수 리전 icn1)

## 아키텍처 규칙
- CRITICAL: 금액 합계·월별 추이·정기결제 탐지 같은 숫자는 반드시 `src/lib/` 순수 함수로 계산할 것. Claude에게 산술을 맡기지 말 것. Claude는 열 매핑, 가맹점 카테고리 분류, 요약·제안 문장만 담당한다.
- CRITICAL: Claude API 호출은 `src/services/claude/` 안에서만, 서버에서만 할 것. 클라이언트 컴포넌트에서 외부 API(Claude, Polar, Supabase service role)를 직접 호출하지 말 것. API 키는 서버 환경변수로만 다룬다.
- CRITICAL: 모든 테이블에 RLS를 켜고, 사용자에게는 본인 행(`user_id = auth.uid()`) select 정책만 둔다. 사용자 세션은 읽기 전용이다. 쓰기(insert/update/delete)와 Storage 접근은 서버 라우트에서 `auth.getUser()`로 인증한 뒤 admin(service role) 클라이언트로 하고, user_id는 반드시 `getUser()` 결과의 id만 쓴다(요청 본문의 값을 쓰지 않는다). service role 키에는 `NEXT_PUBLIC_` 접두사를 붙이지 않는다.
- CRITICAL: Polar 웹훅은 서명을 검증한 뒤에만 처리한다. subscriptions는 user_id 기준 upsert로 갱신해, 같은 이벤트가 여러 번 와도 결과가 같게 한다.
- 서버에서 로그인 여부는 `auth.getUser()`로 판단한다. `getSession()`을 인증 판단에 쓰지 않는다. 각 API 라우트가 직접 인증을 확인한다(미들웨어만 믿지 않는다).
- MVP다. 요청받지 않은 기능, 라이브러리, 추상화를 추가하지 않는다. 더 단순한 방법이 있으면 그것을 쓴다.
- 외부 서비스 래퍼(`src/services/*`)는 클라이언트를 인자로 주입받아 테스트에서 mock할 수 있게 만든다. 테스트에서 실제 외부 API를 호출하지 않는다.
- 컴포넌트는 `src/components/`, 공용 타입은 `src/types/`, 순수 로직은 `src/lib/`, 외부 API 래퍼는 `src/services/`에 둔다.
- 화면 문구는 한국어로 쓴다.

## 개발 프로세스
- CRITICAL: 새 기능 구현 시 반드시 테스트를 먼저 작성하고, 테스트가 통과하는 구현을 작성할 것 (TDD). `scripts/hooks/tdd-guard.sh` 훅이 테스트 파일 없는 구현 파일 작성을 막는다.
- 커밋 메시지는 conventional commits 형식을 따를 것 (feat:, fix:, docs:, refactor:)

## 명령어
npm run dev      # 개발 서버
npm run build    # 프로덕션 빌드
npm run lint     # ESLint
npm run test     # 테스트 (vitest run)
