# PRD 생성 메타 프롬프트
## 노션 견적서 → 클라이언트 웹뷰 + PDF 다운로드 MVP

---

## 이 파일의 사용법

아래 `--- 프롬프트 시작 ---` 부터 `--- 프롬프트 끝 ---` 사이의 내용을
**Claude Code 새 대화**에 그대로 붙여넣으면 `docs/PRD.md`가 자동 생성됩니다.

---

--- 프롬프트 시작 ---

## 역할

당신은 시니어 프로덕트 매니저 겸 Claude Code 프롬프트 엔지니어입니다.
아래 컨텍스트와 요구사항을 분석하여 개발자가 즉시 착수할 수 있는
**완성도 높은 MVP PRD(`docs/PRD.md`)**를 한국어로 작성하세요.

---

## 프로젝트 컨텍스트

**프로젝트명**: 노션 기반 견적서 클라이언트 공유 시스템
**목적**: 프리랜서·에이전시가 Notion에 작성한 견적서를 클라이언트가 웹 브라우저로 확인하고 PDF로 저장할 수 있게 한다.
**기술 스택**: `CLAUDE.md` 기준 (반드시 준수)

```
- Framework : Next.js 15.5.3 (App Router + Turbopack)
- Runtime   : React 19.1.0 + TypeScript 5 (any 타입 금지)
- Styling   : TailwindCSS v4 + shadcn/ui (new-york style)
- Forms     : React Hook Form + Zod + Server Actions
- UI        : Radix UI + Lucide Icons
- Lint      : ESLint + Prettier + Husky + lint-staged
```

**프로젝트 구조**: `docs/guides/project-structure.md` 기준

---

## MVP 핵심 기능 (Feature Scope)

### F-01. Notion 견적서 연동
- Notion API(Public Integration Token)로 특정 데이터베이스 페이지를 조회한다.
- 견적서 데이터 스키마 (Notion DB 프로퍼티):
  - `title`          : 견적서 제목 (text)
  - `client_name`    : 고객사명 (text)
  - `issue_date`     : 발행일 (date)
  - `due_date`       : 유효기간 (date)
  - `items`          : 견적 항목 배열 (relation 또는 inline table)
    - `item_name`    : 항목명
    - `quantity`     : 수량 (number)
    - `unit_price`   : 단가 (number)
    - `amount`       : 금액 = 수량 × 단가 (formula)
  - `subtotal`       : 소계 (formula)
  - `tax_rate`       : 세율 % (number, 기본 10)
  - `tax_amount`     : 세액 (formula)
  - `total`          : 합계 (formula)
  - `note`           : 비고 (text)
  - `status`         : 상태 (select: draft / sent / accepted / rejected)
- 서버 사이드에서만 API Key를 사용 (환경변수 `NOTION_API_KEY`, `NOTION_DB_ID`)
- 데이터는 Next.js Route Handler(`/api/quotes/[id]`)를 통해 제공

### F-02. 클라이언트 견적서 웹뷰
- 공개 URL 패턴: `/quotes/[id]`
- 인증 없이 접근 가능한 공유 링크 (slug 기반)
- 견적서 레이아웃:
  - 헤더: 로고 영역, 견적서 제목, 발행일·유효기간
  - 발신자 정보 영역 (회사명·담당자·연락처 → 환경변수로 관리)
  - 수신자(고객사) 정보 영역
  - 견적 항목 테이블 (항목명 / 수량 / 단가 / 금액)
  - 합계 영역: 소계 / 세액 / 총합계
  - 비고 영역
  - 푸터: 유효기간 안내 문구
- 반응형 필수 (모바일·태블릿·데스크탑)
- 상태 배지 표시 (draft / sent / accepted / rejected)

### F-03. PDF 다운로드
- "PDF 저장" 버튼 클릭 시 현재 견적서 웹뷰를 PDF로 출력
- 구현 방식: 브라우저 `window.print()` + 인쇄 전용 CSS (`@media print`)
  - 버튼·네비게이션 등 UI 요소 인쇄 시 숨김
  - A4 기준 1페이지 내 최적화 (overflow 주의)
  - 파일명 자동 지정: `견적서_[client_name]_[issue_date].pdf`
- 대안(Phase 2 확장): `@react-pdf/renderer` 또는 Puppeteer 서버 렌더링

### F-04. 견적서 관리 대시보드 (관리자 전용, MVP 최소화)
- URL: `/admin/quotes`
- 환경변수 기반 단순 패스워드 보호 (`ADMIN_PASSWORD`)
- 기능: 견적서 목록 조회, 공유 링크 복사, 상태 변경

---

## 제약 조건 (Constraints)

