# Unifying Storage

Unifying Storage는 macOS의 공유 저장소와 Git 작업 공간을 브라우저에서 관리하는 자체 호스팅 웹 앱입니다. NAS처럼 파일을 탐색하고 대용량 데이터셋을 주고받으며, 같은 화면에서 프로젝트와 Mac의 서비스 상태를 확인할 수 있습니다. 폴더별 API 키를 발급하면 학습 스크립트나 자동화 작업에서도 같은 데이터를 사용할 수 있습니다.

## 실행 화면

![브라우저에서 labels.csv를 연 Unifying Storage 파일 미리보기](docs/screenshots/storage-hub.jpg)

로컬에서 앱을 실행해 예제 데이터셋의 `labels.csv`를 미리 본 화면입니다.

## 주요 기능

### 공유 파일 탐색

- 경로 표시줄로 폴더를 오가고 현재 폴더의 항목을 이름으로 검색합니다. 웹에서 폴더를 만들고 파일·폴더 이름을 바꾸거나 삭제할 수 있습니다.
- 개별 파일은 바로 내려받고, 폴더는 서버에서 ZIP으로 묶어 내려받습니다. Markdown·CSV·JSON 같은 텍스트는 10 MiB까지 미리 볼 수 있으며, MP3는 브라우저에서 재생합니다.
- 공유 폴더를 Git 작업 공간에 복사해 프로젝트 목록에 추가할 수 있습니다.

### 파일·ZIP 업로드

- 일반 파일을 여러 개 선택하거나 **ZIP 폴더 선택**으로 압축된 데이터셋을 올립니다. 브라우저는 파일을 32 MiB 단위로 나눠 파일 최대 10개를 동시에 보내고, 각 파일에서 최대 3개 조각을 병렬 전송합니다.
- 파일별 진행률과 전체 전송 속도·예상 시간을 표시합니다. 취소하면 진행 중인 요청과 서버에 남은 업로드 세션을 정리합니다.
- 서버는 임시 디렉터리에 세션 정보와 조각을 기록하고, 조립 후 크기를 확인합니다. 서버가 다시 시작돼도 같은 세션 ID로 기존 세션을 불러올 수 있습니다. 브라우저를 새로고침한 경우에는 새 업로드를 시작해야 합니다.
- ZIP은 macOS의 `ditto`로 풉니다. 최상위 폴더가 하나면 그 이름을 사용하고, 그 외에는 ZIP 파일명으로 폴더를 만듭니다. 심볼릭 링크·특수 파일이 있거나 대상 이름이 겹치면 업로드가 실패합니다. 업로드 가능한 데이터 크기는 공유 볼륨과 업로드 작업용 임시 볼륨의 여유 공간에 영향을 받습니다.

### Git 프로젝트와 호스트 상태

- 빈 프로젝트를 만들면 서버가 `git init`을 실행합니다. GitHub SSH·HTTPS 주소로 저장소를 복제하고 현재 브랜치와 변경 항목 수를 확인할 수 있습니다.
- 대시보드는 저장공간 사용량과 macOS 메모리 압력, 가동 시간, Tailscale·SSH·Colima 상태를 표시합니다. Colima가 설치돼 있으면 Docker 환경을 시작하거나 중지할 수 있습니다.
- 호스팅 카드에서 Cloudflare 설정에 등록된 주소와 로컬 서비스 매핑, 실행 중인 Docker 컨테이너, TCP 리스너를 함께 확인합니다.

### 접근과 폴더 API

- 웹 관리 화면은 단일 `Administrator` 계정으로 접속합니다. 로그인 세션은 12시간 유지되며 `HttpOnly`, `Secure`, `SameSite=Strict` 쿠키를 사용합니다.
- 폴더 API는 읽기 전용 키와 읽기·쓰기·삭제 키를 지원합니다. 목록 조회, 파일 다운로드, `HEAD`·`Range` 요청, 새 파일 업로드와 하위 항목 삭제에 사용할 수 있습니다.
- 파일 경로를 지정한 루트 기준으로 검사하며, 삭제 시 공유 루트와 관리 경로(`Developer/mac-hub` 및 상위 폴더), 프로젝트 `mac-hub`를 보호합니다.

