# AFRF Backup Verify

**Don't just back up. Verify.**

Compare a backup with the original folder, or check it against a saved SHA-256 snapshot after disconnecting the original drive. AFRF Backup Verify runs locally on Windows 11 x64. It reads the files you select and leaves them in place.

[**Download 0.2.0 for Windows**](https://github.com/afrfuniverse/afrf-backup-verify/releases/download/v0.2.0/AFRF-Backup-Verify-0.2.0-win-x64.zip) · [Microsoft Store](https://apps.microsoft.com/detail/9MVT2078XCW2) · [راهنمای فارسی](#فارسی) · [Privacy](PRIVACY.md) · [Support](https://github.com/afrfuniverse/afrf-backup-verify/issues/new/choose) · [💖 Sponsor my work](https://github.com/sponsors/afrfuniverse)

![Backup Verify 0.2.0 showing the four scan modes and snapshot instructions](screenshots/0.2.0/home.png)

## Choose a scan

| What you have | Mode | What to do |
| --- | --- | --- |
| The original and its backup | **Compare folders** | Select both folders and start the scan. Click a result count to see the corresponding files. |
| A trusted original | **Create snapshot** | Scan it and select **Save snapshot**. Keep the `.bvscan` file outside both folders. |
| A snapshot and a backup | **Verify snapshot** | Select the snapshot and the backup folder. The saved filters apply automatically. |
| One folder | **Inspect one folder** | Look for duplicate content, shortcuts and signs of file damage. |

Enter extensions such as `png, zip, docx` to narrow the scan. Exclude folders, names or patterns such as `Cache, *.tmp, data/*.bak`. Shortcuts stay visible unless excluded. Pause and resume the current scan, or save the settings as a profile for next time.

A snapshot contains relative names, sizes, timestamps and hashes. Keep a trusted copy. It can identify changes but cannot restore lost files.

## Read the results

![Example scan with identical, missing and changed files, damage alerts and duplicate groups](screenshots/0.2.0/results.png)

- **Match rate** compares SHA-256 hashes at matching relative paths. A backup-only file appears separately. Two identical copies can both be damaged, so check the file health column as well.
- **File health** includes PNG and ZIP checksums, supported Office and OpenDocument containers, and basic structural markers for PDF, JPEG, BMP, GIF and WebP. Large or encrypted archives may get a limited check. A successful check cannot guarantee that every page or image will open.
- **Duplicates** group nonempty files with matching content in the backup or the single folder. The repeated byte count is an estimate. No files are removed.
- **Shortcuts** are never launched. Only supported local targets inside the selected folder are checked. External and unsupported targets are marked unchecked.

Double-click a row to compare both hashes. **Export results** saves the filtered list outside the scanned folders. Excel, CSV and HTML include full relative paths and hashes. PDF provides a printable summary of up to 5,000 rows with shortened paths. Add a company name and logo in Settings for PDF, HTML and Excel reports.

Optional history keeps up to 100 summaries on your PC. Select a row to compare it with the previous scan of the same paths and filters. Press **F1** for the guide.

## Interface languages

Screenshots use synthetic test files. [English](screenshots/0.2.0/results.png) · [فارسی](screenshots/0.2.0/fa.png) · [Türkçe · dark theme](screenshots/0.2.0/tr.png) · [Русский](screenshots/0.2.0/ru.png) · [العربية](screenshots/0.2.0/ar.png)

## GitHub download

[Portable ZIP for Windows 11 x64](https://github.com/afrfuniverse/afrf-backup-verify/releases/download/v0.2.0/AFRF-Backup-Verify-0.2.0-win-x64.zip) · [SHA-256 checksum](https://github.com/afrfuniverse/afrf-backup-verify/releases/download/v0.2.0/SHA256SUMS.txt) · [Release notes](https://github.com/afrfuniverse/afrf-backup-verify/releases/tag/v0.2.0)

Extract the entire ZIP into a new folder and run **AFRF.BackupVerify.exe**. The portable build is unsigned and includes the Windows desktop runtime. The [Microsoft Store](https://apps.microsoft.com/detail/9MVT2078XCW2) distributes its approved version separately.

## فارسی

<div dir="rtl">

برای مقایسهٔ مستقیم، «مقایسه پوشه‌ها» را انتخاب کنید و مسیر پوشهٔ اصلی و بکاپ را بدهید. برای بررسی بکاپ در آینده بدون اتصال هارد اصلی، این مراحل را انجام دهید.

۱. در «ساخت شناسنامه» پوشهٔ اصلی را اسکن کنید و شناسنامه را خارج از هر دو پوشه ذخیره کنید.

۲. در «بررسی با شناسنامه» فایل شناسنامه و پوشهٔ بکاپ را انتخاب کنید. برنامه فیلترهای ذخیره‌شده را اعمال می‌کند.

۳. برای دیدن فایل‌های مفقود، تغییریافته یا تکراری روی کارت مربوطه بزنید. با دوبار کلیک روی هر فایل، اثر انگشت آن را می‌بینید.

شناسنامه امکان بازیابی فایل ندارد. حتی اگر درصد تطابق ۱۰۰ باشد، هشدارهای سلامت فایل را هم بخوانید. تاریخچه اختیاری است و گزارش‌ها ممکن است حاوی نام پرونده‌های خصوصی باشند.

[نمای فارسی برنامه](screenshots/0.2.0/fa.png) · [دانلود از استور](https://apps.microsoft.com/detail/9MVT2078XCW2)

</div>

## Previous version and license

[0.1.1 release](https://github.com/afrfuniverse/afrf-backup-verify/releases/tag/v0.1.1) · [Earlier demo](https://youtu.be/AWULw6d47NA) · [Earlier screenshot](screenshots/backup-results.png)

See the [software license](LICENSE.txt) for the portable build and Microsoft Store edition.
