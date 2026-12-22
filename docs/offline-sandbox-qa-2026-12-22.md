# Offline Windows Sandbox QA | آزمون آفلاین ویندوز

Date: 2026-12-22. Exact public [Beta 9 Audit 2 portable](https://github.com/reallabsprojects/RealCreativeX/releases/tag/v1.0.0-beta.9-audit.2).
SHA-256: `7C3A9C4E82CF75A9D031394B35828BD989122C6DF0727B60AC08A036013548A6`.

The archive hash matched inside a clean Windows 10 Sandbox with networking and clipboard redirection disabled. The portable app ran from guest-local storage, using only the public Vazirmatn Regular TTF fixture (SIL OFL 1.1).

| Check | Result |
|---|---|
| Fresh extraction and first launch | Passed; 1.0 Beta 9 Audit 2 Studio onboarding and Persian dashboard. |
| Scan | Passed: one indexed fixture, zero unreadable and zero duplicate files. |
| Metadata | Passed: Vazirmatn Regular, TTF, version 33.003. |
| Search | Passed: matching, nonmatching and restored query. |
| Preview | Passed: Persian sample and custom English Hello world. |
| Exit | Disposable guest closed. |

This was a manual smoke test of the exact portable build, not the previous Beta 9 Setup installer. Signing, complete feature coverage and Windows 11 compatibility remain unverified. The prior 20 native Windows tests were a separate run. No project data migrated. A subsequent run of the same checksum-verified portable build was recorded in a fresh offline Sandbox. [Watch the actual font demo](assets/audit2-font-management-demo.gif) (19 seconds, shortened pauses).

## فارسی
هش نسخهٔ پرتابل عمومی بتا ۹ Audit 2 تطبیق داده شد. اجرای نسخه روی Windows Sandbox آفلاین، اسکن یک فونت عمومی با صفر فایل تکراری یا ناخوانا، نمایش مشخصات، جست‌وجو و پیش‌نمایش فارسی و انگلیسی موفق بودند. این آزمون، نصب نصاب قدیمی، امضا و سازگاری ویندوز ۱۱ را تأیید نمی‌کند.
