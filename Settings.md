# Settings

**English** · [한국어](설정)

This page is a reading mirror. The source of truth (SSOT) is **[docs/manual/settings/README.en.md](https://github.com/hanjoongcho/aaf-easydiary/blob/master/docs/manual/settings/README.en.md)** in the repository, and it is updated there first.

**Settings** holds everything you can change about how Easy Diary looks, writes and backs up. Open it from the main screen: tap the menu button (☰) at the top right, then **Settings**.

The screen is a row of pages you move through sideways — swipe left and right, or follow the dots at the bottom. The page you are on is named in the top bar next to the back arrow (in the GMS build as the subtitle under an empty title), and a lightbulb button in the bar opens the online user manual for that page.

## The pages

The two builds have the same pages except one: the Google Play / GitHub build (GMS) has **seven**, the F-Droid build (FOSS) has **six** (no Google Drive page).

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

The F-Droid build has no Google libraries, so these are left out of the app instead of shown switched off:

* The whole **Backup and Restore (Google Drive & Calendar)** page.
* Two of the five schedule types: **Diary backup (Google Drive)** and **Google Calendar event sync** — a restored schedule of either type is switched off with a notification.
* The **Google Play In-App Review** switch in Basic Settings.
* The **Sync Google Calendar** card in Quick Settings.

## Full manual

Each page is summarized in the wiki pages above. The complete card-by-card reference — every setting, its default, range and behaviour — is in the repository: **[docs/manual/settings/README.en.md](https://github.com/hanjoongcho/aaf-easydiary/blob/master/docs/manual/settings/README.en.md)** (baseline `origin/develop` at `4cd8ed1`, 2026-12-23).

---

**[한국어로 보기 →](설정)**
