# 11주차 - 쿠버네티스 설정과 상태 점검
- **ConfigMap**: 설정값을 이미지 밖으로 빼서 다시 빌드하지 않고 바꾼다
- **Secret**: base64 인코딩일 뿐 암호화가 아니다 → `secret.yaml`은 Git에 올리지 않는다
- **readiness**: 실패하면 READY 0/1 (요청 안 보냄) / **liveness**: 실패하면 재시작 (RESTARTS 증가)
- **3단 루틴**: `get pods`(상태) → `describe pod`(Events로 원인) → `logs`(앱의 말)
- 아직 못 한 것: ConfigMap/Secret/probe 실습 기록
