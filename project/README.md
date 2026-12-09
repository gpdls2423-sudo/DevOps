# 🚀 방명록 (DevOps) - 프로젝트 완주 기록

> 👤 김혜인 · B반 · DevOps 2026-2
> 📎 발표 자료: [김혜인_DevOps_발표.pdf](김혜인_DevOps_발표.pdf)

---

## 🎤 발표 요약 (3분)
| 순서 | 내용 |
|---|---|
| 1. 결과 (30초) | 설정을 바꿀 때도 kubectl 대신 **PR 머지** → Argo CD가 반영. 제목 **김혜인의 방명록**, 보라색, replicas 3, 포트 30090 |
| 2. 실패담 ① | ConfigMap을 바꿨는데 Pod 안의 값은 그대로 → `rollout restart` |
| 3. 실패담 ② | readiness(503, 0/1) vs liveness(404, 재시작) 비교 |
| 4. 느낀 점 | 도구별 느낀 점 + 다시 한다면 `git diff` 먼저 |

---

## 🏗️ 1. 아키텍처
```
코드 ──git push──▶ GitHub (저장소)
                    │ PR + Branch Protection (main 직접 push 금지)
                    ▼
            GitHub Actions ──ruff 검사 · unittest · 빌드──▶ ghcr.io/gpdls2423-sudo/guestbook:커밋해시
                                                              │ 이미지 pull
                    Argo CD (Git을 감시, prune + selfHeal)     ▼
┌──────────────────── Kubernetes (minikube) ──────────────────────────┐
│ [Service: guestbook, NodePort 30090]                                │
│        │ selector: app=guestbook                                    │
│ [Deployment: guestbook, replicas 3] ── Pod Pod Pod ◀── ConfigMap, Secret │
│        │                                                            │
│ [Service: redis, ClusterIP] ── [Deployment: redis] ── Pod           │
└─────────────────────────────────────────────────────────────────────┘
                    ▲
사용자 ──브라우저──┘
```

## 🧰 2. 기술 스택
Python / Flask, Redis, Docker, ghcr.io, Kubernetes (minikube), GitHub Actions, Argo CD

## ▶️ 3. 실행 방법
1. `minikube start --driver=docker`
2. `gh repo clone gpdls2423-sudo/devops && cd devops`
3. Secret 만들기 (Git에는 예시만 있음)
   ```bash
   cp guestbook/k8s/secret.yaml.example guestbook/k8s/secret.yaml
   nano guestbook/k8s/secret.yaml        # CHANGE_ME를 내 비밀번호로
   kubectl apply -f guestbook/k8s/secret.yaml
   ```
4. 배포: Argo CD가 있으면 `kubectl apply -f argocd-application.yaml`, 없으면 `kubectl apply -f guestbook/k8s`
5. `kubectl get pods` → guestbook Pod 3개, redis Pod 1개가 `1/1 Running`
6. `kubectl port-forward svc/guestbook 8085:80` → http://127.0.0.1:8085

## 🚚 4. 배포 절차
```
코드 수정 PR → CI 통과 → main 머지 → CI가 이미지 게시 (태그 = 커밋 해시)
→ deployment.yaml의 image: 태그를 바꾸는 PR 머지 → Argo CD가 감지 → 롤링 업데이트
```
실제 기록: PR #12 (제목 `CI/CD` 변경) → CI가 `guestbook:3d6de8f` 게시 → PR #13 `배포: 3d6de8f`

## ⚙️ 5. 설정
| 종류 | 이름 | 값 |
|---|---|---|
| ConfigMap | `guestbook-config` | `APP_TITLE`, `THEME_COLOR`, `REDIS_HOST`, `REDIS_PORT` |
| Secret | `guestbook-secret` | `REDIS_PASSWORD` (Git에 안 올림, `.gitignore` + `secret.yaml.example`) |

## 🔧 6. 설정 바꿔서 진행 (전부 PR 머지로)
| 바꾼 것 | 전 | 후 | PR |
|---|---|---|---|
| `APP_TITLE` | 방명록 (k8s) | **김혜인의 방명록** | #23 |
| `THEME_COLOR` | #2563eb | **#7C3AED** (보라) | #23 |
| `replicas` | 4 | **3** | #24 |
| 포트 `nodePort` | 30080 | **30090** | #24 |
| probe | 없음 | readiness `/readyz`, liveness `/healthz` | #25 |
| probe 일부러 틀리기 → 원복 | `/healthz` | `/healthzz` → `git revert` | #26 → #27 |
| Redis 연결 복구 | - | `REDIS_HOST`, `REDIS_PORT`, `secretRef` | #30 |
| 코드 수정 → 새 이미지 태그 | v1 | `3d6de8f` | #12 → #13 |

> 💡 명령어와 결과 기록: [logs/](logs/)

## 🔥 7. 트러블슈팅 기록 (증상 → 확인 → 원인 → 조치 → 결과)

