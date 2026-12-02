# 12주차 - 깃허브 액션 (CI)

## 1. 배운 내용
- **CI**: 작은 변경을 자주 합치고, 합칠 때마다 자동으로 검사·테스트·빌드한다
- 워크플로 파일: [.github/workflows/build.yml](../.github/workflows/build.yml)
  - `runs-on: ubuntu-latest` → GitHub가 빌려주는 서버(러너)에서 실행
  - 순서: 코드 가져오기 → `ruff` 문법 검사 → `unittest` 테스트 → buildx 멀티 플랫폼 빌드 → ghcr.io 푸시
  - PR에서는 검사와 빌드만 하고, **main에 머지될 때만 푸시**한다
  - 이미지 태그는 **커밋 해시**(`type=sha`) → 어떤 코드로 만든 이미지인지 바로 안다 (`latest`는 뭔지 모름)
- 각 단계의 **종료 코드가 0이 아니면** 실패(빨간 X)
- **Branch Protection**: main에 직접 push 금지 → 브랜치 → PR → CI 통과 → 머지

## 2. 내가 한 것 (GitHub 기록)
| PR | 내용 |
|---|---|
| #6 | CI 파이프라인 추가 (`build.yml`, `tests/test_app.py`) |
| #7 | 일부러 문법 오류를 넣어서 CI가 빨간 X가 되는 것 확인 → 수정 |
| - | main 보호 규칙 설정. 그 뒤로 main에 직접 push하면 `GH006`으로 거절됨 |

## 3. 막혔던 것
- 보호 규칙을 건 뒤 7주차를 main에 직접 push했다가 `GH006: Protected branch update failed`로 거절됐다.
  로컬에는 커밋이 있는데 GitHub에는 없어서 한참 헤맸다. 브랜치 → PR → 머지로 올려서 해결했다 (PR #14).
