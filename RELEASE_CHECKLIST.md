# Release checklist · RealCreativeX
# چک‌لیست انتشار

[Real Labs master checklist](https://github.com/reallabsprojects/reallabsprojects/blob/main/RELEASE_CHECKLIST.md) · [Current public release](https://github.com/reallabsprojects/RealCreativeX/releases/tag/v1.0.0-beta.9-audit.2) · [Website](https://reallabsprojects.github.io/RealCreativeX/)

**Audit date / تاریخ بررسی:** 2026-12-22. **Tag:** `v1.0.0-beta.9-audit.2`. **Main evidence snapshot:** [`7c9ab94`](https://github.com/reallabsprojects/RealCreativeX/tree/7c9ab94087a6cfb6b23c6c91db88d2b136860678).

**Scope / دامنه:** Unsigned Windows x64 portable Beta 9 Audit 2, free closed-source distribution; earlier Beta 9 Setup is a separate preview. / پرتابل متن‌بسته و بی‌امضا؛ نصاب قدیمی جداست.

`[x]` = documented evidence at the pinned snapshot (not a blanket certification). `[ ]` = pending or not verified for the stated build; do not tick without evidence. / تایید فقط برای شواهد مشخص این نسخه؛ موارد باز باید مستند و آزموده شوند.

## Current-release record / وضعیت نسخهٔ فعلی

- [x] Release stage and exact public scope / نوع انتشار و محدوده: Unsigned Windows x64 portable Beta 9 Audit 2, free closed-source distribution; earlier Beta 9 Setup is a separate preview. / پرتابل متن‌بسته و بی‌امضا؛ نصاب قدیمی جداست.
- [x] Tag and public download identity / تطبیق تگ و فایل: `v1.0.0-beta.9-audit.2`; public release API identifies it as a prerelease. README identifies the current release; website and release page returned HTTP 200 on this audit. Review all labels again for each new build.
- [x] Recorded QA and limits / گزارش آزمون و محدودیت: 20 native Windows tests plus launcher/font-worker checks; clean offline Sandbox portable launch, font scan/filter and bilingual preview. / تست نصاب Audit 2 وجود ندارد؛ تست پرتابل انجام شده.
- [ ] Clean installation/upgrade/rollback or supported portable/host startup / نصب و ارتقا و بازگردانی کامل: only the checks documented above are evidenced; complete outstanding product-specific gates below.
- [x] Direct release assets, SHA-256 manifest and downloads / پیوست ریلیز و هش: Native release assets / فایل‌های پیوست ریلیز. A checksum is not a publisher signature; see links below. Retest exact bytes and manifest before new release.
- [x] Visual evidence is scoped / تصویر و دمو: README contains actual Audit 2 GIF; earlier Beta 3 shots explicitly labeled. / GIF واقعی Audit 2 و تصاویر قدیمی برچسب‌دار.
- [x] License and third-party rights are documented / حقوق و مجوز: Original code and identity reserved, distribution free for personal/professional use; [README rights notice](README.md), package NOTICE/licenses; third-party fonts/runtime retain terms.
- [x] Existing project guides and support / راهنما، مستندات و گزارش مشکل: [clean portable QA](docs/offline-sandbox-qa-2026-12-22.md), [README](README.md), [contributing](CONTRIBUTING.md). Issue templates exist. Creator: Amir Mirbagheri · Real Labs.
- [ ] Scan source/artifact secrets for the next release and record SHA-256/SBOM/provenance for new artifact / بررسی مجدد اسرار و فایل‌ها؛ no new build is produced by this documentation change.
- [ ] Final public verification before announcing a new release / بررسی پروفایل، صفحهٔ ریلیز، سایت، دانلود برای نسخهٔ بعدی.

## Versioned downloads / دانلود و صحت فایل

Native release assets / فایل‌های پیوست ریلیز

- [RealCreativeX-1.0-Beta9-Audit2-Portable-Win64.zip](https://github.com/reallabsprojects/RealCreativeX/releases/download/v1.0.0-beta.9-audit.2/RealCreativeX-1.0-Beta9-Audit2-Portable-Win64.zip) — HTTP 200 on audit
- [SHA256SUMS.txt](https://github.com/reallabsprojects/RealCreativeX/releases/download/v1.0.0-beta.9-audit.2/SHA256SUMS.txt) — HTTP 200 on audit

## Product-specific release gates / آزمون‌های لازم قبل از نسخهٔ بعدی

- [ ] Test clean native Setup when a matching installer is built, upgrade/catalog preservation, backup/restore and uninstall. / نصب تمیز و حفظ کاتالوگ.
- [ ] Verify Authenticode for matching installer and executable; never bypass SmartScreen. / امضای معتبر؛ هش معادل امضا نیست.
- [ ] Verify optional FFmpeg, cancel scans, malformed/large font sets, performance, RTL and file previews on supported Windows. / عملکرد و اسکن.

## Required for every next release / الزامات هر انتشار بعدی

- [ ] Record exact tag, commit, version, supported platforms, release type, build commands, artifact names, platform/architecture, and rollback path. / ثبت نسخه، محیط و مسیر بازگردانی.
- [ ] Run automated tests and user-visible smoke; record pass/fail/skip and unsupported paths; distinguish live device/network from simulation. / ثبت نتایج واقعی.
- [ ] Verify checksums against exact downloadable bytes, verify publisher signatures if claimed, and ensure download links work. / هش و امضای واقعی.
- [ ] Update FA/EN README, About, changelog, versioned release notes, site, actual current-build image/demo and known limitations. / هماهنگی تمام مستندات و رسانه‌ها.
- [ ] Check third-party licenses, artwork/fonts, privacy/security documentation and source/asset secret scans; do not publish private data or broaden licensing. / بررسی حقوق، حریم خصوصی و امنیت.
- [ ] Confirm backup/restore where user data is held, accessibility and performance; preserve existing release tags and assets. / حفظ داده و نسخه‌های قبلی.
- [ ] Verify public links and actual release state after publishing, then announce to approved channels; track genuine feedback, issues and traffic. / بررسی پس از انتشار و بازخورد واقعی.

**Release sign-off / تأیید نهایی:** pending for the next release. A documentation audit is not a new binary release, stability claim or security certification.

## V2 evidence receipt / ثبت شواهد نسخهٔ دوم

Keep every historical record above unchanged. The next candidate must be evaluated against the [master release checklist](https://github.com/reallabsprojects/reallabsprojects/blob/main/RELEASE_CHECKLIST.md). Record PASS, PARTIAL, FAIL, UNVERIFIED or N/A with a reason, exact commit/artifact, test environment and dated evidence; an unchecked P0 (or unresolved P0 PARTIAL) blocks a release. N/A needs an explicit product-scope reason. No score overrides a blocking gate.

- [ ] G01–G04: review README/hero, About/topics/social preview, folder structure and original/third-party scope, support/examples/recovery and versioned links. / بررسی معرفی، ساختار، حقوق و مستندات.
- [ ] G05–G06: record source/build scope, actual CI/test outcomes and contribution/triage evidence; do not infer test success from a workflow file. / ثبت ساخت، تست، CI و مشارکت.
- [ ] G07–G09: record exact release/tag/asset provenance, hashes/signature as applicable, security checks, privacy, supported-platform usability/accessibility and current visual evidence. / ثبت منشأ، امضا، امنیت و تجربه کاربر.
- [ ] G10: owner approves exact candidate; verify public readback after publication, keep prior artifact and report regressions or pause promotion. / تایید مالک، بررسی پس از انتشار و بازخورد.

### Candidate-specific evidence / شواهد ویژهٔ محصول
- [ ] Match portable build and any future Setup to an explicit source/build receipt and release identity; verify profile/catalog preservation, upgrade/failure rollback, font and media dependency notices, signing. / انطباق بسته و نصاب، حفظ کاتالوگ، مجوز و امضا.
- [ ] Keep actual Audit 2 font GIF labeled; capture any future release-specific demo with synthetic content and distinguish prior screenshots. / ثبت دموی واقعی همان نسخه.

Receipt: candidate commit and tag; exact artifact/SHA-256; dated environment; commands/result and skips; privacy/rights/security scope; links/screenshots; rollback decision; owner sign-off. Preserve old releases and never imply that this documentation update is an app release.

فرم ثبت: کامیت و تگ، هش فایل، تاریخ و محیط، دستور و نتیجهٔ واقعی با موارد اجرا‌نشده، دامنهٔ امنیت و حقوق، لینک و شواهد تصویری، تصمیم بازگردانی و تأیید مالک. این بخش انتشار نرم‌افزار نیست.

[Support and recovery / پشتیبانی و بازگردانی](docs/preview-support.md)
