# TIL Board — Notion CMS 기반 개발 학습 기록 보드

개발하면서 배운 짧은 지식을 Notion에 기록하면 자동으로 웹 카드 그리드로 게시되는 TIL(Today I Learned) 보드입니다.
Notion이 CMS 역할을 하며, 글 작성은 Notion에서, 웹 발행은 자동으로 이루어집니다.

## 주요 기능

- **Notion 연동**: Notion 데이터베이스를 CMS로 활용
- **카테고리 필터**: React / TypeScript / Next.js / JavaScript 등 카테고리별 탭 필터링
- **태그 필터링**: 태그 클릭으로 관련 TIL 모아보기
- **카드 그리드**: 반응형 카드 레이아웃 (1/2/3열)
- **상세 페이지**: Notion 블록 렌더링으로 상세 내용 표시
- **ISR 캐싱**: Notion API rate limit 대응을 위한 Next.js ISR 적용

## 기술 스택

| 분류 | 기술 |
|------|------|
| Framework | Next.js 15.5.3 (App Router + Turbopack) |
| Runtime | React 19.1.0 + TypeScript 5 |
| Styling | TailwindCSS v4 + shadcn/ui |
| CMS | Notion API (`@notionhq/client`) |
| Forms | React Hook Form + Zod |
| 배포 | Vercel |

## 시작하기

### 1. 환경 변수 설정

`.env.local` 파일을 생성하고 Notion API 정보를 입력합니다.

```bash
cp .env.example .env.local
```

```env
NOTION_API_KEY=secret_xxxxxxxxxxxxxxxxxxxx
NOTION_DATABASE_ID=xxxxxxxxxxxxxxxxxxxx
```

### 2. Notion 데이터베이스 설정

Notion에서 다음 속성을 가진 데이터베이스를 생성하세요:

| 속성명 | 타입 | 설명 |
|--------|------|------|
| Title | 제목 | TIL 제목 |
| Category | 선택 | React / TypeScript / Next.js / JavaScript / 기타 |
| Date | 날짜 | 학습 날짜 |
| Tags | 멀티 선택 | 세부 태그 |
| Summary | 텍스트 | 한 줄 요약 (선택사항) |

### 3. 의존성 설치 및 개발 서버 실행

```bash
npm install
npm run dev
```

브라우저에서 [http://localhost:3000](http://localhost:3000)을 열어 확인합니다.

## 프로젝트 구조

```
src/
├── app/
│   ├── page.tsx          # TIL 목록 홈 페이지
│   └── til/
│       └── [slug]/
│           └── page.tsx  # TIL 상세 페이지
├── components/
│   ├── til-card.tsx      # TIL 카드 컴포넌트
│   ├── category-tabs.tsx # 카테고리 필터 탭
│   └── tag-filter.tsx    # 태그 필터
└── lib/
    └── notion.ts         # Notion API 클라이언트
```

## 개발 명령어

```bash
npm run dev         # 개발 서버 실행 (Turbopack)
npm run build       # 프로덕션 빌드
npm run check-all   # 모든 검사 통합 실행
```

## 문서

- [PRD (제품 요구사항)](./docs/PRD2.md)

## 라이선스

MIT
