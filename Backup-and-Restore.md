# Backup and Restore

**English** · [한국어](백업-및-복원)

Easy Diary keeps your diary in a database on the phone, so a backup is the only copy you have if the phone is lost, wiped, or replaced. The app offers four different backup paths, and they do not all carry the same things. This page explains each one, what is inside it, and how to restore it.

> **Start with this rule:** the app's own backup never carries your lock settings (PIN and fingerprint), and no backup carries your backup password or your diary-encryption PIN. Those are yours to remember.

## The four backup paths at a glance

| Path | Menu | What it contains | Where it goes |
| --- | --- | --- | --- |
| Database backup | Settings → [Backup and Restore (Device Storage)](Backup-and-Restore-Device) → **Backup diary** | All entries, tags, custom symbols, schedules, D-Days, settings, as one JSON file inside a ZIP. No photos or symbol pictures. | App-private storage, or a folder you pick |
| Database restore | **Recover diary** | Reads that ZIP back into the app | From app storage or a file you pick |
| Google Drive backup | Settings → [Backup and Restore (Google Drive & Calendar)](Backup-and-Restore-GMS) → **Backup diary**, **Backup attached photos** | Database, and separately the attached photos and the custom symbol pictures | Your Google Drive (GMS build only) |
| Full data backup | **\[BETA] Backup full data** / **\[BETA] Recover full data** | The entire working directory in one ZIP: database snapshot, photos, custom symbol pictures, postcards, fonts, cached markdown | A file you pick with the system file picker |
| Scheduled backup | Settings → [Schedule setting](Schedule-Settings) → a backup schedule | Depending on the type: database, Google Drive, or the full archive | Internal storage, Google Drive, or an external folder you pick |

## 1. Database backup (local)

**Settings → [Backup and Restore (Device Storage)](Backup-and-Restore-Device)**

* **Backup diary** writes a ZIP named `easy_diary.db_<yyyyMMdd_HHmmss>.zip` into the app's own folder (`AAFactory/EasyDiary/Backup/Database/`). The ZIP holds a single pretty-printed JSON file, `easy_diary_all.json`, with one key per table: `PREFERENCE`, `META`, `ACTION_LOG`, `ALARM`, `D_DAY`, `DIARY`, `TAGS`, `DIARY_TAG_CROSS_REF`, and (since v1.4.359) `CUSTOM_SYMBOL`.
* **Backup to external storage** writes the same ZIP to a location you choose with the system file picker, so you can put it in a shared folder, a cloud-synced folder, or an SD card.
* **Backup password (optional)** — since v1.4.357 the app asks for a password before you choose where to save. Leave it empty and the ZIP is an ordinary, unencrypted ZIP. Enter a password and the file is written as an AES-256 encrypted ZIP (zip4j).
* **Notification permission** — a backup and a recovery report their progress and result in a notification. Since v1.4.361, while notifications are off (Android 13 and later), starting one asks for the permission first; when Android will no longer show its dialog, the app explains the state and offers a button to its own notification settings.
* **Delete backup file** removes the backup ZIPs the app keeps in its own storage. Backups you saved to an external location are not touched.

Two things to know about the internal location: files there are deleted when you uninstall the app, and other apps cannot read them. Use **Backup to external storage** (or Google Drive) if the backup has to outlive the app.

## 2. Restoring the database

**Settings → [Backup and Restore (Device Storage)](Backup-and-Restore-Device) → Recover diary** (from app storage) or **Restore from external storage** (from a file you pick).

* A file is treated as a database backup when its name ends in `.zip` and contains `db_`. A full-data archive is not accepted here — restore that one with **\[BETA] Recover full data** first (see below).
* **If the archive is encrypted** the app asks for the password before it opens anything. A wrong password lets you try again; cancelling leaves your data exactly as it was. A damaged file is reported as a failed import, not as a successful one that changed nothing.
* **A restore replaces the current data.** Each section in the file (action log, schedules, D-Days, entries, tags, tag links, settings) is cleared and written back from the backup. It is not a merge, so entries written after the backup are gone from the app once you restore.
* **Schedules are re-registered.** The alarms the app had registered are cancelled, the restored rows are inserted, and the schedules that are switched on are registered again, so they run on the new data rather than on the old.
* **The app language is applied** right after the restore, and the screens you open next use it.
* **Old backups still work.** A backup written before tags existed has no `TAGS` or `DIARY_TAG_CROSS_REF` keys; the tag tables simply stay empty. Tag links that point at an entry or a tag missing from the file are skipped instead of failing the restore.
* **The custom symbol list comes back with the file.** From v1.4.359 the export carries the symbol list under `CUSTOM_SYMBOL`, and a restore replaces the list of this device with it, so the names and tabs an entry's symbol is drawn with return together with the entry. The picture files themselves are not inside this ZIP: they travel with the Google Drive photo job (section 3), or with the rows in a full data backup (section 4). A database backup written before v1.4.359 has no such key: restoring it clears the symbol list and rebuilds it from the `Easter Egg` photos the restored entries point at, which is what those older entries carried.

