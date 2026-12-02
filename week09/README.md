# 9주차 - 쿠버네티스 첫 배포

## 사용한 도구
- **minikube** (Docker 드라이버): 컨테이너 하나를 서버(노드) 1대처럼 써서 그 위에 클러스터를 올림
- **kubectl**: 클러스터에 명령을 보내는 리모컨

## 1. 노드 확인
결과: [get-nodes.txt](get-nodes.txt). `minikube` 노드가 `Ready` 상태다.

## 2. 자가 치유
guestbook Pod 하나를 `kubectl delete`로 지웠다.
- 지우기 전: [before.txt](before.txt)
- 지운 후: [after.txt](after.txt)

지운 Pod 대신 **이름이 다른 새 Pod**가 생겼다(AGE가 짧은 것). "다시 살려라"고 명령한 적은 없다.
Deployment에 "Pod가 이만큼 있어야 한다"고 선언만 했는데, 개수가 모자라니까 쿠버네티스가 알아서 새로 만든 것이다.

## 3. 선언형을 내 말로
"어떻게 하라"고 하나하나 시키는 게 아니라 "이런 상태여야 해"라고 결과만 적어 두면, 쿠버네티스가 계속 그 상태로 맞춘다.
에어컨을 24도로 맞춰 두면 알아서 24도를 유지하는 것과 비슷하다.

## 4. 막혔던 것
- 도커 실습 때 ghcr.io에 올린 내 이미지가 **Private**이라서 pull이 `denied`로 실패했다.
  쿠버네티스도 이미지를 못 받으면 `ImagePullBackOff`가 나기 때문에, 패키지를 Public으로 바꿔 두었다.