### ① PR은 머지했는데 클러스터가 그대로
| 단계 | 내용 |
|---|---|
| 증상 | 제목·replicas·포트를 바꾸는 PR(#23, #24)을 머지했는데 화면은 "방명록 (k8s)" 그대로 |
| 확인 | `kubectl get application -n argocd` → `OutOfSync` / `kubectl get svc guestbook` → `80:30080` ([logs/00-before.txt](logs/00-before.txt)) |
| 원인 | 11주차 실습 때 selfHeal이 kubectl 변경을 되돌리지 않도록 **Argo CD 자동 동기화를 꺼 놓고 다시 켜지 않았음** |
| 조치 | `kubectl apply -f argocd-application.yaml`로 `automated` 다시 켜기 |
| 결과 | `Synced`, 포트 `30090` 반영 |

> ⚠️ **주의**: 그래서 #26 → #27(probe 일부러 틀리기)은 Git에는 남았지만, 그때는 OutOfSync라서 클러스터에는 적용되지 않았다. probe 실패 실험은 11주차 실습에서 확인했다 ([week11](../week11/)).

### ② 새 Pod가 CrashLoopBackOff
| 단계 | 내용 |
|---|---|
| 증상 | 동기화 후에도 화면이 안 바뀜. 새 Pod 하나가 `0/1 CrashLoopBackOff`, RESTARTS 7 |
| 확인 | 3단 루틴 `get pods` → `describe pod` → `logs --previous` → `ValueError: invalid literal for int() with base 10: 'tcp://10.104.15.113:6379'` |
| 원인 | #23에서 ConfigMap의 `REDIS_PORT` 줄이 빠짐. 쿠버네티스는 `redis` Service가 있으면 `REDIS_PORT=tcp://...` 환경 변수를 **자동으로** 넣는데, 앱이 이걸 숫자로 바꾸려다 죽음 |
| 조치 | ConfigMap에 `REDIS_HOST`, `REDIS_PORT: "6379"`, Deployment에 `secretRef`를 다시 넣는 PR #30 |
| 결과 | 새 Pod `Running`, 화면에 **"김혜인의 방명록"**, 보라색, 저장소 Redis |

### ③ ConfigMap을 바꿨는데 화면이 그대로 (11주차)
| 단계 | 내용 |
|---|---|
| 증상 | `THEME_COLOR`를 초록 → 파랑으로 바꿨는데 화면 그대로 |
| 확인 | ConfigMap은 `#2563eb`, `kubectl exec ... printenv THEME_COLOR`는 `#16a34a` |
| 원인 | 환경 변수는 Pod가 시작할 때 한 번만 읽음 |
| 조치 | `kubectl rollout restart deployment guestbook` |
| 결과 | 새 Pod에서 `#2563eb` |

### ④ probe 일부러 틀리기 (11주차)
| | readiness 실패 (Redis 0개) | liveness 실패 (경로 `/devops`) |
|---|---|---|
| 증상 | `READY 0/1`, RESTARTS 0 | `1/1`인데 RESTARTS 1 |
| 확인 | `Readiness probe failed ... 503`, endpoints 비어 있음 | `Liveness probe failed ... 404`, `will be restarted` |
| 조치 | `kubectl scale deployment redis --replicas=1` | 원래 deployment.yaml 다시 `apply` |

## 💭 8. 도구별 느낀 점
- **Docker / Compose**: "내 컴퓨터에선 되는데"가 사라짐. "켜짐(Started)"과 "준비됨(Healthy)"이 다르다는 걸 배움
- **Kubernetes**: Pod를 지워도 다시 생김(선언형). 문제는 `get → describe → logs` 순서로 찾음
- **GitHub Actions**: 일부러 문법 오류를 넣으니 빨간 X (PR #7). 사람보다 CI가 먼저 잡아 줌
- **Argo CD**: Git에 적힌 게 곧 배포라서 실수도 그대로 나감 (#23에서 빠진 한 줄이 CrashLoopBackOff로). 그리고 머지했다고 끝이 아니라 **Sync 상태까지** 봐야 함

## 🔁 9. 다시 한다면 무엇을 먼저?
1. 커밋 전에 `git diff`로 **바뀐 줄부터** 확인하기 (#23에서 `REDIS_PORT`가 빠진 걸 못 봤음)
2. 실습 환경을 바꿨으면(자동 동기화 끄기 등) **원래대로 돌려놓기**까지가 실습
3. 막히면 그때그때 에러 메시지와 명령어를 기록하기

---

## ✅ 핵심 요약
- **GitOps**: Git이 곧 진실. 머지하면 Argo CD가 맞추고, 실수도 그대로 배포된다
- **머지 ≠ 배포**: Argo CD의 `Synced` / `Healthy`까지 확인해야 끝
- **설정 ≠ 반영**: ConfigMap을 바꿔도 Pod를 새로 띄워야 앱이 읽는다
- **probe**: readiness는 손님을 안 보내고, liveness는 재시작한다
- **막히면**: `get pods` → `describe` → `logs --previous`
