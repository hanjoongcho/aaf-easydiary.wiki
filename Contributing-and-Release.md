# Contributing and Release

**English** · [한국어](기여-및-릴리스-규칙)

Easy Diary accepts every kind of contribution: a bug report, a use case, a translation, a documentation fix, or code. This page covers how to send one, the conventions a pull request has to follow, and the manual release procedure the project uses.

Where this page and a document in the repository disagree, the repository document wins: `Contributing.md` holds the contribution rules, `GEMINI.md` and the `.agents/skills/*/SKILL.md` checklists hold the coding rules, and `AGENTS.md` is the map of which rule lives where. This page repeats them for a reader who arrives through the wiki, and keeps the step-by-step release procedure that `Contributing.md` does not spell out.

## Before you write code

* **Search the issues first.** If the same request exists and is closed as "won't fix", it is still fair to reopen the conversation with a new reason — just do not open a duplicate silently.
* **One issue per request.** An issue that lists five features is hard to track and usually gets none of them.
* **Say what you were doing, what you expected, and what happened.** For a bug, add the app version (Settings → Application Information), the Android version and device model, and the steps that reproduce it. A screenshot or a short recording helps more than a paragraph.
* **For a large change** — a new screen, a storage change, a new dependency — open an issue or send an email first. It is better to disagree on a design before the code exists.

## Branches and pull requests

| Branch | What it is |
| --- | --- |
| `master` | What is released. Every release tag points into it, and merges after a tag move its head on. |
| `develop` | The integration branch. **Pull requests target `develop`, not `master`.** |
| `fix/…`, `feat/…`, `chore/…`, `security/…`, `i18n/…`, `docs/…` | Working branches, named after the change and often the issue number |

A good pull request here looks like this:

* **A title that says what changed**, with the issue number when there is one — for example `fix: handle a missing or revoked exact alarm permission (#327)`.
* **A body that explains the problem before the change.** What was wrong, how you verified it, what you changed and why, and what you could not verify. Real-device observations are worth stating explicitly.
* **One concern per pull request**, or a short series of commits that each stand on their own. A refactor and a bug fix in one diff are hard to review and hard to revert.
* **The smallest diff that solves the problem.** Do not reformat files you did not need to touch.

Before opening it:

```bash
./gradlew test                    # unit tests
./gradlew assembleFossRelease     # at least one flavor must build
```

