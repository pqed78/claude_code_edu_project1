# Step 4: supabase-schema

## 읽어야 할 파일

먼저 아래 파일들을 읽고 프로젝트의 아키텍처와 설계 의도를 파악하라:

- `/docs/ARCHITECTURE.md` (데이터 모델 표)
- `/docs/ADR.md` (특히 ADR-002)
- `/src/types/transaction.ts`, `/src/types/category.ts`, `/src/types/analysis.ts`
- `/.env.example`
- `/scripts/hooks/tdd-guard.sh`

이전 step에서 만들어진 코드를 꼼꼼히 읽고, 설계 의도를 이해한 뒤 작업하라.

## 작업

DB 스키마 SQL과 Supabase 클라이언트·저장소 함수를 만든다. 실제 Supabase 프로젝트는 아직 없다. SQL은 파일로만 만들고(사용자가 나중에 적용), 코드는 mock 클라이언트로 테스트한다.

TDD 훅 규칙: `src/` 아래 구현 파일마다 같은 폴더에 `<이름>.test.ts`를 먼저 작성하라. `src/types/`와 `.sql`은 예외다.

### 1. 패키지
`npm install @supabase/supabase-js @supabase/ssr server-only`

### 2. 마이그레이션 — `supabase/migrations/0001_init.sql`
- 테이블 (ARCHITECTURE.md 데이터 모델 표 기준)
  - `uploads`: `id uuid pk default gen_random_uuid()`, `user_id uuid not null references auth.users(id) on delete cascade`, `file_path text`, `original_name text not null`, `row_count int`, `status text not null check (status in ('processing','done','failed'))`, `created_at timestamptz default now()`
  - `transactions`: `id bigint generated always as identity pk`, `upload_id uuid references uploads(id) on delete cascade`, `user_id uuid not null`, `date date not null`, `merchant text not null`, `amount bigint not null`, `direction text check (direction in ('income','expense'))`, `category text not null`, `is_recurring boolean default false`
  - `analyses`: `upload_id uuid pk references uploads(id) on delete cascade`, `user_id uuid not null`, `summary jsonb not null`, `created_at timestamptz default now()`
  - `subscriptions`: `user_id uuid pk references auth.users(id) on delete cascade`, `polar_customer_id text`, `polar_subscription_id text`, `status text not null`, `current_period_end timestamptz`, `updated_at timestamptz default now()`
  - `webhook_events`: `id text pk`, `processed_at timestamptz default now()`
- 인덱스: `uploads(user_id, created_at desc)`, `transactions(upload_id)`
- **RLS: 모든 테이블에 `enable row level security`**
  - uploads, transactions, analyses: 본인(`user_id = auth.uid()`) 행만 select/insert/update/delete
  - subscriptions: 본인 행 select만. insert/update는 정책 없음(서버 service role만)
  - webhook_events: 정책 없음(service role만)
- Storage
  - 비공개 버킷 `statements` 생성: `insert into storage.buckets (id, name, public) values ('statements', 'statements', false) on conflict do nothing;`
  - `storage.objects` 정책: `bucket_id = 'statements' and (storage.foldername(name))[1] = auth.uid()::text`인 객체만 본인이 insert/select/delete

### 3. DB 행 타입 — `src/types/db.ts`
위 테이블에 맞는 행 타입(`UploadRow`, `TransactionRow`, `AnalysisRow`, `SubscriptionRow`)을 직접 작성한다. Supabase CLI 타입 생성은 쓰지 않는다(프로젝트가 아직 없음).

### 4. 클라이언트 — `src/services/supabase/`
```ts
createServerSupabase(): Promise<SupabaseClient>   // server.ts — @supabase/ssr createServerClient + next/headers cookies() (Next 15에서는 await cookies())
createBrowserSupabase(): SupabaseClient           // browser.ts — @supabase/ssr createBrowserClient, NEXT_PUBLIC_ 키만 사용
createAdminSupabase(): SupabaseClient             // admin.ts — SUPABASE_SERVICE_ROLE_KEY 사용, 파일 첫 줄 import "server-only"
```
테스트는 `@supabase/ssr`·`@supabase/supabase-js`·`next/headers`를 `vi.mock`해서 올바른 URL·키로 생성하는지만 확인한다. `server-only`는 테스트에서 빈 모듈로 mock한다.

