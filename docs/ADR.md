# Architecture Decision Records

## 철학
MVP 속도를 우선하되, 금융 데이터의 정확성과 보안은 양보하지 않는다. 관리형 서비스로 운영 부담을 줄이고, 작동하는 최소 구현을 선택한다.

---

### ADR-001: Next.js App Router 풀스택 단일 앱
**결정**: 화면과 API(분석, 결제 웹훅)를 Next.js 15 App Router 하나로 만든다. 언어는 TypeScript strict.
**이유**: 서버가 하나라 배포·환경변수 관리가 단순하다. 하네스 템플릿과 TDD 훅이 TypeScript를 전제로 한다.
**트레이드오프**: pandas 같은 Python 데이터 도구를 쓰지 못한다. CSV 파싱·집계는 직접 구현한다.

### ADR-002: Supabase (Auth + Postgres + Storage)
**결정**: 로그인(구글, 이메일 매직링크), DB, 원본 CSV 저장을 Supabase 한 곳에서 처리한다. 서울 리전.
사용자 세션은 읽기 전용(RLS select 정책만)이고, 쓰기와 Storage 접근은 서버 라우트가 인증 확인 후 admin 클라이언트로 한다.
**이유**: 세 가지를 따로 연결할 필요가 없고, RLS로 사용자별 데이터 격리를 DB 수준에서 강제할 수 있다. 쓰기를 서버로 모으면 사용자가 REST로 업로드 상태를 바꾸거나 지워 사용 횟수를 되살리는 일을 막을 수 있고, 정책도 select 하나로 단순해진다.
**트레이드오프**: Supabase에 종속된다. 무료 플랜 한도를 넘으면 유료로 전환해야 한다. 쓰기에서는 RLS 보호가 없으므로, user_id를 반드시 `getUser()` 결과로만 채워야 한다.

### ADR-003: Polar 월 구독 (달러)
**결정**: 결제는 Polar(판매 대행, Merchant of Record)로 하고 가격은 달러($4.99/월)로 표시한다. 무료는 분석 3회, 구독자는 한 달(달력 기준)에 30회까지. 구독 관리는 Polar 고객 포털 링크로 한다.
**이유**: 세금·영수증 처리를 Polar가 대행하고, 국내 PG 계약 없이 시작할 수 있다. 분석 1회의 Claude 비용이 약 $0.1(추정)이라 월 30회면 비용이 구독료 안에 머문다.
**트레이드오프**: 원화 결제 지원이 확인되지 않았다. 한국 사용자는 해외결제가 되는 카드가 필요하고 해외결제 수수료가 붙을 수 있다.

### ADR-004: CSV 열 매핑은 Claude, 파싱은 코드
**결정**: CSV 헤더와 샘플 몇 줄만 Claude에 보내 날짜·금액·가맹점 열과 날짜 형식을 찾게 하고, 전체 행 파싱은 코드가 한다.
**이유**: 은행·카드사마다 다른 형식을 회사별 파서 없이 받을 수 있다. 전체 CSV를 보내지 않아 비용이 작고, 파싱 결과가 결정적이다.
**트레이드오프**: 매핑이 틀리면 분석 전체가 틀린다. 그래서 매핑 결과를 검증(필수 열 존재, 샘플 행 파싱 성공)한 뒤 진행한다.

### ADR-005: 숫자는 코드가 계산, Claude는 판단만
**결정**: 합계·월별 추이·정기결제 탐지는 순수 함수로 계산한다. Claude는 가맹점 카테고리 분류와 요약·제안 문장만 쓴다. 가맹점은 중복을 제거해 묶어서 보낸다.
**이유**: 금융 숫자에 LLM 산술 오류가 섞이면 안 된다. 고유 가맹점만 보내면 토큰 비용과 시간이 줄어든다.
**트레이드오프**: 정기결제 탐지가 규칙 기반이라, 간격이나 금액이 불규칙한 구독은 놓칠 수 있다.

### ADR-006: Claude API 사용 방식
**결정**: `@anthropic-ai/sdk`, 모델 `claude-opus-5-5`.
- 응답은 structured outputs로 받는다: `client.messages.parse` + `zodOutputFormat`(`@anthropic-ai/sdk/helpers/zod`). `parsed_output`이 null이면 오류로 처리한다.
- `output_config.effort`를 명시한다. 열 매핑·가맹점 분류는 `low`, 요약은 `medium`에서 시작하고 품질을 보고 조정한다.
- 응답마다 `stop_reason`을 확인하고 `"refusal"`을 처리한다.
- 서버 측 refusal fallback(`fallbacks: "default"`, beta `server-side-fallback-2026-07-01`, `client.beta.messages.*`)을 structured outputs와 함께 쓸 수 있으면 켠다. 함께 쓰는 방법은 설치된 SDK 타입으로 확인한다.
- `thinking`은 지정하지 않는다(이 모델은 항상 adaptive). assistant prefill과 `temperature`는 쓰지 않는다.
**이유**: 스키마가 보장된 응답으로 파싱 실패를 없앤다. effort를 명시해 비용과 지연을 조절한다.
**트레이드오프**: Opus 단가($4/$20 per MTok)가 작은 모델보다 높다. 분석 1회 비용은 구현 후 `usage`로 측정한다.

### ADR-007: Vercel 배포, 함수 리전 icn1
**결정**: Vercel에 배포하고 서버 함수 리전을 서울(icn1)로 둔다. 분석 API는 `maxDuration`을 설정하고, MVP에서는 동기 처리한다.
**이유**: Next.js 배포가 가장 간단하고, Supabase 서울 리전과 가까워 지연이 작다.
**트레이드오프**: 함수 실행 시간 제한 때문에 큰 파일은 처리할 수 없다. 그래서 파일 2MB·5,000행 한도를 둔다.

### ADR-008: 테스트는 Vitest + Testing Library, 외부 서비스는 mock
**결정**: 단위·컴포넌트 테스트는 Vitest와 Testing Library로 쓴다. Claude·Supabase·Polar는 래퍼에 클라이언트를 주입해 mock하고, 테스트에서 실제 API를 부르지 않는다.
**이유**: 키 없이 모든 step의 AC를 돌릴 수 있고, 테스트가 빠르고 결정적이다.
**트레이드오프**: 실제 연동 오류는 배포 후 end-to-end 확인에서만 드러난다.

### ADR-009: MVP 단순화 원칙과 감수한 위험
**결정**: 더 단순한 방법이 있으면 그것을 쓴다.
- 차트는 라이브러리 없이 HTML/CSS 막대로 그린다.
- 웹훅 중복은 별도 이벤트 테이블 대신 user_id 기준 upsert로 처리한다.
- AI 요약은 별도 테이블 대신 `uploads.summary`에 둔다.
- 로그인 후에는 항상 `/dashboard`로 보낸다.
- 보안 헤더는 기본 3개(X-Frame-Options, X-Content-Type-Options, Referrer-Policy)만 둔다.
**이유**: 프로토타입을 빨리 완성하고, 구성 요소를 줄여 버그가 날 곳을 줄인다.
**트레이드오프 (감수한 위험)**:
- 같은 순간 여러 번 업로드하면 쿼터를 1~2회 넘을 수 있다. 업로드 행을 분석 전에 만들어 틈을 줄였지만 락은 걸지 않았다.
- CSP가 없다.
- 분석 도중 실패하면 이미 쓴 Claude 비용은 횟수에 포함되지 않는다.
