<p align="center"><img src="https://github.com/ponte-desk.png?size=192" width="96" alt="Ponte Desk"></p>

<h1 align="center">Ponte Desk</h1>

<p align="center"><b>Cross-platform remote desktop</b><br>QUIC · hardware H.264 · one app to share and to connect<br>Linux · Windows · macOS · Android</p>

<p align="center">
  <a href="https://github.com/ponte-desk/ponte/releases/latest"><img src="https://img.shields.io/github/v/release/ponte-desk/ponte?style=flat-square" alt="Latest release"></a>
  <a href="https://github.com/ponte-desk/ponte/releases"><img src="https://img.shields.io/github/downloads/ponte-desk/ponte/total?style=flat-square" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/platforms-Linux%20%7C%20Windows%20%7C%20macOS%20%7C%20Android-blue?style=flat-square" alt="Platforms">
</p>

<p align="center"><b>English</b> · <a href="README.ko.md">한국어</a></p>

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/home-dark.png">
    <img src="assets/screenshots/home-light.png" width="49%" alt="Home screen">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/first-run-dark.png">
    <img src="assets/screenshots/first-run-light.png" width="49%" alt="First run">
  </picture>
</p>

## Features

- **One app, both roles**: every PC can share its screen (host) and control other computers (client). Android phones and tablets are clients.
- **Low latency**: hardware H.264 (NVENC, VA-API, VideoToolbox, Media Foundation) over QUIC. A slow link drops to the newest frame instead of piling up delay.
- **Finds your devices**: same network (mDNS) and Tailscale, no account or server needed.
- **Tabs**: several remote computers in one window. Hidden tabs pause their video.
- **Clipboard and files**: text and images both ways, file transfer.
- **Access control**: accept each request, optional password, authenticator-app code, view-only devices, allowed address ranges.
- **Start at boot**: a PC takes connections after power-on with nobody signed in (Linux, macOS).

The app UI is in Korean.

## Compared with other apps

| | Ponte Desk | AnyDesk | Parsec | Sunshine + Moonlight |
|---|---|---|---|---|
| Price | Free | Free for personal use | Free, paid Teams | Free, open source |
| Account | Not needed | Not needed | Required | Not needed |
| Connection | Direct (same network, Tailscale, public IP) | Through AnyDesk servers | Matched by Parsec servers | Direct (same network, port forwarding) |
| Share a Linux screen on Wayland | ✓ (GNOME) | ✗ (Xorg only) | ✗ (no Linux host) | ✓ |
| iOS client | ✗ | ✓ | ✗ | ✓ |
| Clipboard | Text, images | Text, images, files | Text | Text, client to host only (typed as keys) |
| File transfer | ✓ | ✓ | ✗ | ✗ |
| Sound | ✗ (planned) | ✓ | ✓ | ✓ |
| Video codec | H.264 | DeskRT | H.264, H.265 | H.264, HEVC, AV1 |

As of December 2026.

## Download

