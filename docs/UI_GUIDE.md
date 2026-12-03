# UI 디자인 가이드

## 디자인 원칙
1. 도구처럼 보여야 한다. 마케팅 페이지가 아니라 매달 열어 보는 지출 대시보드다.
2. 숫자가 주인공이다. 금액은 크게, 정렬은 맞추고, 장식은 숫자보다 눈에 띄지 않게 한다.
3. 색은 의미가 있을 때만 쓴다. 포인트 색(에메랄드)은 주요 행동(CTA)과 강조에만, 데이터 색은 수입·지출·경고에만 쓴다.

## AI 슬롭 안티패턴 — 하지 마라
| 금지 사항 | 이유 |
|-----------|------|
| backdrop-filter: blur() | glass morphism은 AI 템플릿의 가장 흔한 징후 |
| gradient-text (배경 그라데이션 텍스트) | AI가 만든 SaaS 랜딩의 1번 특징 |
| "Powered by AI" 배지 | 기능이 아니라 장식. 사용자에게 가치 없음 |
| box-shadow 글로우 애니메이션 | 네온 글로우 = AI 슬롭 |
| 보라/인디고 브랜드 색상 | "AI = 보라색" 클리셰 |
| 모든 카드에 동일한 rounded-2xl | 균일한 둥근 모서리는 템플릿 느낌 |
| 배경 gradient orb (blur-3xl 원형) | 모든 AI 랜딩 페이지에 있는 장식 |

## 색상
### 배경
| 용도 | 값 |
|------|------|
| 페이지 | #0a0a0a |
| 카드 | #141414 |
| 입력 필드·표 행 hover | #1a1a1a |
| 경계선 | border-neutral-800 |

### 텍스트
| 용도 | 값 |
|------|------|
| 주 텍스트 | text-white |
| 본문 | text-neutral-300 |
| 보조 | text-neutral-400 |
| 비활성 | text-neutral-500 |

### 포인트 색
| 용도 | 값 |
|------|------|
| CTA 버튼·링크 강조 | emerald-500 (#10b981) |
| CTA hover | emerald-400 |

### 데이터/시맨틱 색상
| 용도 | 값 |
|------|------|
| 수입 | #22c55e |
| 지출 | #e5e5e5 (neutral-200, 지출은 기본값이라 무채색) |
| 경고·오류·초과 | #ef4444 |
| 중립·기타 | #525252 |
| 카테고리 막대 | 기본 bg-neutral-600, 최대 지출 카테고리만 bg-emerald-500 |

## 컴포넌트
### 카드
```
rounded-lg bg-[#141414] border border-neutral-800 p-6
```

### 숫자 표시 (요약 카드)
```
라벨: text-sm font-medium text-neutral-400
값:   text-3xl font-semibold text-white tabular-nums
```

### 버튼
```
Primary: rounded-md bg-emerald-500 text-black font-medium px-4 py-2 hover:bg-emerald-400
Secondary: rounded-md border border-neutral-700 text-neutral-200 px-4 py-2 hover:bg-neutral-900
Text:    text-neutral-500 hover:text-neutral-300
Danger(삭제): text-red-400 hover:text-red-300
```

### 입력 필드
```
rounded-md bg-neutral-900 border border-neutral-800 px-4 py-3 text-neutral-200 focus:border-neutral-600
```

### 막대 (차트 대신, 라이브러리 없이)
```
행:   grid grid-cols-[8rem_1fr_7rem] items-center gap-3 text-sm
라벨: text-neutral-300
트랙: h-2 bg-neutral-900 rounded-sm
막대: h-2 rounded-sm (style={{ width: `${percent}%` }})
값:   text-right tabular-nums text-neutral-300
```
월별 추이는 달마다 수입 막대(#22c55e)와 지출 막대(#e5e5e5)를 한 줄씩 보여준다. 막대 너비는 표시 기간 최댓값 대비 %다.

### 표 (거래·구독 목록)
```
헤더: text-xs text-neutral-500 uppercase tracking-wide
행:   border-b border-neutral-800 text-sm text-neutral-300
금액 열: text-right tabular-nums
```

## 레이아웃
- 전체 너비: max-w-5xl mx-auto px-6
- 정렬: 좌측 정렬 기본. 랜딩의 히어로도 좌측 정렬, 중앙 정렬 금지
- 간격: 카드 사이 gap-4, 섹션 사이 space-y-10
- 대시보드 상단: 요약 숫자 카드 3~4개를 한 줄(grid-cols-2 md:grid-cols-4)

## 타이포그래피
| 용도 | 스타일 |
|------|--------|
| 페이지 제목 | text-3xl font-semibold text-white |
| 섹션 제목 | text-lg font-medium text-white |
| 카드 제목 | text-sm font-medium text-neutral-400 |
| 본문 | text-sm text-neutral-300 leading-relaxed |
| 금액 | tabular-nums, 원 단위는 천 단위 쉼표 + "원" (예: 1,234,000원) |

## 애니메이션
- fade-in (0.3s)만 허용. 페이지·카드 등장 시 한 번
- 업로드 분석 중 표시는 텍스트 + 단순 스피너
- 그 외 모든 애니메이션 금지

## 아이콘
- SVG 인라인, strokeWidth 1.5, 크기 16~20px
- 아이콘 컨테이너(둥근 배경 박스)로 감싸지 않는다