## 로컬 실행

### 준비 환경

- macOS, Node.js 22.13 이상, npm
- 공유할 로컬 폴더 또는 쓰기 가능한 외장 볼륨
- Git 프로젝트 기능에는 Git, Docker 제어에는 Colima와 Docker CLI가 필요합니다. Tailscale과 Cloudflare Tunnel은 원격 연결이 필요할 때 준비합니다.

빌드와 데이터 경로 설정을 진행합니다. 아래 예시는 Mac 홈 아래에 테스트용 폴더를 만듭니다.

```bash
git clone https://github.com/yiseowon/unifying-storage.git
cd unifying-storage
npm ci
npm run build

export HUB_PROJECT_ROOT="$HOME/UnifyingStorageDemo/projects"
export HUB_SHARED_ROOT="$HOME/UnifyingStorageDemo/shared"
export HUB_ADMIN_FILE="$HOME/UnifyingStorageDemo/config/admin.json"
export HUB_API_KEYS_FILE="$HOME/UnifyingStorageDemo/config/api-keys.json"
export HUB_HOST="127.0.0.1"
export HUB_PORT="8787"

mkdir -p "$HUB_PROJECT_ROOT" "$HUB_SHARED_ROOT/datasets"
printf 'id,label\n1,coast\n2,forest\n' > "$HUB_SHARED_ROOT/datasets/labels.csv"
```

최초 1회 비밀번호를 입력해 `Administrator` 계정을 생성합니다. 입력값은 터미널에 표시되지 않습니다.

```bash
read -r -s HUB_ADMIN_PASSWORD
printf '\n'
printf '%s' "$HUB_ADMIN_PASSWORD" | node hub-server.mjs --setup-admin
unset HUB_ADMIN_PASSWORD
```

```bash
npm run hub
```

브라우저에서 `http://localhost:8787`을 열고 설정한 비밀번호로 로그인합니다. **파일 → datasets → labels.csv** 순서로 들어가 텍스트 미리보기를 확인하고, 상위 폴더의 열쇠 아이콘으로 읽기 전용 API 키를 만들어 볼 수 있습니다. 브라우저의 로컬 HTTP 쿠키 지원 여부에 따라 HTTPS 프록시가 필요할 수 있습니다.

### 설정 값

| 환경변수 | 기본값 | 역할 |
| --- | --- | --- |
| `HUB_HOME` | 현재 사용자의 홈 | 자식 프로세스 홈과 기본 설정 경로의 기준 |
| `HUB_PROJECT_ROOT` | `~/Developer` | Git 프로젝트 목록과 작업 위치 |
| `HUB_SHARED_ROOT` | `/Volumes/UnifyingStorage` | 파일 공유 루트 |
| `HUB_HOST` | Tailscale 형식의 IPv4 주소 | Hub 바인딩 주소. 같은 Mac에서 사용하려면 `127.0.0.1` 지정 |
| `HUB_PORT` | `8787` | Hub의 HTTP 포트 |
| `HUB_ADMIN_FILE` | `~/.unifying-storage/admin.json` | 관리자 비밀번호 해시와 세션 서명 키 |
| `HUB_API_KEYS_FILE` | `~/.unifying-storage/api-keys.json` | 폴더 연결 정보와 API 키 해시 |
| `HUB_CLOUDFLARE_CONFIG` | `~/.cloudflared/config.yml` | 대시보드에서 읽는 공개 호스트·서비스 매핑 |
| `HUB_NO_FRONTEND` | 기본적으로 미설정 | `1`이면 vinext 자식 프로세스를 실행하지 않음 |
| `HUB_NPM`, `HUB_GIT`, `HUB_COLIMA`, `HUB_DOCKER` | `npm`, `/usr/bin/git`, `/opt/homebrew/bin/colima`, `/opt/homebrew/bin/docker` | 실행 파일 경로를 직접 지정 |
| `HUB_SCUTIL`, `HUB_NC`, `HUB_LSOF`, `HUB_DITTO`, `HUB_MEMORY_PRESSURE` | macOS 시스템 경로 | 상태 수집 및 ZIP 처리 명령 재지정 |

