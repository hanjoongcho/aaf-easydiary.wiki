# Contributing and Release

**English** · [한국어](기여-및-릴리스-규칙)

Easy Diary accepts every kind of contribution: a bug report, a use case, a translation, a documentation fix, or code. This page covers how to send one, the conventions a pull request has to follow, and the manual release procedure the project uses.

## Where these rules come from

The Markdown documents committed in the repository are the single source of truth (SSOT) of the project, and they sit on two levels ([`AGENTS.md` §1](https://github.com/hanjoongcho/aaf-easydiary/blob/develop/AGENTS.md)):

| Level | Documents | What it is |
| --- | --- | --- |
| Source (SSOT) | `README.md`/`README_ko.md`, `CONTRIBUTING.md`, `docs/build-guide.en.md`/`.ko.md`, `docs/adr/`, `docs/diagrams/`, `docs/faq/faq_*.md` (the root `FAQs*.md` are its legacy mirror for app versions up to v1.4.360), `PRIVACY*.md`, `THIRDPARTY.md` | A rule, a version, a path or a decision is defined here and nowhere else |
| Derived and guidance | `AGENTS.md`, `GEMINI.md`, `.agents/skills/*/SKILL.md`, this wiki | They follow the source, cite or link it, and are corrected when they drift from it |

This page is in the second level: a reader-facing mirror for someone who arrives through the wiki. `CONTRIBUTING.md` holds the contribution rules, `GEMINI.md` and the `.agents/skills/*/SKILL.md` checklists hold the coding rules, `AGENTS.md` is the map of which rule lives where, and [`release-process`](https://github.com/hanjoongcho/aaf-easydiary/blob/develop/.agents/skills/release-process/SKILL.md) holds the release checklist this page summarises. When a wiki page and a repository document disagree, the repository document wins and the wiki page is corrected — a project rule is never recorded only on the wiki.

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

The full project rules live in the repository — `CONTRIBUTING.md` for the process, `GEMINI.md` and `.agents/skills/*/SKILL.md` for the code, `AGENTS.md` as the map — and the architecture decisions are recorded as ADRs in `docs/adr/`.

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

* **FOSS Release CI** (`foss-release-ci.yml`) builds `./gradlew assembleFossRelease -PciBuild=true` on JDK 21 for pull requests against `develop` that change a file the build reads and uploads the APK as a build artifact kept for 14 days. A pull request whose changed files all fall under the workflow's `paths-ignore` list — documentation, agent skills, store metadata and images — starts no run; use *FOSS Release CI* → *Run workflow* from Actions when one is wanted anyway. With no keystore present, `-PciBuild=true` signs with the debug key and adds `.ci.foss` to the application ID and `-ci.foss` to the version name, so the artifact installs beside a Play build of the app. It builds the `foss` flavor only: a change under `gms` or `lab`, or a ProGuard rule those flavors use, still needs a local build.
* **Deploy GitHub Pages** (`deploy-pages.yml`) publishes the repository site from `master`, rewriting the standalone `user-attachments` video URLs of `README.md` and `README_ko.md` into `<video>` tags on the way, which is what makes the preview videos play on the site.

Neither one publishes a release. That is still done by hand, and the APK `FOSS Release CI` produces is a check artifact rather than a release asset (see [Release procedure](#release-procedure)).

## Release procedure

There is no release job in CI, so a release is made by hand. The order matters: the release notes go into `develop` first, `develop` is merged into `master` next, and the tag is cut on `master` afterwards — a tag taken earlier points at source that is not the release.

The full checklist is the [`release-process`](https://github.com/hanjoongcho/aaf-easydiary/blob/develop/.agents/skills/release-process/SKILL.md) skill in the repository (written in Korean). Where a value differs, `CONTRIBUTING.md`, `app/build.gradle.kts` and the [Build Guide](Build-Guide) win over it. The steps below follow the last release, v1.4.361.202612180 (version code 361, published 2026-12-18), as the example.

### 1. Collect the changes while you develop

Each merged pull request adds one row to the pinned `[Notice] Upcoming changes in v<version>` issue — [#460](https://github.com/hanjoongcho/aaf-easydiary/issues/460) for v1.4.362. Merged only, since an open pull request may still change or never land; user-visible only, so internal refactors, CI, documentation and the dev samples stay out; one or two sentences and the link to the pull request, not the whole history. The release notes are chosen from that issue, and a change the issue does not carry does not go into the notes either.

The issue changes number with every release, so find it by title rather than by number: `gh issue list --search "Upcoming changes in:title" --state all`.

### 2. Open the release branch

```bash
git fetch origin develop
git checkout -b release/google-play/v1.4.361.202612180 origin/develop
```

The name is `release/google-play/v<versionName>`, and it is the name kept in the pull request. Older names such as `chore/release-1.4.357` or `docs/release-notes-356` are no longer used. `versionCode` and `versionName` are changed only here, never inside a feature pull request.

### 3. Write the release notes

A release's notes go into four places with the same words; a place left out means the notes reach only one of the app's release-notes screen, its "What's new" dialog, the GitHub release page or the F-Droid client.

* **The `release_<versionCode>` string, in all 13 `strings.xml` files** (the list is under [Strings and localization](#strings-and-localization)). The first line is `v<versionName> / <yyyy.MM.dd>` and the lines below it are the user-visible changes; at most seven items, picked for what a user notices; 500 characters is the hard limit — the Google Play "What's new" limit as well as what fits the app's release-notes screen — and the target is **420 characters or less** with the header included, leaving room for bullets, line breaks and language tags in the Google Play Console and a margin before F-Droid's cut-off (do not let a note creep into the 490s; the v1.4.361 notes reached en 495, fr 497 and es 494 characters and the last line had to be dropped by hand in the console). Escape an apostrophe as `\'` and a `%` in a string with no argument as `%%`, or the resource does not compile. Continue each locale's own wording from its previous `release_*` block; do not machine-translate a language you cannot check.
* **The `Release(...)` entry** at the top of `checkWhatsNewDialog()` in `EasyDiaryActivity`: `add(Release(361, R.string.release_361))`. Its id must equal `versionCode`, or the dialog never appears or appears on every launch. This one list feeds both **Settings → Application Information → Release Notes** and the "What's new" dialog.
* **`app/src/main/assets/RELEASE_en.txt`, `RELEASE_ko.txt` and `RELEASE_ja.txt`**, each with a new section at the top: a `# Changes in <versionName> (date: yyyy.MM.dd)` heading and `  * ` items that match the locale's `strings.xml` text character for character.
* **The F-Droid changelogs**, `fastlane/metadata/android/<locale>/changelogs/<versionCode>.txt` — one file per F-Droid locale, 11 in all (`en-US`, `ko-KR`, `ja-JP`, `de-DE`, `es-ES`, `fr-FR`, `hi-IN`, `it-IT`, `ru-RU`, `zh-CN`, `zh-TW`; `values`, `values-en` and `values-sat` all feed `en-US`). The file name is the literal `versionCode` with no padding, the body is that locale's `release_<versionCode>` string with the `v<versionName> / <yyyy.MM.dd>` header left out and its `\n` and `\'` escapes turned into real line breaks and `'`, at most 500 characters (the 420-character target applies here too), and it belongs to the release pull request beside the strings and assets — F-Droid reads the metadata of the newest release it knows, so a changelog committed after its tag waits for the next release. The full rules are under F-Droid "What's New" changelogs in `CONTRIBUTING.md`.

`./gradlew prepareRelease` copies the block into the other locale files and writes the three asset files for you (`syncReleaseString`, `syncNewString` and `syncReleaseNote` in that order). It depends on `compileFossDebugKotlin` and therefore needs the Android SDK and a JDK; the translations still need a look by hand, and editing the files directly is faster when only the format has to be matched. The F-Droid changelogs are not written by that task and are made by hand.

### 4. Prepare the version

In `defaultConfig` of `app/build.gradle.kts`:

```kotlin
defaultConfig {
    versionCode = 361
    versionName = "1.4.361.202612180"
}
```

Both are literals on their own lines, and they have to stay that way: F-Droid's `checkupdates` bot reads them from the tagged commit with a regular expression that matches the literal and does not follow a named val. Moving them to a `val` above stops F-Droid's automatic updates — see [F-Droid Release Tracking](F-Droid-Release-Tracking).

`versionCode` is usually already raised on `develop`, so the release branch leaves it alone; raising it again would put `Release(<versionCode>)` and the `1.4.<versionCode>` in the name out of step. What the release branch does change is the placeholder date in `versionName`: `1.4.362.202612xx0` becomes, for a release on 2026-12-18, `1.4.362.202612180`. If the preview videos were recorded again for this version, move the preview heading in `README.md` and `README_ko.md` to the new name in the same pull request — the two READMEs are kept one-to-one.

The version name is `<major>.<minor>.<versionCode>.<yyyyMMdd><sequence>` (the sequence counts releases of the same version on the same day, and is usually `0`), and it is also the tag and the APK file name, so a character out of place shows up three times. v1.4.361, the current release, is `1.4.361.202612180`: version code 361, dated 2026-12-18 in its name and published on 2026-12-18. That pair is the example used throughout this section, and a new release takes the next version code and its own date.

### 5. Open the pull request

Open the pull request against **`develop`**, not `master`:

* title `docs: add the <versionName> release notes and bump the app version`;
* a body that carries the notes themselves (Korean and English), the issues the items come from, the items kept out and why, the 13 locales, and what still needs a look on a device — whether the release-notes screen and the "What's new" dialog fit in one screen.

A pull request against `develop` gets `FOSS Release CI` automatically ([Automation](#automation)), and for a change that touches only release-note strings, the version pair and documentation that green build is all the compile check a release needs; no local Gradle run is required. What the CI build cannot tell you is whether the notes look right on a phone, which stays with the maintainer.

### 6. Merge into master

Once the release pull request is on `develop`:

```bash
gh pr create --base master --head develop \
  --title "chore(release): merge develop into master for v1.4.361.202612180" \
  --body-file pr-body.md
```

`master` is protected, so the maintainer merges this one on the web. This merge is what carries the release to the released sources — including any document change, since the released app reads `PRIVACY.md` and the FAQ under `docs/faq/` from `master` through its privacy link and its `faq_url` strings.

### 7. Tag the master head

```bash
git fetch origin master
git tag v1.4.361.202612180 origin/master
git push origin v1.4.361.202612180
```

* A lightweight tag, not an annotated one, on the `master` commit the merge produced. At this moment `master`'s head and the tag are the same commit; development carries on afterwards, so `master` moves past the tag with later work.
* The tag is what F-Droid builds from — its recipe uses `UpdateCheckMode: Tags`, so cutting the tag is what starts a release there ([F-Droid Release Tracking](F-Droid-Release-Tracking)).
* If a version-related commit lands on `master` after the tag (a version-literal fix, say), move the tag to the new head: the bot builds the source at the tag, so otherwise the old source ships. v1.4.359.202612110 was moved that way to the merge carrying the F-Droid version-literal fix.

### 8. Build the release APK

```bash
./gradlew assembleGmsProdRelease
```

with `local.properties` pointing at the release keystore (see [Build Guide — Signing](https://github.com/hanjoongcho/aaf-easydiary/blob/develop/docs/build-guide.en.md#signing)). The output is `app/build/outputs/apk/gmsProd/release/app-gmsProdRelease-<versionName>.apk`.

#### Why this one is built by hand

Three things a `gmsProdRelease` needs are git-ignored and only the maintainer holds them:

* the symbol pictures — 292 of the 297 in `gmsProd`, in `app/src/gmsProd/res/drawable/`, plus the dashboard backup icons `ic_drive` and `ic_server`. Their Flaticon licence, credited in `THIRDPARTY.md`, does not allow them to be published in the repository;
* `app/src/gmsProd/res/values/keys.xml`, the Google OAuth and Drive client ID;
* the release keystore that `local.properties` points at.

So `assembleGmsProdRelease` fails at the resource step on a fresh clone and on an Actions runner, and there is no workflow that publishes to Google Play or to GitHub Releases. What each flavor ships, and how to supply the artwork, is the repository's [Build Guide — Symbol and icon scope](https://github.com/hanjoongcho/aaf-easydiary/blob/develop/docs/build-guide.en.md#symbol-and-icon-scope) and [— Signing](https://github.com/hanjoongcho/aaf-easydiary/blob/develop/docs/build-guide.en.md#signing); the release checklist states the same conclusion in its [§6.3.1](https://github.com/hanjoongcho/aaf-easydiary/blob/develop/.agents/skills/release-process/SKILL.md#631-왜-배포본은-로컬-빌드인가--actions-자동화ci-apk를-쓰지-않는-이유).

**The APK `FOSS Release CI` builds is not a release asset and does not replace this build.** It is built with `-PciBuild=true`, which gives it the application ID `me.blog.korn123.easydiary.ci.foss`, the version name `<versionName>-ci.foss`, and AGP's default debug key — that is what lets it install beside a Play build while a pull request is checked ([Build Guide — Continuous integration](https://github.com/hanjoongcho/aaf-easydiary/blob/develop/docs/build-guide.en.md#continuous-integration)). It is also the `foss` flavor, which has no Drive backup, no calendar sync and nineteen symbols (weather 15, tasks 4) rather than 297, so it is not the app the release page hands out. The `foss` release is built and signed by F-Droid from the tag, not uploaded from here.

### 9. Publish the GitHub Release

```bash
gh release create v1.4.361.202612180 \
  app/build/outputs/apk/gmsProd/release/app-gmsProdRelease-1.4.361.202612180.apk \
  --title "Changes in 1.4.361.202612180 (date: 2026.12.18)" \
  --notes-file notes-en.md \
  --latest
```

* **One asset**, the `gmsProdRelease` APK.
* **The title is `Changes in <versionName> (date: yyyy.MM.dd)`**, the form every published release uses.
* **The body is the English items as a `* ` list**, the same items as `RELEASE_en.txt` without that file's heading block.
* **`--latest`**, not a draft and not a prerelease: Obtainium's default configuration follows the release marked *Latest*, so the APK has to be attached there and that release has to be the latest one. An APK on Google Play alone is not enough.

### 10. F-Droid

F-Droid builds the `foss` flavor on its own, from the tagged source, with its own signing key, on its own schedule. Nothing is uploaded for it, but two things make its life easier: the tag must point at a commit that builds with the FOSS source set, and the `// gms` dependency block in `app/build.gradle.kts` must keep the shape the F-Droid recipe expects. To follow a release through F-Droid afterwards — the bot's merge request, the recipe, the store page and the reproducibility report — use [F-Droid Release Tracking](F-Droid-Release-Tracking).

### 11. After the release

* **Close the notice issue and open the next one**, pinned again. Do this once the GitHub Release exists, not when the tag is cut: until F-Droid has built the release a user cannot have it, and a closed issue would file it as last release's news. While v1.4.358 was being prepared the issue was [#326](https://github.com/hanjoongcho/aaf-easydiary/issues/326), v1.4.359 used [#346](https://github.com/hanjoongcho/aaf-easydiary/issues/346), v1.4.360 used [#394](https://github.com/hanjoongcho/aaf-easydiary/issues/394), v1.4.361 used [#423](https://github.com/hanjoongcho/aaf-easydiary/issues/423), and the next release has [#460](https://github.com/hanjoongcho/aaf-easydiary/issues/460).
* **Raise the placeholders on `develop`** — `versionCode` to the next number and `versionName` to a name that keeps the month and the day open, so the next change does not reuse the released version (`versionCode = 362`, `versionName = "1.4.362.2026MMxx0"`).
* **Mirror what a wiki page summarises.** The wiki follows this repository, not the other way round: when a release changes something a page states, change the page afterwards, and when a rule changes, change it in the repository first and here second.

## Questions

Open an [issue](https://github.com/hanjoongcho/aaf-easydiary/issues/new) or email hanjoongcho@gmail.com. Contributions of documentation and translation are as welcome as code.

---

**[한국어로 보기 →](기여-및-릴리스-규칙)**
