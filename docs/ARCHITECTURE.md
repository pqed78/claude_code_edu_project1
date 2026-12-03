# 아키텍처

## 디렉토리 구조
```
src/
├── app/
│   ├── page.tsx                  # 랜딩 페이지
│   ├── login/page.tsx            # 로그인 (구글 + 매직링크)
│   ├── auth/callback/route.ts    # Supabase OAuth/매직링크 콜백
│   ├── auth/signout/route.ts     # 로그아웃
│   ├── dashboard/page.tsx        # 업로드 폼 + 업로드 목록
│   ├── dashboard/[uploadId]/page.tsx  # 분석 상세
│   └── api/
│       ├── analyze/route.ts      # CSV 업로드 → 분석 → 저장
│       ├── uploads/[id]/route.ts # 업로드 삭제
│       ├── checkout/route.ts     # Polar 결제 세션 생성
│       ├── portal/route.ts       # Polar 고객 포털(구독 관리)로 이동
│       └── webhooks/polar/route.ts  # Polar 웹훅
├── components/                   # UI 컴포넌트 (landing/, dashboard/, auth/)
├── types/                        # 공용 타입 (Transaction, ColumnMapping, Category, AnalysisResult, AiSummary, DB 행 타입)
├── lib/
│   ├── csv/                      # 인코딩 판별, CSV 파싱, 금액·날짜 파싱, 정규화 (순수 함수)
│   ├── analysis/                 # 카테고리 합계, 월별 추이, 정기결제 탐지, 개요 (순수 함수)
│   ├── auth/redirect.ts          # 로그인 리다이렉트 판단, 안전한 next 경로 (순수 함수)
│   ├── quota.ts                  # 무료 횟수·구독 여부로 분석 가능 여부 판단 (순수 함수)
│   ├── upload-validation.ts      # 업로드 파일 검증 (순수 함수)
│   ├── format.ts                 # 금액·월 표시 형식 (순수 함수)
│   ├── env.ts                    # 서버 환경변수 검증 (호출 시점에 검사)
│   └── config.ts                 # 상수 (무료 횟수, 파일 한도, 모델명 등)
├── services/
│   ├── claude/                   # Claude API 래퍼 (열 매핑, 가맹점 분류, 요약)
│   ├── supabase/                 # Supabase 클라이언트(서버·브라우저·관리자) + 저장소(repo) 함수
│   ├── polar/                    # Polar API 래퍼 (checkout, 고객 포털, 웹훅 검증·변환)
│   └── analysis/pipeline.ts      # 분석 파이프라인 조립: 디코딩 → 매핑 → 정규화 → 분류 → 집계 → 요약 (DB 접근 없음)
└── middleware.ts                 # /dashboard 보호, 세션 갱신
supabase/
└── migrations/                   # 테이블, RLS, 스토리지 정책 SQL
```

## 패턴
- Server Components가 기본. 업로드 폼, 차트처럼 상호작용이 필요한 곳만 Client Component로 만든다.
- 비즈니스 로직은 `src/lib/`의 순수 함수로 두고, 라우트 핸들러는 인증·입력 검증·조립만 한다.
- 외부 서비스 래퍼(`src/services/*`)는 클라이언트(Anthropic, Supabase, Polar)를 인자로 받는다. 테스트는 mock 클라이언트를 주입한다.
- Claude 응답은 structured outputs(zod 스키마)로 받아 타입이 보장된 객체만 다룬다.

## 데이터 흐름
```
[업로드·분석]
사용자 CSV 선택 → UploadForm(Client) → POST /api/analyze
  → 인증 확인(Supabase) → 쿼터 확인(lib/quota) → 파일 검증(크기·행 수)
  → 원본 CSV를 Storage statements/{user_id}/{upload_id}.csv 에 저장
  → 인코딩 판별·CSV 파싱(lib/csv)
  → 헤더+샘플 → Claude: 열 매핑(services/claude)
  → 매핑으로 전체 행 정규화(lib/csv) → Transaction[]
  → 고유 가맹점 목록 → Claude: 카테고리 분류(services/claude)
  → 집계·월별 추이·정기결제 탐지(lib/analysis)  ← 숫자는 여기서만 계산
  → 집계 결과 → Claude: 요약·절약 제안(services/claude)
  → uploads / transactions / analyses 저장 → 응답(upload_id) → /dashboard/{upload_id}

[결제]
가격 CTA → POST /api/checkout → Polar checkout URL → 결제
  → Polar 웹훅 → /api/webhooks/polar → 서명 검증 → webhook_events로 멱등 처리
  → subscriptions 갱신 → 이후 쿼터 확인에서 구독자로 판단

[인증]
/login → 구글 OAuth 또는 매직링크 → /auth/callback → 세션 쿠키 → /dashboard
middleware: 세션 없으면 /dashboard/* → /login 리다이렉트
```

## 데이터 모델
| 테이블 | 주요 컬럼 |
|---|---|
| uploads | id, user_id, file_path, original_name, row_count, status, created_at |
| transactions | id, upload_id, user_id, date, merchant, amount, direction(income/expense), category, is_recurring |
| analyses | upload_id, user_id, summary(jsonb), created_at |
| subscriptions | user_id, polar_customer_id, polar_subscription_id, status, current_period_end |
| webhook_events | id(Polar 이벤트 id, PK), processed_at |

모든 사용자 테이블에 RLS(`user_id = auth.uid()`)를 건다. webhook_events와 subscriptions 쓰기는 서버(service role)만 한다.

## 상태 관리
- 서버 상태(업로드 목록, 분석 결과, 구독 상태)는 Server Components에서 Supabase로 읽는다.
- 클라이언트 상태(업로드 진행 중 여부, 에러 메시지)는 useState로 관리한다.
- 업로드·삭제·결제 후에는 `router.refresh()`로 서버 데이터를 다시 읽는다. 전역 상태 라이브러리는 쓰지 않는다.
