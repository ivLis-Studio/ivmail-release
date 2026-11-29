# ivMail

[한국어](#한국어) · [English](#english) · [Downloads / 다운로드](https://github.com/ivLis-Studio/ivmail-release/releases/latest)

## 한국어

ivMail은 여러 기기의 메일을 한 곳에서 동기화하는 네이티브 메일 앱입니다. 앱에서 사용할 서버를 직접 운영할 수 있습니다.

### 앱 다운로드

[최신 릴리즈](https://github.com/ivLis-Studio/ivmail-release/releases/latest)에서 기기에 맞는 파일을 받으세요.

| 플랫폼 | 설치 방법 |
| --- | --- |
| macOS 14 이상 | macOS ZIP을 풀고 `ivMail.app`을 응용 프로그램 폴더로 옮깁니다. Apple Silicon과 Intel을 지원합니다. 서명과 공증 상태는 릴리즈 설명을 확인하세요. |
| Windows 10 2004 이상 | PC의 시스템 종류에 맞는 x64 또는 ARM64 ZIP을 풀고 해당 폴더에서 `ivMail.exe`를 실행합니다. |
| Android 8 이상 | APK를 다운로드한 앱에서 설치를 엽니다. Android가 요청하면 해당 앱에 앱 설치 권한을 허용합니다. 이전 개발 빌드는 서명 키가 달라 별도 제거가 필요할 수 있습니다. |
| iPhone·iPad | Apple Silicon Mac의 Xcode용 **시뮬레이터 ZIP**과 재서명용 **미서명 IPA**를 제공합니다. IPA는 사용자가 자신의 Apple 계정으로 재서명해야 하며, 실제 기기 설치는 확인하지 않았습니다. |

미서명 IPA를 쓰려면 SideStore처럼 본인의 Apple 계정으로 앱을 재서명할 수 있는 도구가 필요합니다. [SideStore 안내](https://docs.sidestore.io/docs/faq.html#what-is-sidestore)

시뮬레이터 빌드를 쓰려면 ZIP을 풀고 Xcode에서 iOS 17 이상 시뮬레이터를 부팅하세요. 그런 다음 ZIP을 푼 폴더에서 아래 명령을 실행합니다.

```sh
xcrun simctl install booted ./ivMail.app
xcrun simctl launch booted studio.ivlis.ivmail
```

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

4. 다른 기기에서 접속하려면 `.env`의 `IVMAIL_PUBLIC_URL`을 실제 HTTPS 주소(예: `https://mail.example.com`)로 바꿉니다. HTTPS 리버스 프록시 또는 Cloudflare Tunnel의 원본을 `http://127.0.0.1:8080`으로 연결하세요. 서버는 기본적으로 이 로컬 주소에서만 수신합니다. PostgreSQL 포트는 호스트에 공개되지 않습니다. 프록시에서는 `/api/v1/events/stream`의 응답 버퍼링을 끄세요.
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

## English

ivMail is a native email client that syncs your mail across devices. You can run the sync server on your own machine.

### Download the app

Choose a file from the [latest release](https://github.com/ivLis-Studio/ivmail-release/releases/latest).

| Platform | Installation |
| --- | --- |
| macOS 14 or later | Unzip the macOS download and move `ivMail.app` to Applications. Both Apple Silicon and Intel are supported. See the release notes for signing and notarization status. |
| Windows 10 2004 or later | Unzip the x64 or ARM64 build that matches your PC and run `ivMail.exe` from the extracted folder. |
| Android 8 or later | Open the APK from the app that downloaded it. If Android prompts you, allow that app to install it. Existing development builds may need to be removed first if they use a different signing key. |
| iPhone and iPad | The release includes a **Simulator ZIP** for Xcode on Apple Silicon and an **unsigned IPA** for re-signing with your own Apple account. Installation on a physical device is unverified. |

An app such as SideStore can re-sign an unsigned IPA with your Apple account. [SideStore documentation](https://docs.sidestore.io/docs/faq.html#what-is-sidestore)

To use the simulator build, unzip it and boot an iOS 17 or later simulator in Xcode. Run these commands from the extracted folder.

```sh
xcrun simctl install booted ./ivMail.app
xcrun simctl launch booted studio.ivlis.ivmail
```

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

4. For access from other devices, set `IVMAIL_PUBLIC_URL` in `.env` to your HTTPS address, such as `https://mail.example.com`. Point your HTTPS reverse proxy or Cloudflare Tunnel to `http://127.0.0.1:8080`. The server binds to loopback by default. Docker keeps PostgreSQL on its internal network. If your proxy buffers responses, disable buffering for `/api/v1/events/stream`.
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