`HUB_HOME`으로 홈을 바꾸면 표의 기본 `~` 경로도 그 위치를 따릅니다. 관리자 파일은 처음 생성될 때 권한 `0600`으로 저장됩니다. 해당 파일이 없거나 읽을 수 없으면 Hub는 시작되지 않습니다.

## 요청 흐름과 코드 구조

```text
브라우저 또는 데이터 작업 스크립트
  │ HTTP(로컬) 또는 HTTPS(원격 프록시)
  ▼
hub-server.mjs                               기본 포트 8787
  ├─ 웹 로그인 → 세션 확인 → vinext UI       로컬 포트 3000
  ├─ 관리자 API → 프로젝트 / 공유 파일 / Mac 서비스
  └─ 폴더 API → Bearer 키 확인 → 공유 폴더
```

| 경로 | 역할 |
| --- | --- |
| `hub-server.mjs` | Node HTTP 서버, 로그인과 프록시, 파일·업로드·폴더 API, macOS 상태 수집 |
| `app/page.tsx` | React 대시보드, 프로젝트와 파일 UI, 업로드 진행 상태 및 키 관리 |
| `app/layout.tsx`, `app/globals.css` | 웹 레이아웃과 스타일 |
| `vite.config.ts` | vinext·Vite 실행 설정 |
| `tests/mac-hub.test.mjs` | 파일 경로와 삭제 정책, 인증과 키, 업로드 및 빌드 결과 검증 |

운영 실행은 Hub가 vinext를 `127.0.0.1:3000`에서 시작하므로 이 포트를 비워 둡니다. 로컬 개발 시에도 로그인부터 파일 API까지 확인하려면 Hub 포트로 접속합니다.

## 폴더 API 사용

### 키 발급

1. 관리자 화면에서 공유 폴더의 열쇠 아이콘을 누릅니다.
2. 키 이름과 **읽기 전용** 또는 **읽기·쓰기·삭제**를 선택한 뒤 **새 키 발급**을 누릅니다.
3. Folder ID와 `us_live_…`로 시작하는 키를 복사합니다. 키 원문은 발급 직후에만 표시되며 서버에는 SHA-256 해시를 저장합니다.

키를 교체할 때 관리 화면에서 **폐기**를 누르면 해당 키를 이용한 이후 요청이 거부됩니다. API 키는 로컬 환경변수나 배포 서비스의 비밀 저장소에 등록합니다.

### 목록, 다운로드, 업로드 예제

```bash
export STORAGE_URL="https://storage.example.com"
export STORAGE_FOLDER_ID="발급된-folder-id"
export STORAGE_API_KEY="us_live_발급된_키"

FOLDER_API="$STORAGE_URL/api/v1/folders/$STORAGE_FOLDER_ID/files"

curl -f -H "Authorization: Bearer $STORAGE_API_KEY" "$FOLDER_API"
curl -f -H "Authorization: Bearer $STORAGE_API_KEY" "$FOLDER_API/train"
curl -f -C - -H "Authorization: Bearer $STORAGE_API_KEY" \
  "$FOLDER_API/train/labels.csv" -o labels.csv
```

쓰기 권한이 있는 키는 아래처럼 새 파일 경로에 업로드하고, 하위 파일이나 폴더를 지울 수 있습니다.

```bash
curl -f -X PUT -H "Authorization: Bearer $STORAGE_API_KEY" \
  -H "Content-Type: application/octet-stream" --data-binary @result.csv \
  "$FOLDER_API/results/result-new.csv"

curl -f -X DELETE -H "Authorization: Bearer $STORAGE_API_KEY" \
  "$FOLDER_API/results/result-new.csv"
```

