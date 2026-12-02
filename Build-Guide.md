# Build Guide

**English** · [한국어](빌드-가이드)

This page takes you from a fresh clone to an installable APK. The FOSS build needs nothing but Android Studio; the Google Play (GMS) build needs a few files that are not in the repository, because they carry the developer's OAuth client ID and weather artwork.

## Requirements

| | |
| --- | --- |
| Android Studio | Current stable, with the Android SDK for **API 37** |
| JDK | **18** (`sourceCompatibility`/`targetCompatibility` and `jvmTarget` are 18) |
| Gradle | The wrapper in the repository (Gradle 9.6) |
| Android Gradle Plugin | 9.4.1 (declared in `gradle/libs.versions.toml`) |
| Kotlin / KSP / Hilt | Kotlin 2.4.21, KSP 2.3.6, Hilt 2.60.1 |
| `minSdk` / `targetSdk` | 26 (Android 8.0) / 37 |

Open the project root (`aaf-easydiary/`) in Android Studio and let it sync. `compileSdk` and `targetSdk` both come from `appCompileSdk = 37` in `app/build.gradle.kts`.

## Build variants

Four product flavors are defined in `app/build.gradle.kts`; the flavor dimension is `mode`:

| Flavor | Google libraries | Purpose |
| --- | --- | --- |
| `gmsProd` | Yes | What is published to Google Play and GitHub Releases |
| `gmsDev` | Yes | The same code with a development setup |
| `foss` | No | What F-Droid builds; no Google Drive, no calendar sync, fewer symbols |
| `lab` | Yes | A scratch flavor for experiments; not published |

Each flavor has `debug` and `release` build types, so the variants are `gmsProdRelease`, `fossRelease`, and so on. Release builds enable R8 (`isMinifyEnabled`) and resource shrinking, and are named `app-<variant>-<versionName>.apk`. The version lives in `appVersionCode` and `appVersionName` at the top of `app/build.gradle.kts`.

## Signing

Both build types use one signing config that reads two properties from `local.properties` in the project root (the file is git-ignored, so create it):

```properties
storeFile=/absolute/path/to/your-signing-key.jks
storePassword=your-keystore-password
```

The key alias is fixed to `android` and the key password is read from the same `storePassword` value, so a keystore made with the Android Studio wizard's defaults works as is. If you do not have a key, generate one per [the Android documentation](https://developer.android.com/studio/publish/app-signing#generate-key). Without `local.properties` the build still compiles but the release APK is signed with a placeholder named `dummy.jks`, which Android will not install as an update.

## Building the FOSS flavor

Nothing else is needed:

```bash
./gradlew assembleFossRelease
```

The APK lands in `app/build/outputs/apk/foss/release/`. On Windows use `gradlew.bat`.

Things to expect in this flavor:

* Google Drive backup and the Google Calendar schedule are absent, and a schedule of either type arriving from a restored backup is switched off with a notification.
* The symbol picker has only the weather and tasks categories, because the emoji symbol arrays live in the `gmsProd` resources.
* The scheduled-work notification strings and screens that depend on Google libraries are the same; only the Google-backed paths are missing.

## Building the GMS flavor

The GMS flavors need three things that are not in the repository.

### 1. An OAuth client ID

```xml
<!-- app/src/gmsProd/res/values/keys.xml -->
<resources>
    <string name="oauth_request_id_token">YOUR_CLIENT_ID.apps.googleusercontent.com</string>
</resources>
```

This file is git-ignored (`app/src/gmsProd/res/values/keys.xml`). Create the OAuth 2.0 client in the [Google Cloud console](https://console.cloud.google.com/), enable the **Google Drive API**, and register the package name and your signing certificate's SHA-1 as an Android client.

### 2. Weather icons

The GMS build draws weather from ten vector icons that come from the Flaticon pack ["weather-set-2"](https://www.flaticon.com/packs/weather-set-2). Download the pack, then in Android Studio choose **File → New → Vector Asset** for each SVG, set the resource directory to `gmsProd`, and name them as follows:

| SVG | Resource |
| --- | --- |
| `clouds-and-sun.svg` | `ic_clouds_and_sun.xml` |
| `umbrella-1.svg` | `ic_umbrella_1.xml` |
| `sunny.svg` | `ic_sunny.xml` |
| `stars-2.svg` | `ic_stars_2.xml` |
| `snowing.svg` | `ic_snowing.xml` |
| `raindrops.svg` | `ic_raindrops.xml` |
| `rainbow.svg` | `ic_rainbow.xml` |
| `night-rain.svg` | `ic_night_rain.xml` |
| `moon-9.svg` | `ic_moon_9.xml` |
| `bolt.svg` | `ic_bolt.xml` |

These drawables are git-ignored as well (`app/src/gmsProd/res/drawable/ic_*`), which is why a fresh clone of `develop` cannot produce a GMS release without them.

### 3. Build it

```bash
./gradlew assembleGmsProdRelease
```

The APK lands in `app/build/outputs/apk/gmsProd/release/`. In Android Studio, pick the variant in **Build → Select Build Variant** and run.

## Tests

Unit tests live in `app/src/test`:

```bash
./gradlew test
```

They cover the logic that is worth pinning down without a device: tag name rules and tag share arithmetic, streak calculation, the time-zone handling of all-day entries, clickable links, the draft auto-save, the Jasypt encryption helpers, the ZIP helpers (archive classification and the Keystore envelope for scheduled backup passwords), and a check that no string is missing from any locale. Instrumented tests in `app/src/androidTest` need a device or emulator.

## The Room schema

Room exports its schema to `app/schemas/me.blog.korn123.easydiary.data.local.AppDatabase/` (`ksp { arg("room.schemaLocation", …) }`). `1.json` … `9.json` are committed; the database is at version 9.

When you change an entity:

1. edit the entity,
2. build, so KSP writes the new `N.json`,
3. write the migration in `data/local/Migrations.kt`,
4. register it with `addMigrations(...)` in `DatabaseModule`,
5. commit the entity, the new schema JSON and the migration together.

The committed schema files are what a reviewer compares between versions, so a missing JSON is a missing record of the change.

## Troubleshooting

| Symptom | Cause |
| --- | --- |
| `keys.xml` / `ic_sunny.xml` unresolved in a GMS build | The two git-ignored GMS resources are missing — see above |
| Release APK will not install over the published app | Different signing key (yours), or a FOSS build over a Play build |
| `Unsupported class file major version` | Wrong JDK; the project needs 18 |
| Google sign-in fails at runtime | The OAuth client's package name or SHA-1 does not match the certificate you built with |
| Room schema error after an entity change | The migration or the exported schema is missing for the new version |

---

**[한국어로 보기 →](빌드-가이드)**
