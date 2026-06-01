# API 명세서

**Base URL**: `/api`  
**인증**: 모든 보호된 엔드포인트는 Supabase 세션 쿠키 필요 (미인증 시 `401`)

---

## 계정 (`/api/account`)

### `POST /api/account/password`
비밀번호 변경

**인증**: 필수

**요청**
```json
{ "newPassword": "string (6자 이상)" }
```

**응답**
```json
{ "ok": true }
```

**에러**: `400` 검증 실패

---

### `DELETE /api/account`
계정 및 모든 데이터 삭제

**인증**: 필수

**응답**
```json
{ "ok": true }
```

삭제 순서: `activities` → `certifications` → `careers` → `educations` → `profiles` → `interview_sessions` → `job_postings` → Supabase Auth

---

## 면접 세션 (`/api/interview`)

### `POST /api/interview/sessions`
새 면접 세션 생성

**인증**: 필수

**요청**
```json
{
  "messages": "Message[]",
  "difficulty": "easy | normal | hard"
}
```

**응답**
```json
{ "sessionId": "uuid" }
```

---

### `PATCH /api/interview/sessions/[id]/messages`
세션 메시지 업데이트

**인증**: 필수  
**URL 파라미터**: `id` (sessionId)

**요청**
```json
{ "messages": "Message[]" }
```

**응답**
```json
{ "ok": true }
```

---

### `PATCH /api/interview/sessions/[id]`
세션 핀 고정/해제

**인증**: 필수  
**URL 파라미터**: `id` (sessionId)

**요청**
```json
{ "pinned": true }
```

**응답**
```json
{ "ok": true }
```

---

### `DELETE /api/interview/sessions/[id]`
세션 삭제

**인증**: 필수  
**URL 파라미터**: `id` (sessionId)

**응답**
```json
{ "ok": true }
```

---

### `POST /api/interview/question`
면접관 에이전트 질문 생성

**인증**: 필수  
**Timeout**: 300초

**요청**
```json
{
  "messages": "Message[]",
  "agentId": "AgentId",
  "difficulty": "easy | normal | hard"
}
```

**응답**
```json
{
  "question": "string",
  "thought": "string"
}
```

**사전 조건**: 프로필 + 채용공고 등록 필요

---

### `POST /api/interview/follow-up`
다음 꼬리질문 에이전트 선택

**인증**: 필수  
**Timeout**: 300초

**요청**
```json
{
  "messages": "Message[]",
  "difficulty": "easy | normal | hard",
  "currentAgentId": "AgentId",
  "followUpRound": "number (optional)"
}
```

**응답**
```json
{
  "thought": "string",
  "selectedAgentId": "AgentId"
}
```

---

### `POST /api/interview/prepare`
면접 준비 (뉴스/컨텍스트 캐시 워밍)

**인증**: 필수  
**Timeout**: 300초

**요청**
```json
{ "difficulty": "easy | normal | hard (optional)" }
```

**응답**
```json
{ "ok": true }
```

> `easy`는 뉴스 불필요, `normal`/`hard`만 백그라운드 수집. 실패해도 무시됨 (폴백 있음).

---

### `POST /api/interview/debate`
면접 종료 후 토론 평가 실행

**인증**: 필수  
**Timeout**: 300초

**요청**
```json
{
  "messages": "Message[]",
  "difficulty": "easy | normal | hard",
  "sessionId": "string (optional, 기존 세션 재사용)"
}
```

**응답**
```json
{ "sessionId": "string" }
```

토론은 백그라운드 실행 (4라운드):  
`Round 0` BARS 독립 평가 → `Round 1` 스탠스 피드백 → `Round 2a` 재반박 → `Round 2b` 최종 의견 → 가중 점수 + 종합 평가

---

### `GET /api/interview/debate/[sessionId]/status`
토론 평가 진행 상태 폴링

**인증**: 필수  
**URL 파라미터**: `sessionId`

**응답**
```json
{
  "status": "evaluating | debating | finalizing | done | error",
  "agentEvaluations": "AgentEvaluation[]",
  "debateReplies": "AgentReply[]",
  "agentRebuttals": "AgentRebuttal[]",
  "agentFinalOpinions": "AgentStanceUpdate[]",
  "finalScore": "number",
  "finalFeedback": "object",
  "debateSummary": "string",
  "improvementTips": "object",
  "errorMessage": "string (optional)"
}
```

---

## 채용공고 (`/api/job-posting`)

### `POST /api/job-posting`
채용공고 URL 또는 텍스트 붙여넣기 등록 (분석 전 초기 저장)

**인증**: 필수

