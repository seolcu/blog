---
title: "kakaotalk-linux — KakaoTalk on Linux (Proton-based installer)"
summary: "Unofficial installer that runs the official Windows KakaoTalk on Linux through umu-launcher + GE-Proton (no Steam needed), with native tray menus, the desktop file picker, patched Wine modules for emoji and Korean IME composition, and a fix for slow logins on public Wi-Fi."
date: 2026-11-09
status: experimental
lastmod: 2026-12-09
verified_at: 2026-12-09
verified_how: "Summary checked against the repository README on 2026-12-09. Tested environments are those the README states."
repo: "https://github.com/seolcu/kakaotalk-linux"
license: "MIT (patched Wine modules win32u.so, winex11.so, riched20.dll: LGPL-2.1+)"
applies_to:
  tested on: "Fedora 44 GNOME (fresh install, login, tray, attachments, emoji, Korean input); Fedora 45 KDE Plasma (install, tray icon, tray Quit, fcitx5 Korean input)"
  needs: "x86_64, python3, curl, tar, Korean fonts, 32-bit glibc (Fedora glibc.i686, Ubuntu libc6:i386); GNOME needs the AppIndicator extension for the tray"
  latest release: "v0.3.2 (2026-11-20)"
keywords:
  - "카카오톡 리눅스"
  - "KakaoTalk Linux"
  - "kakaotalk wine 한글 입력"
  - "kakaotalk proton"
  - "카카오톡 우분투 설치"
---

## What it solves

KakaoTalk has no Linux client. This tool downloads Kakao's official installer, installs it into your home directory (no root, about 1.4 GB of downloads), and makes it behave like a desktop app:

| Feature | Detail |
|---|---|
| Tray | Uses the desktop's own tray menu (on GNOME: click opens the menu, double-click opens the window) |
| File picker | Native desktop file chooser for attachments and saving |
| Slow login fix | Clears Wine's accumulated audio device list before launch (slow logins on public Wi-Fi) |
| Emoji / Korean IME patch | Emoji render instead of boxes; jamo appear while composing; clicking reply mid-composition no longer crashes |
| fcitx5 | The installer turns on XIM on-the-spot style so the syllable being composed shows inline, not in a separate popup (takes effect after logging in again) |
| No Steam | Runs through umu-launcher + GE-Proton |

## Install

```bash
git clone https://github.com/seolcu/kakaotalk-linux.git
cd kakaotalk-linux
./install.sh
```

Remove it with `./uninstall.sh`. This also deletes the chat data stored on that PC.

## Known limitations

- Emoji are monochrome and flags show as two letters (KakaoTalk draws with GDI, which cannot render color fonts).
- KakaoTalk's own message view and notifications cannot be restyled to match the system.
- KakaoTalk allows one PC login at a time; logging in here can end the session on another PC.
- On Wayland with IBus, Korean input can stop when IBus restarts and its X11 input server goes away. Restart it with `setsid -f /usr/libexec/ibus-x11`, then KakaoTalk if needed.
- If someone else's Mac shows up as an audio output on public Wi-Fi, that is PipeWire's AirPlay (RAOP) discovery. Put `context.properties = { module.raop = false }` in `~/.config/pipewire/pipewire.conf.d/90-disable-raop.conf` and log in again.

Not affiliated with Kakao. KakaoTalk itself is not modified or redistributed.
