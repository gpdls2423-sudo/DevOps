# 10주차 - 쿠버네티스 배포와 서비스
- **Deployment**: 원하는 Pod 개수(replicas)를 선언하면 쿠버네티스가 계속 맞춰 준다
- **Service**: Pod는 이름과 IP가 바뀌므로 Service가 고정 주소를 주고 요청을 나눠 준다 (NodePort 30080 → 80 → 5000)
- **롤링 업데이트 / 롤백**: `kubectl rollout status`, `kubectl rollout undo`
- 설정 파일: [deployment.yaml](../guestbook/k8s/deployment.yaml), [service.yaml](../guestbook/k8s/service.yaml)
- 아직 못 한 것: v1 → v2 롤링 업데이트와 롤백 기록
