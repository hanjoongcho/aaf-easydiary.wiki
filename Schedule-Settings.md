# Schedule Settings

**English** · [한국어](스케줄-설정)

This page is a reading mirror. The source of truth (SSOT) is **[docs/manual/settings/schedule-settings.en.md](https://github.com/hanjoongcho/aaf-easydiary/blob/master/docs/manual/settings/schedule-settings.en.md)** in the repository, and it is updated there first.

**Settings → Schedule setting** is the sixth page of [Settings](Settings) in the GMS build and the fifth in the F-Droid build. It lists your schedules and is the only page with the **New schedule** button (bottom right).

* **Schedule card** — time, weekdays, description, on/off switch and a type tag (`diary-writing`, `diary-backup-local`, `diary-backup-external`, `diary-backup-gms`, `calendar-schedule-sync`). The switch turns the alarm on or off; turning it on registers the next alarm at once.
* **Warning cards** — shown above the schedules while a switched-on schedule lacks a permission: **Exact alarm permission required** and **Notification permission required**, each with a **Settings** button to the system screen. Once exact alarms are allowed again, the on schedules re-register by themselves.
* **The schedule dialog** — day and time, and five types: **Diary writing**, **Diary backup (App internal storage, database only)**, **Full backup (External folder)**, **Diary backup (Google Drive)** (GMS only) and **Google Calendar event sync** (GMS only). A description is required; the external-folder type adds a backup folder, a **Backup password (optional)**, file handling (overwrite `easy_diary.zip` or a new `easy_diary_yyyyMMdd_HHmmss.zip`) and **Backups to keep** (all, or the latest 3 / 5 / 10).
* **Backup password** is sealed with the phone's Android Keystore and only opens there; if it cannot be opened (new phone or reset Keystore) the schedule skips the run, switches itself off and notifies. It is never stored in plain text.
* **F-Droid build** hides the two Google types; a restored schedule of those types is switched off with a notification and opens as **Diary writing** in the dialog.
* Run details and permissions are in [Schedules and Permissions](Schedules-and-Permissions); backup archives are compared in [Backup and Restore (Device Storage)](Backup-and-Restore-Device).

Full details: **[docs/manual/settings/schedule-settings.en.md](https://github.com/hanjoongcho/aaf-easydiary/blob/master/docs/manual/settings/schedule-settings.en.md)** (baseline `origin/develop` at `4cd8ed1`, 2026-12-23).

---

**[한국어로 보기 →](스케줄-설정)**
