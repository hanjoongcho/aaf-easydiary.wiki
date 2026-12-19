# Settings

**English** · [한국어](설정)

**Settings** holds everything you can change about how Easy Diary looks, writes and backs up. Open it from the main screen: tap the menu button (☰) at the top right, then **Settings**.

The screen is a row of pages you move through sideways — swipe left and right, or follow the dots at the bottom. The name of the page you are on appears in the top bar, next to the back arrow, and a lightbulb button in the bar opens the online user manual for that page.

## The pages

The two builds have the same pages except one. The Google Play / GitHub build (GMS) has **seven** pages; the F-Droid build (FOSS) has **six**, because the Google Drive page is not part of the F-Droid build.

| Page | GMS | FOSS | What it holds |
| --- | --- | --- | --- |
| [Basic Settings](Settings-Basic) | 1 | 1 | Theme, editor options, list and card display, language, calendar display, and more |
| [Font setting](Font-Settings) | 2 | 2 | Typeface, font size, line spacing, TTF fonts and bold titles |
| [Lock setting](Lock-Settings) | 3 | 3 | PIN lock and fingerprint lock |
| [Backup and Restore (Google Drive & Calendar)](Backup-and-Restore-GMS) | 4 | — | **GMS only:** Google account, Google Drive backup and restore of the diary and the attached photos, Google Calendar sync |
| [Backup and Restore (Device Storage)](Backup-and-Restore-Device) | 5 | 4 | Local database backup and restore, full data backup and restore |
| [Schedule setting](Schedule-Settings) | 6 | 5 | Schedules: diary writing reminder, backups, Google Calendar sync (**GMS only**) |
| [Application Information](Application-Information) | 7 | 6 | Rate App, Invite friends, FAQs, Privacy Policy, Release Notes, Open Source Licenses |

## GMS build only

These parts exist only in the Google Play / GitHub build (GMS). The F-Droid build (FOSS) has no Google libraries, so they are left out of the app instead of being shown switched off.

* **The whole [Backup and Restore (Google Drive & Calendar)](Backup-and-Restore-GMS) page.** The F-Droid build has only the Device Storage page. The GMS page holds:
  * **Sign in with Google** — sign in once to use Google Drive backup and Google Calendar sync. Once signed in, the card shows **Linked Google account information**, and **Reset Google linked account** clears the token Easy Diary holds.
  * **Backup diary** / **Recover diary** — the database, without attached photos, to and from Google Drive.
  * **Backup attached photos** / **Recover attached photos** — attached photos and custom symbol pictures, as a separate job.
  * **Sync Google Calendar** — creates diaries from Google Calendar events within three months before and after today (v1.4.362; 30 days each way before). An event already synced is not created again.
* **Two of the five schedule types** in [Schedule setting](Schedule-Settings). **Diary backup (Google Drive)** and the Google Calendar event sync are hidden in the New schedule dialog in the F-Droid build. A schedule of either type that arrives from a restored backup is switched off with a notification instead of running into nothing.
* **The Google Play In-App Review switch** in [Basic Settings](Settings-Basic) is hidden in the F-Droid build.
* **The Sync Google Calendar card in Quick Settings** — the screen that opens when the device is shaken with **[BETA] Quick Settings** on — is also GMS only.

## Basic Settings

**Settings → Basic Settings** is the first page, the everyday options: theme, Markdown and keyboard behaviour, photo highlights, tasks, tags, location, language, date and time formats, calendar and search options, card display, and the Google Play review switch. Every card is described in **[Basic Settings](Settings-Basic)**.

## Font setting

**Settings → Font setting** is the second page: the typeface, text size, line spacing, TTF fonts you add, and bold titles. See **[Font Settings](Font-Settings)**.

## Lock setting

**Settings → Lock setting** is the third page: the 4-digit app lock PIN and fingerprint lock. The two cards are described in **[Lock Settings](Lock-Settings)**; how the lock behaves, and the separate 6-digit diary encryption PIN and backup passwords, are in **[Security and Lock](Security-and-Lock)**.

## Backup and Restore

**Settings → Backup and Restore** has two pages in the GMS build and one in the F-Droid build. Each page is described card by card in its own article, and the backup paths, what each backup carries and how to restore it are covered in **[Backup and Restore](Backup-and-Restore)**.

* **[Backup and Restore (Google Drive & Calendar)](Backup-and-Restore-GMS)** — GMS build only, the fourth page. Google account sign-in, Google Drive backup and restore of the database and the attached photos, and the Google Calendar sync card.
* **[Backup and Restore (Device Storage)](Backup-and-Restore-Device)** — the fifth page in the GMS build, the fourth in the F-Droid build. Local database backup and restore, deleting the app's own backup files, and the full data backup and restore.

## Schedule setting

**Settings → Schedule setting** is the sixth page in the GMS build and the fifth in the F-Droid build. The **New schedule** button appears on this page only. A schedule is one of five types — diary writing, diary backup (app internal storage, database only), full backup (external folder), diary backup (Google Drive — GMS only) and Google Calendar event sync (GMS only) — and the page shows warning cards when the exact-alarm or notification permission a switched-on schedule needs is missing.

The page and its dialog are described in **[Schedule Settings](Schedule-Settings)**; the schedule types, what happens when one runs, and every permission the app asks for are in **[Schedules and Permissions](Schedules-and-Permissions)**.

## Application Information

The last page (seventh in the GMS build, sixth in the F-Droid build) has six cards: **Rate App**, **Invite friends**, **FAQs**, **Privacy Policy**, **Release Notes** and **Open Source Licenses**. Each one, and the long-press on **Open Source Licenses** that switches the debug console on or off, is described in **[Application Information](Application-Information)**.

---

**[한국어로 보기 →](설정)**
