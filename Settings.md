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
| [Lock setting](Security-and-Lock) | 3 | 3 | PIN lock and fingerprint lock |
| [Backup and Restore (Google Drive & Calendar)](Backup-and-Restore) | 4 | — | **GMS only:** Google account, Google Drive backup and restore of the diary and the attached photos, Google Calendar sync |
| [Backup and Restore (Device Storage)](Backup-and-Restore) | 5 | 4 | Local database backup and restore, full data backup and restore |
| [Schedule setting](Schedules-and-Permissions) | 6 | 5 | Schedules: diary writing reminder, backups, Google Calendar sync (**GMS only**) |
| Application Information | 7 | 6 | Rate App, Invite friends, FAQs, Privacy Policy, Release Notes, Open Source Licenses |

## GMS build only

These parts exist only in the Google Play / GitHub build (GMS). The F-Droid build (FOSS) has no Google libraries, so they are left out of the app instead of being shown switched off.

* **The whole Backup and Restore (Google Drive & Calendar) page.** The F-Droid build has only the Device Storage page. The GMS page holds:
  * **Sign in with Google** — sign in once to use Google Drive backup and Google Calendar sync. Once signed in, the card shows **Linked Google account information**, and **Reset Google linked account** clears the token Easy Diary holds.
  * **Backup diary** / **Recover diary** — the database, without attached photos, to and from Google Drive.
  * **Backup attached photos** / **Recover attached photos** — attached photos and custom symbol pictures, as a separate job.
  * **Sync Google Calendar** — creates diaries from Google Calendar events within three months before and after today (v1.4.362; 30 days each way before). An event already synced is not created again.
* **Two of the five schedule types** in **Schedule setting**. **Diary backup (Google Drive)** and the Google Calendar event sync are hidden in the New schedule dialog in the F-Droid build. A schedule of either type that arrives from a restored backup is switched off with a notification instead of running into nothing.
* **The Google Play In-App Review switch** in [Basic Settings](Settings-Basic) is hidden in the F-Droid build.
* **The Sync Google Calendar card in Quick Settings** — the screen that opens when the device is shaken with **[BETA] Quick Settings** on — is also GMS only.

## Basic Settings

**Settings → Basic Settings** is the first page, the everyday options: theme, Markdown and keyboard behaviour, photo highlights, tasks, tags, location, language, date and time formats, calendar and search options, card display, and the Google Play review switch. Every card is described in **[Basic Settings](Settings-Basic)**.

## Font setting

**Settings → Font setting** is the second page: the typeface, text size, line spacing, TTF fonts you add, and bold titles. See **[Font Settings](Font-Settings)**.

## Lock setting

**Settings → Lock setting** is the third page: the 4-digit app lock PIN and fingerprint lock. See **[Security and Lock](Security-and-Lock)**.

## Backup and Restore

**Settings → Backup and Restore** has two pages in the GMS build and one in the F-Droid build:

* **Backup and Restore (Google Drive & Calendar)** — GMS build only, the fourth page. Google account sign-in, Google Drive backup and restore of the database and the attached photos, and the Google Calendar sync card.
* **Backup and Restore (Device Storage)** — the fifth page in the GMS build, the fourth in the F-Droid build. Local database backup and restore, deleting the app's own backup files, and the full data backup and restore.

Both pages, what each backup carries, and how to restore it are covered in **[Backup and Restore](Backup-and-Restore)**.

## Schedule setting

**Settings → Schedule setting** is the sixth page in the GMS build and the fifth in the F-Droid build. The **New schedule** button appears on this page only. A schedule is one of five types: diary writing reminder, diary backup (app internal storage, database only), full backup (external folder), diary backup (Google Drive — GMS only) and Google Calendar event sync (GMS only). The page also shows warning cards when the exact-alarm or notification permission that schedules need is missing.

The schedule types, what happens when one runs, and every permission the app asks for are covered in **[Schedules and Permissions](Schedules-and-Permissions)**.

## Application Information

The last page (seventh in the GMS build, sixth in the F-Droid build) has six cards:

| Card | What it does |
| --- | --- |
| **Rate App** | Shows the app version on the card; tapping opens the store listing — Google Play in the GMS build, the F-Droid page in the F-Droid build |
| **Invite friends** | Opens the Android share sheet with a short message and the store link |
| **FAQs** | Opens the Easy Diary FAQ document |
| **Privacy Policy** | Opens the Easy Diary privacy policy |
| **Release Notes** | Opens the release notes: what is new in each version (the same dialog as the in-app release notes) |
| **Open Source Licenses** | Opens the open-source notices (`THIRDPARTY.md`) |

> Long-pressing **Open Source Licenses** switches the debug console on or off (the app shows `Debug console is enabled.` or `Debug console is disabled.`).

---

**[한국어로 보기 →](설정)**
