# 11주차 - 쿠버네티스 설정과 상태 점검

## 1. 배운 내용
- **ConfigMap**: 설정값(APP_TITLE, THEME_COLOR 등)을 이미지 밖으로 빼서, 이미지를 다시 빌드하지 않고 설정만 바꾼다
- **Secret**: 비밀번호 같은 값을 따로 관리한다
  - 그런데 Secret의 값은 **base64 인코딩일 뿐 암호화가 아니다.** `base64 -d` 한 줄이면 원래 값이 보인다
  - 그래서 `secret.yaml`은 Git에 올리면 안 되고, `.gitignore`에 넣고 `secret.yaml.example`(CHANGE_ME)만 올린다
- **Probe**
  - **readiness**: "요청 받을 준비가 됐나?" 실패하면 `READY 0/1`, Service가 요청을 안 보낸다 (재시작은 안 함)
  - **liveness**: "살아 있나?" 실패하면 컨테이너를 재시작해서 `RESTARTS`가 늘어난다
- **트러블슈팅 3단 루틴**
  1. `kubectl get pods`: 지금 상태가 뭔지 (Running? Pending? CrashLoopBackOff?)
  2. `kubectl describe pod <이름>`: 맨 아래 Events에서 왜 그런지
  3. `kubectl logs <이름>`: 앱이 뭐라고 했는지 (재시작됐으면 `--previous`)

## 2. 혼자 해보기 진행 상황
| 과제 | 상태 |
|---|---|
| Secret을 `base64 -d`로 읽은 화면 | 아직 못 함 |
| ConfigMap만 바꿔서 제목/색 변경 | 아직 못 함 |
| readiness 실패(READY 0/1), liveness 실패(RESTARTS 증가) | 아직 못 함 |
| 3단 루틴을 내 말로 | 위에 정리함 |

> 저장소의 `deployment.yaml`에는 아직 ConfigMap/Secret 연결(`envFrom`)과 probe가 없습니다. 실습 후 기록할 예정입니다.