### 5. 저장소 함수 — `src/services/supabase/` (파일 분리는 재량)
모두 `SupabaseClient`를 첫 인자로 받는다.
```ts
countCompletedUploads(db, userId): Promise<number>                 // status = 'done'
createUpload(db, { userId, originalName }): Promise<{ id: string }> // status 'processing'
uploadRawCsv(db, { userId, uploadId, bytes }): Promise<string>     // statements/{userId}/{uploadId}.csv, 경로 반환
completeUpload(db, { uploadId, filePath, rowCount }): Promise<void> // status 'done'
failUpload(db, uploadId): Promise<void>                            // status 'failed'
saveTransactions(db, { uploadId, userId, transactions }): Promise<void> // 1000행씩 나눠 insert
saveAnalysis(db, { uploadId, userId, summary }): Promise<void>
listUploads(db, userId): Promise<UploadRow[]>                      // 최신순
getUploadDetail(db, uploadId): Promise<{ upload: UploadRow; transactions: TransactionRow[]; analysis: AnalysisRow | null } | null>
deleteUpload(db, uploadId): Promise<void>                          // Storage 파일 삭제 후 uploads 행 삭제(cascade)
getSubscription(db, userId): Promise<SubscriptionRow | null>
recordWebhookEvent(admin, eventId): Promise<boolean>               // 새로 기록하면 true, 이미 있으면 false
upsertSubscription(admin, row: SubscriptionRow): Promise<void>
```
- Supabase 응답의 `error`가 있으면 `Error`로 던진다.
- 테스트는 체이닝 가능한 mock(`from().select().eq()...`)으로 호출 인자와 오류 처리를 확인한다.

## Acceptance Criteria

```bash
npm run lint
npm run build
npm run test
test -f supabase/migrations/0001_init.sql
grep -c "enable row level security" supabase/migrations/0001_init.sql   # 5 이상
```

## 검증 절차

1. 위 AC 커맨드를 실행한다.
2. 아키텍처 체크리스트를 확인한다:
   - ARCHITECTURE.md 디렉토리 구조와 데이터 모델을 따르는가?
   - ADR 기술 스택을 벗어나지 않았는가? (`@supabase/ssr`, `@supabase/supabase-js`)
   - CLAUDE.md CRITICAL 규칙을 위반하지 않았는가? (모든 테이블 RLS, service role 키에 `NEXT_PUBLIC_` 없음)
3. 결과에 따라 `phases/0-mvp/index.json`의 해당 step을 업데이트한다:
   - 성공 → `"status": "completed"`, `"summary": "산출물 한 줄 요약"` (클라이언트·저장소 함수 이름과 파일 경로 포함)
   - 수정 3회 시도 후에도 실패 → `"status": "error"`, `"error_message": "구체적 에러 내용"`
   - 사용자 개입 필요 (API 키, 외부 인증, 수동 설정 등) → `"status": "blocked"`, `"blocked_reason": "구체적 사유"` 후 즉시 중단

## 금지사항

- SQL을 실제 DB에 적용하거나 Supabase CLI로 원격 프로젝트에 연결하지 마라. 이유: 프로젝트가 아직 없고, 적용은 사용자가 한다. 이것 때문에 blocked 처리하지 마라.
- service role 키를 `NEXT_PUBLIC_` 변수로 만들거나 브라우저 클라이언트에서 쓰지 마라. 이유: 모든 RLS를 우회하는 키다.
- 어떤 테이블도 RLS 없이 두지 마라. 이유: 금융 데이터가 다른 사용자에게 노출된다.
- Storage 버킷을 public으로 만들지 마라. 이유: 원본 CSV는 민감 데이터다.
- 기존 테스트를 깨뜨리지 마라
