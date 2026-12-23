# Backup and Restore (Google Drive & Calendar)

**English** · [한국어](백업-및-복구-(Google-Drive))

This page is a reading mirror. The source of truth (SSOT) is **[docs/manual/settings/backup-and-restore-gms.en.md](https://github.com/hanjoongcho/aaf-easydiary/blob/master/docs/manual/settings/backup-and-restore-gms.en.md)** in the repository, and it is updated there first.

**Settings → Backup and Restore (Google Drive & Calendar)** is the fourth page of [Settings](Settings) and exists only in the Google Play / GitHub build (GMS). The F-Droid build (FOSS) has only the [Backup and Restore (Device Storage)](Backup-and-Restore-Device) page.

| Card | What it does |
| --- | --- |
| **Sign in with Google** → **Linked Google account information** | Signs in once for Drive backup and Calendar sync; shows the linked account |
| **Reset Google linked account** | Clears the Google token Easy Diary holds |
| **Backup diary** | Uploads the database ZIP (without attached photos) to Google Drive; optional AES-256 password |
| **Recover diary** | Downloads a database ZIP from Drive and restores it — **replaces** the current data |
| **Backup attached photos** / **Recover attached photos** | Separate beta job for `Photos/` and `CustomSymbols/` (foreground service with progress notification) |
| **Sync Google Calendar** | Creates diaries from Google Calendar events; range three months before and after today (v1.4.362; 30 days each way before); already-synced events are not created again |

* The schedules **Diary backup (Google Drive)** and **Google Calendar event sync** are GMS only: hidden in the F-Droid build, and a restored schedule of either type is switched off with a notification. A scheduled Drive backup whose sealed password cannot be opened (new phone or reset Keystore) skips the run, switches off and notifies instead of writing an unencrypted archive.
* All cards except **Sync Google Calendar** check the notification permission first (Android 13+), because progress and results arrive as notifications.

Full walkthrough: **[docs/manual/settings/backup-and-restore-gms.en.md](https://github.com/hanjoongcho/aaf-easydiary/blob/master/docs/manual/settings/backup-and-restore-gms.en.md)** (baseline `origin/develop` at `4cd8ed1`, 2026-12-23). The comparison of all backup paths is in [Backup and Restore (Device Storage)](Backup-and-Restore-Device).

---

**[한국어로 보기 →](백업-및-복구-(Google-Drive))**
