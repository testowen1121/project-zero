# 노션 견적서 클라이언트 공유 시스템 MVP PRD

> **버전**: 2.0.0 | **작성일**: 2026-02-26 | **상태**: Draft

---

## 목적과 사용자

**목적**: 노션(Notion)에서 작성한 견적서를 클라이언트에게 고유 URL로 즉시 공유하고 PDF로 저장할 수 있게 하여, 파일 이메일 발송 방식의 불편함을 제거한다.

**사용자**: 노션을 업무 도구로 활용하는 프리랜서 및 5인 이하 소규모 에이전시 담당자와 견적서를 확인하는 클라이언트.

---

## 사용자 여정

```
1. [관리자] 노션 데이터베이스
   ↓ 견적서 항목 직접 입력 (노션 UI)

2. [관리자] 관리자 로그인 페이지
   ↓ 비밀번호 입력 후 로그인

   인증 실패 → 에러 메시지 표시 (동일 페이지)
   인증 성공 ↓

3. [관리자] 견적서 관리 페이지
   ↓ 견적서 목록 확인 및 공유 링크 복사

   링크 복사 → 클립보드 저장 + 토스트 알림
   상태 변경 → 노션 DB 즉시 반영
   ↓ 클라이언트에게 URL 전달 (이메일, 메신저 등)

4. [클라이언트] 견적서 웹뷰 페이지 (URL 직접 접근, 로그인 불필요)
   ↓ 견적서 내용 확인

   유효기간 만료 → 만료 배지 표시
   PDF 저장 버튼 클릭 ↓

5. [클라이언트] 브라우저 인쇄 대화상자
   ↓ PDF로 저장 완료

6. [완료] 클라이언트 PDF 파일 보유 → 내부 결재 진행
```

---

## 기능 명세

### MVP 핵심 기능

| ID | 기능명 | 설명 | MVP 필수 이유 | 관련 페이지 |
|----|--------|------|-------------|------------|
| **F001** | 노션 견적서 조회 | 노션 API로 견적서 단건 및 목록 데이터를 가져옴 | 서비스의 유일한 데이터 소스 | 견적서 웹뷰 페이지, 견적서 관리 페이지 |
| **F002** | 견적서 웹뷰 표시 | 고유 URL로 접근 시 견적서 전체 내용을 레이아웃에 맞게 표시 | 클라이언트에게 견적서를 전달하는 핵심 기능 | 견적서 웹뷰 페이지 |
| **F003** | PDF 저장 | window.print() + @media print CSS로 견적서를 PDF 파일로 저장 | 클라이언트 내부 결재를 위한 필수 기능 | 견적서 웹뷰 페이지 |
| **F004** | 공유 링크 복사 | 견적서 고유 URL을 클립보드에 복사하고 토스트 알림 표시 | 관리자가 클라이언트에게 링크 전달하는 핵심 수단 | 견적서 관리 페이지 |
| **F005** | 견적서 상태 변경 | 관리자가 draft, sent, accepted, rejected 상태를 변경하고 노션 DB에 반영 | 견적서 진행 현황 추적에 필수 | 견적서 관리 페이지 |
| **F006** | 유효기간 표시 | 유효기간 만료 여부 및 마감 임박(3일 이내) 배지를 시각적으로 표시 | 클라이언트가 견적서 유효성을 즉시 파악 | 견적서 웹뷰 페이지 |

### MVP 필수 지원 기능

| ID | 기능명 | 설명 | MVP 필수 이유 | 관련 페이지 |
|----|--------|------|-------------|------------|
| **F010** | 관리자 인증 | 비밀번호 입력으로 관리자 페이지에 접근하고 세션 쿠키로 상태 유지 | 무단 접근으로부터 관리 기능 보호 | 관리자 로그인 페이지 |
| **F011** | 노션 DB 스키마 매핑 | 노션 API 응답을 내부 Quote 타입으로 변환하는 방어적 파싱 (선택적 체이닝, 기본값 처리) | 노션 응답 구조 변경에도 서비스 안정적 운영 | 별도 UI 없음 - notion-mapper.ts 서버 레이어에서 F001이 호출될 때 자동 실행 |

