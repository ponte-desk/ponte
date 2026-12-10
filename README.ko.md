<p align="center"><img src="https://github.com/ponte-desk.png?size=192" width="96" alt="Ponte Desk"></p>

<h1 align="center">Ponte Desk</h1>

<p align="center"><b>여러 플랫폼 원격 데스크톱</b><br>QUIC · 하드웨어 H.264 · 화면 공유와 원격 연결을 앱 하나로<br>Linux · Windows · macOS · Android</p>

<p align="center">
  <a href="https://github.com/ponte-desk/ponte/releases/latest"><img src="https://img.shields.io/github/v/release/ponte-desk/ponte?style=flat-square" alt="최신 릴리스"></a>
  <a href="https://github.com/ponte-desk/ponte/releases"><img src="https://img.shields.io/github/downloads/ponte-desk/ponte/total?style=flat-square" alt="다운로드"></a>
  <img src="https://img.shields.io/badge/platforms-Linux%20%7C%20Windows%20%7C%20macOS%20%7C%20Android-blue?style=flat-square" alt="플랫폼">
</p>

<p align="center"><a href="README.md">English</a> · <b>한국어</b></p>

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/home-dark.png">
    <img src="assets/screenshots/home-light.png" width="49%" alt="홈 화면">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/first-run-dark.png">
    <img src="assets/screenshots/first-run-light.png" width="49%" alt="첫 실행">
  </picture>
</p>

## 기능

- **앱 하나로 두 역할**: PC는 화면을 공유하는 호스트도, 다른 컴퓨터를 조작하는 클라이언트도 된다. Android 폰·패드는 클라이언트로만 쓴다.
- **낮은 지연**: 하드웨어 H.264(NVENC, VA-API, VideoToolbox, Media Foundation)를 QUIC으로 보낸다. 회선이 느리면 지연을 쌓지 않고 가장 최근 화면으로 건너뛴다.
- **기기 자동 찾기**: 같은 네트워크(mDNS)와 Tailscale에서 기기를 찾는다. 계정이나 서버는 필요 없다.
- **탭**: 여러 원격 컴퓨터를 한 창에서 쓴다. 보이지 않는 탭은 영상을 받지 않는다.
- **클립보드와 파일**: 글과 이미지를 양쪽으로 복사해 붙이고, 파일을 보낸다.
- **접속 제어**: 접속 요청 수락, 비밀번호(선택), 인증 앱 코드, 보기 전용 기기, 허용 주소 대역.
- **부팅 자동 실행**: PC를 켜면 아무도 로그인하지 않아도 접속을 받는다(Linux, macOS).

## 다른 앱과 비교

| | Ponte Desk | AnyDesk | Parsec | Sunshine + Moonlight |
|---|---|---|---|---|
| 가격 | 무료 | 개인 무료 | 무료, Teams 유료 | 무료, 오픈소스 |
| 계정 | 필요 없음 | 필요 없음 | 필요 | 필요 없음 |
| 연결 | 직접 (같은 네트워크, Tailscale, 공인 IP) | AnyDesk 서버 경유 | Parsec 서버가 연결을 맺어 줌 | 직접 (같은 네트워크, 포트 포워딩) |
| Linux Wayland 화면 공유 | ✓ (GNOME) | ✗ (Xorg만) | ✗ (Linux 호스트 없음) | ✓ |
| iOS 클라이언트 | ✗ | ✓ | ✗ | ✓ |
| 클립보드 | 글, 이미지 | 글, 이미지, 파일 | 글 | 글, 클라이언트 → 호스트만 (키 입력으로) |
| 파일 전송 | ✓ | ✓ | ✗ | ✗ |
| 소리 | ✗ (예정) | ✓ | ✓ | ✓ |
| 영상 코덱 | H.264 | DeskRT | H.264, H.265 | H.264, HEVC, AV1 |

2026년 12월 기준.

## 다운로드

