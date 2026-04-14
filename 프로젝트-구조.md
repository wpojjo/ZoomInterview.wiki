# 프로젝트 구조

## 폴더 개요

```
ai-interview/
├── app/          # Next.js App Router — 페이지 및 API 라우트
├── components/   # UI 컴포넌트
├── lib/          # 핵심 비즈니스 로직
└── types/        # TypeScript 타입 정의
```

---

## app/

Next.js 14 App Router 기반. 페이지와 API 라우트가 함께 위치합니다.

### 페이지 라우트

| 경로 | 파일 | 역할 |
|------|------|------|
| `/` | `app/page.tsx` | 홈 |
| `/login` | `app/login/page.tsx` | 로그인 |
| `/signup` | `app/signup/page.tsx` | 회원가입 |
| `/profile` | `app/profile/page.tsx` | 프로필 입력 |
| `/profile/detail` | `app/profile/detail/page.tsx` | 프로필 상세 보기 |
| `/job-posting` | `app/job-posting/page.tsx` | 채용공고 입력 |
| `/job-posting/edit` | `app/job-posting/edit/page.tsx` | 채용공고 수정 |
| `/interview` | `app/interview/page.tsx` | 면접 진행 |
| `/settings` | `app/settings/page.tsx` | 계정 설정 |

각 라우트에는 `loading.tsx`가 함께 있어 Suspense 기반 로딩 UI를 처리합니다.

### API 라우트

| 경로 | 역할 |
|------|------|
| `/api/profile` | 프로필 CRUD |
| `/api/job-posting` | 채용공고 CRUD |
| `/api/job-posting/analyze` | Jina Reader + Ollama URL 분석 |
| `/api/job-posting/manual` | 수동 입력 폴백 |
| `/api/interview/question` | 질문 생성 |
| `/api/interview/debate` | 토론 오케스트레이터 (fire-and-forget) |
| `/api/interview/debate/[sessionId]/status` | 토론 진행 상태 폴링 |
| `/api/interview/feedback` | 피드백 |
| `/api/account` | 회원탈퇴 |

---

## components/

| 파일 | 역할 |
|------|------|
| `InterviewSession.tsx` | 면접 진행 화면 — 질문/답변 인터페이스 |
| `DebateLoading.tsx` | 토론 평가 중 로딩 화면 |
| `DebateResult.tsx` | 면접 결과 화면 — 점수·피드백·토론 요약 |
| `DifficultySelect.tsx` | 난이도 선택 화면 |
| `Header.tsx` | 공통 헤더 |
| `JobPostingForm.tsx` | 채용공고 URL 입력 폼 |
| `JobPostingEditForm.tsx` | 채용공고 수정 폼 |
| `ProfileForm.tsx` | 프로필 입력 폼 |
| `ProfileNameForm.tsx` | 이름 입력 폼 |
| `SettingsForm.tsx` | 계정 설정 폼 |
| `ProgressBarProvider.tsx` | 페이지 이동 시 상단 프로그레스 바 |

---

## lib/

| 파일 | 역할 |
|------|------|
| `interview.ts` | 에이전트별 질문 생성 + 꼬리질문 여부 판단 + Ollama 호출 |
| `agents.ts` | Round 0 독립 평가 + Round 1 상호 반론 + 중재자 최종 점수 |
| `auth.ts` | `getAuthUser()` — Server Component·API Route 공통 인증 |
| `schemas.ts` | Zod 스키마 — 런타임 검증 + TypeScript 타입 |
| `supabase-admin.ts` | Supabase 서버 전용 클라이언트 — **클라이언트에서 import 금지** |

---

## types/

| 파일 | 역할 |
|------|------|
| `supabase.ts` | Supabase CLI 자동생성 DB 타입 — **직접 수정 금지** |

DB 스키마 변경 시 재생성:
```bash
npx supabase gen types typescript --project-id <project-id> > types/supabase.ts
