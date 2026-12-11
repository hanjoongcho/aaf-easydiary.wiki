# F-Droid Release Tracking

**English** · [한국어](F-Droid-배포-확인)

Easy Diary is on F-Droid as `me.blog.korn123.easydiary`, but F-Droid neither takes an upload from us nor builds on our schedule. Its build server picks up a tagged commit, builds the `foss` flavor, signs it with F-Droid's own key, and publishes it when the build is done. Between our tag and the store listing there are four handoffs, and any of them can stall. This page is the checklist for following one release through them, and the two rules the source has to keep so the handoffs keep happening by themselves.

## The four places to look

They are in order: a release moves from the first to the fourth.

| # | What it shows | Where |
| --- | --- | --- |
| 1 | Whether F-Droid's `checkupdates` bot has seen the new tag and opened a merge request against `fdroiddata` | [`fdroiddata` merge requests matching `me.blog.korn123.easydiary`](https://gitlab.com/fdroid/fdroiddata/-/merge_requests?scope=all&search=me.blog.korn123.easydiary) |
| 2 | What our recipe says — `CurrentVersion`, `CurrentVersionCode`, the `Builds` list and its `prebuild` steps | [`metadata/me.blog.korn123.easydiary.yml`](https://gitlab.com/fdroid/fdroiddata/-/blob/master/metadata/me.blog.korn123.easydiary.yml) |
| 3 | Which version the F-Droid client offers, and when it was added | [f-droid.org/packages/me.blog.korn123.easydiary](https://f-droid.org/packages/me.blog.korn123.easydiary/) |
| 4 | Whether F-Droid could rebuild the published APK byte for byte | [verification.f-droid.org/packages/me.blog.korn123.easydiary](https://verification.f-droid.org/packages/me.blog.korn123.easydiary/) |

### 1. The merge request

The bot opens one titled `bot: Update Easy Diary to <versionCode>`; for v1.4.355 that was [!57341](https://gitlab.com/fdroid/fdroiddata/-/merge_requests/57341), opened on 2026-11-14. There is nothing to push from this repository and nothing to upload — the request is the whole handover. If a week has passed since a release tag and no request has appeared, read the first rule under [What keeps it running](#what-keeps-it-running); that is where the line usually stops.

### 2. The recipe

`CurrentVersion` and `CurrentVersionCode` are the last version the bot could read and accept. The last entry under `Builds:` is what F-Droid builds: it pins a `commit:` (one of our tags), `subdir: app`, `gradle: - foss`, and the `prebuild` commands applied to the source before the build. A recipe that still names an older version code is normal while a newer request is open or unmerged.

### 3. The store page

The page shows the version F-Droid currently ships — `Version 1.4.355.202611140 (355)` with the date under **Added on** — and the same version the client offers. The gap between that date and the tag is how long the release took to arrive: the v1.4.355 tag was cut on 2026-11-14, the bot's request was opened the same day, and the page listed it on 2026-11-17, three days later. Treat a few days as the usual lag and a fortnight as slow, not broken.

### 4. Reproducibility

The verification server rebuilds published APKs on its own schedule and lists a row per version code with ✔️ and a raw report. A ✔️ means the published APK matches a rebuild from the tagged source; a failure means the build was not reproducible, **not** that the app is broken. This check does not hold up publication — v1.4.355 was verified on 2026-11-29, twelve days after it was already in the store.

## What keeps it running

### 1. `versionCode` and `versionName` have to be literals at the tag

The recipe uses `UpdateCheckMode: Tags` with `AutoUpdateMode: Version`. For `Tags`, `fdroidserver` reads the build file in each tagged revision and takes the highest version code it finds there, and with `Version` it adds a `Builds` entry pointing at that tag. The reading is a regular expression over the line itself, so both values must be written as literals directly in `defaultConfig`:

```kotlin
defaultConfig {
    versionCode = 359
    versionName = "1.4.359.202612110"
}
```

A value assigned through a named val — `val appVersionCode = 359` at the top of the file and `versionCode = appVersionCode` here — does not match. The bot then finds no version, opens no merge request, and the recipe quietly stays on the last version it could read.

That is exactly what happened between v1.4.356 and v1.4.358. From v1.4.356 (tagged 2026-11-25) the two values were moved out of `defaultConfig` into top-level vals, no request was produced, and the recipe was still on 355 on 2026-12-11. Commit `4e044fc3b` (PR [#385](https://github.com/hanjoongcho/aaf-easydiary/pull/385) / [#386](https://github.com/hanjoongcho/aaf-easydiary/pull/386), 2026-12-11) put the literals back and left a comment on the two lines saying why they have to stay that way.

Because the bot reads the file **at the tag** and not on `develop`, the fix only counts for tags that point to a commit containing it. `v1.4.359.202612110` was moved to the `master` commit (`82915712d`) that includes this fix.

### 2. The `// gms` block has to keep its shape

F-Droid cannot ship Google libraries, so the recipe removes them from the build file before building:

```yaml
prebuild:
  - sed -i -e '/maven.pkg.jetbrains.space/d' ../settings.gradle.kts
  - sed -i -e '/\/\/ gms/,+16d' build.gradle.kts
```

The second command deletes the `// gms (for gmsProd, gmsDev, lab)` line and the 16 lines after it. Today that is 17 lines: the block itself — the comment, the list of eight Google artifacts applied to `gmsProd`, `gmsDev` and `lab`, and its closing brace — then the blank line after it and the `// google components common` comment that opens the next section. The count is by line, not by structure. Add or remove one dependency inside the block and the deletion stops short or runs further into the next section, so the count has to be changed together with the dependency.

That number lives in F-Droid's metadata, not in this repository. Changing it means a merge request to `fdroiddata`, opened by hand and reviewed there, at the same time as the change here. The `// gms` marker line has to keep starting with `// gms` as well: that is the text the `sed` matches.

The first command drops the `maven.pkg.jetbrains.space` repository from `settings.gradle.kts`. The project no longer declares that repository, so the command matches nothing and does nothing; it is harmless and is left in place.

### Switching builds

F-Droid signs the APK with its own key, so the F-Droid build and the Play/GitHub build cannot update each other in place — the same caveat as in [Home](Home#google-play-build-vs-foss-build), and the reason the FOSS build is usually a release behind.

## When nothing happens

* **No merge request after a tag.** Look at `app/build.gradle.kts` in that tag (`git show v1.4.359.202612110:app/build.gradle.kts`) and check that `versionCode` and `versionName` are literals on their own lines. This is the first thing to rule out, because it fails silently.
* **A request is open but not merged.** F-Droid maintainers review and merge it; nothing here can move it. A review comment is the only lever.
* **Merged, but the store page has not moved.** The build server may still be running, or the build may have failed; the merge request's pipeline and the recipe's `Builds` entry say which version was actually built.

---

**[한국어로 보기 →](F-Droid-배포-확인)**
