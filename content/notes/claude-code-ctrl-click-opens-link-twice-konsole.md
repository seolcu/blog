---
title: "Claude Code in Konsole: Ctrl+click on a link opens it in two browser tabs"
summary: "In Claude Code's fullscreen renderer, Ctrl+click on a URL is handled by Claude Code and by Konsole, so the link opens twice. Use Ctrl+Shift+click inside Claude Code (Shift keeps the click away from Claude Code, so only Konsole opens it), or set `CLAUDE_CODE_DISABLE_MOUSE_CLICKS=1`."
date: 2026-12-09
status: working
verified_at: 2026-11-19
verified_how: "Observed and worked around on a Fedora 45 KDE desktop in Konsole with Claude Code's fullscreen renderer on 2026-11-19: Ctrl+click opened two tabs, a plain click none, Ctrl+Shift+click one; Ctrl+click in a plain shell opened one. The CLAUDE_CODE_DISABLE_MOUSE_CLICKS option was checked against Claude Code's fullscreen docs on 2026-12-09 but not tried."
applies_to:
  Claude Code: "2.1.x, fullscreen renderer (`/tui fullscreen` or `CLAUDE_CODE_NO_FLICKER=1`)"
  terminal: "Konsole (Fedora 45 KDE Plasma)"
keywords:
  - "claude code ctrl click opens two tabs"
  - "claude code link opens twice"
  - "konsole ctrl click link twice"
  - "CLAUDE_CODE_DISABLE_MOUSE_CLICKS"
  - "claude code fullscreen mouse"
---

## Symptom

Inside Claude Code, Ctrl+clicking a URL opens the same page in **two** browser tabs. A plain click opens nothing. In a normal shell in the same Konsole window, Ctrl+click opens one tab.

## Cause

Claude Code's fullscreen renderer captures the mouse and opens a Ctrl+clicked URL itself (its docs: "Hold `Cmd` on macOS, or `Ctrl` on Linux and Windows, and click a URL or file path to open it"). Konsole also recognises the URL under the pointer and opens it on Ctrl+click. Both act on the same click.

## Fix

Pick one:

- **Ctrl+Shift+click** links inside Claude Code. Shift makes Konsole keep the click instead of passing it to the application, so only Konsole opens the link. Nothing to configure. (Verified.)
- **Turn off Claude Code's click handling** while keeping wheel scrolling, in `~/.claude/settings.json`:
  ```json
  {
    "env": { "CLAUDE_CODE_DISABLE_MOUSE_CLICKS": "1" }
  }
  ```
  Per the docs, left clicks then do nothing inside Claude Code (so plain Ctrl+click is left to Konsole), and you also lose click-to-position-cursor and click-to-expand. Not tried here.
- **Use the classic renderer** with `/tui default`. Claude Code then doesn't capture the mouse.

## Not working

- `CLAUDE_CODE_DISABLE_MOUSE=1` also stops the double open, but it turns off wheel scrolling inside Claude Code too (keyboard `PgUp`/`PgDn` still work).

Source: <https://code.claude.com/docs/en/fullscreen>
