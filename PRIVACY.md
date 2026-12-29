# AFRF Backup Verify Privacy Policy

Publisher Alireza Foroughifar. This policy covers versions 0.2.0, 0.3.0 and 0.4.0.

## Local checks

The app reads the folders you choose and compares relative paths and SHA-256 hashes. It checks supported file structures and can check whether a local shortcut target exists inside the selected folder. It does not launch shortcuts, repair, move or delete files. Windows can contact a file server if you choose a network folder. The app has no user account, advertising or publisher telemetry.

## Local settings and scan history

Language, appearance, optional company name and logo, and profiles you explicitly save are stored under your Windows user profile. Saved profiles include selected paths and filters. Scan history is off by default. When enabled it keeps up to 100 summaries with counts, times, mode and a fingerprint of the scan configuration. You can clear history and remove individual profiles in the app. Disabling history stops new entries.

## Snapshots and reports

Snapshots contain relative paths, times, sizes, hashes, rules and check results. They cannot restore files. Reports may contain sensitive file names, fingerprints and branding. Since version 0.3.0, a report showing a possible move or rename can include both relative paths even if a filter hides one of the two rows. These files and settings are not encrypted by the app. Save them outside the folders being checked and share them only with trusted recipients. Keep a trusted copy of each snapshot.

## Duplicate review

Version 0.4.0 uses results of the current scan to group files by size and SHA-256 within each folder. Group exports include all relative paths within the groups shown, even when only one member matches the search. If you choose **Copy paths**, the selected group's relative paths are placed on the Windows clipboard. Other apps can read the clipboard. Clipboard history and sync depend on your Windows settings. The app does not upload the group list or delete, move or change the scanned files.

## Support

About links open in your browser. The destination site's privacy policy applies. Please omit private files, paths, snapshots and reports from [public support requests](https://github.com/afrfuniverse/afrf-backup-verify/issues).
