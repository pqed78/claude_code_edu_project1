# Step 4: supabase-schema

## 읽어야 할 파일

먼저 아래 파일들을 읽고 프로젝트의 아키텍처와 설계 의도를 파악하라:

- `/CLAUDE.md` (RLS·쓰기 경로 CRITICAL 규칙)
- `/docs/ARCHITECTURE.md` (읽기·쓰기 경로, 데이터 모델 표)
- `/docs/ADR.md` (특히 ADR-002, ADR-009)
- `/src/types/transaction.ts`, `/src/types/category.ts`, `/src/types/analysis.ts`
- `/.env.example`
- `/scripts/hooks/tdd-guard.sh`

이전 step에서 만들어진 코드를 꼼꼼히 읽고, 설계 의도를 이해한 뒤 작업하라.

## 작업

DB 스키마 SQL과 Supabase 클라이언트·저장소 함수를 만든다. 실제 Supabase 프로젝트는 아직 없다. SQL은 파일로만 만들고(사용자가 나중에 적용), 코드는 mock 클라이언트로 테스트한다.

**핵심 원칙: 사용자 세션은 읽기 전용이다.** 사용자에게는 select 정책만 준다. 쓰기와 Storage 접근은 서버 라우트가 admin 클라이언트로만 한다. 그래야 사용자가 Supabase REST로 업로드 상태를 바꾸거나 지워 사용 횟수를 되살릴 수 없다.

TDD 훅 규칙: `src/` 아래 구현 파일마다 같은 폴더에 `<이름>.test.ts`를 먼저 작성하라. `src/types/`와 `.sql`은 예외다.

### 1. 패키지
`npm install @supabase/supabase-js @supabase/ssr` (`server-only`는 step 3에서 설치했다)

### 2. 마이그레이션 — `supabase/migrations/0001_init.sql`
- 테이블 (ARCHITECTURE.md 데이터 모델 표 기준)
  - `uploads`: `id uuid pk default gen_random_uuid()`, `user_id uuid not null references auth.users(id) on delete cascade`, `file_path text`, `original_name text not null`, `row_count int`, `status text not null check (status in ('processing','done','failed','deleted'))`, `summary jsonb`, `created_at timestamptz not null default now()`
  - `transactions`: `id bigint generated always as identity pk`, `upload_id uuid not null references uploads(id) on delete cascade`, `user_id uuid not null`, `date date not null`, `merchant text not null`, `amount bigint not null`, `direction text not null check (direction in ('income','expense'))`, `category text not null`
  - `subscriptions`: `user_id uuid pk references auth.users(id) on delete cascade`, `status text not null`, `polar_subscription_id text`, `updated_at timestamptz not null default now()`
- 인덱스: `uploads(user_id, created_at desc)`, `transactions(upload_id)`
- **RLS: 세 테이블 모두 `enable row level security`**
  - 각 테이블에 select 정책 하나만: `using (user_id = auth.uid())`
  - insert/update/delete 정책은 만들지 않는다. 쓰기는 service role(admin)만 한다.
- Storage: 비공개 버킷 `statements`만 만든다. `storage.objects` 정책은 만들지 않는다(서버 admin만 접근).
  ```sql
  insert into storage.buckets (id, name, public) values ('statements', 'statements', false) on conflict do nothing;
  ```

### 3. DB 행 타입 — `src/types/db.ts`
위 테이블에 맞는 `UploadRow`(`summary: AiSummary | null`), `TransactionRow`, `SubscriptionRow`를 직접 작성한다. Supabase CLI 타입 생성은 쓰지 않는다(프로젝트가 아직 없음).

### 4. 클라이언트 — `src/services/supabase/`
```ts
createServerSupabase(): Promise<SupabaseClient>   // server.ts — @supabase/ssr createServerClient + next/headers cookies() (Next 15에서는 await cookies())
createBrowserSupabase(): SupabaseClient           // browser.ts — @supabase/ssr createBrowserClient, NEXT_PUBLIC_ 키만 사용
createAdminSupabase(): SupabaseClient             // admin.ts — 파일 첫 줄 import "server-only". SUPABASE_SERVICE_ROLE_KEY, auth: { persistSession: false }
```
테스트는 `@supabase/ssr`·`@supabase/supabase-js`·`next/headers`를 `vi.mock`해서 올바른 URL·키로 생성하는지만 확인한다.

