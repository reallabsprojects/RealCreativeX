# RealCreativeX

**A free-to-use, closed-source Windows creative workspace for designers and editors.**

**محیط کار رایگان و متن‌بسته برای طراح‌ها و ادیتورها در ویندوز.**

**Release channel:** unsigned Windows x64 portable prerelease · personal and professional use at no charge · not a stable installer.

[**Latest portable beta (Beta 9 Audit 2)**](https://github.com/reallabsprojects/RealCreativeX/releases/tag/v1.0.0-beta.9-audit.2) · [**دانلود آخرین بتای پرتابل**](https://github.com/reallabsprojects/RealCreativeX/releases/tag/v1.0.0-beta.9-audit.2) · [Website](https://reallabsprojects.github.io/RealCreativeX/en.html) · [فارسی](#معرفی-فارسی)

![Beta 9 Windows official release cover](docs/assets/beta9-windows-cover.png)

RealCreativeX brings font management, file previews, and palette design together in one desktop app. The interface is available in English and Persian.

## Latest release — portable Audit 2

1. Open the [Beta 9 Audit 2 release](https://github.com/reallabsprojects/RealCreativeX/releases/tag/v1.0.0-beta.9-audit.2).
2. Download [`RealCreativeX-1.0-Beta9-Audit2-Portable-Win64.zip`](https://github.com/reallabsprojects/RealCreativeX/releases/download/v1.0.0-beta.9-audit.2/RealCreativeX-1.0-Beta9-Audit2-Portable-Win64.zip) and [`SHA256SUMS.txt`](https://github.com/reallabsprojects/RealCreativeX/releases/download/v1.0.0-beta.9-audit.2/SHA256SUMS.txt); compare the SHA-256 before use. In the download folder, run `Get-FileHash .\RealCreativeX-1.0-Beta9-Audit2-Portable-Win64.zip -Algorithm SHA256` in PowerShell. Stop if the hash differs or Windows security blocks the file.
3. Extract the full ZIP to a writable folder and run `Open-RealCreativeX.cmd`. It uses a separate `PortableProfile` and does not migrate an installed profile. Optional video processing requires FFmpeg separately.

20 native Windows tests passed on this exact portable package after fresh extraction, plus launcher and font-worker checks. A separate [clean offline Sandbox smoke test](docs/offline-sandbox-qa-2026-12-22.md) confirmed launch, font scanning, filtering and Persian/English preview for this portable build. This is an unsigned Windows x64 portable prerelease, not a Setup installer or stable release. The GitHub-generated repository source archives contain distribution documentation, not the application source. The portable package’s embedded SBOM uses the equivalent internal build identifier v1.0.0-beta.9.audit.2, while the GitHub release tag is v1.0.0-beta.9-audit.2. Use the release URL and published checksum above; neither the historic ZIP nor its tag has been changed.

## What you can do

- **Font Library:** Scan local folders, filter fonts, preview them with your own Persian or Latin text, and check character coverage.
- **File Library:** Sort, tag, and organize resources in virtual collections without moving the originals. Preview supported images, text, and video frames. For resources like Photoshop actions, see the required app and import steps; RealCreativeX does not execute the actions.
- **Color Studio:** Generate a 3–8 color palette with six harmony modes, lock swatches, check contrast, and copy CSS or export a GPL palette.

## Current Audit 2 font-management demo

![RealCreativeX Audit 2 actual offline font management demo](docs/assets/audit2-font-management-demo.gif)

Actual screen recording of the released portable Beta 9 Audit 2 running in a clean, offline Windows 10 Sandbox: folder selection, scan of a public test font, filtering, and Persian/English preview. Pauses shortened (19 seconds); no simulated UI or personal data. [Test details](docs/offline-sandbox-qa-2026-12-22.md).

ویدیوی کوتاه واقعی از نسخهٔ پرتابل منتشرشده: انتخاب پوشه، اسکن Vazirmatn، جست‌وجو و پیش‌نمایش فارسی و انگلیسی. زمان مکث‌ها کوتاه شده است؛ رابط مصنوعی نیست.
## Interface screenshots (earlier Beta 3; not current Audit 2)

![Asset Library, earlier Beta 3](docs/assets/en-03-asset-library.webp)

![Color Studio, earlier Beta 3](docs/assets/en-04-color-studio.webp)

## Previous Beta 9 Setup (not Audit 2)

1. Open the [Beta 9 release](https://github.com/reallabsprojects/RealCreativeX/releases/tag/v1.0.0-beta.9).
2. Under **Assets**, download `RealCreativeX-1.0-Beta9-Setup-x64.exe` and `Setup-SHA256.txt`. The **Source code** archives are not installers.
3. Run this command in PowerShell from the download folder and compare the result with the value in `Setup-SHA256.txt` before running the installer:

   ```powershell
   Get-FileHash .\RealCreativeX-1.0-Beta9-Setup-x64.exe -Algorithm SHA256
   ```

Beta 9 is a Windows x64 preview with an unsigned installer. A clean Windows installation and Authenticode signing have not been verified. Close RealCreativeX and back up your catalogue and settings before testing an upgrade. [Beta 8 remains available](https://github.com/reallabsprojects/RealCreativeX/releases/tag/v1.0.0-beta.8).

## معرفی فارسی

RealCreativeX ابزارهای مدیریت فونت، پیش‌نمایش فایل و ساخت پالت رنگ را در یک برنامهٔ دسکتاپ جمع می‌کند. رابط برنامه فارسی و انگلیسی است.

- **کتابخانهٔ فونت:** پوشه‌ها را اسکن کنید، فونت‌ها را فیلتر کنید و با متن دلخواه فارسی یا لاتین پیش‌نمایش بگیرید.
- **کتابخانهٔ فایل:** روی منابع برچسب بگذارید و بدون جابه‌جا کردن فایل‌های اصلی، آن‌ها را در مجموعه‌های مجازی مرتب کنید. تصویر، متن و فریم ویدیو برای فایل‌های سازگار پیش‌نمایش دارند. برای منابعی مثل اکشن فتوشاپ، برنامه فقط راهنمای واردکردن را نشان می‌دهد و اکشن را اجرا نمی‌کند.
- **استودیوی رنگ:** پالت ۳ تا ۸ رنگه بسازید، رنگ‌ها را قفل کنید، کنتراست را بسنجید و خروجی CSS یا GPL بگیرید.

تصاویر زیر مربوط به رابط نسخهٔ قدیمی‌تر بتا ۳ هستند، نه Audit 2.

![کتابخانهٔ فایل، بتا ۳](docs/assets/fa-03-asset-library.webp)

![استودیوی رنگ، بتا ۳](docs/assets/fa-04-color-studio.webp)

**آخرین نسخهٔ پرتابل:** [بتا ۹ Audit 2](https://github.com/reallabsprojects/RealCreativeX/releases/tag/v1.0.0-beta.9-audit.2). فایل ZIP و SHA256SUMS.txt را بگیرید؛ پس از استخراج، Open-RealCreativeX.cmd را اجرا کنید. پروفایل پرتابل جداست؛ این نسخه امضا نشده، نصاب نیست و پایدار اعلام نشده است. ۲۰ آزمون ویندوز روی همین بسته پاس شد. [آزمون جداگانهٔ Sandbox آفلاین](docs/offline-sandbox-qa-2026-12-22.md) اجرای نسخهٔ پرتابل، اسکن و جست‌وجوی فونت و پیش‌نمایش دوزبانه را تأیید کرد. آرشیو سورس خودکار گیت‌هاب شامل مستندات توزیع است، نه سورس برنامه. شناسهٔ داخلی SBOM با نقطه و تگ گیت‌هاب با خط تیره نوشته شده است؛ برای تطبیق بسته از هش و لینک دقیق بالا استفاده کنید.

**نصاب قبلی بتا ۹:** از بخش **Assets** در [پیش‌انتشار بتا ۹](https://github.com/reallabsprojects/RealCreativeX/releases/tag/v1.0.0-beta.9)، نصاب x64 و `Setup-SHA256.txt` را بگیرید و پیش از اجرا هش را مقایسه کنید. نصاب امضا ندارد و نصب تمیز ویندوز تأیید نشده است. پیش از آزمون ارتقا، برنامه را ببندید و از فهرست و تنظیمات پشتیبان بگیرید.

## Rights and third-party notices / حقوق نرم‌افزار

Copyright © 2026 Amir Mirbagheri / Real Labs. All rights reserved in the original RealCreativeX application code and visual identity. The compiled preview is free of charge for personal and professional use, as stated in the distributed package's notice. This repository provides public distribution and documentation, not an open-source release. Public access to a ZIP or this repository does not grant an additional source-code, artwork or redistribution license. GPL palette export is a file format feature, not a license grant for the application.

Third-party components retain their own licenses. For the actual Beta 9 Audit 2 portable package, read its included NOTICE.txt, licenses/, runtime/LICENSE.txt and package-specific notices under runtime/packages/. Those files document CPython, SQLite, fontTools, Brotli, Qt / PySide6 / Shiboken and build-runtime components as applicable. The website's included Vazirmatn font has a separate [SIL Open Font License 1.1](docs/assets/Vazirmatn-OFL.txt). FFmpeg is an optional separate installation, not bundled. Nothing in this notice alters third-party terms.

© ۲۰۲۶ امیر میرباقری / ریال لبز. تمام حقوق کد اصیل و هویت بصری RealCreativeX محفوظ است. استفادهٔ شخصی و حرفه‌ای از پیش‌انتشار اجرایی طبق اطلاعیهٔ داخل بسته رایگان است؛ مخزن عمومی مستندات و توزیع است، نه انتشار متن‌باز. دسترسی عمومی به فایل ZIP مجوز جدیدی برای سورس، آثار بصری یا بازتوزیع اعطا نمی‌کند. حقوق اجزای شخص ثالث به قوت خود باقی است؛ اطلاعیه‌ها و فایل‌های مجوز همراه همان بسته را بخوانید.

## Feedback · بازخورد

[**Report a problem / گزارش مشکل**](https://github.com/reallabsprojects/RealCreativeX/issues)  
Include the exact release, Windows version, app language, and steps to reproduce. Remove private names, paths, catalogue contents and personal data from logs and screenshots before attaching them.

نسخهٔ دقیق انتشار، نسخهٔ ویندوز، زبان برنامه و مراحل رسیدن به مشکل را بنویسید. نام و مسیر فایل‌های شخصی، محتوای کتابخانه و دادهٔ حساس را از گزارش و تصویر حذف کنید.

Built by **Real Labs** · Creator: **Amir Mirbagheri**

[YouTube](https://www.youtube.com/@RealLabsProjects) · [Instagram](https://www.instagram.com/reallabsprojects/) · [Telegram](https://t.me/Reallabsprojects)

[Release readiness checklist / چک‌لیست انتشار و وضعیت آزمون‌ها](RELEASE_CHECKLIST.md)

[Preview troubleshooting and recovery / راهنمای رفع مشکل و بازگردانی](docs/preview-support.md) · [Contribution guide / راهنمای مشارکت](CONTRIBUTING.md) · [Security reporting / گزارش امنیتی](SECURITY.md).

## Start exploring in about 60 seconds

Watch existing 19-second actual offline Sandbox font demo and read Audit 2 notes; optional executable evaluation only after verifying exact release SHA and allowed security policy.

This is a short orientation, not an installation-time promise. Prepare documented prerequisites before running local examples. See the [release readiness checklist](RELEASE_CHECKLIST.md) for known limits and exact version evidence.

[Roadmap and feedback priorities](ROADMAP.md) · [راهنمای فارسی](README.fa.md)

**Feedback:** Describe font or asset search issue with version, sanitized OS/locale and steps. [Issues](https://github.com/reallabsprojects/RealCreativeX/issues). Use SECURITY for vulnerability reports; no private data.
