# 10주차 - 쿠버네티스 배포와 서비스

## 배운 것
- **apply**: "이 파일처럼 돼 있게 해" (선언형). 차이만 반영하고 여러 번 해도 같음 (`unchanged` / `configured`)
- **Deployment → ReplicaSet → Pod**: Deployment가 ReplicaSet을, ReplicaSet이 Pod 개수를 유지
- **Service**: Pod는 IP가 바뀌므로 고정 주소를 주고, selector(`app=guestbook`)로 찾은 Pod에 요청을 나눠 줌
- **포트 세 개**: nodePort(노드 바깥 문, 30000~32767) → port(서비스의 문, 80) → targetPort(컨테이너의 문, 5000)
- **롤링 업데이트**: 새 Pod가 준비되면 옛 Pod를 하나씩 내림 → 서비스가 멈추지 않음
- **롤백**: 옛 ReplicaSet을 0개로 남겨 두었다가 다시 늘림

## 혼자 해보기 기록
| 과제 | 기록 |
|---|---|
| replicas 5로 늘리고 `get pods` | [1-replicas5.txt](1-replicas5.txt) |
| Service를 통과한 요청에서 서로 다른 Pod hostname | [2-lb-check.txt](2-lb-check.txt) |
| Pod 하나 강제 삭제 → 새 Pod 생성 | [3-self-heal.txt](3-self-heal.txt) |
| 롤링 업데이트 후 `rollout history` | [4-rolling.txt](4-rolling.txt) |
| 롤백 | [5-rollback.txt](5-rollback.txt) |

## 막혔던 것: 롤링 업데이트가 3 out of 5에서 멈춤
| 단계 | 내용 |
|---|---|
| 증상 | `kubectl set image ... :v3` 후 `rollout status`가 `3 out of 5 new replicas have been updated`에서 멈춤 |
| 확인 | `kubectl get pods` → 새 Pod 3개 `ImagePullBackOff`, **옛 Pod 4개는 Running** / `minikube image load` → `image ... v3 was not found` |
| 원인 | v3 이미지가 내 PC에도 ghcr.io에도 없었음 (push는 credential 에러로 실패) |
| 조치 | 내 PC에 있던 v2를 `minikube image load` → `kubectl set image ... :v2` → `successfully rolled out` |
| 배운 점 | 새 Pod가 준비되지 않으면 **옛 Pod를 내리지 않아서 서비스가 멈추지 않았다** (롤링 업데이트의 안전장치) |

## rollout history에서 알게 된 것
- 되돌리거나 예전과 같은 설정으로 돌아가면, 그 예전 번호가 **새 번호로 옮겨 간다** (번호가 띄엄띄엄 남음)
- `change-cause`는 Deployment에 붙는 메모라서, 바꿀 때마다 **새로 써야** 한다. 안 쓰면 이전 메모가 다음 번호에 따라옴
- 실습 동안 Argo CD 자동 동기화를 껐다가, 다시 켜니 **Git 상태(3d6de8f, replicas 3)로 자동 복구**됐다 (selfHeal)
