# 개발 로드맵 (ROADMAP)

> **프로젝트**: 노션 견적서 클라이언트 공유 시스템
> **최종 업데이트**: 2026-02-23

---

## Phase 1: MVP (현재)

### 우선순위 1 — 인프라 설정

- [ ] T-01: Notion Integration 생성 및 DB 연결 확인
- [ ] T-02: 환경변수 설정 (`.env.local` + Vercel)
- [ ] T-03: `@notionhq/client` 패키지 설치

### 우선순위 2 — 데이터 레이어

- [ ] T-04: `src/types/quote.ts` 타입 정의
- [ ] T-05: `src/lib/notion.ts` API 클라이언트 구현
- [ ] T-06: `src/lib/notion-mapper.ts` 응답 변환 함수 구현
- [ ] T-07: `GET /api/quotes/[id]` Route Handler 구현

### 우선순위 3 — 견적서 웹뷰

- [ ] T-08: `QuoteView` 레이아웃 컴포넌트
- [ ] T-09: `QuoteItemsTable` 테이블 컴포넌트
- [ ] T-10: `QuoteSummary` 합계 컴포넌트
- [ ] T-11: `QuoteStatusBadge` 상태 배지
- [ ] T-12: 반응형 레이아웃 (모바일 대응)

### 우선순위 4 — PDF 저장

- [ ] T-13: `PdfDownloadButton` 컴포넌트
- [ ] T-14: `@media print` CSS 인쇄 스타일
- [ ] T-15: A4 레이아웃 최적화

### 우선순위 5 — 관리자 대시보드

- [ ] T-16: `middleware.ts` 인증 미들웨어
- [ ] T-17: 관리자 로그인 페이지 + API
- [ ] T-18: `GET /api/admin/quotes` 목록 API
- [ ] T-19: `QuoteListTable` 관리자 목록 테이블
- [ ] T-20: `CopyLinkButton` 링크 복사
- [ ] T-21: `PATCH /api/admin/quotes/[id]` 상태 변경 API

### 우선순위 6 — 마무리

- [ ] T-22: `not-found.tsx` 404 페이지
- [ ] T-23: 에러 핸들링 (`error.tsx`)
- [ ] T-24: Vercel 배포 및 환경변수 등록
- [ ] T-25: `npm run check-all` 통과 확인

---

## Phase 2: 확장 기능 (MVP 이후)

- [ ] 서버 사이드 PDF 렌더링 (`@react-pdf/renderer`)
- [ ] 견적서 열람 알림 (Slack Webhook)
- [ ] 이메일 자동 발송 (Resend API)
- [ ] 클라이언트 수락/거절 액션
- [ ] 전자서명 연동
