cat > ~/devops/week07/README.md << 'EOF'
# 7주차 - Docker Compose (방명록 + Redis + nginx)

## 이번 주에 한 것
지난주에는 방명록 컨테이너를 재시작하면 글이 다 사라지는 문제가 있었다.
이번 주에는 docker compose로 web, redis, nginx 컨테이너를 한 번에 띄우고,
redis 데이터를 볼륨에 저장해서 컨테이너를 지워도 글이 남도록 만들었다.

- `compose.yaml` : web / redis / nginx 서비스 정의
- `nginx.conf` : 8080으로 들어온 요청을 web 컨테이너들에게 나눠 주는 설정
- `.env.example` : 필요한 환경 변수 이름만 적어 둔 양식 (실제 값은 `.env`에만 있음)

## 1. docker compose ps 결과
`docker compose up -d --scale web=3` 실행 후 결과 → [compose-ps.txt](compose-ps.txt)

redis와 web 3개가 모두 `(healthy)`로 나왔다.
healthy는 컨테이너가 그냥 켜진 게 아니라, healthcheck의 test 명령이 성공(종료 코드 0)해서
실제로 요청을 받을 준비가 됐다는 뜻이다.
그래서 `depends_on`에 `condition: service_healthy`를 걸어 두면
redis가 준비된 다음에 web이 뜨고, web이 준비된 다음에 nginx가 뜬다.
처음에는 `(health: starting)`이었다가 몇 초 지나니까 `(healthy)`로 바뀌었다.

## 2. scale 결과 (web 3개)
web을 3개로 늘리려고 했더니 처음에는 web 3개가 전부 호스트의 8080을 쓰려고 해서
`port is already allocated` 오류가 났다. (4주차 포트 충돌이랑 같은 원리)
그래서 web은 `ports` 대신 `expose`로 안쪽에서만 열고,
앞에 nginx를 문지기로 두어서 8080 하나로 들어온 요청을 web 3개에게 나눠 주게 했다.

![docker ps 결과](images/docker-ps.png)

브라우저에서 새로고침할 때마다 화면의 Host 값이 바뀌었고,
`docker ps`로 본 web-1, web-2, web-3의 컨테이너 ID와 같았다.
nginx가 요청을 web들에게 번갈아 보내서(로드 밸런싱) 매번 다른 컨테이너가 응답한 것이다.

![scale 결과 1](images/scale-1.png)
![scale 결과 2](images/scale-2.png)

신기했던 점은 어느 web이 응답해도 방명록 글은 똑같이 보였다는 것이다.
web은 3개지만 데이터는 redis 하나에 저장되어 있기 때문이다. (앱은 여러 개, DB는 한 개)

## 3. down 후 up vs down -v 후 up
방명록에 글을 하나 남긴 뒤 두 가지를 비교해 봤다.

| 명령 | 지워지는 것 | 다시 up 했을 때 |
|---|---|---|
| `docker compose down` → `up` | 컨테이너, 네트워크 | 글이 그대로 남아 있음 |
| `docker compose down -v` → `up` | 컨테이너, 네트워크, **볼륨** | 글이 사라짐 |

![down 후 up](images/down.png)
![down -v 후 up](images/down-v.png)

redis 데이터는 컨테이너 안이 아니라 `redis-data` 볼륨(컨테이너 밖)에 저장된다.
그래서 `down`으로 컨테이너를 지워도 볼륨은 남아서 글이 유지되고,
`-v`를 붙이면 볼륨까지 지워져서 데이터도 같이 사라진다.
`down -v`는 되돌릴 수 없으니까 실제 서비스에서는 정말 조심해서 써야 할 것 같다.

## 4. .env를 Git에 올리지 않는 이유
처음 compose.yaml에는 redis 비밀번호(`devops1234`)가 그대로 적혀 있었다.
이 파일을 GitHub에 올리면 비밀번호가 전 세계에 공개되고,
나중에 파일에서 지워도 Git 이력에 남아서 누구나 볼 수 있다.

그래서 비밀번호 같은 값은 `.env` 파일로 빼고 `.gitignore`에 `.env`를 넣어서 Git에 안 올라가게 했다.
compose.yaml에는 `${REDIS_PASSWORD}`처럼 빈칸만 남겨 두면
`docker compose up` 할 때 같은 폴더의 `.env` 값이 자동으로 채워진다.
다른 사람은 `.env.example`을 보고 어떤 값이 필요한지 알 수 있다.
설정 파일은 Git에 올리고, 비밀 값은 Git 밖에 둔다는 원칙을 배웠다.

## 느낀 점
명령어를 여러 번 치는 대신 compose.yaml 파일 하나에 원하는 상태를 적어 두니까
`docker compose up -d` 한 줄로 네트워크, 볼륨, 컨테이너가 한 번에 만들어져서 편했다.
YAML은 들여쓰기 한 칸만 틀려도 오류가 나서, 실행 전에 `docker compose config -q`로
미리 검사하는 습관을 들여야겠다고 생각했다.
EOF
