# 11주차 - 쿠버네티스 설정과 상태 점검

## 혼자 해보기 기록
| 과제 | 결과 | 기록 |
|---|---|---|
| Secret을 base64 -d로 읽기 | 비밀번호가 그대로 보임 → base64는 인코딩일 뿐 암호화가 아님 | [0-configmap-secret.txt](0-configmap-secret.txt) |
| ConfigMap만 바꿔서 색 바꾸기 | patch 직후 Pod 안은 옛날 값(#16a34a) → rollout restart 후 새 값(#2563eb) | [2-configmap-change.txt](2-configmap-change.txt) |
| readiness 실패 | redis를 0개로 줄이자 READY 0/1, 재시작은 안 함 | [3-readiness.txt](3-readiness.txt) |
| liveness 실패 | 경로를 /devops로 틀리게 하자 RESTARTS 증가 | [4-liveness.txt](4-liveness.txt) |

※ 화면 캡처 대신 터미널 출력을 텍스트로 저장했습니다.

## 배운 것
- **ConfigMap**: 설정을 이미지 밖으로 빼서, 다시 빌드하지 않고 바꾼다. 단, 환경 변수는 Pod가 시작할 때 읽으므로 바꾼 뒤 rollout restart가 필요하다.
- **Secret**: base64 인코딩일 뿐이라 누구나 풀 수 있다 → secret.yaml은 .gitignore에 넣고 secret.yaml.example만 올렸다.
- **readiness**: 실패하면 Endpoints에서 빠져 요청을 받지 않는다 (READY 0/1).
- **liveness**: 실패하면 컨테이너를 재시작한다 (RESTARTS 증가).

## 트러블슈팅 3단 루틴 (내 말로)
1. `kubectl get pods`로 어디가 아픈지 본다 (STATUS, READY, RESTARTS).
2. `kubectl describe pod`의 Events를 본다. 컨테이너가 뜨기 전 문제(ImagePullBackOff, CreateContainerConfigError, Pending)는 여기서 답이 나온다.
3. 컨테이너가 뜬 뒤 죽는 문제(CrashLoopBackOff)는 `kubectl logs --previous`로 앱이 남긴 에러를 본다.
