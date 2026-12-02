# 11주차 - 쿠버네티스 설정과 상태 점검

## 1. 배운 내용
- **ConfigMap**: 설정값(제목, 색 등)을 이미지 밖으로 빼서, 다시 빌드하지 않고 설정만 바꾼다
- **Secret**: 비밀번호 같은 값을 따로 둔다
  - 값은 **base64 인코딩일 뿐 암호화가 아니다.** `base64 -d`면 바로 보인다
  - 그래서 `secret.yaml`은 `.gitignore`에 넣고 `secret.yaml.example`(CHANGE_ME)만 올린다
- **Probe**
  - **readiness**: 준비됐나? 실패하면 `READY 0/1`, 요청을 안 보냄 (재시작 X)
  - **liveness**: 살아 있나? 실패하면 재시작 → `RESTARTS` 증가

## 2. 트러블슈팅 3단 루틴 (내 말로)
1. `kubectl get pods`: **지금 어떤 상태**인지 본다 (Running? Pending? CrashLoopBackOff?)
2. `kubectl describe pod <이름>`: 맨 아래 **Events**에서 **왜** 그런지 본다
3. `kubectl logs <이름>`: **앱이 뭐라고 했는지** 본다 (재시작됐으면 `--previous`)

## 3. 아직 못 한 것
- Secret `base64 -d` 화면, ConfigMap으로 제목/색 바꾸기, probe 실패 실험 (시간 부족)