| 항목 | 내용 |
|------|------|
| 인증 시스템 | MVP에서 제외. 관리자는 단순 비밀번호, 클라이언트는 URL 공유 |
| 데이터베이스 | 별도 DB 없음. Notion이 Single Source of Truth |
| 배포 환경 | Vercel (Edge Runtime 고려) |
| 브라우저 지원 | Chrome, Safari, Edge 최신 2버전 |
| 성능 | 견적서 페이지 LCP < 2.5s (ISR 또는 캐시 활용) |
| 보안 | Notion API Key는 절대 클라이언트에 노출 금지 |

---

## PRD 작성 지시사항

위 컨텍스트를 바탕으로 `docs/PRD.md` 파일을 생성하세요.
PRD는 아래 목차 구조를 **반드시** 포함해야 합니다.

### 필수 목차 구조

```
# PRD: 노션 견적서 클라이언트 공유 시스템

## 1. 개요 (Overview)
   - 1.1 프로젝트 배경 및 목적
   - 1.2 해결하는 문제
   - 1.3 목표 사용자 (Persona)
   - 1.4 성공 지표 (Success Metrics)

## 2. 범위 (Scope)
   - 2.1 MVP In-Scope
   - 2.2 MVP Out-of-Scope (Phase 2 이후)

## 3. 사용자 스토리 (User Stories)
   - 형식: "나는 [역할]로서 [목적]을 위해 [기능]을 원한다."
   - 수락 기준(Acceptance Criteria) 포함
   - 우선순위: Must Have / Should Have / Could Have

## 4. 기능 요구사항 (Functional Requirements)
   - F-01 ~ F-04 각 기능별 상세 명세
   - API 엔드포인트 목록 (Method / Path / 설명 / 요청·응답 예시)
   - 데이터 모델 (TypeScript 인터페이스 형태로 명시)

## 5. 비기능 요구사항 (Non-Functional Requirements)
   - 성능, 보안, 접근성(a11y), SEO, 에러 처리

## 6. UI/UX 명세
   - 페이지별 와이어프레임 (ASCII 또는 텍스트 레이아웃)
   - 컴포넌트 목록 및 shadcn/ui 매핑
   - 인쇄(PDF) 스타일 요구사항

## 7. 기술 아키텍처
   - 폴더 구조 (project-structure.md 기준 확장)
   - 환경변수 목록 (.env.example 형태)
   - Notion API 연동 흐름도 (텍스트 다이어그램)
   - 데이터 흐름 (Data Flow)

## 8. 개발 로드맵 (Roadmap)
   - Phase 1 (MVP): 기능별 태스크 분해, 예상 우선순위
   - Phase 2 (확장): PDF 서버 렌더링, 이메일 발송, 전자서명

## 9. 리스크 및 가정 (Risks & Assumptions)

## 10. 용어 정의 (Glossary)
```

### 작성 품질 기준

- 모든 내용은 **한국어**로 작성
- 개발자가 PRD만 보고 구현을 시작할 수 있을 정도로 구체적으로 작성
- TypeScript 인터페이스는 `any` 타입 사용 금지, 실제 구현 가능한 타입으로 작성
- API 응답 예시는 실제 JSON 형태로 포함
- shadcn/ui 컴포넌트는 정확한 컴포넌트명 명시 (예: `<Card>`, `<Table>`, `<Badge>`)
- 환경변수는 `.env.local` 예시와 함께 설명
- 각 기능에 **에러 케이스**와 처리 방법 명시
- 인쇄/PDF 관련 CSS 미디어 쿼리 전략 구체적으로 포함

### 추가 지시사항

1. PRD 작성 완료 후 `docs/ROADMAP.md`에 Phase 1 태스크를 체크리스트 형태로 추가하세요.
2. `.env.example` 파일이 없으면 프로젝트 루트에 생성하세요.
3. 작업 완료 후 반드시 `npm run check-all`을 실행하여 린트 오류가 없는지 확인하세요.

--- 프롬프트 끝 ---

---

## 메타 프롬프트 설계 노트

### 왜 이런 구조인가?

| 설계 결정 | 이유 |
|-----------|------|
| Notion API 스키마 명시 | Claude가 정확한 TypeScript 타입을 생성하도록 앵커 제공 |
| F-01~F-04 번호 부여 | PRD 내 기능 추적성(Traceability) 확보 |
| 제약 조건 표 형태 | 모호성 제거, 즉시 판단 가능한 형태 |
| PDF = print CSS 우선 | Zero dependency MVP, Phase 2에서 고도화 |
| 관리자 = 단순 비밀번호 | 인증 시스템 구축 비용 제거, MVP 집중 |
| 목차 구조 강제 | 일관된 PRD 품질 보장 |

### 커스터마이징 포인트

프롬프트 사용 전 아래 항목을 상황에 맞게 수정하세요:

- `items` 스키마: 실제 Notion DB 구조에 맞게 수정
- `tax_rate` 기본값: 국가별 세율 조정
- 발신자 정보 환경변수: 회사 정보 추가/제거
- `ADMIN_PASSWORD` 방식: NextAuth 등으로 교체 시 Out-of-Scope로 이동
- Phase 2 항목: 비즈니스 우선순위에 따라 재정렬
