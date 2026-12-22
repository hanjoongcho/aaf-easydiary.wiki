# Easy Diary Wiki

**English** · [한국어](Home-(한국어))

Easy Diary is a diary app for Android that keeps your entries on your own device: no account, no sign-up, no ads, and no fee. It has been developed and maintained by [Hanjoong Cho (@hanjoongcho)](https://github.com/hanjoongcho) since 2017 and is published under the GPL-3.0 license.

| | |
| --- | --- |
| Package | `me.blog.korn123.easydiary` |
| Minimum Android | 8.0 (API 26) |
| Languages | 12 — German, English, Spanish, French, Hindi, Italian, Japanese, Korean, Russian, Santali, Chinese (Simplified), Chinese (Traditional) |
| License | GPL-3.0 |
| Price | Free, no in-app purchases |

## Where to get it

* **Google Play** — search for Easy Diary, or open [the Play Store listing](https://play.google.com/store/apps/details?id=me.blog.korn123.easydiary).
* **GitHub Releases** — the same app build as Google Play, as an APK you can install directly; this is the source [Obtainium](https://github.com/ImranR98/Obtainium) can follow for automatic updates.
* **F-Droid** — [the F-Droid listing](https://f-droid.org/en/packages/me.blog.korn123.easydiary), built from source without Google libraries.

## Start here

| I want to… | Read |
| --- | --- |
| Back up my diary and move it to a new phone | [Backup and Restore](Backup-and-Restore) |
| Understand the app lock and the diary encryption PIN | [Security and Lock](Security-and-Lock) |
| Use symbols and tags, and see them in the dashboard and charts | [Diary Symbols and Tags](Diary-Tags-and-Symbols) |
| Find a setting, and see what each Settings page holds | [Settings](Settings) |
| Change the theme, calendar, list display and other everyday options | [Basic Settings](Settings-Basic) |
| Change the font, text size and line spacing | [Font Settings](Font-Settings) |
| Set up a schedule, and know which permissions the app asks for | [Schedules and Permissions](Schedules-and-Permissions) |
| Get a quick answer | [FAQ](FAQ) |
| Build the app myself | [Build Guide](Build-Guide) |
| Understand how the app stores data | [Architecture and Storage](Architecture-and-Storage) |
| Send a pull request or cut a release | [Contributing and Release](Contributing-and-Release) |

## Google Play build vs. FOSS build

The app is built in two variants from one source tree. They share every diary feature; they differ in whether Google services are included.

| | Google Play / GitHub (GMS) | F-Droid (FOSS) |
| --- | --- | --- |
| Package name | `me.blog.korn123.easydiary` | `me.blog.korn123.easydiary` |
| Google Play services | Included | Not included |
| Google Drive backup (database) | Yes | No |
| Google Drive backup (attached photos) | Yes | No |
| Google Calendar → diary schedule | Yes | No |
| Google sign-in | Yes | Not offered |
| Symbols | Weather, emotion, daily, tasks, food, leisure, landscape, symbols, flags (about 300) | Weather and tasks only |
| Weather icons | Ten Flaticon "weather-set-2" vector icons (15 weather pictures in all) | Fifteen 2D flat vector weather symbols shared with the `gmsDev` build |
| Update path | Google Play, or APK from GitHub Releases / Obtainium | F-Droid |
| Signing key | The developer's release key | F-Droid's own key |

Two consequences worth knowing:

* **Do not switch between the F-Droid build and the Play/GitHub build in place.** They are signed with different keys, so Android refuses to update one over the other. Back up first, uninstall, then install the other build and restore.
* **New features arrive on the GMS build first.** The FOSS build follows, sometimes a release later, because the Google-backed screens have to be removed and the release has to pass F-Droid's build.

## Releases

* Latest release: [v1.4.361.202612180](https://github.com/hanjoongcho/aaf-easydiary/releases/tag/v1.4.361.202612180) (2026-12-18)
* Upcoming release notes: [Issue #460 — Upcoming changes in v1.4.362](https://github.com/hanjoongcho/aaf-easydiary/issues/460)
* All releases: [github.com/hanjoongcho/aaf-easydiary/releases](https://github.com/hanjoongcho/aaf-easydiary/releases)
* Release notes inside the app: **Settings → Application Information → Release Notes**

### How this wiki follows the app

This wiki describes the app as it is in the latest published release, **v1.4.361.202612180**, and every page is checked against the code — against that release tag for what has shipped, against `develop` for what is already merged for the next release. A feature merged for the next release is described here and marked with the version it arrives in — the searchable **All tags** dialog and the paged dashboard rows of **v1.4.360**, the notification permission asked once at launch of **v1.4.361**, and the multi-tag OR filter and the ±3-month Google Calendar sync of **v1.4.362** are documented that way — while work still in review waits; the pinned [upcoming-changes issue](https://github.com/hanjoongcho/aaf-easydiary/issues/460) lists what is on its way.

Where the release a feature arrived in matters, the page names it, so an older install can tell what it has.

## Questions and issues

* Bugs and feature requests: [open an issue](https://github.com/hanjoongcho/aaf-easydiary/issues/new)
* Email: hanjoongcho@gmail.com
* Privacy policy: [PRIVACY.md](https://github.com/hanjoongcho/aaf-easydiary/blob/master/PRIVACY.md) · [한국어](https://github.com/hanjoongcho/aaf-easydiary/blob/master/PRIVACY_ko.md)

---

**[한국어로 보기 →](Home-(한국어))**