## 3. Google Drive backup (GMS build only)

**Settings → [Backup and Restore (Google Drive & Calendar)](Backup-and-Restore-GMS)**

* **Backup diary** uploads the database backup; **Recover diary** downloads it again. **Backup attached photos** and **Recover attached photos** handle the photos as a separate job, which is why the photo part is marked BETA and can fail on some devices.
* You must be signed in to a Google account; the app asks once and keeps the sign-in.
* **The symbol pictures travel with the photos.** Since v1.4.359 the photo job copies both folders: `Photos/` into its Drive folder and `CustomSymbols/` into one of its own ([#357](https://github.com/hanjoongcho/aaf-easydiary/issues/357)). **Backup attached photos** therefore carries the pictures of your custom symbols and **Recover attached photos** puts them back, and a device without a custom symbol never creates the second folder. The symbol rows themselves come with the database, so a restore from Drive means two jobs: **Recover diary** for the rows and **Recover attached photos** for the pictures.
* The FOSS build has no Google integration, so this page is not part of it. A Google Drive schedule that arrives from a restored backup is switched off with a notification instead of running into nothing.

## 4. Full data backup

**Settings → [Backup and Restore (Device Storage)](Backup-and-Restore-Device) → \[BETA] Backup full data**

This is the one to use when you want *everything*: the app compresses its whole working directory (`AAFactory/EasyDiary/` under the app's private storage) into a single ZIP and writes it wherever you point the system file picker.

Inside the archive:

* `Backup/Database/easy_diary.db_<yyyyMMdd_HHmmss>.zip` — the latest database snapshot, produced right before the archive is built
* `Photos/` — attached photos, including sketches
* `CustomSymbols/` — the pictures you added as custom symbols (v1.4.359)
* `Postcards/` — exported postcards
* `Fonts/` — TTF fonts you added
* `Markdown/` — cached help and markdown pages

Like the database backup, the full archive takes an **optional password**; with one it is written as an AES-256 encrypted ZIP.

## 5. Restoring a full data backup — it is two steps

**Settings → [Backup and Restore (Device Storage)](Backup-and-Restore-Device) → \[BETA] Recover full data**

1. Pick the archive. The app checks that it really is a full backup (it reads the ZIP's central directory and looks for the `Backup/Database/` entry) and refuses anything else before asking for a password. An encrypted archive asks for its password at this point.
2. The archive is **decompressed into the working directory**. The app then tells you *"Import complete — you can now select a restore point using the Restore Diary feature."*
3. Now run **Recover diary** and pick the database snapshot that arrived inside the archive (for example `easy_diary.db_20261129_214500.zip`). That step is what actually writes the entries into the app.

A full recovery on its own does not change what you see in the app. Photos, fonts and postcards appear as soon as they are unpacked; entries appear only after step 3.

## 6. Scheduled backups

**Settings → [Schedule setting](Schedule-Settings) → +** and choose one of the three backup types:

| Schedule type | What it writes | Where |
| --- | --- | --- |
| Diary backup (App internal storage, database only — no photos) | `easy_diary.db_<yyyyMMdd_HHmmss>.zip` | The app's own storage; only Easy Diary can read it, and a folder-sync tool cannot reach it |
| Diary backup (Google Drive) | Database, attached photos and the custom symbol pictures | Your Google Drive (GMS build only) |
| Full backup (External folder) | The same archive as **\[BETA] Backup full data** | A folder you pick, which a folder-sync tool can collect; it can be told to keep only the newest 3, 5 or 10 archives |

On the schedule dialog you can also set:

* **Backup password (optional)** — encrypts the archive the schedule writes. The password is stored sealed with a key in the Android Keystore, never in plain text.
* **File handling** (external folder only) — **Overwrite a fixed file name (`easy_diary.zip`)** keeps exactly one archive, or **Create a new file on every run (`easy_diary_yyyyMMdd_HHmmss.zip`)** keeps a history.
* **Backups to keep** (external folder, new file per run only) — **Keep every backup** never removes an archive; **Keep the latest 3, 5 or 10 backups** deletes the oldest timestamped archives once the new one is in the folder. Only files named `easy_diary_yyyyMMdd_HHmmss.zip` are counted and deleted — the fixed `easy_diary.zip`, a run's temporary `.easy_diary.part` and anything else in the folder are left alone — and a run whose own archive failed deletes nothing. A deletion the folder's provider refuses just leaves more archives; it does not turn the backup into a failure. The choice is stored with the schedule and restored with it (v1.4.359).

The app keeps the folder permission you granted when you picked the folder, so later runs can write there without asking again. If the folder is deleted or the permission is lost, the run posts a notification asking you to choose the folder again — it does not fail silently.

**If the saved password can no longer be opened** — after moving to a new phone, or after the phone's Keystore was reset — the schedule does not fall back to writing an unencrypted archive. It skips the run, switches itself off, and posts a notification telling you to enter the password again. A schedule restored from another phone's backup is switched off with a notification, for the same reason.

## 7. What a backup leaves out

Two things no backup carries, and two that only the database backup leaves out.

**What no backup carries**

* **Lock settings.** The app's own backup leaves out the PIN lock (enabled flag, saved PIN, pause timestamp) and the fingerprint lock (enabled flag, encrypted key and IV, failure count). A restored phone starts without an app lock. This is deliberate: a lock that restores together with the data protects nothing.
* **Your backup password and your diary-encryption PIN.** Neither can be recovered by the developer. If you forget them, an encrypted archive stays closed and an encrypted entry stays unreadable.

**What only the database backup leaves out**

A database backup holds the entries, their photo URIs and the custom symbol list, but none of the files in the working directory: no photos, no symbol pictures, no fonts, no postcards and no cached pages. The other paths cover them — **Backup attached photos** on Google Drive copies `Photos/` and `CustomSymbols/` (section 3), and a full data backup packs every folder together with the entries' snapshot (section 4), which is also the only path that keeps the fonts you added and the postcards you exported.

* **Photos.** The JSON file holds the entries and the photo URIs, not the image files. Use Google Drive photo backup or the full data backup for the images.
* **Custom symbol pictures.** The list comes with the database; the pictures of `CustomSymbols/` do not. They arrive with the Google Drive photo job or the full data backup (v1.4.359).

**Android's own backup**

* **Photos and custom symbol pictures.** Both folders sit under `AAFactory/` at the root of the app's data directory, outside the directories the backup rules include (section 8), so Android's cloud backup and device transfer carry the database and the preferences but not the images.

## 8. Android's own backup

Separately from everything above, Android may back up app data to your Google account. The app allows this, with rules:

* On Android 12 and later, the app's database, shared preferences and its `files/` directory are included in **cloud backup** and in **device-to-device transfer**; the cache and no-backup folders are excluded. `AAFactory/`, the working directory that holds the photos and the symbol pictures, sits at the root of the app's data directory, which these rules do not include. Google's cloud backup has a 25 MB per-app quota, which a large diary can exceed.
* On Android 11 and earlier, the app opts out of Android Auto Backup, so nothing is backed up this way.
* Since v1.4.358 the PIN and fingerprint lock settings live in their own file, `aaf_lock_prefs.xml`, and that file is excluded from both cloud backup and device transfer — the same rule the app's own backup follows.

An OS backup made by an older version than v1.4.358 can still restore an app PIN, because the PIN sat in the general preferences file at that time. The fingerprint lock is switched off in that case, since its key belongs to the old device's Keystore.

## Practical advice

1. **Do a backup you have tested.** Make a full data backup, install the app on another phone (or after clearing data), and restore it once. A backup you have never restored is a guess.
2. **Keep one copy off the phone.** Internal storage disappears with the app; an external folder or Google Drive does not.
3. **Write the password down somewhere safe.** A password you set on a backup cannot be recovered, by you or by anyone else.
4. **For moving to a new phone**, the shortest path is: full data backup → copy the ZIP to the new phone → install Easy Diary → **\[BETA] Recover full data** → **Recover diary** → enter the app lock again if you want it.

---

**[한국어로 보기 →](백업-및-복원)**
