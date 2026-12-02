# 10주차 - 쿠버네티스 배포와 서비스 / 왜 굳이

## 1. 배운 내용
- **Deployment**: 원하는 Pod 개수(replicas)를 선언하면 쿠버네티스가 계속 맞춰 준다
- **Service**: Pod는 지워지고 새로 생기면서 이름과 IP가 바뀐다. Service가 고정된 주소를 주고 여러 Pod로 요청을 나눠 준다
  - `NodePort 30080` → Service `port 80` → Pod `targetPort 5000`
  - Service는 `selector: app=guestbook` 라벨로 Pod를 찾는다
- **scale**: `kubectl scale deployment guestbook --replicas=5`
- **롤링 업데이트**: 새 Pod를 조금씩 늘리고 옛 Pod를 조금씩 줄여서 서비스를 멈추지 않고 버전을 바꾼다
- **롤백**: `kubectl rollout undo deployment/guestbook`, 기록은 `kubectl rollout history`

## 2. 저장소에 있는 것
- [guestbook/k8s/deployment.yaml](../guestbook/k8s/deployment.yaml): Deployment (지금은 replicas 4, 이미지 태그 `3d6de8f`)
- [guestbook/k8s/service.yaml](../guestbook/k8s/service.yaml): NodePort 30080 Service

## 3. 왜 굳이 (10 교안)
- **Docker**: "내 컴퓨터에서는 되는데"를 없애려고, 실행 환경을 이미지로 묶는다
- **Git/GitHub**: 누가, 언제, 왜 바꿨는지 기록이 남고 되돌릴 수 있다
- **터미널**: 클릭은 기록과 반복이 어렵지만 명령어는 스크립트로 자동화할 수 있다
- **Compose**: 컨테이너 여러 개를 파일 하나로 선언한다
- **쿠버네티스**: 서버가 여러 대이거나 Pod가 죽어도 원하는 상태를 유지한다
- 결국 도구들은 **코드 → 이미지 → 배포 → 운영**으로 이어진다

## 4. 혼자 해보기 진행 상황
| 과제 | 상태 |
|---|---|
| replicas 5로 늘리고 `get pods` 캡처 | 아직 못 함 |
| Service로 요청해서 서로 다른 Pod hostname 기록 | 아직 못 함 |
| Pod 강제 삭제 후 되살아나는 것 확인 | 9주차에서 확인 ([week09](../week09/)) |
| v1 → v2 롤링 업데이트 후 `rollout history` | 아직 못 함 |
| 롤백 | 아직 못 함 |

> 시간이 부족해서 롤링 업데이트와 롤백은 아직 기록하지 못했습니다. 실습 후 이 표를 채울 예정입니다.
