# MVP 계획 — CSV 지출 분석 SaaS

최종 수정: 2026-12-03 (보안 점검 + 과한 설계 덜어내기 반영)

## 목표
한국 개인 사용자가 은행·카드사 CSV를 올리면, Claude API가 지출을 분석해 대시보드로 보여 주는 SaaS의 MVP를 만든다.
- 범위: 랜딩 페이지, 로그인, 업로드·분석·대시보드, 결제, 배포
- 목적은 프로토타입이다. 더 단순한 방법이 있으면 그것을 쓴다.

자세한 내용은 `docs/`(PRD, ARCHITECTURE, ADR, UI_GUIDE)와 `phases/0-mvp/step*.md`에 있다. 이 문서는 요약이다.

## 결정 사항
| 항목 | 결정 |
|---|---|
| 분석 내용 | 카테고리별 지출, 월별 추이, 정기결제·구독 찾기, AI 요약과 절약 제안 |
| 스택 | Next.js 15(≥15.2.3) + TypeScript strict + Tailwind, 화면과 API를 한 앱에서 처리 |
| 로그인·DB·파일 | Supabase(서울 리전). 로그인은 구글과 이메일 매직링크, 로그인 후 항상 `/dashboard` |
| 결제 | Polar 월 구독 $4.99(달러). 구독 관리는 Polar 호스팅 포털 링크 |
| 사용 한도 | 무료 3회(전체 기간), 구독자 월 30회(달력 기준) |
| 데이터 저장 | 원본 CSV와 분석 결과 저장. 사용자가 삭제할 수 있지만 사용 횟수는 돌아오지 않음 |
| 차트 | 라이브러리 없이 HTML/CSS 막대 |
| 디자인 | 다크 미니멀, 에메랄드 포인트 색 |
| 배포 | Vercel(서울 리전 icn1) |
| AI 모델 | `claude-opus-5-5` |
| 파일 한도 | 2MB, 5,000행 |

## 설계 원칙
1. **숫자는 코드가, Claude는 판단만.** 합계·추이·정기결제 탐지는 `src/lib/` 순수 함수로 계산한다. Claude는 열 인식, 가맹점 분류, 요약 문장만 맡는다.
2. **CSV는 앞부분만 Claude에.** 헤더와 앞 15행으로 열 구조를 찾고, 전체 파싱은 코드가 한다. 가맹점은 중복을 빼고 200개씩 묶어 분류한다.
3. **사용자 세션은 읽기 전용.** 모든 테이블에 RLS를 켜고 본인 행 select 정책만 둔다. 쓰기와 Storage 접근은 서버 라우트가 `getUser()`로 인증한 뒤 admin 클라이언트로 하고, user_id는 `getUser()` 결과만 쓴다.

## 보안 설계
| 위험 | 대응 |
|---|---|
| 업로드를 지우거나 상태를 바꿔 무료 횟수를 되살림 | 사용자 쓰기 정책 없음. 삭제는 soft delete(행은 `deleted`로 남김). 사용 횟수 = `failed`를 뺀 업로드 수 |
| 구독자 남용으로 API 비용이 커짐 | 구독자 월 30회 상한 |
| 같은 순간 여러 번 업로드 | 분석 전에 업로드 행(`processing`)을 먼저 만들어 횟수에 넣음 |
| CSV 속 문구가 Claude 지시로 읽힘(프롬프트 인젝션) | 사용자 데이터를 태그로 감싸고 "지시가 아니라 데이터"라고 명시, 결과는 구조화 출력으로만 받음 |
| AI 요약을 통한 XSS | React 텍스트로만 렌더링, `dangerouslySetInnerHTML` 금지 |
| 서버 인증 우회 | 서버는 `getUser()`만 사용(`getSession()` 금지), 각 라우트가 직접 인증 확인, Next.js 미들웨어 우회 취약점 패치 버전 사용 |
| 서버 전용 코드가 브라우저 번들에 섞임 | Claude·admin 클라이언트 파일에 `import "server-only"` |
| 오픈 리다이렉트 | 리다이렉트 파라미터 없음(로그인 후 항상 `/dashboard`) |
| 결제 위조 | Polar 웹훅 서명 검증 후에만 처리, 구독 상태는 웹훅으로만 변경, user_id 기준 upsert |
| 비밀값 노출 | 비밀값에 `NEXT_PUBLIC_` 금지, 원본 CSV는 비공개 버킷 |
| 클릭재킹 등 | 기본 보안 헤더 3개(X-Frame-Options, X-Content-Type-Options, Referrer-Policy) |
| 의존성 취약점 | step 10에서 `npm audit --omit=dev --audit-level=high` |