### MVP 이후 기능 (제외)

- 클라이언트 열람 로그 및 Slack 알림
- 서버 사이드 PDF 렌더링 (@react-pdf/renderer)
- 이메일 자동 발송 (Resend API)
- 클라이언트 수락/거절 버튼 (전자서명)
- OAuth 기반 인증 시스템
- 다국어 지원

---

## 메뉴 구조

```
[공개 접근 - 로그인 불필요]
└── 견적서 웹뷰 (URL 직접 접근)
    기능: F001, F002, F003, F006 (노션 데이터 조회, 웹뷰 표시, PDF 저장, 유효기간 표시)

[관리자 영역 - 비밀번호 인증 필요]
├── 관리자 로그인
│   기능: F010 (관리자 인증)
└── 견적서 관리
    기능: F001, F004, F005 (노션 데이터 조회, 공유 링크 복사, 상태 변경)
    └── 로그아웃
```

---

## 페이지별 상세 기능

### 견적서 웹뷰 페이지

> **구현 기능:** `F001`, `F002`, `F003`, `F006` | **인증:** 불필요 (공개 접근)

| 항목 | 내용 |
|------|------|
| **역할** | 클라이언트가 공유 URL로 접근하여 견적서 전체 내용을 확인하고 PDF로 저장하는 핵심 페이지 |
| **진입 경로** | 관리자가 복사한 URL을 클라이언트에게 전달, 클라이언트는 URL 직접 접근 (로그인 불필요) |
| **사용자 행동** | 견적서 항목, 금액, 유효기간 확인 후 PDF 저장 버튼 클릭하여 파일 저장 |
| **주요 기능** | - 발신자 정보, 수신 고객사명, 견적서 번호, 발행일, 유효기간 표시<br>- 항목명, 수량, 단가, 금액 테이블 렌더링<br>- 소계, 부가세, 합계 자동 계산 표시<br>- 상태 배지 (초안/발송됨/수락됨/거절됨) 색상 구분 표시<br>- 유효기간 만료 또는 마감 임박(3일 이내) 배지 표시<br>- 비고 사항 표시<br>- 모바일/태블릿/데스크탑 반응형 레이아웃<br>- **PDF 저장** 버튼 (인쇄 미리보기에서 UI 요소 숨김) |
| **다음 이동** | PDF 저장 버튼 클릭 → 브라우저 인쇄 대화상자 오픈, 잘못된 ID → 404 페이지, Notion API 오류 → 에러 페이지 |

---

### 관리자 로그인 페이지

> **구현 기능:** `F010` | **인증:** 없음 (인증 전 접근)

| 항목 | 내용 |
|------|------|
| **역할** | 관리자가 비밀번호를 입력하여 견적서 관리 기능에 접근하기 위한 인증 전용 페이지 |
| **진입 경로** | 브라우저에서 관리자 영역 직접 접근 시 자동 리디렉션, 또는 URL 직접 입력 |
| **사용자 행동** | 비밀번호 입력 후 로그인 버튼 클릭, 인증 성공 시 견적서 관리 페이지로 이동 |
| **주요 기능** | - 비밀번호 입력 필드 (패스워드 마스킹)<br>- 입력 검증 (빈값 방지)<br>- 인증 실패 시 에러 메시지 표시<br>- 5회 실패 시 1분 잠금 안내<br>- **로그인** 버튼 |
| **다음 이동** | 인증 성공 → 견적서 관리 페이지, 인증 실패 → 에러 메시지 표시 후 동일 페이지 유지 |

---

### 견적서 관리 페이지

> **구현 기능:** `F001`, `F004`, `F005` | **인증:** 관리자 세션 필요

