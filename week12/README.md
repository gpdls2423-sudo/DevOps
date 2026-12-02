# 12주차 - 깃허브 액션 (CI)

## 1. 배운 내용
- **CI**: 작은 변경을 자주 합치고, 합칠 때마다 자동으로 검사·테스트·빌드
- 워크플로: [build.yml](../.github/workflows/build.yml)
  - `runs-on: ubuntu-latest` → GitHub가 빌려주는 서버에서 실행
  - 순서: 코드 가져오기 → `ruff` 문법 검사 → `unittest` → buildx 빌드 → ghcr.io 푸시
  - PR에서는 검사·빌드만, **main에 머지될 때만 푸시**
  - 이미지 태그 = **커밋 해시** → 어떤 코드로 만든 이미지인지 바로 앎 (`latest`는 모름)
- 종료 코드가 0이 아니면 실패(빨간 X)
- **Branch Protection**: main 직접 push 금지 → 브랜치 → PR → CI 통과 → 머지

## 2. 내가 한 것
| PR | 내용 |
|---|---|
| #6 | CI 파이프라인 추가 (`build.yml`, `tests/test_app.py`) |
| #7 | 일부러 문법 오류 → 빨간 X 확인 → 수정 |

실행 기록: [run-list.txt](run-list.txt)

## 3. 막혔던 것
보호 규칙을 건 뒤 7주차를 main에 직접 push했다가 `GH006: Protected branch update failed`로 거절됐다.
로컬엔 커밋이 있는데 GitHub엔 없어서 헤맸고, 브랜치 → PR → 머지로 해결했다 (PR #14).