A pull request against `develop` also gets an `assembleFossRelease` build from CI, with no keystore needed (see [Automation](#automation)), so a local build is an extra check rather than the only one. If you can, try the change on a device in both the `gmsProd` and the `foss` build, since several screens differ between them.

## Code conventions

* **Compose first.** New screens and components are Jetpack Compose. Existing XML layouts are left alone until a screen is refactored; a new element inside an XML layout is added as a `ComposeView`.
* **Layers stay apart.** UI → ViewModel → domain repository interface → data implementation → DAO. Room entities never reach the UI; `RoomMapper` is the only converter; a screen never sees a DAO.
* **Hilt for wiring.** `@HiltViewModel` for ViewModels, `@Binds` for repository interfaces, `@Provides` in the modules.
* **State is a read-only `StateFlow`**, with a private mutable backing property (`_uiState` → `uiState`).
* **Coroutines and Flow for async work**, with I/O on `Dispatchers.IO` and streams closed with `.use { }`.
* **Kotlin standard library before a new dependency.** Apache Commons, Guava and similar are not added for something the standard library or AndroidX KTX already does.
* **Comment the *why*.** A comment that repeats the code is noise; a comment that explains an Android quirk, a compatibility decision or an ordering constraint saves the next reader an afternoon.

The full project rules live in the repository — `Contributing.md` for the process, `GEMINI.md` and `.agents/skills/*/SKILL.md` for the code, `AGENTS.md` as the map — and the architecture decisions are recorded as ADRs in `docs/adr/`.

## Strings and localization

The UI ships in 12 languages, and a user-facing string has to exist in **all 13 `strings.xml` files** — the default `values/strings.xml` (English) plus:

```
values-en  values-de  values-es  values-fr  values-hi  values-it
values-ja  values-ko  values-ru  values-sat  values-zh-rCN  values-zh-rTW
```

* Add the key to `values/strings.xml` first, then translate. A missing translation is caught by a unit test (`StringTranslationTest` finds keys that a locale does not have), so a build with a half-added string fails the tests rather than shipping a blank label.
* **Escape apostrophes** in Android string resources (`\'`) or the resource will not compile. The same goes for `%` in a format string that has no argument.
* Gradle tasks help with the bulk work:

| Task | What it does |
| --- | --- |
| `./gradlew syncNewString` | Copies new keys into the other locale files |
| `./gradlew syncReleaseString` | Syncs the release-note strings across locales |
| `./gradlew syncReleaseNote` | Writes `app/src/main/assets/RELEASE_*.txt` from the release strings |
| `./gradlew prepareRelease` | All of the above, in order |

Do not use machine translation for a language you cannot check. A wrong label is worse than an English one.

## Tests

Add a unit test when you add logic that can be tested without a device — a rule, a calculation, a mapping, a parser. The existing suite (`app/src/test`) is the model: tag rules, tag shares, streak arithmetic, date and time-zone handling, link detection, draft auto-save, the AES-GCM and legacy jasypt encryption helpers, the photo highlight state machine, the custom symbol numbering, ZIP classification and the Keystore envelope. Instrumented tests (`app/src/androidTest`) need a device or an emulator.

## Automation

Two GitHub Actions workflows live in `.github/workflows`:

* **FOSS Release CI** (`foss-release-ci.yml`) builds `./gradlew assembleFossRelease -PciBuild=true` on JDK 21 for every pull request against `develop` and uploads the APK as a build artifact kept for 14 days. With no keystore present, `-PciBuild=true` signs with the debug key and adds `.ci.foss` to the application ID and `-ci.foss` to the version name, so the artifact installs beside a Play build of the app. It builds the `foss` flavor only: a change under `gms` or `lab`, or a ProGuard rule those flavors use, still needs a local build.
* **Deploy GitHub Pages** (`deploy-pages.yml`) publishes the repository site from `master`, rewriting the standalone `user-attachments` video URLs of `README.md` and `README_ko.md` into `<video>` tags on the way, which is what makes the preview videos play on the site.

Neither one publishes a release. That is still done by hand.

## Release procedure

There is no release job in CI, so a release is made by hand, and it goes like this.

### 1. Prepare the version

In `defaultConfig` of `app/build.gradle.kts`:

```kotlin
defaultConfig {
    versionCode = 359
    versionName = "1.4.359.202612110"
}
```

Both are literals on their own lines, and they have to stay that way: F-Droid's `checkupdates` bot reads them from the tagged commit with a regular expression that matches the literal and does not follow a named val. Moving them to a `val` above stops F-Droid's automatic updates — see [F-Droid Release Tracking](F-Droid-Release-Tracking).

The version name is `<major>.<minor>.<versionCode>.<yyyyMMdd><sequence>` (the sequence counts releases of the same version on the same day, and is usually `0`), and it is also the tag and the APK file name. v1.4.359, the current release, is `1.4.359.202612110`: version code 359, dated 2026-12-11 in its name and published on 2026-12-11. That pair is the example used throughout this section, and a new release takes the next version code and its own date. `develop` already carries `versionCode = 360` and a placeholder `versionName` (`1.4.360.202612xx0`) for the next release, which the release branch replaces with the real date.

### 2. Write the release notes

* Add a `release_<versionCode>` string to `values/strings.xml` whose first line is `v<versionName> / <yyyy.MM.dd>` and whose following lines are the user-visible changes. The FOSS-only, developer-only and internal items are usually left out.
* Register it in `EasyDiaryActivity`'s release list: `add(Release(359, R.string.release_359))`. This is what **Settings → Application Information → Release Notes** shows, and what the "What's new" dialog reads.
* Run `./gradlew prepareRelease` to copy the notes into the other locale files and into `app/src/main/assets/RELEASE_en.txt`, `RELEASE_ko.txt` and `RELEASE_ja.txt`.

### 3. Merge to master

Open a `release/google-play/v<versionName>` branch from `develop` (for example `release/google-play/v1.4.359.202612110`), merge it into `master` through a pull request, and tag that merge:

```bash
git tag v1.4.359.202612110
git push origin v1.4.359.202612110
```

At release time `master`'s head and the tag are the same commit. Development carries on afterwards, so `master` moves past the tag with later work. A tag can also be moved later to a newer commit on `master` — v1.4.359.202612110 was moved to the master merge that carried the F-Droid version-literal fix — which only counts for a bot that reads the file at the tag.

### 4. Build the APK

```bash
./gradlew assembleGmsProdRelease
```

with `local.properties` pointing at the release keystore (see [Build Guide](Build-Guide)). The output is `app-gmsProdRelease-<versionName>.apk`.

### 5. Publish the release

```bash
gh release create v1.4.359.202612110 \
  app/build/outputs/apk/gmsProd/release/app-gmsProdRelease-1.4.359.202612110.apk \
  --title "v1.4.359.202612110" \
  --notes-file app/src/main/assets/RELEASE_en.txt
```

The release page is also what Obtainium reads, so the APK asset has to be attached there, not only on Google Play.

### 6. F-Droid

F-Droid builds the `foss` flavor on its own, from the tagged source, with its own signing key, on its own schedule. Nothing is uploaded for it, but two things make its life easier: the tag must point at a commit that builds with the FOSS source set, and the `// gms` dependency block in `app/build.gradle.kts` must keep the shape the F-Droid recipe expects. To follow a release through F-Droid afterwards — the bot's merge request, the recipe, the store page and the reproducibility report — use [F-Droid Release Tracking](F-Droid-Release-Tracking).

### 7. After the release

* Raise `versionCode` and `versionName` in `defaultConfig` on `develop` so the next change does not reuse the released version.
* Keep the upcoming-release notice pinned at the top of the issues list up to date with what has been merged since the last tag — it is what tells users what is coming. While v1.4.358 was being prepared that was [#326](https://github.com/hanjoongcho/aaf-easydiary/issues/326), v1.4.359 used [#346](https://github.com/hanjoongcho/aaf-easydiary/issues/346), and the next release has [#394](https://github.com/hanjoongcho/aaf-easydiary/issues/394).

## Questions

Open an [issue](https://github.com/hanjoongcho/aaf-easydiary/issues/new) or email hanjoongcho@gmail.com. Contributions of documentation and translation are as welcome as code.

---

**[한국어로 보기 →](기여-및-릴리스-규칙)**