| 항목 | 내용 |
|------|------|
| **역할** | 노션에서 가져온 견적서 목록을 확인하고 공유 링크 복사 및 상태 변경을 수행하는 관리자 전용 페이지 |
| **진입 경로** | 관리자 로그인 페이지에서 인증 성공 후 이동, 또는 세션 유지 중 URL 직접 접근 |
| **사용자 행동** | 견적서 목록 확인, 클라이언트에게 보낼 링크 복사, 견적서 진행 상태 변경 |
| **주요 기능** | - 견적서 목록 테이블 (견적서명, 고객사, 발행일, 합계금액, 상태 컬럼)<br>- 각 행의 링크 복사 버튼 (클립보드 저장 + 토스트 알림)<br>- 각 행의 상태 변경 셀렉트 (draft/sent/accepted/rejected)<br>- 상태 변경 즉시 노션 DB 반영<br>- 상태 배지 색상 구분 표시<br>- 로딩 상태 스켈레톤 UI<br>- **로그아웃** 버튼 |
| **다음 이동** | 로그아웃 → 관리자 로그인 페이지, 상태 변경 성공 → 해당 행 상태 즉시 갱신 |

---

## 노션 데이터베이스 스키마

### 견적서 데이터베이스 (Quotes Database)

| 필드명 | 노션 속성 타입 | 설명 |
|--------|--------------|------|
| title | Title | 견적서 제목 |
| client_name | Text | 고객사명 |
| issue_date | Date | 발행일 (ISO 8601) |
| due_date | Date | 유효기간 (ISO 8601) |
| items | Relation | 견적 항목 DB와 연결 |
| subtotal | Formula | items.amount 합계 자동 계산 |
| tax_rate | Number(%) | 세율 (기본값: 10) |
| tax_amount | Formula | subtotal × (tax_rate / 100) |
| total | Formula | subtotal + tax_amount |
| note | Text | 비고 사항 |
| status | Select | draft, sent, accepted, rejected |

### 견적 항목 데이터베이스 (Quote Items Database)

| 필드명 | 노션 속성 타입 | 설명 |
|--------|--------------|------|
| item_name | Title | 항목명 |
| quantity | Number | 수량 |
| unit_price | Number | 단가 (원) |
| amount | Formula | quantity × unit_price 자동 계산 |

---

## 데이터 모델 (TypeScript)

### Quote (견적서)

| 필드 | 설명 | 타입/관계 |
|------|------|----------|
| id | 노션 페이지 ID | string |
| title | 견적서 제목 | string |
| clientName | 고객사명 | string |
| issueDate | 발행일 | string (ISO 8601) |
| dueDate | 유효기간 | string (ISO 8601) |
| items | 견적 항목 목록 | → QuoteItem[] |
| subtotal | 공급가액 | number |
| taxRate | 세율 (퍼센트) | number |
| taxAmount | 부가세 | number |
| total | 최종 합계 | number |
| note | 비고 | string |
| status | 견적서 상태 | QuoteStatus |

### QuoteItem (견적 항목)

| 필드 | 설명 | 타입/관계 |
|------|------|----------|
| id | 노션 페이지 ID | string |
| itemName | 항목명 | string |
| quantity | 수량 | number |
| unitPrice | 단가 | number |
| amount | 금액 (수량 x 단가) | number |

### QuoteStatus (상태 열거형)

```
draft | sent | accepted | rejected
```

---

## API 엔드포인트 설계

### 공개 API (인증 불필요)

```
GET /api/quotes/[id]
  - 응답: { success: true, data: Quote } | { success: false, error: string }
  - 에러: 404 (미존재 ID), 500 (Notion API 오류), 504 (타임아웃)
```

### 관리자 API (세션 쿠키 인증 필요)

