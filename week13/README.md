# 13주차 - 깃옵스 (Argo CD)

## 1. 배운 내용
- **GitOps**: Git이 곧 진실. 클러스터는 항상 Git에 적힌 상태와 같아야 한다
- **Push vs Pull**: CI가 클러스터에 직접 배포하려면 CI에 권한을 줘야 한다.
  Argo CD는 클러스터 **안에서** Git을 보고 가져와 적용하므로(Pull) 바깥에 권한을 줄 필요가 없다
- **drift**: 손으로 바꿔서 Git과 달라진 상태 / **selfHeal**: Git대로 되돌림 / **prune**: Git에서 지운 건 클러스터에서도 지움
- **배포 전략**: Recreate / Rolling / Blue-Green / Canary (A/B 테스트는 배포가 아니라 실험)
- **모니터링**: 메트릭(숫자) / 로그(텍스트) / 트레이스(요청의 여정)

## 2. 내가 한 것
| PR | 실습 | 내용 |
|---|---|---|
| #9 | 앱 등록 기록 | [argocd-application.yaml](../argocd-application.yaml): `guestbook/k8s` 감시, prune·selfHeal 켬 |
| #8 | 실습 1 | replicas를 4로 바꾸는 PR만 머지 → Argo CD가 반영 |
| #10, #11 | 실습 4 prune | `hello` ConfigMap 추가 → Git에서 삭제 → 클러스터에서도 사라짐 |
| #12, #13 | 실습 5 이미지 배포 | 제목 `CI/CD` 코드 PR → CI가 이미지 게시 → `image:` 태그를 `3d6de8f`로 바꾸는 PR |

- Argo CD 상태: [argocd-app.txt](argocd-app.txt)
- 관련 커밋: [gitops-prs.txt](gitops-prs.txt)

**느낀 점**: 실습 1, 4, 5에서 나는 `kubectl`로 배포하지 않고 **PR 머지만** 했다. 배포 기록이 커밋으로 남는다.

## 3. 아직 못 한 것
- 실습 3 `git revert` 롤백, `kubectl top`, Grafana
