# ---------------------------------------------------------------
# 학생 과제: 아래 각 줄이 무엇을 하는지 주석으로 설명을 달아보세요.
# ---------------------------------------------------------------

FROM python:3.12-slim 
# 시작 재료 (파이썬3.12가 깔린 가벼운(slim)이미지)
             
WORKDIR /app
#이미지 안의 작업 폴더를 /app 으로 (없으면 만들고 cd처럼 이동)

COPY requirements.txt .
#필요한 라이브러리 목록 파일만 먼저 복사 (캐시때문에)
RUN pip install --no-cache-dir -r requirements.txt
#빌드할 떄 라이브러리 (flask,redis  설치)
# --no-cache-dir : pip가 다운로드한 설치 파일을 보관하지 않게 하는 옵션 
#어차피 다시 안쓰니까 이미지 크기가 줄어든다. 

COPY . .
#나머지 코드 전부 내 폴더 -> 이미지를 /app 으로

RUN useradd -m appuser
#appuser라는 일반 사용자 계정 만들기
#
USER appuser
#이후 앱을 root가 아닌 appuser로 진행
#루트로 실행하면 위험하기 떄문에 root가 아닌 appuser로 실행 
#(2주차의 최소권한원칙) - 항상 root로 일하지 않기 

ENV APP_TITLE="김혜인의 방명록" \
    THEME_COLOR="#E91E63"
#제목,색같은 환경변수 기본 값을 이미지에 굽는다

EXPOSE 5000
#"5000번 쓸 예정" 메모일 뿐이고 진짜 열기는 -p

CMD ["python", "app.py"]
#컨테이너 시작할 떄 마다 앱실행 (배열 형태)
