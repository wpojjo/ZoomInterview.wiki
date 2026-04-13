# 시작하기

본 프로젝트에 합류하는 팀원을 위한 로컬 환경 설정 가이드입니다.

## 사전 요구사항

#### Node.js 18+

```bash
node -v  # v18.0.0 이상인지 확인
```

설치가 안 되어 있다면 [nodejs.org](https://nodejs.org)에서 LTS 버전 다운로드.

#### Ollama

[ollama.com](https://ollama.com)에서 OS에 맞는 버전 설치 후, 아래 명령어로 모델 다운로드 (최초 1회, 약 4.7GB):

```bash
ollama pull [모델명]
```

---

### 1. 저장소 클론

```bash
git clone https://github.com/wpojjo/ai-interview.git
cd ai-interview
```

### 2. 환경변수 설정

`.env.example`을 복사해 `.env` 파일 생성:

```bash
cp .env.example .env   # Mac/Linux
copy .env.example .env  # Windows
```

`.env` 파일을 열어 아래 값을 채워 넣습니다.

```env
SUPABASE_URL="https://elxbazkeqbkuwuzgbwxf.supabase.co"
SUPABASE_ANON_KEY="<anon-key>"
SUPABASE_SERVICE_ROLE_KEY="<service-role-key>"
NEXT_PUBLIC_SUPABASE_URL="https://elxbazkeqbkuwuzgbwxf.supabase.co"
NEXT_PUBLIC_SUPABASE_ANON_KEY="<anon-key>"
OLLAMA_BASE_URL="http://localhost:11434"
OLLAMA_MODEL="[모델명]"
```

**Ollama** (`OLLAMA_BASE_URL`)
- Ollama를 같은 PC에서 실행하면 `http://localhost:11434` 그대로 사용
- 다른 기기에서 실행하는 경우 해당 기기의 IP 주소로 변경 (예: `http://192.168.0.10:11434`)

### 3. 의존성 설치

```bash
npm install
```

### 4. Ollama 실행

```bash
ollama serve
```

> 이미 백그라운드에서 실행 중이라면 건너뛰어도 됩니다. `ollama list`로 모델이 설치됐는지 확인할 수 있습니다.

### 5. 개발 서버 실행

```터미널
npm run dev
```

브라우저에서 [http://localhost:3000](http://localhost:3000) 접속.