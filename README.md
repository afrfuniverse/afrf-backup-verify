# AFRF Backup Verify

Check whether a folder backup matches the original. AFRF Backup Verify is a free Windows 11 x64 utility that compares readable file content, flags damaged files in supported formats, and saves the results to CSV.

**[Install free from Microsoft Store](https://apps.microsoft.com/detail/9MVT2078XCW2)** · [GitHub ZIP](#github-download) · [Watch the quick demo](https://youtu.be/AWULw6d47NA)

[Privacy policy](PRIVACY.md) · [Report an issue](https://github.com/afrfuniverse/afrf-backup-verify/issues/new/choose)

![Backup Verify showing matching, missing, changed, and damaged sample files](screenshots/backup-results.png)

## Run a scan

1. Install the app from the [Microsoft Store](https://apps.microsoft.com/detail/9MVT2078XCW2) or use the [GitHub ZIP](#github-download).
2. Pick the original folder and the backup folder. To check only selected formats, enter extensions such as `png, zip, docx` in **File formats**.
3. Select **Run verification**. Filter the results or save a CSV report outside the scanned folders.

The comparison looks for identical, missing, changed, backup-only, and unverified paths. PNG chunk checks and ZIP entry checks can find damage in supported formats, including ZIP-based Office files. Shortcuts are reported without opening their targets.

The app reads files from the folders you select. Press **F1** for the guide to file health and scan limits.

## GitHub download

**[Download AFRF Backup Verify 0.1.1 for Windows 11 x64](https://github.com/afrfuniverse/afrf-backup-verify/releases/download/v0.1.1/AFRF-Backup-Verify-0.1.1-win-x64.zip)** · [Release notes and SHA-256 checksum](https://github.com/afrfuniverse/afrf-backup-verify/releases/tag/v0.1.1)

Extract all files into a folder and run **AFRF.BackupVerify.exe**. The GitHub executable is unsigned.
