# 웹서비스설계 13주차 Docker 실습

Nginx 기본 이미지에 정적 웹페이지(`index.html`)를 넣어 Docker 이미지로 만들고, 이미지와 컨테이너의 차이, 포트 연결, 파일 격리, 재시작과 재생성, v1→v2 변경을 확인한 실습 저장소입니다.

## 파일 구성

| 파일 | 설명 |
|---|---|
| `Dockerfile` | `nginx:1.28-alpine`을 기본 이미지로 하고 `index.html`을 Nginx 웹 루트에 복사 |
| `.dockerignore` | 빌드 컨텍스트에 `Dockerfile`과 `index.html`만 포함 |
| `index.html` | 웹페이지 (현재 v2) |

```dockerfile
FROM nginx:1.28-alpine
COPY index.html /usr/share/nginx/html/index.html
```

- `FROM`: 기본 이미지를 지정합니다. Nginx 실행 환경과 설정은 이 이미지에서 가져옵니다.
- `COPY`: **빌드하는 시점의** 로컬 `index.html`을 이미지 안에 복사합니다. 빌드 뒤에 로컬 파일을 고쳐도 이미 만든 이미지나 실행 중인 컨테이너는 바뀌지 않습니다.

## 실행 방법

Docker Desktop(Linux 컨테이너) 또는 Docker Engine이 필요합니다. 이 폴더에서 실행합니다.

```bash
docker build -t wsd13ko:v2 .
docker run -d --name wsd13ko-v2 -p 127.0.0.1:18383:80 wsd13ko:v2
```

브라우저에서 <http://127.0.0.1:18383> 에 접속하면 `Release v2 is online.`이 표시됩니다.

정리:

```bash
docker stop wsd13ko-v2
docker rm wsd13ko-v2
docker image rm wsd13ko:v2
```

## 포트

| 컨테이너 | 호스트 포트 → 컨테이너 포트 |
|---|---|
| A (`wsd13ko:v1`) | 18381 → 80 |
| B (`wsd13ko:v1`) | 18382 → 80 |
| v2 (`wsd13ko:v2`) | 18383 → 80 |

Windows에서는 Hyper-V/WSL이 일부 포트 범위를 예약할 수 있습니다(`netsh interface ipv4 show excludedportrange protocol=tcp`로 확인). 처음 실습할 때 18381이 예약 범위(18293–18392)에 들어 있어 `ports are not available` 오류가 났습니다. 재부팅한 뒤에는 예약 범위가 바뀌어 원래 포트를 그대로 사용했습니다. 포트가 막히면 호스트 쪽 번호만 바꾸고 컨테이너 포트 80은 유지합니다.

## v1 → v2 변경 내용

`index.html`의 제목 한 줄만 바꿨습니다. 커밋 이력에서도 확인할 수 있습니다.

```diff
-  <h1>Release v1 is online.</h1>
+  <h1>Release v2 is online.</h1>
```

| 커밋 | 내용 |
|---|---|
| v1 | 제공된 시작 코드 (`Release v1 is online.`) |
| v2 | 제목 문구를 `Release v2 is online.`으로 변경 |

변경 사항을 서비스에 반영하려면 **파일 수정·저장 → 이미지 다시 빌드 → 새 이미지로 컨테이너 실행**, 이 세 단계가 모두 필요합니다. 이미 실행 중인 v1 컨테이너는 v2 이미지를 빌드해도 자동으로 바뀌지 않습니다.
