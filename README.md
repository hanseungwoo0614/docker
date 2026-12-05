# 13주차 Docker 실습 (웹서비스설계)

Nginx 기본 이미지에 HTML 한 장을 넣어 실행하는 실습입니다. 같은 이미지로 만든 컨테이너의 격리, 재시작과 재생성의 차이, v1 → v2 변경 과정을 확인했습니다.

## 파일

| 파일 | 내용 |
|---|---|
| `Dockerfile` | `FROM nginx:1.28-alpine` 기본 이미지에서 시작해, `COPY`로 `index.html`을 Nginx 웹 폴더(`/usr/share/nginx/html/`)에 넣습니다. |
| `.dockerignore` | `Dockerfile`과 `index.html`만 빌드에 사용합니다. |
| `index.html` | 화면에 표시되는 페이지입니다. 현재 버전은 v2입니다. |
| `README.txt` | 제공된 시작 안내입니다. |

## 실행 방법

Docker Desktop(Linux 컨테이너)을 실행한 뒤 이 폴더에서 아래 명령을 실행합니다.

```sh
docker build -t wsd13ko:v2 .
docker run -d --name wsd13ko-v2 -p 127.0.0.1:18383:80 wsd13ko:v2
```

브라우저에서 http://127.0.0.1:18383 을 열면 `Release v2 is online.`이 보입니다. `18383`은 내 컴퓨터(호스트) 포트이고, `80`은 컨테이너 안 Nginx의 포트입니다.

정리:

```sh
docker stop wsd13ko-v2
docker rm wsd13ko-v2
docker image rm wsd13ko:v2
```

## v1 → v2 변경 기록

- **v1** (커밋 `fd67eb3`): `<h1>Release v1 is online.</h1>`
- **v2**: `<h1>Release v2 is online.</h1>`. `index.html`의 이 한 줄만 바꿨습니다.
- 실습에서는 컨테이너 A(18381)를 v1으로, v2 컨테이너(18383)를 v2로 동시에 실행해 비교했습니다. 로컬 파일만 고쳤을 때는 실행 중인 A가 바뀌지 않았고, v2 이미지를 새로 빌드해 새 컨테이너로 실행해야 v2가 보였습니다.
