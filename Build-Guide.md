# Build Guide

**English** · [한국어](빌드-가이드)

The build guide is kept in the repository, next to the sources it describes: **[docs/build-guide.en.md](https://github.com/hanjoongcho/aaf-easydiary/blob/develop/docs/build-guide.en.md)**. It is written on `develop` and reaches [`master`](https://github.com/hanjoongcho/aaf-easydiary/blob/master/docs/build-guide.en.md) with each release.

In short: the `foss` flavor builds with nothing but Android Studio (`./gradlew assembleFossRelease`), while the Google flavors (`gmsDev`, `gmsProd`) need an OAuth client ID in `keys.xml` and the ten Flaticon weather icons, and `gmsProd`, the build published on Google Play, also needs the symbol pictures that are not in the repository. The repository file holds the requirements, the per-flavor icon lists, signing, the build and test commands, the Room schema workflow and troubleshooting.

**[한국어로 보기 →](빌드-가이드)**
