# 13주차 - 깃옵스 (Argo CD)
- **GitOps**: Git이 곧 진실. Argo CD가 클러스터 안에서 Git을 보고 맞춘다 (Pull 방식)
- **selfHeal**: 손으로 바꾼 것을 되돌림 / **prune**: Git에서 지운 것은 클러스터에서도 지움

| PR | 실습 |
|---|---|
| #9 | [argocd-application.yaml](../argocd-application.yaml) 등록 기록 |
| #8 | replicas 4로 바꾸는 PR만 머지 → Argo CD가 반영 |
| #10, #11 | hello ConfigMap 추가 → 삭제 (prune) |
| #12, #13 | 제목 CI/CD 변경 → 이미지 태그 `3d6de8f`로 배포 |

- 아직 못 한 것: git revert 롤백, kubectl top, Grafana