```
GET  /api/admin/quotes
  - 응답: { success: true, data: QuoteListItem[] }
  - 에러: 401 (미인증), 500 (Notion API 오류)

PATCH /api/admin/quotes/[id]
  - 요청 바디: { "status": "sent" }
  - 응답: { success: true }
  - 에러: 401 (미인증), 400 (유효하지 않은 상태값), 500

POST /api/admin/auth
  - 요청 바디: { "password": "입력값" }
  - 응답: { success: true } + HttpOnly 세션 쿠키 발급
  - 에러: 401 (비밀번호 불일치), 429 (5회 초과 시 1분 잠금)

POST /api/admin/logout
  - 응답: { success: true } + 세션 쿠키 삭제
```

---

## 컴포넌트 구조

```
src/
├── app/
│   ├── page.tsx                          # / → /admin/quotes 리다이렉트
│   ├── quotes/
│   │   └── [id]/
│   │       ├── page.tsx                  # 견적서 웹뷰 (Server Component)
│   │       └── loading.tsx               # Skeleton UI
│   ├── admin/
│   │   ├── layout.tsx                    # 관리자 레이아웃 (세션 검증)
│   │   ├── login/
│   │   │   └── page.tsx                  # 관리자 로그인 페이지
│   │   └── quotes/
│   │       └── page.tsx                  # 견적서 관리 페이지
│   ├── api/
│   │   ├── quotes/[id]/route.ts          # GET /api/quotes/[id]
│   │   └── admin/
│   │       ├── auth/route.ts             # POST /api/admin/auth
│   │       ├── logout/route.ts           # POST /api/admin/logout
│   │       └── quotes/
│   │           ├── route.ts              # GET /api/admin/quotes
│   │           └── [id]/route.ts         # PATCH /api/admin/quotes/[id]
│   ├── not-found.tsx
│   └── error.tsx
├── components/
│   ├── ui/                               # shadcn/ui 컴포넌트
│   ├── quotes/
│   │   ├── QuoteView.tsx                 # 견적서 전체 레이아웃
│   │   ├── QuoteHeader.tsx               # 로고, 제목, 견적서 번호, 날짜
│   │   ├── QuoteParties.tsx              # 발신자/수신자 정보
│   │   ├── QuoteItemsTable.tsx           # 견적 항목 테이블
│   │   ├── QuoteSummary.tsx              # 소계/부가세/합계
│   │   ├── QuoteFooter.tsx               # 유효기간 안내 문구
│   │   ├── QuoteStatusBadge.tsx          # 상태 배지 (색상 구분)
│   │   └── PdfDownloadButton.tsx         # PDF 저장 버튼 (Client Component)
│   └── admin/
│       ├── QuoteListTable.tsx            # 관리자 견적서 목록 테이블
│       ├── QuoteStatusSelect.tsx         # 상태 변경 셀렉트 (Client Component)
│       ├── CopyLinkButton.tsx            # 링크 복사 버튼 (Client Component)
│       └── AdminLoginForm.tsx            # 관리자 로그인 폼 (Client Component)
├── lib/
│   ├── notion.ts                         # Notion API 클라이언트 (getQuoteById, getQuoteList, updateQuoteStatus)
│   ├── notion-mapper.ts                  # Notion 응답 → Quote 타입 변환 (방어적 파싱)
│   ├── auth.ts                           # 세션 쿠키 검증, bcrypt 비교 유틸리티
│   └── format.ts                         # 원화 포맷 (5500000 → 5,500,000원), 날짜 포맷
├── types/
│   └── quote.ts                          # Quote, QuoteItem, QuoteStatus, QuoteListItem, ApiResponse 타입
└── middleware.ts                          # /admin/* 경로 세션 쿠키 검증 + 미인증 시 /admin/login 리다이렉트
```

### shadcn/ui 컴포넌트 활용

| UI 요소 | shadcn/ui 컴포넌트 |
|---------|------------------|
| 상태 배지 | Badge |
| 견적 항목 표 | Table, TableHeader, TableRow, TableCell |
| PDF 저장 버튼 | Button variant="default" |
| 링크 복사 버튼 | Button variant="outline" |
| 상태 변경 드롭다운 | Select |
| 토스트 알림 | Sonner (toast) |
| 에러 카드 | Card, CardContent |
| 로그인 폼 입력 | Input type="password" |
| 로딩 상태 | Skeleton |

