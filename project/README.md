# 🚀 DevOps 프로젝트 발표: 김혜인 (B반)

## 1. 결과 (30초)

**코드 → Docker 이미지 → Compose → Kubernetes(minikube) → GitHub Actions CI → 커밋 태그로 배포 → Argo CD**

![방명록 실행 화면](images/result-k8s.png)
![Actions 성공 목록](images/result-actions.png)

| 단계 | 도구 | 기록 |
|---|---|---|
| 이미지 만들기/공유 | Docker, ghcr.io | week06 |
| 여러 컨테이너 | Docker Compose | week07 |
| 배포·자가치유 | minikube, kubectl | week09, week10 |
| 자동 빌드 | GitHub Actions | PR #6, #7 |
| 태그로 배포 | 이미지 태그 `3d6de8f` | PR #13 |
| GitOps | Argo CD | PR #10, #11 |

---

## 2. 실패담과 느낀 점 (2분)

### 🔥 실패 ① 푸시는 됐는데 아무도 못 받는 이미지

| 단계 | 내용 |
|---|---|
| **증상** | ghcr.io에 내 이미지를 푸시했는데, `docker pull ghcr.io/gpdls2423-sudo/guestbook:v2` 하니까 `denied` |
| **확인** | pull 에러 메시지가 `denied` → GitHub 프로필 → Packages → guestbook 페이지에 **Private** 표시 |
| **원인** | ghcr.io 패키지는 **기본이 Private**이라서, 로그인 안 한 상태(또는 다른 사람)는 받을 수 없음 |
| **조치** | Package settings → Change visibility → **Public** → 다시 pull하니까 성공 |
| **배운 점** | "올렸다" ≠ "배포할 수 있다". 친구나 **Kubernetes**가 내 이미지를 받으려면 **공개 범위(권한)**까지 맞춰야 배포가 끝난다 |

![ghcr denied](images/ghcr-denied.png)

### 🔥 실패 ② healthcheck가 계속 안 됨

| 단계 | 내용 |
|---|---|
| **증상** | `docker compose up` 해도 `Healthy`가 안 뜨고 `Started`만 뜸 |
| **확인** | `docker compose ps` → STATUS에 `(healthy)`가 없음 → `docker compose config -q` → `mapping key "redis" already defined at line 23` |
| **원인** | healthcheck를 `healthcheck.yaml`이라는 **다른 파일**에 씀(Compose는 `compose.yaml`만 읽음). 합치면서 `redis:`를 두 번 씀 |
| **조치** | compose.yaml 하나로 합치고, `config -q`로 문법 먼저 검사 → `depends_on: condition: service_healthy` |
| **배운 점** | **"켜졌다(Started)"와 "준비됐다(Healthy)"는 다르다.** 에러에 줄 번호가 있으니 그 줄부터 보면 된다 |

### 기타 짧게

- **GH006 (7주차가 GitHub에 없음)**: main 보호 규칙 때문에 직접 push가 거절됨 → 브랜치 → PR → 머지로 해결. 내가 건 자물쇠에 내가 갇힘 😂
- **포트 8080 충돌**: `ss` 결과의 `4096`을 PID로 착각하고 `kill 4096` → 실패. 4096은 **Send-Q**였음 → 출력 칸의 의미부터 확인하기
- **CI 일부러 고장내기 (PR #7)**: 문법 오류 → 빨간 X → 수정 → 초록 ✓. 사람보다 CI가 먼저 잡아 줌

### 💭 느낀 점

- 처음에는 명령어를 따라 쳤는데, 에러가 나면서 **"어디서 확인하지?"**를 먼저 생각하게 됨 (`ps` → `logs` → `describe`)
- Docker, Compose, K8s, Actions, Argo CD로 갈수록 **사람이 하던 일을 파일(Git)이 대신**하게 됨. 이게 DevOps라고 느낌
- **다시 한다면**: 실습하자마자 캡처하고 커밋하기. 몰아서 하니까 기록이 빠짐
