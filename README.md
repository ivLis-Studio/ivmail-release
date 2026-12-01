# ivMail

[한국어](#한국어) · [English](#english) · [Downloads / 다운로드](https://github.com/ivLis-Studio/ivmail-release/releases/latest)

## 한국어

ivMail은 여러 기기의 메일을 한 곳에서 동기화하는 네이티브 메일 앱입니다. 앱에서 사용할 서버를 직접 운영할 수 있습니다.

### 주요 기능

- **내 서버가 계속 일합니다**: 모든 기기가 꺼져 있어도 서버가 규칙, 예약 발송, 수신 메일 번역, 후속 확인, 인증 코드 메일 정리를 처리하고 아침에 한 일을 보고합니다.
- **모든 기기가 같은 상태**: 지금 쓰는 기기에서만 알림이 울리고, 한 기기에서 처리한 메일의 알림은 다른 기기에서도 사라집니다. 쓰던 메일은 다른 기기에서 커서 위치부터 이어 씁니다.
- **AI**: 요약, 답장 초안, 번역, 받은편지함 정리, 메일 질문을 서버의 AI가 처리하고, 다른 기기에서 진행 중인 AI 작업도 바로 보입니다. 답장할 메일을 한 화면에서 AI 초안으로 처리합니다.
- **한국 메일 환경**: 조사가 붙어도 찾는 본문·첨부 검색, HWP·HWPX·PDF 미리보기, 택배·결제·여행 카드, 영수증 CSV, 기관·은행 사칭 경고를 지원합니다.
- **AI 에이전트와 자동화**: 권한과 범위를 정한 API 키로 MCP 클라이언트가 메일을 읽고 초안을 쓰며, 발송은 기기에서 승인해야 나갑니다. 웹훅으로 자동화 도구와 연결합니다.
- **함께 쓰기**: 같은 서버 사용자와 대화를 공유하고 메모와 담당자를 정합니다.

### 앱 다운로드

[최신 릴리즈](https://github.com/ivLis-Studio/ivmail-release/releases/latest)에서 기기에 맞는 파일을 받으세요.

| 플랫폼 | 설치 방법 |
| --- | --- |
| macOS 14 이상 | Apple Silicon·Intel용 미리보기 ZIP을 제공합니다. 이번 빌드는 임시 서명 상태이며, Apple 공증이 완료되면 일반 배포용 파일을 제공합니다. |
| Windows 10 2004 이상 | 0.4.3 이상에서는 PC에 맞는 x64 또는 ARM64 `-setup.exe`를 실행합니다. 시작 메뉴에서 ivMail을 열 수 있습니다. 포터블 ZIP을 사용할 때는 압축을 풀고 `ivMail.exe`를 실행하세요. |
| Android 8 이상 | APK를 다운로드한 앱에서 설치를 엽니다. Android가 요청하면 해당 앱에 앱 설치 권한을 허용합니다. 이전 개발 빌드는 서명 키가 달라 별도 제거가 필요할 수 있습니다. |
| iPhone·iPad | Apple Silicon Mac의 Xcode용 **시뮬레이터 ZIP**과 재서명용 **미서명 IPA**를 제공합니다. IPA는 사용자가 자신의 Apple 계정으로 재서명해야 하며, 실제 기기 설치는 확인하지 않았습니다. |

최신 릴리즈에 macOS나 iOS 파일이 없으면 [0.4.45 릴리즈](https://github.com/ivLis-Studio/ivmail-release/releases/tag/v0.4.45)의 파일을 사용하세요. 최신 릴리즈에 Android APK가 없으면 [서명된 0.4.43 APK](https://github.com/ivLis-Studio/ivmail-release/releases/tag/v0.4.43)를 사용하세요.

미서명 IPA를 쓰려면 SideStore처럼 본인의 Apple 계정으로 앱을 재서명할 수 있는 도구가 필요합니다. [SideStore 안내](https://docs.sidestore.io/docs/faq.html#what-is-sidestore)

시뮬레이터 빌드를 쓰려면 ZIP을 풀고 Xcode에서 iOS 17 이상 시뮬레이터를 부팅하세요. 그런 다음 ZIP을 푼 폴더에서 아래 명령을 실행합니다.

```sh
xcrun simctl install booted ./ivMail.app
xcrun simctl launch booted studio.ivlis.ivmail
```

Windows와 macOS는 실행 중 새 릴리즈를 확인합니다. Android 앱은 0.4.32부터 새 릴리즈를 알려 주고, 서명과 파일 해시를 확인한 뒤 Android 설치 화면을 엽니다. 처음 한 번은 ivMail에 앱 설치 권한을 허용해야 합니다. Windows 설치판은 관리자 권한 없이 현재 사용자에게 설치되며 Windows 설정에서 제거할 수 있습니다. 포터블판을 쓰고 있다면 앱을 종료한 뒤 같은 Windows 사용자로 설치하세요. 설치판에서도 기존 로그인과 설정을 그대로 사용합니다. 이후 릴리즈는 앱 알림에서 다운로드하고 설치할 수 있습니다. macOS가 설치 요건을 충족하면 같은 방식으로 업데이트할 수 있습니다. 미리보기 릴리즈는 다운로드 페이지에서 설치하세요.

### Docker로 서버 설치

Linux 서버에 Docker Engine, Docker Compose v2, OpenSSL이 필요합니다. 빌드된 ivMail 이미지와 PostgreSQL 17을 사용합니다.

1. 빈 디렉터리에 릴리즈의 `compose.yaml`과 서버 이미지 파일을 받습니다. `uname -m`이 `x86_64`면 `ivMail-server-linux-amd64.tar.gz`, `aarch64` 또는 `arm64`면 `ivMail-server-linux-arm64.tar.gz`를 고르세요.
2. 받은 이미지를 불러옵니다. ARM 서버에서는 명령의 파일명을 ARM64 파일명으로 바꾸세요.

   ```sh
   docker image load -i ivMail-server-linux-amd64.tar.gz
   ```

3. 같은 폴더에서 첫 설치에 필요한 비밀값을 생성합니다. 아래 명령은 기존 `.env`를 덮어쓰지 않습니다.

   ```sh
   (
     umask 077
     set -C
     {
       printf 'IVMAIL_PUBLIC_URL=http://localhost:8080\n'
       printf 'IVMAIL_SETUP_TOKEN=%s\n' "$(openssl rand -hex 32)"
       printf 'IVMAIL_ENCRYPTION_KEY=%s\n' "$(openssl rand -hex 32)"
       printf 'IVMAIL_DB_PASSWORD=%s\n' "$(openssl rand -hex 32)"
     } > .env
   )
   ```

4. 다른 기기에서 접속하려면 `.env`의 `IVMAIL_PUBLIC_URL`을 실제 HTTPS 주소(예: `https://mail.example.com`)로 바꿉니다. HTTPS 리버스 프록시 또는 Cloudflare Tunnel의 원본을 `http://127.0.0.1:8080`으로 연결하세요. 서버는 기본적으로 이 로컬 주소에서만 수신합니다. PostgreSQL 포트는 호스트에 공개되지 않습니다. 프록시에서는 `/api/v1/events/stream`의 응답 버퍼링을 끄세요. 로그인 시도 제한은 프록시가 `X-Forwarded-For` 끝에 추가한 방문자 주소마다 적용됩니다. Caddy와 Cloudflare Tunnel은 이 헤더를 기본으로 보내고, Nginx는 `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;`가 필요합니다.
5. 서버를 시작하고 상태를 확인합니다.

   ```sh
   docker compose up -d --wait
   curl -fsS http://127.0.0.1:8080/healthz
   ```

   `{"status":"ok"}`가 나오면 앱에 서버 주소를 입력하세요. `.env`의 `IVMAIL_SETUP_TOKEN`과 본인의 로그인 정보로 첫 관리자를 만듭니다. 이후 사용자는 관리자가 만든 초대 코드로 가입할 수 있습니다.

### 메일 계정 및 업데이트

- **Gmail**은 Google Cloud에서 Gmail API를 켜고 웹 OAuth 클라이언트를 만든 뒤, 서버 주소에 `/oauth/google/callback`을 붙인 URI를 등록하세요. Gmail 권한은 `https://www.googleapis.com/auth/gmail.modify`입니다. 앱의 **설정 → 서버 관리 → AI 및 로그인**에서 발급값을 입력하고 Gmail을 켭니다. [Google OAuth 웹 서버 가이드](https://developers.google.com/identity/protocols/oauth2/web-server)
- **일반 메일**은 앱의 계정 추가에서 IMAP·SMTP를 골라 메일 제공자가 안내하는 서버 주소와 로그인 정보를 입력합니다. 제공자에 따라 앱 비밀번호가 필요할 수 있습니다.
- **업데이트**할 때는 `.env`와 PostgreSQL 볼륨을 백업하고, 새 릴리즈의 이미지와 `compose.yaml`을 받아 같은 폴더에서 `docker compose up -d --wait`를 실행하세요. 기존 `IVMAIL_ENCRYPTION_KEY`를 유지해야 저장된 메일 계정 정보를 계속 사용할 수 있습니다.
- 릴리즈의 `SHA256SUMS.txt`에서 파일 해시를 확인할 수 있습니다.

### 서버 관리와 보안

- **첫 관리자 설정 링크**: 0.4.18 이상 서버는 처음 시작할 때 일회용 설정 링크를 로그에 남깁니다. `docker compose logs server`에서 링크를 찾아 브라우저로 열면 설정 토큰을 입력하지 않고 첫 관리자를 만들 수 있습니다. 앱에서는 기존처럼 `.env`의 `IVMAIL_SETUP_TOKEN`을 입력해도 됩니다.
- **백업**: 아래 명령은 데이터베이스와 서버 설정을 한 파일로 저장합니다. 백업 파일에는 메일과 개인정보가 들어 있으니 접근을 제한하세요. 복원하려면 같은 `IVMAIL_ENCRYPTION_KEY`가 필요하므로 키는 백업 파일과 다른 곳에 보관하세요. 서버 관리의 **개요**에서 키의 SHA-256 지문을 확인할 수 있습니다.

  ```sh
  umask 077
  docker compose exec -T server ivmail backup > ivmail.backup
  ```

- **복원**: 서버를 멈추고 데이터베이스만 실행한 뒤 복원합니다. 복원하면 대상 데이터베이스의 기존 데이터가 바뀝니다. 서버를 다시 시작하면 필요한 마이그레이션이 적용됩니다.

  ```sh
  docker compose stop server
  docker compose up -d --wait db
  docker compose run --rm -T --no-deps server restore --replace < ivmail.backup
  docker compose up -d --wait server
  ```

- **2단계 인증과 패스키**: 웹 클라이언트의 **설정**에서 인증 앱 2단계 인증과 패스키를 등록할 수 있습니다. 복구 코드는 등록할 때 한 번만 표시됩니다. 앱의 비밀번호 로그인은 아직 2단계 인증 코드를 묻지 않으므로, 2단계 인증을 켠 뒤에는 이미 연결된 기기의 연결 코드나 QR로 새 기기를 추가하세요.
- **푸시 알림**: 웹 푸시 키는 서버가 자동으로 만듭니다. iOS·Mac 앱으로 푸시를 받으려면 직접 서명한 앱의 번들 ID와 Apple Developer에서 만든 APNs 인증 키(.p8), 키 ID, 팀 ID를 서버 관리의 **푸시 알림**에 입력하세요.
- **Android 알림**: 폰에 ntfy 같은 UnifiedPush 앱이 있으면 그 앱으로 푸시를 받습니다. 없으면 ivMail이 서버와 실시간 연결을 유지해 바로 알리고, 그동안 상단에 상시 알림이 표시됩니다. 앱 설정 → 일반 → 알림에서 지금 쓰는 방식과 배터리 최적화 제외 버튼을 볼 수 있습니다.
- **Gmail 즉시 알림(선택)**: Gmail 변경을 바로 받으려면 Google Cloud에서 Pub/Sub 주제를 만들고 `gmail-api-push@system.gserviceaccount.com`에 게시자 권한을 주세요. 서버 관리의 **연동 → Gmail 푸시**에 표시되는 HTTPS 주소로 인증된 푸시 구독을 만든 뒤 주제, 구독, 서비스 계정을 저장합니다. 설정하지 않아도 주기적 동기화는 계속 동작합니다.
- **새 버전과 AI 사용량**: 서버 관리의 **개요**에 새 서버 버전이 표시됩니다. 사용자·기능별 AI 사용량을 볼 수 있고, 자동 번역 같은 자동 AI 작업의 한도를 직접 요청한 AI 한도와 따로 정할 수 있습니다.

### 메일 읽기와 기기 연결

- 0.4.3 이상에서는 검색창에서 정확한 문구, 제목, 발신자, 읽지 않음, 첨부 파일 조건을 조합할 수 있습니다. 예를 들어 `subject:"월간 보고서" has:attachment`를 검색할 수 있습니다.
- 0.4.9 이상에서는 열린 메일의 **메일 본문에서 찾기**에서 일치하는 구절로 이동할 수 있습니다. Mac은 `⌘F`, Windows는 `Ctrl+F`로 엽니다. 본문 찾기는 기기 안에서 실행됩니다.
- 0.4.10 이상에서는 복사한 스크린샷이나 이미지를 새 메일이나 답장에 붙여넣어 첨부할 수 있습니다.
- 앱과 서버를 0.4.11 이상으로 업데이트하면 **AI → 받은편지함 검토**에서 메일 제목과 정리 제안을 확인할 수 있습니다. **예**를 누르면 해당 메일을 휴지통으로 보내거나 발신자별 라벨에 묶습니다. AI 답변의 메일 제목을 누르면 앱에서 해당 메일을 엽니다.
- 앱과 서버가 0.4.13 이상이면 **휴지통**에서 메일을 골라 **받은편지함으로 복원**할 수 있습니다.
- 0.4.14 이상에서는 전에 열어 본 메일을 **오프라인에 저장된 메일**에서 읽을 수 있습니다. 일반 텍스트로 암호화해 기기에 저장하며, 로그아웃하면 저장본을 지웁니다.
- **번역**을 실행하면 원본 메일의 표와 서식을 유지한 채 번역된 텍스트가 순서대로 표시됩니다. 서식을 유지하는 번역과 발신 도메인 아이콘에는 ivMail 서버 0.4.2 이상이 필요합니다.
- **외부 이미지**는 한 번만, 해당 발신 주소, 해당 발신 도메인으로 범위를 정해 허용할 수 있습니다. 저장한 규칙은 읽기 설정에서 수정할 수 있습니다.
- **다른 기기로 연결**에서 표시된 QR을 같은 서버에 로그인된 폰으로 스캔하면 승인 화면을 열 수 있습니다. 카메라에서 링크 열기를 고른 뒤 기기 정보를 확인하고 승인하세요.

### 메일 API

서버와 앱을 0.4.1 이상으로 업데이트하고 **설정 → API 키**에서 키를 발급하세요. 키마다 목록 조회, 본문 읽기, 발송 권한을 조합하고, 모든 메일이나 선택한 계정·대화·개별 메일로 범위를 제한할 수 있습니다. 발급한 키는 그 자리에서 한 번만 표시됩니다. 설정에서 권한과 범위를 바꾸거나 키를 폐기할 수 있습니다.

```sh
curl -fsS -H "Authorization: Bearer ${IVMAIL_API_KEY:?Set IVMAIL_API_KEY}" \
  "https://mail.example.com/api/v1/mail/messages?limit=25"
```

기본 주소는 `https://mail.example.com/api/v1`입니다. 개별 메일 범위의 키는 `/mail/messages`에서 선택한 메일을 조회합니다. 선택한 대화 또는 개별 메일로 범위를 제한한 발송 키는 해당 메일에 답장할 수 있습니다. [전체 요청 경로와 발송 예시](#mail-api)

### AI 에이전트(MCP)와 웹훅

서버와 앱을 0.4.19 이상으로 업데이트하면 Claude, ChatGPT, Codex 같은 MCP 클라이언트가 API 키로 메일을 읽고 초안을 쓸 수 있습니다. MCP 주소는 `https://mail.example.com/api/v1/mcp`이고 Streamable HTTP 방식입니다. 요청 헤더에 `Authorization: Bearer <API 키>`를 넣으세요. 키에 준 권한과 메일 범위가 MCP 도구에도 똑같이 적용됩니다.

- 쓸 수 있는 도구는 `search_mail`, `list_conversations`, `list_messages`, `read_conversation`, `read_message`, `create_draft`, `request_send`입니다.
- `request_send`로 보내려는 메일은 바로 나가지 않습니다. 앱의 **발송 승인** 목록이나 알림에서 승인해야 보내고, 24시간 안에 승인하지 않으면 만료됩니다.
- 웹 클라이언트의 **설정 → API 키 → 웹훅 관리**에서 HTTPS 주소와 받을 이벤트를 고르면 n8n 같은 자동화 도구로 이벤트가 전송됩니다. 만들 때 한 번만 표시되는 비밀키로 `X-IvMail-Signature` 헤더를 검증하세요. 서명은 `X-IvMail-Timestamp` 값, 점(.), 요청 본문을 이어 붙인 바이트의 HMAC-SHA256이며 `sha256=` 뒤에 16진수로 붙습니다. 실패한 전송은 최대 6번까지 다시 시도합니다.

## English

ivMail is a native email client that syncs your mail across devices. You can run the sync server on your own machine.

### Features

- **Your server keeps working**: With every device off, the server runs rules, scheduled sends, incoming mail translation, follow-up checks and verification-code clean-up, and reports what it did in the morning.
- **Every device in the same state**: Alerts ring only on the device you are using, and mail handled on one device clears its alerts everywhere. Continue a draft on another device from the same cursor position.
- **AI**: The server's AI summarizes, drafts replies, translates, tidies the inbox and answers questions about your mail, and AI work running on another device shows up right away. Work through mail that needs a reply on one screen with AI drafts.
- **Korean mail**: Body and attachment search that matches Korean words with particles, HWP, HWPX and PDF previews, delivery, payment and travel cards, receipt CSV export and warnings about impersonated institutions and banks.
- **AI agents and automation**: MCP clients read mail and write drafts with API keys limited by permission and scope, and sending needs approval on a device. Webhooks connect ivMail to automation tools.
- **Working together**: Share conversations with people on the same server, with notes and a responsible person.

### Download the app

Choose a file from the [latest release](https://github.com/ivLis-Studio/ivmail-release/releases/latest).

| Platform | Installation |
| --- | --- |
| macOS 14 or later | A preview ZIP is available for Apple Silicon and Intel. The preview has an ad hoc signature. A general distribution build will be available after Apple notarization. |
| Windows 10 2004 or later | For 0.4.3 or later, run the x64 or ARM64 `-setup.exe` that matches your PC and open ivMail from Start. For a portable installation, unzip the ZIP and run `ivMail.exe`. |
| Android 8 or later | Open the APK from the app that downloaded it. If Android prompts you, allow that app to install it. Existing development builds may need to be removed first if they use a different signing key. |
| iPhone and iPad | The release includes a **Simulator ZIP** for Xcode on Apple Silicon and an **unsigned IPA** for re-signing with your own Apple account. Installation on a physical device is unverified. |

If the latest release has no macOS or iOS files, use the files from the [0.4.45 release](https://github.com/ivLis-Studio/ivmail-release/releases/tag/v0.4.45). If the latest release has no Android APK, use the [signed 0.4.43 APK](https://github.com/ivLis-Studio/ivmail-release/releases/tag/v0.4.43).

An app such as SideStore can re-sign an unsigned IPA with your Apple account. [SideStore documentation](https://docs.sidestore.io/docs/faq.html#what-is-sidestore)

To use the simulator build, unzip it and boot an iOS 17 or later simulator in Xcode. Run these commands from the extracted folder.

```sh
xcrun simctl install booted ./ivMail.app
xcrun simctl launch booted studio.ivlis.ivmail
```

Windows and macOS check for new releases while open. From 0.4.32, the Android app announces new releases, verifies the signature and file hash, and opens the Android installer. Allow ivMail to install apps the first time. The Windows installer runs without administrator privileges and registers ivMail in Installed apps. To switch from the portable build, quit it and run Setup under the same Windows user. The installed app reuses your existing sign-in and settings. Start subsequent updates from the in-app notification. macOS can install Developer ID–signed, notarized updates from the notification. Install preview releases from the download page.

### Install the server with Docker

Install Docker Engine, Docker Compose v2, and OpenSSL on your Linux server. The release uses a prebuilt ivMail image and PostgreSQL 17.

1. Download `compose.yaml` and the server image into an empty directory. If `uname -m` shows `x86_64`, choose `ivMail-server-linux-amd64.tar.gz`. For `aarch64` or `arm64`, choose `ivMail-server-linux-arm64.tar.gz`.
2. Load the image. On an ARM server, use the ARM64 filename in this command.

   ```sh
   docker image load -i ivMail-server-linux-amd64.tar.gz
   ```

3. Generate the initial secrets in the same directory. This command preserves any existing `.env`.

   ```sh
   (
     umask 077
     set -C
     {
       printf 'IVMAIL_PUBLIC_URL=http://localhost:8080\n'
       printf 'IVMAIL_SETUP_TOKEN=%s\n' "$(openssl rand -hex 32)"
       printf 'IVMAIL_ENCRYPTION_KEY=%s\n' "$(openssl rand -hex 32)"
       printf 'IVMAIL_DB_PASSWORD=%s\n' "$(openssl rand -hex 32)"
     } > .env
   )
   ```

4. For access from other devices, set `IVMAIL_PUBLIC_URL` in `.env` to your HTTPS address, such as `https://mail.example.com`. Point your HTTPS reverse proxy or Cloudflare Tunnel to `http://127.0.0.1:8080`. The server binds to loopback by default. Docker keeps PostgreSQL on its internal network. If your proxy buffers responses, disable buffering for `/api/v1/events/stream`. Sign-in attempt limits apply per visitor address that the proxy appends to `X-Forwarded-For`. Caddy and Cloudflare Tunnel send this header by default, and Nginx needs `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;`.
5. Start the service and check its health.

   ```sh
   docker compose up -d --wait
   curl -fsS http://127.0.0.1:8080/healthz
   ```

   When it returns `{"status":"ok"}`, open the app and enter the server address. Use the `IVMAIL_SETUP_TOKEN` from `.env` and your chosen sign-in details to create the first administrator. The administrator can invite additional users.

### Add mail accounts and update

- **Gmail.** Enable the Gmail API in Google Cloud and create a web OAuth client. Register your server URL followed by `/oauth/google/callback` as the redirect URI. The scope is `https://www.googleapis.com/auth/gmail.modify`. In ivMail, enter the client credentials and enable Gmail in **Settings → Server Administration → AI and Sign-in**. [Google OAuth web server guide](https://developers.google.com/identity/protocols/oauth2/web-server)
- **IMAP and SMTP.** Add an account in ivMail using the server information provided by your email service. Some providers require an app password.
- **Updates.** Back up `.env` and the PostgreSQL volume. Load the new release image, replace `compose.yaml`, then run `docker compose up -d --wait` from the same directory. Keep the existing `IVMAIL_ENCRYPTION_KEY` so the server can continue to read stored mail credentials.
- Use the release's `SHA256SUMS.txt` to verify downloads.

### Server administration and security

- **First administrator setup link.** On first start, servers running 0.4.18 or later write a one-time setup link to the log. Find it with `docker compose logs server` and open it in a browser to create the first administrator without typing the setup token. Apps still accept `IVMAIL_SETUP_TOKEN` from `.env`.
- **Backup.** The command below saves the database and server settings to one file. The backup contains mail and personal data, so restrict access to it. A restore needs the same `IVMAIL_ENCRYPTION_KEY`, so store the key separately from the backup. The server administration **Overview** shows the key's SHA-256 fingerprint.

  ```sh
  umask 077
  docker compose exec -T server ivmail backup > ivmail.backup
  ```

- **Restore.** Stop the server, start only the database, then restore. Restoring replaces existing data in the target database. The server applies any required migrations when it starts again.

  ```sh
  docker compose stop server
  docker compose up -d --wait db
  docker compose run --rm -T --no-deps server restore --replace < ivmail.backup
  docker compose up -d --wait server
  ```

- **Two-factor authentication and passkeys.** Set up an authenticator app and passkeys in the web client's **Settings**. Recovery codes appear only once, during setup. Password sign-in in the apps does not ask for a two-factor code yet, so after you turn it on, add new devices with a pairing code or QR code from a device that is already connected.
- **Push notifications.** The server creates its Web Push keys automatically. For push on the iOS and Mac apps, enter your own signed app's bundle ID and an APNs authentication key (.p8), key ID and team ID from Apple Developer in server administration under **Push Notifications**.
- **Android notifications.** With a UnifiedPush app such as ntfy on the phone, ivMail receives push through it. Without one, ivMail keeps a live connection to the server and shows a persistent notification while it runs. Settings → General → Notifications shows the current method and a button to exclude ivMail from battery optimization.
- **Instant Gmail updates (optional).** Create a Pub/Sub topic in Google Cloud and give `gmail-api-push@system.gserviceaccount.com` publisher access. Create an authenticated push subscription to the HTTPS address shown in server administration under **Integrations → Gmail Push**, then save the topic, subscription and service account. Periodic sync keeps working without this setup.
- **New versions and AI usage.** The server administration **Overview** announces new server versions. You can review AI usage by user and feature and give automatic AI work such as automatic translation its own limit, separate from AI requests users make themselves.

### Reading mail and pairing a device

- In 0.4.3 and later, combine exact phrases, subject, sender, unread and attachment filters. For example, `subject:"monthly report" has:attachment`.
- In 0.4.9 and later, use **Find in Message** to jump between matching phrases in an open email. Press `⌘F` on Mac or `Ctrl+F` on Windows. Find runs on your device.
- In 0.4.10 and later, paste a copied screenshot or image into a new message or reply to attach it.
- Update the app and server to 0.4.11 or later to use **AI → Inbox Review**. Read the mail subjects before approving a proposal to move messages to Trash or group them under a sender label. Select a mail title in an AI answer to open the conversation in ivMail.
- With app and server version 0.4.13 or later, select mail in **Trash** and choose **Restore to Inbox**.
- In 0.4.14 or later, read previously opened messages in **Saved for Offline**. ivMail encrypts local plaintext copies and removes them when you sign out.
- **Translate** keeps the original tables and formatting while replacing translated passages as they finish. Formatted translation and sender-domain icons require ivMail server 0.4.2 or later.
- **Remote images** can be allowed once, by sender email address, or by sender domain. Manage saved rules in Reading settings.
- **Pair a device.** On the new device, choose Other Device. Scan its QR code with a phone already signed in to the same server. Open the link, review the device details, and approve the request.

### Mail API

With app and server 0.4.1 or later, open **Settings → API Keys** to create a key. Each key has independent list, read and send permissions. Its scope can cover all your mail, selected accounts, selected conversations or individual messages. Copy the key when it is issued. You can edit its permissions and scope or revoke it in Settings.

Use `Authorization: Bearer <key>` over HTTPS. The base path is `/api/v1`.

| Method and path | Permission |
| --- | --- |
| `GET /mail/accounts` | List |
| `GET /mail/conversations?view=all&limit=50` | List |
| `GET /mail/conversations/{id}` | Read |
| `GET /mail/messages?limit=50` | List |
| `GET /mail/messages/{id}` | Read |
| `GET /mail/messages/{id}/body` | Read |
| `POST /mail/send` | Send |
| `GET /mail/send/{id}` | Send |

Conversation endpoints are unavailable with individual-message scope. Use the message endpoints for that scope. For listing, pass the returned `next_cursor` as `cursor` to read the next page. Use an account ID and message fields to send a new message. Use a fresh UUID per send and reuse it with the same payload after a retry to avoid a duplicate send.

```json
{
  "id": "3ea192c2-4934-47e4-b959-57073458d537",
  "account_id": "b5c0c33f-0894-4276-8cbb-ad6a78e77971",
  "to": [{"email": "recipient@example.test"}],
  "subject": "Hello",
  "text": "Message text"
}
```

With a key scoped to selected conversations or messages, send a reply with `id`, `reply_to_message_id` and `text` or `html`. The server derives the account, recipient and subject. An accepted send returns `202` with the queued operation. Use its ID to check delivery status.

### AI agents (MCP) and webhooks

With the server and apps on 0.4.19 or later, MCP clients such as Claude, ChatGPT and Codex can read mail and write drafts with an API key. The MCP address is `https://mail.example.com/api/v1/mcp` over Streamable HTTP. Send `Authorization: Bearer <API key>` with each request. The key's permissions and mail scope apply to the MCP tools as well.

- The tools are `search_mail`, `list_conversations`, `list_messages`, `read_conversation`, `read_message`, `create_draft` and `request_send`.
- Mail requested with `request_send` does not go out right away. Approve it from **Send Approvals** or the notification in the app. Requests expire after 24 hours.
- In the web client, open **Settings → API Keys → Manage Webhooks** and choose an HTTPS address and the events to send to automation tools such as n8n. Verify the `X-IvMail-Signature` header with the secret shown once at creation. The signature is the HMAC-SHA256 of the `X-IvMail-Timestamp` value, a dot and the request body, written as hexadecimal after `sha256=`. Failed deliveries are retried up to six times.