[Releases](https://github.com/ponte-desk/ponte/releases/latest)에서 받는다. `<version>`은 릴리스 번호다(예: `0.1.0`).

| 플랫폼 | 파일 | 이 화면 공유 | 다른 기기 연결 |
|---|---|---|---|
| Linux (x86_64) | `ponte-<version>-x86_64.AppImage`, `ponte_<version>_amd64.deb` | ✓ (GNOME, Wayland) | ✓ |
| Windows (x86_64) | `ponte-<version>-x86_64.msi`, `ponte-<version>-x86_64-portable.exe` | ✓ | ✓ |
| macOS | `ponte-<version>-macos-<arch>.dmg` | ✓ | ✓ |
| Android | `ponte-<version>-android.apk` | | ✓ |

## 설치

### Linux

Ubuntu 24.04 이상(glibc 2.39 이상)에서 동작한다. 둘 중 하나를 고른다.

| | AppImage | .deb |
|---|---|---|
| 설치 | 없음. 파일 하나를 실행한다 | `apt`로 설치한다 |
| 관리자 권한 | 필요 없음 | 필요 (`sudo`) |
| 배포판 | 대부분 | Ubuntu, Debian |
| 명령줄 도구 | `./ponte-<version>-x86_64.AppImage host …` | `ponte-host …` |
| 지우기 | 파일을 지운다 | `sudo apt remove ponte` |

#### AppImage

```sh
chmod +x ponte-<version>-x86_64.AppImage   # 실행 권한을 준다
./ponte-<version>-x86_64.AppImage          # 실행한다. 첫 실행 때 앱 메뉴에 "Ponte Desk"가 생긴다
```

- 파일을 옮기면 앱 메뉴가 예전 위치를 가리킨다. 옮긴 뒤 한 번 다시 실행한다.
- 아래 `ponte-host` 명령은 `./ponte-<version>-x86_64.AppImage host`로 바꿔 쓴다.

#### .deb

```sh
sudo apt install ./ponte_<version>_amd64.deb   # 필요한 라이브러리도 함께 설치한다
```

- 앱 메뉴에 "Ponte Desk"가 생긴다. `ponte-host` 명령도 바로 쓸 수 있다.

### Windows

- `.msi`: 더블클릭해서 설치한다. `portable.exe`: 설치 없이 실행한다.
- SmartScreen 경고가 나오면 **추가 정보 → 실행**을 누른다.

### macOS

1. `.dmg`를 열고 `Ponte.app`을 `Applications`로 끈다.
2. Apple 공증을 받지 않은 앱이라 처음 한 번은 다음 중 하나로 연다.
   - `Ponte.app`을 Control-클릭 → **열기** → **열기**.
   - macOS 15 이상: 한 번 실행한 뒤 **시스템 설정 → 개인정보 보호 및 보안 → 그래도 열기**.
   - 터미널: `xattr -dr com.apple.quarantine /Applications/Ponte.app`
3. **시스템 설정 → 개인정보 보호 및 보안**에서 Ponte를 켠다.
   - **화면 및 시스템 오디오 녹음**: 이 Mac 화면을 공유할 때.
   - **손쉬운 사용**: 원격에서 이 Mac을 조작할 때.
4. 앱을 다시 시작한다.

### Android

휴대폰에서 `.apk`를 열고 "출처를 알 수 없는 앱" 설치를 허용한다. PC에서: `adb install ponte-<version>-android.apk`

## 연결

1. **호스트**(조작할 컴퓨터): Ponte Desk를 열고 **화면 공유**를 켠다. 홈 화면 맨 위의 큰 숫자가 기기 ID다.
2. **클라이언트**: Ponte Desk를 연다. 목록에서 호스트를 고르거나, 맨 위 입력칸에 기기 ID나 IP 주소를 넣는다.
3. 호스트에 접속 요청이 뜬다. **수락**을 누르면 연결된다. **이 기기 기억하기**를 켜고 수락하면 다음부터 묻지 않는다. 호스트에 비밀번호를 정해 두었다면 비밀번호로도 연결할 수 있다.

## Tailscale로 밖에서 접속

두 기기에 [Tailscale](https://tailscale.com)을 설치하고 같은 계정으로 로그인한다. 호스트가 목록에 저절로 나온다.

## 공인 IP로 밖에서 접속

클라이언트에 Tailscale이 없을 때 쓴다.

1. 호스트에 비밀번호를 정한다. 포트가 인터넷 전체에 열리므로 꼭 정한다.

   ```sh
   ponte-host password set
   ```

2. 호스트 쪽 공유기에서 UDP 21118을 연다. 공유기 UPnP를 켜고 `ponte-host upnp on`을 실행하거나, UDP 21118을 호스트로 직접 포트 포워딩한다.
3. 클라이언트에서 호스트 홈 화면에 나오는 **공인 주소**로 연결한다. 예: `203.0.113.7:21118`

- 카드에 밖에서 연결할 수 없다고 나오면 통신사가 CGNAT를 쓰는 경우다. 이때는 Tailscale을 쓴다.
- 가정용 공인 IP는 바뀔 수 있다. 바뀌면 3번을 다시 한다.
- 끄기: `ponte-host upnp off`

## 보안

- 통신은 TLS 1.3(QUIC)으로 암호화된다. 클라이언트는 처음 연결한 호스트의 인증서를 기억하고, 바뀐 인증서는 거절한다.
- 코드나 비밀번호를 여러 번 틀리면 한동안 로그인이 잠긴다.
- 선택: 인증 앱 코드(`ponte-host totp enable`), 허용 주소 대역(`ponte-host allow add <cidr>`, 예: `192.168.0.0/24`), 보기 전용 기기(`ponte-host device grant`).
- 클라이언트에서 호스트 설정을 바꾸는 기능은 기본으로 꺼져 있다. 켜기: `ponte-host remote-admin on`

## 업데이트

앱이 새 버전을 확인해 설치한다. 직접 확인: `ponte-host check-update`

## 계획

- [ ] 호스트 소리 전송
- [ ] 원격 터미널
- [ ] H.265, AV1
- [ ] 가상 디스플레이, 프라이버시 모드(호스트 화면 가리기)
- [ ] X11 데스크톱(XFCE, i3)의 Linux 호스트
- [ ] 기기 그룹, 연결 경로 표시, Wake-on-LAN, 자동 재연결, 원격 재시작
- [ ] 여러 화면 한눈에 보기, 옮길 수 있는 툴바, 전체 화면 키보드 잠금, 클립보드를 키 입력으로 치기
- [ ] 클립보드로 파일 주고받기
- [ ] Windows 부팅 자동 실행
- [ ] 랑데부·중계 서버: Tailscale이나 포트 포워딩 없이 밖에서 접속