Get the files from [Releases](https://github.com/ponte-desk/ponte/releases/latest). `<version>` is the release number (for example `0.1.0`).

| Platform | File | Share this screen | Connect to others |
|---|---|---|---|
| Linux (x86_64) | `ponte-<version>-x86_64.AppImage`, `ponte_<version>_amd64.deb` | ✓ (GNOME, Wayland) | ✓ |
| Windows (x86_64) | `ponte-<version>-x86_64.msi`, `ponte-<version>-x86_64-portable.exe` | ✓ | ✓ |
| macOS | `ponte-<version>-macos-<arch>.dmg` | ✓ | ✓ |
| Android | `ponte-<version>-android.apk` | | ✓ |

## Install

### Linux

Needs Ubuntu 24.04 or later (glibc 2.39 or later). Pick one.

| | AppImage | .deb |
|---|---|---|
| Install | None. Run one file | With `apt` |
| Admin rights | Not needed | Needed (`sudo`) |
| Distributions | Most | Ubuntu, Debian |
| Command-line tool | `./ponte-<version>-x86_64.AppImage host …` | `ponte-host …` |
| Remove | Delete the file | `sudo apt remove ponte` |

#### AppImage

```sh
chmod +x ponte-<version>-x86_64.AppImage   # make it executable
./ponte-<version>-x86_64.AppImage          # run it; the first run adds "Ponte Desk" to the app menu
```

- If you move the file, the app menu points to the old place. Run it once from the new place.
- For the `ponte-host` commands below, use `./ponte-<version>-x86_64.AppImage host` instead.

#### .deb

```sh
sudo apt install ./ponte_<version>_amd64.deb   # also installs the libraries it needs
```

- "Ponte Desk" appears in the app menu. The `ponte-host` command works right away.

### Windows

- `.msi`: double-click to install. `portable.exe`: runs without installing.
- If SmartScreen warns, click **More info → Run anyway**.

### macOS

1. Open the `.dmg` and drag `Ponte.app` to `Applications`.
2. The app is not notarized. Open it once in one of these ways:
   - Control-click `Ponte.app` → **Open** → **Open**.
   - macOS 15 or later: run it once, then **System Settings → Privacy & Security → Open Anyway**.
   - Terminal: `xattr -dr com.apple.quarantine /Applications/Ponte.app`
3. In **System Settings → Privacy & Security**, turn on Ponte under:
   - **Screen & System Audio Recording**: to share this Mac's screen.
   - **Accessibility**: to let others control this Mac.
4. Restart the app.

### Android

Open the `.apk` on the phone and allow installing unknown apps. From a PC: `adb install ponte-<version>-android.apk`.

## Connect

1. **Host** (the computer to control): open Ponte Desk and turn on screen sharing. The large number at the top of the home screen is the device ID.
2. **Client**: open Ponte Desk. Pick the host from the list, or type its device ID or IP address in the box at the top.
3. The host shows an access request. Accept it to connect. If you also tick the box to remember the device, it connects without asking next time. If the host has a password, the client can use the password instead.

## Connect from outside with Tailscale

Install [Tailscale](https://tailscale.com) on both devices and sign in to the same account. The host appears in the list by itself.

## Connect from outside with a public IP

For a client without Tailscale.

1. On the host, set a password. The port becomes reachable from the whole internet.

   ```sh
   ponte-host password set
   ```

2. Open UDP 21118 on the host's router: turn on UPnP on the router and run `ponte-host upnp on`, or forward UDP 21118 to the host by hand.
3. On the client, connect to the public address shown on the host's home screen, for example `203.0.113.7:21118`.

- If the card says it cannot be reached from outside, your carrier uses CGNAT. Use Tailscale.
- A home public IP can change. Then repeat step 3.
- Turn it off: `ponte-host upnp off`

## Security

- Traffic is encrypted with TLS 1.3 (QUIC). A client remembers each host's certificate on first connect and refuses a changed one.
- Too many wrong codes or passwords lock login for a while.
- Optional: authenticator-app code (`ponte-host totp enable`), allowed address ranges (`ponte-host allow add <cidr>`, for example `192.168.0.0/24`), view-only devices (`ponte-host device grant`).
- Remote settings changes are off by default (`ponte-host remote-admin on`).

## Updates

The app checks for a new version and installs it. Check by hand: `ponte-host check-update`.

## Roadmap

- [ ] Sound from the host
- [ ] Remote terminal
- [ ] H.265 and AV1
- [ ] Virtual display, privacy mode (blank the host's screen)
- [ ] Linux host on X11 desktops (XFCE, i3)
- [ ] Device groups, connection route badge, Wake-on-LAN, automatic reconnect, remote restart
- [ ] Overview of several screens, movable toolbar, full-screen keyboard lock, type the clipboard as keys
- [ ] Files through the clipboard
- [ ] Start at boot on Windows
- [ ] Rendezvous and relay server: connect from outside without Tailscale or port forwarding
