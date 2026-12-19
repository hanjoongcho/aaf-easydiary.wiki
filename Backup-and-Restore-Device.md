# Backup and Restore (Device Storage)

**English** · [한국어](백업-및-복구-(디바이스-저장소))

**Settings → Backup and Restore (Device Storage)** is the fifth page of [Settings](Settings) in the Google Play / GitHub build (GMS) and the fourth in the F-Droid build (FOSS). It holds the cards that back the diary up on the phone itself: the database ZIP, the full data ZIP, restoring them, and deleting the copies the app keeps. What each archive contains and how a restore behaves are covered in [Backup and Restore](Backup-and-Restore), sections 1, 2, 4 and 5; this page walks through the cards.

## At a glance

| Card | Kind | What it does |
| --- | --- | --- |
| **Backup diary** | Password dialog → destination popup | Database ZIP (without attached photos) to internal or external storage |
| **Recover diary** | Source popup | Restores the database from a ZIP in internal or external storage |
| **Delete backup file** | Checkbox list | Deletes the database ZIPs kept in the app's internal storage |
| **\[BETA] Backup full data** | Password dialog → system file picker | Packs the whole working directory into one ZIP |
| **\[BETA] Recover full data** | System file picker | Unpacks a full backup ZIP; entries come back with **Recover diary** |

## Before a backup or a restore starts

Every card here except **Delete backup file** checks the notification permission first. With notifications off (Android 13 and later) the app asks for the permission, because a backup or recovery reports its progress and result by notification. When Android will no longer show its request, the app explains why — **Android is not allowing notifications for Easy Diary, so a backup or recovery cannot show its progress. Allow notifications for Easy Diary in the system settings, then try again.** — and offers a button to Easy Diary's notification settings. The permission itself is described in [Schedules and Permissions](Schedules-and-Permissions).

## Backup diary

*Back up database files except the attached photo to the device storage. Since files backed up in the internal storage are deleted when the application is deleted, use the external public storage or Google Drive backup function to permanently store the created data.*

1. The **Backup password (optional)** dialog opens. Leave both fields empty and press **Continue** for an ordinary ZIP; type the same password twice for an AES-256 encrypted ZIP. Different values show **The passwords do not match.** and keep the dialog open, and **Cancel** writes nothing.
2. Choose where the file goes:
   * **Backup to internal storage** — *The backup file is saved in the Easy Diary internal storage. The backed up files cannot be accessed using applications other than Easy Diary.* The ZIP is written to `AAFactory/EasyDiary/Backup/Database/` inside the app's private storage as `easy_diary.db_<yyyyMMdd_HHmmss>.zip`, and the app shows **Operation completed.**
   * **Backup to external storage** — *The backup file is stored in an external public storage. The backed up files can be accessed using File Explorer.* The system file picker opens so you can choose the location; once the file is written the app shows **Operation completed.**

Closing the destination popup without choosing writes nothing, and the password typed for that attempt is dropped.

## Recover diary

*Recovers database files from device storage except attachments.*

1. Choose the source:
   * **Restore from internal storage** — *Diary contents are restored using the database backup file stored in the Easy Diary internal storage.* The app lists the backup ZIPs in its internal storage, newest first, in a dialog titled **Diary Recovery (Total: N)**.
   * **Restore from external storage** — *Diary contents are restored using the database backup file stored in the external public storage.* The system file picker opens for the file you saved earlier.
2. The chosen archive is checked before anything is imported:
   * An unencrypted archive is imported straight away.
   * An encrypted archive opens the **Backup password** dialog. The password is checked against the archive while the dialog stays open — an empty field shows **Enter the password of this backup file.**, a wrong password shows **Wrong password. Please try again.**, and **Recover** with the right one goes on.
   * A file that cannot be read as a backup is reported with **This file is not a valid backup file.**
3. The import **replaces the current data** (it is not a merge), re-registers the restored schedules, applies the restored app language and refreshes the app. What is replaced exactly is described in [Backup and Restore](Backup-and-Restore), section 2.

## Delete backup file

*Delete the backup file stored in the storage.*

Lists the database backup ZIPs kept in Easy Diary's internal storage — newest first — as tick boxes in a dialog titled **Delete backup file (Total: N)**. Tick the files to remove, press **Delete**, and confirm **Are you sure you want to delete?**; the ticked files are then deleted.

Only the copies in the app's own internal storage are listed here. Backups you saved with **Backup to external storage**, or a full data backup saved with the file picker, are not touched by this card.

## \[BETA] Backup full data

*Compress and back up all data related to the diary, such as the database, attached photos, postcards, fonts, etc., into a single file. This is a beta feature, so it may not work properly on some devices.*

1. The optional password dialog opens (the same as for **Backup diary**), then the system file picker with a name made from the date and time (`yyyyMMddHHmmss.zip`).
2. The app first writes a fresh database snapshot, then compresses the whole working directory into that one ZIP in the background, with a **Full data backup** progress notification.
3. When the archive has been written, a notification reports **Export complete** with the file size (**The exported file size is …**), and the full data backup time is recorded for the dashboard.

The archive holds the database snapshot, `Photos/`, `CustomSymbols/`, `Postcards/`, `Fonts/` and `Markdown/` — the full list is in [Backup and Restore](Backup-and-Restore), section 4.

## \[BETA] Recover full data

*Decompress and restore all data related to the diary, such as the database, attached photos, postcards, fonts, etc. This is a beta feature, so it may not work properly on some devices.*

1. The system file picker opens for a `.zip` file.
2. The app checks the archive first. A file that is not a full backup (a damaged archive, an unrelated ZIP, or the database-only ZIP of **Backup diary**) is refused at once with **This file is not a valid backup file.** An encrypted archive opens the **Backup password** dialog at this point.
3. A valid archive is unpacked into the working directory by a foreground job with the **Full data recovery** notification, and the result is posted as **Import complete** — **You can now select a restore point using the Restore Diary feature.**
4. Now run **Recover diary** and pick the database snapshot that came inside the archive. Unpacking alone does not change the entries you see — the restore in step 4 is what writes them into the app.

The two steps are explained in full in [Backup and Restore](Backup-and-Restore), section 5.

---

**[한국어로 보기 →](백업-및-복구-(디바이스-저장소))**
