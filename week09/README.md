# 9주차 - 쿠버네티스 첫 배포

## 사용한 도구
- minikube (Docker 드라이버) : 도커 컨테이너 하나를 서버(노드) 1대처럼 써서 그 위에 클러스터를 올렸다
- kubectl : 클러스터에 명령을 보내는 리모컨

## 1. kubectl get nodes
결과 → [get-nodes.txt](get-nodes.txt)

`minikube` 노드가 `Ready` 상태로 나왔다. 노드 1대가 본부(Control Plane) 역할도 하고 Pod도 실행한다.

## 2. 자가 치유 (Pod를 지우면 새 Pod가 생긴다)
`kubectl delete pod`로 guestbook Pod 하나를 지우고, 다른 터미널에서 `kubectl get pods -w`로 지켜봤다.

![자가 치유](images/self-heal.png)

지운 Pod는 `Terminating`이 되고, 바로 새 이름의 Pod가 `Pending` → `Running`으로 만들어졌다.
나는 "다시 살려라"는 명령을 하지 않았다. Deployment에 "Pod가 이 개수만큼 있어야 한다"고 선언만 했는데,
쿠버네티스가 개수가 모자라니까 알아서 하나를 새로 만든 것이다.
새 Pod는 이름이 다르다. 되살린 게 아니라 **새로 만든 것**이다.

`kubectl run`으로 만든 Pod는 지우면 다시 안 살아나지만,
Deployment로 만든 Pod는 원하는 개수를 계속 유지해 준다는 차이를 알게 됐다.

## 3. 쿠버네티스에서 뜬 내 방명록
`kubectl port-forward deployment/guestbook 8080:5000`으로 접속했다.

![방명록](images/browser.png)

화면의 Pod/Host 배지에 Pod 이름이 나온다. 도커에서는 컨테이너 ID였는데 쿠버네티스에서는 Pod 이름이 hostname이 된다.
Pod를 지우면 Pod는 다시 생기지만 port-forward 연결은 끊겨서 다시 실행해야 했다.
Deployment는 Pod 개수를 유지할 뿐이고, 고정된 접속 주소는 Service가 맡는다는 걸 다음 주에 배운다.

## 4. 선언형을 내 말로
"어떻게 하라"고 하나하나 시키는 게 아니라 "이런 상태가 되어 있어야 해"라고 원하는 결과만 적어 두면,
쿠버네티스가 그 상태를 계속 맞춰 주는 방식이다.
에어컨 온도를 24도로 맞춰 두면 덥든 춥든 에어컨이 알아서 24도를 유지하는 것과 비슷하다.

## 5. 막혔던 것과 해결
- 도커 실습 때 ghcr.io에 처음 올린 내 이미지가 비공개(private)라서 pull이 `denied`로 실패한 적이 있다.
  쿠버네티스도 같은 이유로 이미지를 못 받으면 `ImagePullBackOff`가 나기 때문에,
  패키지를 Public으로 바꿔 두고 이미지 주소와 태그(v1까지)를 정확히 썼다.
