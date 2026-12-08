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

## Install

**macOS:** open the DMG and drag **Raven Mail** into **Applications**. The first time, macOS may say
the app "cannot be opened" because it is not notarized by Apple: open **System Settings → Privacy &
Security** and click **Open Anyway** (or right-click the app → **Open**).

**Windows:** run the `.exe`. The Windows build is not code-signed yet, so Windows may show
"Windows protected your PC": click **More info → Run anyway**.

## Updates

- **3.0.2 and later** check this repository and update themselves (Settings → Check for Updates).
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
- Passwords are stored in the macOS Keychain / Windows credential protection, never in plain files.
- Optional app lock with Touch ID (macOS) and an inactivity timer (Settings → Security).

**Updates.** The app downloads updates only from this repository and checks each file's SHA-256
checksum before installing it.

---

## راهنمای فارسی

**دانلود:** از [آخرین نسخه](https://github.com/Pouya-Mansournia/raven-mail-releases/releases/latest) فایل مناسب سیستم‌تان را بگیرید:

- **مک با تراشهٔ اپل (M1 تا M4):** فایل `arm64.dmg`
- **مک اینتل:** فایل `x64.dmg`
- **ویندوز:** فایل `.exe` (نصبی) یا `.zip` (بدون نصب)

**نصب روی مک:** فایل DMG را باز کنید و Raven Mail را به پوشهٔ Applications بکشید. اگر بار اول پیام «cannot be opened» آمد، به **System Settings → Privacy & Security** بروید و **Open Anyway** را بزنید (یا روی اپ راست‌کلیک → **Open**).

**نصب روی ویندوز:** فایل `.exe` را اجرا کنید. اگر پیام «Windows protected your PC» آمد، روی **More info** و بعد **Run anyway** بزنید (نسخهٔ ویندوز هنوز امضای دیجیتال ندارد).

**به‌روزرسانی:**
- نسخهٔ **3.0.2 و بعدتر** خودش از همین‌جا به‌روز می‌شود.
- اگر **3.0.0 یا 3.0.1** دارید، یک بار آخرین نسخه را دستی نصب کنید.

**ورود به ایمیل شرکت:** در صفحهٔ Company Exchange ایمیل، رمز و آدرس سرور را وارد کنید. اگر رمز درست است و باز خطا می‌دهد، در Advanced options نام کاربری ویندوز را به شکل `DOMAIN\username` وارد کنید.

**امنیت و گواهی‌ها:**
- **امضای دیجیتال:** فایل‌های نصبی هنوز گواهی امضای اپل یا ویندوز ندارند؛ برای همین سیستم بار اول هشدار می‌دهد. برای اطمینان از اصل بودن فایل، هش SHA-256 آن را با فایل `SHA256SUMS.txt` همان نسخه مقایسه کنید.
- **گواهی سرور (TLS):** همهٔ اتصال‌ها حداقل با TLS 1.2 هستند و گواهی و نام سرور همیشه بررسی می‌شود. گواهی‌های نصب‌شده در سیستم (Keychain مک یا Certificate Store ویندوز) هم پذیرفته می‌شوند، پس گواهی داخلی شرکت که IT نصب کرده بدون کار اضافه کار می‌کند.
- گزینهٔ «قبول هر گواهی» **وجود ندارد**. اگر گواهی سرور نامعتبر یا منقضی باشد اتصال برقرار نمی‌شود و باید IT آن را درست کند.
- رمز عبور **فقط از طریق HTTPS** فرستاده می‌شود.
- **اطلاعات روی سیستم:** دیتابیس ایمیل‌ها و فایل‌های پیوست رمزگذاری می‌شوند، کلید و رمزها در Keychain مک یا با DPAPI ویندوز نگه داشته می‌شوند. قفل اپ با Touch ID و تایمر بی‌فعالیتی در Settings → Security هست.
- **به‌روزرسانی:** فقط از همین repo دانلود می‌شود و هش هر فایل قبل از نصب بررسی می‌شود.