---

## 환경변수 목록

```bash
# .env.local (개발) / Vercel 환경변수 (프로덕션)

# Notion 연동 (필수)
NOTION_API_KEY=secret_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
NOTION_DB_ID=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
NOTION_ITEMS_DB_ID=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

# 관리자 인증 (필수) - bcrypt 해시값
ADMIN_PASSWORD_HASH=$2b$10$xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

# 발신자 정보 (필수) - 견적서 웹뷰에 표시
SENDER_COMPANY_NAME=주식회사 우리회사
SENDER_CONTACT_NAME=홍길동
SENDER_EMAIL=contact@company.com
SENDER_PHONE=02-1234-5678
SENDER_ADDRESS=서울시 강남구 테헤란로 123

# 앱 설정 (필수)
NEXT_PUBLIC_APP_URL=https://your-domain.vercel.app

# 선택 설정
NOTION_CACHE_TTL=60
```

---

## 구현 우선순위

### Phase 1 - 인프라 및 데이터 레이어

- [ ] T-01: 노션 Integration 생성 및 DB 연결 확인
- [ ] T-02: .env.local 환경변수 설정
- [ ] T-03: @notionhq/client 패키지 설치
- [ ] T-04: src/types/quote.ts 타입 정의
- [ ] T-05: src/lib/notion.ts Notion API 클라이언트 구현 (getQuoteById, getQuoteList, updateQuoteStatus)
- [ ] T-06: src/lib/notion-mapper.ts 응답 변환 함수 구현
- [ ] T-07: src/lib/format.ts 원화/날짜 포맷 유틸리티
- [ ] T-08: GET /api/quotes/[id] Route Handler 구현

### Phase 2 - 견적서 웹뷰 (클라이언트 핵심 기능)

- [ ] T-09: QuoteStatusBadge 상태 배지 컴포넌트
- [ ] T-10: QuoteHeader 헤더 컴포넌트 (로고, 제목, 날짜)
- [ ] T-11: QuoteParties 발신자/수신자 정보 컴포넌트
- [ ] T-12: QuoteItemsTable 견적 항목 테이블 컴포넌트
- [ ] T-13: QuoteSummary 합계 컴포넌트
- [ ] T-14: QuoteFooter 유효기간 안내 컴포넌트 (만료/마감임박 배지 포함)
- [ ] T-15: QuoteView 전체 레이아웃 조립
- [ ] T-16: PdfDownloadButton PDF 저장 버튼 (Client Component)
- [ ] T-17: @media print CSS 인쇄 스타일 (A4 최적화, UI 요소 숨김)
- [ ] T-18: /quotes/[id]/page.tsx Server Component 구현
- [ ] T-19: 반응형 레이아웃 (모바일 카드형 테이블 대응)

### Phase 3 - 관리자 대시보드

- [ ] T-20: src/lib/auth.ts 세션 쿠키 유틸리티
- [ ] T-21: middleware.ts 인증 미들웨어
- [ ] T-22: POST /api/admin/auth Route Handler (bcrypt 비교)
- [ ] T-23: POST /api/admin/logout Route Handler
- [ ] T-24: AdminLoginForm 로그인 폼 컴포넌트
- [ ] T-25: /admin/login/page.tsx 로그인 페이지
- [ ] T-26: GET /api/admin/quotes Route Handler
- [ ] T-27: PATCH /api/admin/quotes/[id] Route Handler
- [ ] T-28: QuoteStatusSelect 상태 변경 컴포넌트 (Client Component)
- [ ] T-29: CopyLinkButton 링크 복사 버튼 (Client Component)
- [ ] T-30: QuoteListTable 관리자 목록 테이블
- [ ] T-31: /admin/quotes/page.tsx 관리자 목록 페이지

