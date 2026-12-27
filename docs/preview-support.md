# Portable preview support / راهنمای پیش‌نمایش پرتابل

**Scope:** [Beta 9 Audit 2](../README.md) is an unsigned Windows x64 portable package, not a Setup installer; the previous Beta 9 Setup is a separate release. Public application source is not available.

| Symptom | Safe response |
|---|---|
| Hash mismatch or Windows security warning | Stop; compare the exact ZIP SHA-256 with the release manifest. Do not disable protection. |
| Launcher missing or profile not found | Verify that the entire ZIP was extracted into a separate writable folder; keep the PortableProfile separate. Do not migrate or overwrite an installed profile. |
| Font scan problem | Reproduce with a tiny, publicly licensed test-font folder and sample text rather than a private font library. The [actual offline QA](offline-sandbox-qa-2026-12-22.md) documents a successful scan and preview. |
| Video processing unavailable | FFmpeg is optional and requires a separate installation; report this as an optional dependency, not a guaranteed bundled feature. |

**Recovery boundary:** close the app before backing up catalogue/settings. Keep the old portable directory and data intact; do not merge profiles or overwrite/delete data to troubleshoot. Clean matching Setup upgrade, catalog restore and uninstall remain separate release gates, not claims about the public portable preview.

**فارسی:** فایل پرتابل و نصاب قبلی یک نسخه نیستند. ابتدا هش و سیاست امنیتی ویندوز را بررسی کنید. پوشهٔ ZIP را کامل و جداگانه استخراج کنید و پروفایل قبلی را بازنویسی نکنید. برای بازتولید مشکل فونت از نمونهٔ مجاز و متن آزمایشی استفاده کنید؛ اطلاعاتِ کتابخانهٔ شخصی را ارسال نکنید. پردازش ویدیو به FFmpeg جداگانه نیاز دارد. نصب تمیز نصاب هم‌نسخه و بازگردانی کاتالوگ هنوز گیت مستقل انتشار هستند.
