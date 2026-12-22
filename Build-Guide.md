# Build Guide

**English** · [한국어](빌드-가이드)

The build guide is kept in the repository, next to the sources it describes: **[docs/build-guide.en.md](https://github.com/hanjoongcho/aaf-easydiary/blob/develop/docs/build-guide.en.md)**. It is written on `develop` and reaches [`master`](https://github.com/hanjoongcho/aaf-easydiary/blob/master/docs/build-guide.en.md) with each release.

In short: the `foss` and `gmsDev` flavors build with nothing but Android Studio (`./gradlew assembleFossRelease`, `./gradlew assembleGmsDevDebug`) and share fifteen license-free 2D flat vector weather symbols from `app/src/weatherCommon/res`. `gmsProd` and `lab` also need an OAuth client ID in `keys.xml`, the ten Flaticon weather icons and the symbol pictures that are not in the repository. The repository file holds the requirements, the per-flavor icon lists, signing, the build and test commands, the Room schema workflow and troubleshooting.

**[한국어로 보기 →](빌드-가이드)**