### Phase 4 - 마무리 및 배포

- [ ] T-32: not-found.tsx 404 페이지
- [ ] T-33: error.tsx 에러 페이지 (재시도 버튼 포함)
- [ ] T-34: loading.tsx Skeleton UI
- [ ] T-35: Vercel 배포 및 환경변수 등록
- [ ] T-36: npm run check-all 통과 확인

---

## 기술 스택

### 프론트엔드 프레임워크

- **Next.js 15.5.3** (App Router + Turbopack) - React 풀스택 프레임워크
- **TypeScript 5** - 타입 안전성 (any 타입 사용 금지)
- **React 19.1.0** - UI 라이브러리

### 스타일링 및 UI

- **TailwindCSS v4** - 설정 파일 없는 새로운 CSS 엔진
- **shadcn/ui** - 고품질 React 컴포넌트 (new-york 스타일)
- **Lucide React** - 아이콘 라이브러리

### 폼 및 검증

- **React Hook Form 7.x** - 폼 상태 관리
- **Zod** - 스키마 검증 (API 요청 바디 검증)

### 노션 연동

- **@notionhq/client** - 공식 Notion API 클라이언트

### PDF

- **window.print() + @media print CSS** - MVP 브라우저 인쇄 방식 (서버 사이드 PDF는 Phase 2)

### 인증

- **bcrypt** - 관리자 비밀번호 해시 비교
- **HttpOnly 세션 쿠키** - 관리자 세션 관리

### 배포 및 호스팅

- **Vercel** - Next.js 최적화 배포 플랫폼
- **ISR (revalidate: 60초)** - Notion API 호출 최소화 캐싱

### 패키지 관리

- **npm** - 의존성 관리

---

## 에러 처리 정책

| 에러 상황 | HTTP 상태 | 처리 방법 |
|-----------|-----------|-----------|
| 존재하지 않는 견적서 ID | 404 | not-found.tsx 페이지 표시 |
| Notion API Key 오류 | 500 | 에러 페이지 + "관리자에게 문의" 안내 |
| Notion API 레이트 리밋 | 429 | 3초 후 1회 재시도, 실패 시 에러 페이지 |
| 네트워크 타임아웃 (10초 초과) | 504 | 에러 페이지 + 새로고침 버튼 |
| status 필드 누락 | - | 기본값 draft 적용 (방어적 파싱) |
| 관리자 인증 5회 실패 | 429 | 1분 잠금 후 재시도 안내 |

---

## 보안 고려사항

- Notion API Key는 서버 환경변수만 사용하며 클라이언트 코드에 노출 금지
- 관리자 비밀번호는 평문 저장 금지, bcrypt 해시값만 환경변수에 저장
- 세션 쿠키는 HttpOnly, Secure, SameSite=Strict 설정
- 견적서 공개 URL은 추측 불가한 Notion Page ID를 그대로 활용
- SEO: 견적서 페이지 및 관리자 페이지 모두 robots: noindex 처리

---

## 리스크 및 가정

| 리스크 | 영향도 | 대응 방안 |
|--------|--------|-----------|
| Notion API 레이트 리밋 (3req/s) | High | ISR 캐시로 API 호출 최소화 |
| window.print() 브라우저 차이 | Medium | Chrome 우선 최적화, 브라우저 안내 문구 추가 |
| 견적 항목 10개 초과 시 PDF 페이지 넘침 | Medium | 폰트 크기 조정 또는 다중 페이지 안내 |
| Notion DB 구조 변경 | High | notion-mapper.ts에서 방어적 파싱 (선택적 체이닝, 기본값) |

**가정:**

- Notion Free 플랜으로 API 요청 수 충분
- 견적서 1건당 항목은 최대 15개 이하
- 발신자는 1명 (다중 사용자 지원 불필요)
- 클라이언트는 Chrome, Safari, Edge 최신 버전 사용
- 견적서 URL 보안은 Notion Page ID의 추측 불가성으로 충분
