# Backup and Restore (Device Storage)

**English** · [한국어](백업-및-복구-(디바이스-저장소))

This page is a reading mirror. The source of truth (SSOT) is **[docs/manual/settings/backup-and-restore-device.en.md](https://github.com/hanjoongcho/aaf-easydiary/blob/master/docs/manual/settings/backup-and-restore-device.en.md)** in the repository, and it is updated there first.

**Settings → Backup and Restore (Device Storage)** is the fifth page of [Settings](Settings) in the GMS build and the fourth in the F-Droid build. It backs the diary up on the phone itself.

| Card | What it does |
| --- | --- |
| **Backup diary** | Database ZIP (no attached photos) with optional AES-256 password → internal storage (`AAFactory/EasyDiary/Backup/Database/easy_diary.db_<yyyyMMdd_HHmmss>.zip`) or a location you pick |
| **Recover diary** | Restores the database from a ZIP in internal or external storage — **replaces** the current data |
| **Delete backup file** | Deletes database ZIPs kept in the app's internal storage |
| **[BETA] Backup full data** | Packs the whole working directory into one ZIP: database snapshot, `Photos/`, `CustomSymbols/`, `Postcards/`, `Fonts/`, `Markdown/` |
| **[BETA] Recover full data** | Unpacks a full backup ZIP; then pick the database snapshot in **Recover diary** |

* Every card except **Delete backup file** checks the notification permission first (Android 13+), because a backup or recovery reports its progress and result by notification.
* **Backup paths:** database backup (internal or external; schedule **Diary backup (App internal storage)**), Google Drive (GMS only; schedule **Diary backup (Google Drive)**), full data (a file you pick; schedule **Full backup (External folder)**). An encrypted backup is an AES-256 ZIP (zip4j); an empty password field writes a plain ZIP. Schedule passwords are sealed with the phone's Android Keystore; if it cannot be opened, the schedule skips the run, switches off and notifies.
* **What no backup carries:** lock settings, the backup password and diary-encryption PIN, and files a database backup leaves out (photos, symbol pictures, fonts, postcards).
* **Android's own backup:** Android 12+ includes the database, shared preferences and `files/` in cloud backup and device-to-device transfer (`AAFactory/` is excluded; 25 MB per-app cloud quota); Android 11 and earlier opts out; since v1.4.358 lock settings live in `aaf_lock_prefs.xml` and are excluded.

Full details: **[docs/manual/settings/backup-and-restore-device.en.md](https://github.com/hanjoongcho/aaf-easydiary/blob/master/docs/manual/settings/backup-and-restore-device.en.md)** (baseline `origin/develop` at `4cd8ed1`, 2026-12-23).

---

**[한국어로 보기 →](백업-및-복구-(디바이스-저장소))**
