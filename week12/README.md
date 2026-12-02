# 12주차 - 깃허브 액션 (CI)
- 워크플로: [build.yml](../.github/workflows/build.yml): ruff 검사 → unittest → 빌드 → main 머지 시 ghcr.io 푸시
- 이미지 태그 = 커밋 해시 (어떤 코드로 만든 이미지인지 바로 앎)
- **PR #6**: CI 파이프라인 추가 / **PR #7**: 일부러 문법 오류 → 빨간 X → 수정
- main 보호 규칙 설정 → 직접 push하면 `GH006`으로 거절됨 → 브랜치 → PR → 머지로 해결 (PR #14)
