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

## What's new in 3.1.1

- **Calendar fixes:** Find a time works again after an account was re-added, and dragging a meeting to a new time works.
- **Moving a meeting emails the guests** after you confirm, and shows who accepted.
- **Web addresses in plain text are links.**
- **Logo in your signature,** in Settings → Accounts.
- Switching between light and dark changes the whole window at once.

## What's new in 3.1.0

- **New message editor:** real formatting, colors, lists, links, pictures in the text, and Persian and English in
  one message.
- **Help me write:** describe an email and AI drafts it, or let it improve, shorten or translate what you wrote.
  It needs an API key in Settings → AI.
- **Colored labels and folders,** from the right-click menu. They are stored on your computer only.
- **Faster new mail:** the Inbox no longer waits for other folders to sync.
- **Fixes:** notification clicks and Reply, menu bar commands, and `mailto:` links work.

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