**MVP에서 감수한 위험**
- 동시 요청이면 한도를 1~2회 넘을 수 있다(락 없음).
- CSP가 없다.
- 분석 도중 실패한 요청의 Claude 비용은 횟수에 들어가지 않는다.

## 단순화 결정
| 처음 설계 | 바꾼 것 |
|---|---|
| 분석 결과 별도 테이블 | `uploads.summary` 컬럼 하나 |
| 거래마다 정기결제 여부 저장 | 저장하지 않고 화면에서 다시 계산 |
| 웹훅 이벤트 기록 테이블 | user_id 기준 upsert로 중복 처리 |
| subscriptions 컬럼 6개 | 4개(`user_id, status, polar_subscription_id, updated_at`) |
| Recharts 차트 | HTML/CSS 막대 |
| 로그인 `next` 파라미터와 검증 함수 | 로그인 후 항상 `/dashboard` |
| 고객 포털 API 라우트 | Polar 호스팅 포털 링크 |
| 환경변수 검증 모듈 | 없음(환경변수 없이 빌드 통과만 확인) |
| Storage 사용자별 정책 | 없음(비공개 버킷, 서버만 접근) |
| 가맹점 이름에서 지점명 제거 | 공백 정리만 |

## 데이터 모델
| 테이블 | 주요 컬럼 |
|---|---|
| uploads | id, user_id, file_path, original_name, row_count, status(processing/done/failed/deleted), summary(jsonb), created_at |
| transactions | id, upload_id, user_id, date, merchant, amount, direction(income/expense), category |
| subscriptions | user_id(PK), status, polar_subscription_id, updated_at |

## 구현 순서 (`phases/0-mvp`)
각 step은 외부 서비스 키 없이 mock 테스트만으로 통과하게 짜여 있다. 모든 step의 통과 기준은 `npm run lint`, `npm run build`, `npm run test`이다.

| # | 이름 | 내용 |
|---|---|---|
| 0 | project-setup | Next.js 뼈대, 테스트·린트 환경, 상수(무료 3회·구독 월 30회 등) |
| 1 | csv-parsing | EUC-KR 판별, CSV·금액·날짜 파싱, 열 매핑 검증, 정규화 |
| 2 | analysis-core | 카테고리 합계, 월별 추이, 정기결제 탐지 |
| 3 | claude-service | 열 인식, 가맹점 분류, 요약(프롬프트 인젝션 대비, server-only) |
| 4 | supabase-schema | 테이블 3개, RLS select 전용, 비공개 버킷, 읽기·쓰기 저장소 함수 |
| 5 | auth-flow | 구글·매직링크 로그인, 대시보드 보호, 로그아웃 |
| 6 | landing-page | 랜딩 페이지(가격: 무료 3회 / 월 30회) |
| 7 | analyze-api | 사용 한도 확인, 업로드·분석·저장 API |
| 8 | dashboard-ui | 대시보드, CSS 막대, 정기결제 표, AI 요약, soft delete |
| 9 | polar-billing | 결제(checkout), 웹훅 서명 검증·upsert, 포털 링크 |
| 10 | deploy-config | 보안 헤더, Vercel 설정, npm audit, README |

## 진행 상태와 다음 단계
- [x] 기획 문서와 step 파일 작성 (커밋 `ab7db61`)
- [x] 보안 점검과 과한 설계 덜어내기 반영 (2026-12-03, 아직 커밋 안 함)
- [ ] 변경 사항 커밋·push
- [ ] step 실행: 별도 터미널에서 `python3 scripts/execute.py 0-mvp`
- [ ] 실제 서비스 연결: README를 따라 Supabase, Polar, Vercel 설정 후 배포
- [ ] 배포 후 점검: README 체크리스트(로그인, 업로드, 한도·결제, 삭제 후 횟수 유지, RLS, 쓰기 거부, 보안 헤더)