**요청**
```json
{ "sourceUrl": "string (optional)" }
```

**응답**
```json
{ "jobPosting": "JobPosting" }
```

`sourceUrl` 있으면 `sourceType: "LINK"`, 없으면 `"PASTE"`

---

### `GET /api/job-posting`
현재 채용공고 조회

**인증**: 필수

**응답**
```json
{ "jobPosting": "JobPosting | null" }
```

---

### `POST /api/job-posting/analyze`
채용공고 자동 분석 (URL 크롤링 + LLM 추출)

**인증**: 필수  
**Timeout**: 300초

**요청**
```json
{ "pastedText": "string (optional)" }
```

**응답**
```json
{
  "jobPosting": {
    "id": "string",
    "userId": "string",
    "sourceUrl": "string",
    "sourceType": "LINK | PASTE",
    "companyName": "string",
    "divisionName": "string",
    "responsibilities": "string",
    "requirements": "string",
    "preferredQuals": "string",
    "techStack": "string",
    "companyDescription": "string",
    "companyCulture": "string",
    "updatedAt": "string"
  }
}
```

**에러**: `422` 텍스트 자동 추출 실패 시 `{ "needsManualInput": true }` 반환

처리 순서: URL 크롤링 (Jina) → 이미지 OCR → LLM 분석 → DB 저장 → 회사 정보 백그라운드 수집 (DART + 홈페이지)

---

### `POST /api/job-posting/manual`
채용공고 수동 입력

**인증**: 필수

**요청**
```json
{
  "companyName": "string",
  "divisionName": "string",
  "responsibilities": "string",
  "requirements": "string",
  "preferredQuals": "string",
  "techStack": "string"
}
```

**응답**
```json
{ "jobPosting": "JobPosting" }
```

기존 채용공고 있으면 UPDATE, 없으면 INSERT (`sourceType: "MANUAL"`)

---

## 연습 문제 (`/api/practice`)

### `POST /api/practice/generate`
차원별 연습 문제 생성

**인증**: 필수  
**Timeout**: 300초

**요청**
```json
{
  "dimensionId": "DimensionId",
  "sessionId": "string (optional, 약점 기반 맞춤화)"
}
```

**응답**
```json
{
  "question": "string",
  "category": "string"
}
```

**`dimensionId` 유효값** (9개):

| 값 | 설명 |
|---|---|
| `motivation_specificity` | 지원 동기 구체성 |
| `company_understanding` | 기업 이해도 |
| `org_fit` | 조직 적합성 |
| `ownership` | 주도성 |
| `action_concreteness` | 행동 구체성 |
| `result_reproducibility` | 결과 재현 가능성 |
| `tech_actual_use` | 기술 실제 활용 |
| `tech_reasoning` | 기술 추론 |
| `tech_ownership` | 기술 주도성 |

`sessionId` 제공 시 해당 면접의 약점 기반 맞춤 질문 생성

---

### `POST /api/practice/score`
연습 문제 답변 채점

**인증**: 필수  
**Timeout**: 300초

**요청**
```json
{
  "dimensionId": "DimensionId",
  "question": "string",
  "answer": "string (최대 4000자)"
}
```

**응답**
```json
{
  "score": "number",
  "feedback": "string"
}
```

---

## 프로필 (`/api/profile`)

### `GET /api/profile`
프로필 조회

**인증**: 필수

**응답**
```json
{
  "profile": {
    "id": "string",
    "userId": "string",
    "name": "string",
    "updatedAt": "string",
    "educations": "Education[]",
    "careers": "Career[]",
    "certifications": "Certification[]",
    "activities": "Activity[]"
  }
}
```

프로필 미등록 시 `{ "profile": null }`

---

### `POST /api/profile`
프로필 생성/덮어쓰기

**인증**: 필수

**요청**
```json
{
  "name": "string",
  "educations": "Education[]",
  "careers": "Career[]",
  "certifications": "Certification[]",
  "activities": "Activity[]"
}
```

**응답**
```json
{ "ok": true }
```

기존 프로필 있으면 하위 테이블 전체 삭제 후 재삽입

---

### `PATCH /api/profile`
프로필 이름 수정

**인증**: 필수

**요청**
```json
{ "name": "string" }
```

**응답**
```json
{ "ok": true }
```

---

## 공통 에러 코드

| 코드 | 원인 |
|---|---|
| `401` | 미인증 |
| `400` | 입력값 검증 실패 |
| `404` | 리소스 없음 |
| `422` | 채용공고 자동 분석 실패 (수동 입력 필요) |
| `500` | 서버 내부 오류 |