### 5. 저장소 함수 — `src/services/supabase/` (파일 분리는 재량)
모두 `SupabaseClient`를 첫 인자로 받는다.
```ts
// 읽기 — 사용자 세션 클라이언트(createServerSupabase)로 호출. RLS가 본인 행만 돌려준다
countUsage(db, userId, since: string | null): Promise<number>
  // status <> 'failed'인 uploads 수. since(ISO 문자열)가 있으면 created_at >= since만 센다
listUploads(db, userId): Promise<UploadRow[]>                      // status <> 'deleted', 최신순
getUploadDetail(db, uploadId): Promise<{ upload: UploadRow; transactions: TransactionRow[] } | null>
  // status <> 'deleted'. 없으면 null
getSubscription(db, userId): Promise<SubscriptionRow | null>

// 쓰기 — admin 클라이언트(createAdminSupabase)로 호출.
// userId는 호출하는 라우트가 auth.getUser()로 얻은 값만 넘긴다(요청 본문 값 금지)
createUpload(admin, { userId, originalName }): Promise<{ id: string }>  // status 'processing'
uploadRawCsv(admin, { userId, uploadId, bytes }): Promise<string>       // statements 버킷 {userId}/{uploadId}.csv, 경로 반환
completeUpload(admin, { uploadId, filePath, rowCount, summary }): Promise<void> // status 'done', summary 저장
failUpload(admin, uploadId): Promise<void>                              // status 'failed'
saveTransactions(admin, { uploadId, userId, transactions }): Promise<void>  // 1000행씩 나눠 insert
softDeleteUpload(admin, { uploadId, userId }): Promise<boolean>
  // id와 user_id가 모두 일치하는 행만 대상(admin은 RLS를 우회하므로 user_id 조건 필수).
  // 대상이 없으면 false. 있으면 Storage 파일 삭제 → transactions 삭제 → summary·file_path를 null로, status 'deleted' → true
  // 행을 남기는 이유: 삭제해도 사용 횟수가 되살아나지 않게 하려고
upsertSubscription(admin, { userId, status, polarSubscriptionId }): Promise<void>
  // onConflict: "user_id". 같은 이벤트가 여러 번 와도 결과가 같다
```
- Supabase 응답의 `error`가 있으면 `Error`로 던진다.
- 테스트는 체이닝 가능한 mock(`from().select().eq()...`)으로 호출 인자와 오류 처리를 확인한다. 특히 `softDeleteUpload`가 `user_id` 조건을 거는지, 대상이 없을 때 false인지 확인한다.

## Acceptance Criteria

```bash
npm run lint
npm run build
npm run test
test -f supabase/migrations/0001_init.sql
grep -c "enable row level security" supabase/migrations/0001_init.sql   # 3 이상
grep -ciE "for (insert|update|delete|all)" supabase/migrations/0001_init.sql   # 0이어야 한다 (쓰기 정책 없음)
```

## 검증 절차

1. 위 AC 커맨드를 실행한다.
2. 아키텍처 체크리스트를 확인한다:
   - ARCHITECTURE.md 디렉토리 구조와 데이터 모델을 따르는가?
   - ADR 기술 스택을 벗어나지 않았는가? (`@supabase/ssr`, `@supabase/supabase-js`)
   - CLAUDE.md CRITICAL 규칙을 위반하지 않았는가? (모든 테이블 RLS + select 정책만, service role 키에 `NEXT_PUBLIC_` 없음)
3. 결과에 따라 `phases/0-mvp/index.json`의 해당 step을 업데이트한다:
   - 성공 → `"status": "completed"`, `"summary": "산출물 한 줄 요약"` (클라이언트·저장소 함수 이름과 파일 경로 포함)
   - 수정 3회 시도 후에도 실패 → `"status": "error"`, `"error_message": "구체적 에러 내용"`
   - 사용자 개입 필요 (API 키, 외부 인증, 수동 설정 등) → `"status": "blocked"`, `"blocked_reason": "구체적 사유"` 후 즉시 중단

## 금지사항

- SQL을 실제 DB에 적용하거나 Supabase CLI로 원격 프로젝트에 연결하지 마라. 이유: 프로젝트가 아직 없고, 적용은 사용자가 한다. 이것 때문에 blocked 처리하지 마라.
- service role 키를 `NEXT_PUBLIC_` 변수로 만들거나 브라우저 클라이언트에서 쓰지 마라. 이유: 모든 RLS를 우회하는 키다.
- 어떤 테이블도 RLS 없이 두지 마라. 사용자용 insert/update/delete 정책을 만들지 마라. 이유: 금융 데이터 노출과 사용 횟수 조작을 막는다.
- Storage 버킷을 public으로 만들지 마라. 이유: 원본 CSV는 민감 데이터다.
- 이벤트 기록 테이블, 분석 결과 별도 테이블처럼 데이터 모델 표에 없는 테이블을 추가하지 마라. 이유: ADR-009(MVP 단순화).
- 기존 테스트를 깨뜨리지 마라