| 메서드 | `/api/v1/folders/:folderId/files` 기준 | 동작 |
| --- | --- | --- |
| `GET` | 루트 또는 하위 경로 | 폴더 목록 JSON 또는 파일 스트리밍 |
| `HEAD` | 파일 경로 | 파일 크기와 범위 헤더 확인 |
| `PUT` | 새 파일 경로 | 바이너리 업로드. 필요한 중간 디렉터리를 생성합니다. |
| `DELETE` | 하위 경로 | 파일 또는 하위 폴더 삭제 |

모든 요청에 `Authorization: Bearer us_live_…` 헤더를 붙입니다. 파일 경로에서 한글이나 공백이 있는 부분은 URL 인코딩합니다. `Range: bytes=0-1023`처럼 바이트 범위를 지정해 일부만 읽을 수 있습니다.

### Python에서 파일 스트리밍

```python
import os
import shutil
from urllib.parse import quote
from urllib.request import Request, urlopen

base = os.environ["STORAGE_URL"].rstrip("/")
folder_id = os.environ["STORAGE_FOLDER_ID"]
remote_path = quote("train/labels.csv", safe="/")
request = Request(
    f"{base}/api/v1/folders/{folder_id}/files/{remote_path}",
    headers={"Authorization": f"Bearer {os.environ['STORAGE_API_KEY']}"},
)

with urlopen(request, timeout=60) as response, open("labels.csv", "wb") as output:
    shutil.copyfileobj(response, output)
```

## 원격 연결

Hub는 로컬 주소에 바인딩하고, 사용 목적에 맞는 HTTPS 프록시를 앞에 둘 수 있습니다.

### Tailscale Serve

같은 tailnet의 기기에서 접속하려면 Mac에서 Tailscale에 로그인한 상태로 실행합니다.

```bash
tailscale serve --bg http://127.0.0.1:8787
```

### Cloudflare Tunnel

외부 클라이언트가 사용할 HTTPS 주소를 제공하려면 Cloudflare Tunnel을 만들고 관리 중인 호스트명과 연결합니다.

```bash
brew install cloudflared
cloudflared tunnel login
cloudflared tunnel create unifying-storage
cloudflared tunnel route dns unifying-storage storage.example.com
```

`~/.cloudflared/config.yml` 예시입니다.

```yaml
tunnel: YOUR_TUNNEL_ID
credentials-file: /Users/YOU/.cloudflared/YOUR_TUNNEL_ID.json
ingress:
  - hostname: storage.example.com
    service: http://127.0.0.1:8787
  - service: http_status:404
```

```bash
cloudflared tunnel run unifying-storage
```

## 운영 범위

- macOS의 `memory_pressure`, `scutil`, `ditto` 등에 의존합니다. 프로젝트 파일·관리자 설정·터널 자격증명은 설치 환경에서 별도로 준비합니다.
- 웹은 단일 관리자 계정을 사용합니다. 사용자별 권한과 감사 로그가 필요한 환경에는 외부 인증·권한 계층이 필요합니다.
- 삭제는 공유 폴더에서 즉시 이루어지므로 중요한 데이터는 별도로 백업합니다. 현재 폴더 API의 `PUT`은 이미 있는 경로에서 충돌이 발생할 때 기존 파일이 지워질 수 있으므로 항상 새로운 파일명으로 요청합니다.
- 프로젝트와 공유 루트에는 앱에서 다룰 데이터만 두고, 루트 밖을 가리키는 심볼릭 링크를 두지 않습니다.

## 개발

```bash
npm run dev
npm run lint
npm test
```

`npm test`는 프로덕션 빌드 후 Node 기본 테스트 러너로 로그인 세션, 경로·삭제 보호, 업로드 구조, 호스팅 상태 파싱과 API 키 해시 저장 등을 확인합니다.

## 라이선스

[MIT License](LICENSE)
