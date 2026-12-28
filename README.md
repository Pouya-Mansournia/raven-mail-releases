# Raven Mail — Downloads

Mail, Calendar and Contacts for Company Exchange, Microsoft 365, Gmail and IMAP.

## ⬇️ Download

**[Latest release →](https://github.com/Pouya-Mansournia/raven-mail-releases/releases/latest)**

| System | File |
|---|---|
| macOS — Apple Silicon (M1/M2/M3/M4) | `Raven.Mail-<version>-arm64.dmg` |
| macOS — Intel | `Raven.Mail-<version>-x64.dmg` |
| Windows 10/11 — installer | `Raven.Mail-<version>-win-x64-UNSIGNED.exe` |
| Windows 10/11 — portable | `Raven.Mail-<version>-win-x64-UNSIGNED.zip` |

`SHA256SUMS.txt` lists the checksum of every file.

## What's new in 3.2.0

- Connect Claude Desktop, ChatGPT or Cursor under **Settings → AI apps** to find messages, draft replies and plan meetings.
- Choose the accounts and permissions for each app. Raven asks for approval before sending a message or changing a meeting.
- Raven Mail must be open and unlocked. ChatGPT connects through a local Codex or Work chat in the desktop app.

## What's new in 3.1.5

- **Windows:** a click on the icon next to the clock opens Raven; the unread badge on the taskbar comes back by itself when Windows drops it; smaller dots.
- Busy people are listed by full name when you plan a meeting.
- A selected folder keeps its icon color, and the chosen section is easier to read in the dark theme.

## What's new in 3.1.4

- **Windows:** unread mail on the icon next to the clock as well as the taskbar, as a dot, a number or nothing (Settings → General).
- Half-hour meetings one after another no longer cover each other in the calendar.
- Every dialog dims and blurs the page behind it, and closes with Escape or a click outside.

## What's new in 3.1.3

- **Edit repeating meetings:** change, move or cancel one date, this and the following dates, or the whole series, on ActiveSync accounts too.
- **Change how a meeting repeats,** including rules such as the second Tuesday of the month.
- Fixes: nameless meetings at the current time, text and icons that did not line up, unreadable dropdown lists in the dark theme on Windows.

## What's new in 3.1.2

- **Repeating meetings:** daily, weekly, every workday, monthly, yearly or a custom rule.
- **Working hours** and a **fixed time zone,** in Settings → General.
- **Unread mail in the Mac menu bar,** with the newest messages one click away.
- **Windows:** app lock with Windows Hello, an unread dot on the taskbar, meetings and mail next to the clock.
- New Mail / Calendar / Contacts switcher, with shortcut hints.

[Full release notes →](https://github.com/Pouya-Mansournia/raven-mail-releases/releases/latest)

## Install

**macOS:** open the DMG and drag **Raven Mail** into **Applications**. The first time, macOS may say
the app "cannot be opened" because it is not notarized by Apple: open **System Settings → Privacy &
Security** and click **Open Anyway** (or right-click the app → **Open**).

**Windows:** run the `.exe`. The Windows build is not code-signed yet, so Windows may show
"Windows protected your PC": click **More info → Run anyway**.

## Updates

- **3.0.2 and later** check this repository: Settings → About → **Check for Updates**.
- **Windows, from 3.0.8 on:** a copy installed with the `.exe` for your user only updates itself and opens again.
  The portable copy, and installs for all users, open the installer window.
- **macOS:** the app downloads and checks the new version, then shows how to finish installing it.
- Only the latest version is offered here.
- **3.0.0 / 3.0.1** cannot see this repository: install the latest version manually **once**.

## Security

**Code signing.** The installers are **not signed** with an Apple Developer ID or a Windows code-signing
certificate yet, which is why macOS and Windows warn on first launch. To make sure a file is the
genuine one, compare its checksum with `SHA256SUMS.txt` from the same release:

```bash
shasum -a 256 Raven.Mail-*.dmg          # macOS
certutil -hashfile Raven.Mail-<version>-win-x64-UNSIGNED.exe SHA256   # Windows
```

**Server certificates (TLS).**
- Every connection uses **TLS 1.2 or newer**, and the server certificate and host name are always checked.
- Certificates are trusted from the built-in roots **and the system trust store** (macOS Keychain, Windows
  certificate store), so a company CA installed by IT works without extra steps.
- There is **no "accept any certificate" option**. If the server certificate is invalid, expired or for another
  host, Raven Mail refuses to connect: ask IT to fix the certificate or install the company CA.
- Passwords are **sent only over HTTPS**, never over plain `http://`.

**Data on your computer.**
- The mail database is **encrypted**; its key is kept in the macOS Keychain or protected by Windows DPAPI.
- Cached attachments are encrypted too.
- Passwords are stored in the encrypted database (macOS) or with Windows credential protection, never in plain files.
- App lock with Touch ID (macOS) and an inactivity timer; since 3.0.5 it can be turned off (Settings → Security).

**Updates.** The app downloads updates only from this repository and checks each file's SHA-256
checksum before installing it.

**Company Exchange sign-in:** enter your email, password and server address. If the password is
correct but sign-in still fails, enter your Windows logon name as `DOMAIN\username` under
**Advanced options**.
