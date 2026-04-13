
---

## Vercel 배포 + Ollama 연결 (ngrok)

Vercel에 배포된 환경에서 로컬 Ollama 서버를 사용하려면 ngrok으로 외부 터널을 열어야 합니다.

**1. Ollama 실행 (외부 접근 허용)**

**Windows (PowerShell)**
```
$env:OLLAMA_ORIGINS="*"; $env:OLLAMA_HOST="0.0.0.0"; ollama serve
```

**Mac / Linux**
```bash
OLLAMA_ORIGINS="*" OLLAMA_HOST="0.0.0.0" ollama serve
```

**2. 새 터미널에서 ngrok 터널 실행**

```bash
ngrok http 11434
```

출력된 주소 복사 (예: `https://xxxx-xxxx.ngrok-free.app`)

**3. Vercel 환경변수 업데이트**

Vercel 대시보드 → **Settings** → **Environment Variables** → `OLLAMA_BASE_URL`을 ngrok 주소로 변경 → **Redeploy**

> 주의: ngrok 무료 플랜은 재실행 시 주소가 바뀔 수 있음. Ollama 재시작할 때마다 Vercel 환경변수도 업데이트해야 함.


> ngrok을 처음 사용한다면 아래 설치 과정이 필요합니다.

**ngrok 설치 방법 (Windows)**

1. [ngrok.com/download](https://ngrok.com/download)에서 Windows용 다운로드
2. 압축 풀면 `ngrok.exe` 하나 나옴
3. `ngrok.exe`를 `C:\Windows\System32`에 복사하면 어디서든 `ngrok` 명령어로 사용 가능

**ngrok 계정 등록 (무료, 최초 1회)**

1. [dashboard.ngrok.com](https://dashboard.ngrok.com) 가입 후 authtoken 복사
2. 아래 명령어로 등록:

```powershell
.\ngrok.exe config add-authtoken <your-token>
```

이후 `ngrok http 11434` 실행하면 됩니다.
