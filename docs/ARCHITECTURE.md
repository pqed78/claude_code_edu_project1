# 아키텍처

## 디렉토리 구조
```
src/
├── app/
│   ├── page.tsx                  # 랜딩 페이지
│   ├── login/page.tsx            # 로그인 (구글 + 매직링크)
│   ├── auth/callback/route.ts    # Supabase OAuth/매직링크 콜백 → /dashboard
│   ├── auth/signout/route.ts     # 로그아웃
│   ├── dashboard/page.tsx        # 업로드 폼 + 업로드 목록 + 남은 횟수
│   ├── dashboard/[uploadId]/page.tsx  # 분석 상세
│   └── api/
│       ├── analyze/route.ts      # CSV 업로드 → 분석 → 저장
│       ├── uploads/[id]/route.ts # 업로드 삭제 (soft delete)
│       ├── checkout/route.ts     # Polar 결제 세션 생성
│       └── webhooks/polar/route.ts  # Polar 웹훅
├── components/                   # UI 컴포넌트 (landing/, dashboard/, auth/)
├── types/                        # 공용 타입 (Transaction, ColumnMapping, Category, AnalysisResult, AiSummary, DB 행 타입)
├── lib/
│   ├── csv/                      # 인코딩 판별, CSV 파싱, 금액·날짜 파싱, 정규화 (순수 함수)
│   ├── analysis/                 # 카테고리 합계, 월별 추이, 정기결제 탐지, 개요 (순수 함수)
│   ├── auth/redirect.ts          # 로그인 리다이렉트 판단 (순수 함수)
│   ├── quota.ts                  # 무료 3회·구독 월 30회 판단 (순수 함수)
│   ├── upload-validation.ts      # 업로드 파일 검증 (순수 함수)
│   ├── format.ts                 # 금액·월·비율 표시 형식 (순수 함수)
│   └── config.ts                 # 상수 (무료 횟수, 구독 월 상한, 파일 한도, 모델명 등)
├── services/
│   ├── claude/                   # Claude API 래퍼 (열 매핑, 가맹점 분류, 요약)
│   ├── supabase/                 # Supabase 클라이언트(서버·브라우저·admin) + 저장소(repo) 함수
│   ├── polar/                    # Polar API 래퍼 (checkout, 웹훅 검증·변환)
│   └── analysis/pipeline.ts      # 분석 파이프라인 조립: 디코딩 → 매핑 → 정규화 → 분류 → 집계 → 요약 (DB 접근 없음)
└── middleware.ts                 # /dashboard 보호, 세션 갱신
supabase/
└── migrations/                   # 테이블, RLS(읽기 정책), 비공개 버킷 SQL
```

## 패턴
- Server Components가 기본. 업로드 폼, 삭제 버튼, 로그인 폼처럼 상호작용이 필요한 곳만 Client Component로 만든다.
- 비즈니스 로직은 `src/lib/`의 순수 함수로 두고, 라우트 핸들러는 인증·입력 검증·조립만 한다.
- 외부 서비스 래퍼(`src/services/*`)는 클라이언트(Anthropic, Supabase, Polar)를 인자로 받는다. 테스트는 mock 클라이언트를 주입한다.
- Claude 응답은 structured outputs(zod 스키마)로 받아 타입이 보장된 객체만 다룬다.
- 차트는 라이브러리 없이 HTML/CSS 막대(너비 %)로 그린다.

## 읽기·쓰기 경로
- **읽기**: Server Component와 API 라우트가 사용자 세션 클라이언트(`createServerSupabase`)로 읽는다. RLS가 본인 행만 돌려준다.
- **쓰기**: API 라우트만 쓴다. `auth.getUser()`로 인증한 뒤 admin 클라이언트(`createAdminSupabase`)로 쓰고, user_id는 `getUser()` 결과의 id만 쓴다. 사용자는 Supabase REST로 직접 쓸 수 없다(쓰기 정책 없음). 이렇게 해서 사용 횟수를 조작할 수 없게 한다.
- **Storage**: 비공개 버킷 `statements`. 서버(admin)만 올리고 지운다. 사용자 정책은 없다.

## 데이터 흐름
```
[업로드·분석]
사용자 CSV 선택 → UploadForm(Client) → POST /api/analyze
  → 인증 확인(getUser) → 사용량 집계 + 구독 상태 → 쿼터 확인(lib/quota) → 파일 검증
  → uploads 행 생성(status 'processing', admin) ← 이 시점부터 사용 횟수에 포함
  → 원본 CSV를 Storage statements/{user_id}/{upload_id}.csv 에 저장(admin)
  → 인코딩 판별·CSV 파싱(lib/csv)
  → 헤더+샘플 → Claude: 열 매핑(services/claude)
  → 매핑으로 전체 행 정규화(lib/csv) → Transaction[]
  → 고유 가맹점 목록 → Claude: 카테고리 분류(services/claude)
  → 집계·월별 추이·정기결제 탐지(lib/analysis)  ← 숫자는 여기서만 계산
  → 집계 결과 → Claude: 요약·절약 제안(services/claude)
  → transactions 저장, uploads.summary·status 'done' 저장(admin) → 응답(upload_id) → /dashboard/{upload_id}
  (실패하면 status 'failed' — 사용 횟수에서 빠진다)

[삭제]
삭제 버튼 → DELETE /api/uploads/{id} → 인증 + 본인 업로드 확인
  → Storage 파일 삭제, transactions 삭제, summary 비우기, status 'deleted' (행은 남겨 사용 횟수 유지)

[결제]
가격 CTA → POST /api/checkout → Polar checkout URL → 결제
  → Polar 웹훅 → /api/webhooks/polar → 서명 검증 → subscriptions upsert(user_id 기준, admin)
  → 이후 쿼터 확인에서 구독자로 판단
구독 관리 → Polar 고객 포털 링크

[인증]
/login → 구글 OAuth 또는 매직링크 → /auth/callback → 세션 쿠키 → /dashboard
middleware: 세션 없으면 /dashboard/* → /login 리다이렉트
```

## 데이터 모델
| 테이블 | 주요 컬럼 |
|---|---|
| uploads | id, user_id, file_path, original_name, row_count, status(processing/done/failed/deleted), summary(jsonb, AI 요약), created_at |
| transactions | id, upload_id, user_id, date, merchant, amount, direction(income/expense), category |
| subscriptions | user_id(PK), status, polar_subscription_id, updated_at |

- 모든 테이블에 RLS를 켜고, 본인 행 select 정책만 둔다.
- 사용 횟수 = `status <> 'failed'`인 uploads 수. 무료는 전체 기간, 구독자는 이번 달(달력 기준).
- 정기결제 여부는 저장하지 않는다. 화면에서 `detectRecurring`으로 다시 계산한다.

## 상태 관리
- 서버 상태(업로드 목록, 분석 결과, 구독 상태)는 Server Components에서 Supabase로 읽는다.
- 클라이언트 상태(업로드 진행 중 여부, 에러 메시지)는 useState로 관리한다.
- 업로드·삭제 후에는 `router.refresh()`로 서버 데이터를 다시 읽는다. 전역 상태 라이브러리는 쓰지 않는다.
