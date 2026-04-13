# 아키텍처

## 구조

```
브라우저 → Next.js App Router (포트 3000)
  ├── middleware.ts                  → 미인증 시 /login 리다이렉트
  ├── Server Components              → Supabase DB 조회 (SSR)
  └── API Routes
       ├── /api/profile
       ├── /api/job-posting/analyze  → Jina Reader 크롤링 + Ollama 분석
       ├── /api/job-posting/manual   → 수동 입력 폴백
       ├── /api/interview/question   → 맞춤 질문 생성
       ├── /api/interview/debate     → 토론 오케스트레이터 (fire-and-forget)
       ├── /api/interview/debate/[id]/status  → 토론 진행 상태 폴링
       └── /api/account             → 회원탈퇴
```

## 디렉토리 구조

```
ai-interview/
├── app/
│   ├── api/            # API 라우트 (서버 전용, 인증 필수)
│   ├── login/          # 로그인 페이지 (공개)
│   ├── signup/         # 회원가입 페이지 (공개)
│   ├── profile/        # 프로필 입력 2단계
│   ├── job-posting/    # 채용공고 URL 입력 및 AI 분석
│   ├── interview/      # 면접 진행 + 피드백
│   └── settings/       # 프로필 수정 · 회원탈퇴
├── components/         # 클라이언트 UI 컴포넌트
├── lib/                # 서버 유틸리티 (인증, DB 클라이언트, 스키마)
├── types/              # Supabase 자동생성 타입
└── middleware.ts       # 보호 라우트 인증 게이트웨이
```

## 핵심 파일

| 파일 | 역할 |
|------|------|
| `middleware.ts` | 보호 라우트 전체의 인증 검사 |
| `lib/auth.ts` | `getAuthUser()` — 모든 Server Component·API Route 공통 인증 |
| `lib/agents.ts` | 3개 에이전트 정의 + Round 0 독립 평가 + Round 1 상호 반론 + 중재자 최종 점수 |
| `lib/interview.ts` | 에이전트별 질문 생성 + 꼬리질문 여부 판단 |
| `lib/schemas.ts` | Zod 스키마 |

## 코드 흐름

### 채용공고 분석

```
URL 입력
  → /api/job-posting/analyze
  → Jina Reader로 텍스트 추출 (타임아웃 30초)
  → Ollama로 담당업무·자격요건·우대사항 추출 (타임아웃 120초)
  → Supabase job_postings 저장
  → 파싱 실패 시 /job-posting/manual 수동 입력 폴백
```

### 면접 진행

```
난이도 선택
  → 조직 전문가 → 논리 전문가 → 기술 전문가 순차 면접 (꼬리질문 0~3회)
  → POST /api/interview/debate → sessionId 즉시 반환
       Round 0: 3 에이전트 독립 평가 → DB 저장
       Round 1: 3 에이전트 상호 반론 → DB 저장
       중재자: 최종 점수·종합 피드백 생성
  → 클라이언트 1.5초 폴링
  → 결과 화면: 최종 점수·에이전트별 평가·토론 요약·개선 포인트
```
