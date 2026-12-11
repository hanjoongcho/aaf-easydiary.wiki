# F-Droid 배포 확인

[English](F-Droid-Release-Tracking) · **한국어**

Easy Diary는 F-Droid에 `me.blog.korn123.easydiary`로 올라가 있지만, F-Droid는 우리에게서 업로드를 받지도 않고 우리 일정에 맞춰 빌드하지도 않습니다. F-Droid 빌드 서버가 태그된 커밋을 집어 `foss` 플레이버를 빌드하고, F-Droid 자기 키로 서명한 뒤, 빌드가 끝나면 게시합니다. 우리가 태그를 다는 시점과 스토어에 뜨는 시점 사이에는 네 번의 인계가 있고, 그중 어디서든 멈출 수 있습니다. 이 문서는 그 네 곳을 차례로 따라가며 한 릴리스를 확인하는 목록이고, 인계가 스스로 되풀이되도록 소스가 지켜야 할 두 가지 규칙입니다.

## 확인할 네 곳

순서가 있습니다. 릴리스는 첫 번째에서 네 번째로 넘어갑니다.

| # | 보여 주는 것 | 주소 |
| --- | --- | --- |
| 1 | F-Droid의 `checkupdates` 봇이 새 태그를 보고 `fdroiddata`에 머지 리퀘스트를 열었는지 | [`me.blog.korn123.easydiary` 머지 리퀘스트](https://gitlab.com/fdroid/fdroiddata/-/merge_requests?scope=all&search=me.blog.korn123.easydiary) |
| 2 | 레시피가 말하는 것 — `CurrentVersion`, `CurrentVersionCode`, `Builds` 목록과 그 `prebuild` 단계 | [`metadata/me.blog.korn123.easydiary.yml`](https://gitlab.com/fdroid/fdroiddata/-/blob/master/metadata/me.blog.korn123.easydiary.yml) |
| 3 | F-Droid 클라이언트가 실제로 내려주는 버전과 게시 날짜 | [f-droid.org/packages/me.blog.korn123.easydiary](https://f-droid.org/packages/me.blog.korn123.easydiary/) |
| 4 | F-Droid가 게시된 APK를 바이트 단위로 다시 빌드할 수 있었는지 | [verification.f-droid.org/packages/me.blog.korn123.easydiary](https://verification.f-droid.org/packages/me.blog.korn123.easydiary/) |

### 1. 머지 리퀘스트

봇이 `bot: Update Easy Diary to <versionCode>` 제목으로 하나를 엽니다. v1.4.355는 [!57341](https://gitlab.com/fdroid/fdroiddata/-/merge_requests/57341)이고 2026-11-14에 열렸습니다. 이 저장소에서 밀어 넣을 것도, 올릴 것도 없습니다. 이 리퀘스트가 인계의 전부입니다. 릴리스 태그를 단 뒤 일주일이 지나도 리퀘스트가 보이지 않으면 [자동 감지를 유지하는 조건](#자동-감지를-유지하는-조건)의 첫 번째 규칙을 보세요. 보통 그곳에서 멈춥니다.

### 2. 레시피

`CurrentVersion`과 `CurrentVersionCode`는 봇이 마지막으로 읽어 들인 버전입니다. `Builds:`의 마지막 항목이 F-Droid가 빌드하는 대상이고, 거기에 `commit:`(우리 태그), `subdir: app`, `gradle: - foss`, 그리고 빌드 전에 소스에 적용하는 `prebuild` 명령이 함께 적혀 있습니다. 더 새 리퀘스트가 열려 있거나 머지되지 않은 동안 레시피가 옛 버전을 가리키는 것은 정상입니다.

### 3. 스토어 페이지

F-Droid가 지금 내려주는 버전이 보입니다. 2026-12-11 기준으로 `Version 1.4.355.202611140 (355)`이고, **Added on** 아래에 날짜가 있습니다. 클라이언트가 내려주는 버전도 같습니다. 그 날짜와 태그 사이가 릴리스가 도착하기까지 걸린 시간입니다. v1.4.355는 2026-11-14에 태그를 달았고, 봇의 리퀘스트가 같은 날 열렸고, 페이지에는 2026-11-17에 올라왔습니다. 사흘입니다. 며칠은 평소 걸리는 시간으로, 보름은 느린 것으로 보면 되고, 고장은 아닙니다.

### 4. 재현 빌드

재현 빌드 검증 서버는 게시된 APK를 자체 일정으로 다시 빌드하고, 버전 코드마다 한 줄씩 ✔️와 원본 리포트를 남깁니다. ✔️는 게시된 APK가 태그된 소스에서 다시 빌드한 결과와 같다는 뜻이고, 실패는 빌드가 재현되지 않았다는 뜻이지 **앱이 망가졌다는 뜻이 아닙니다**. 이 검증은 게시를 붙잡지 않습니다. v1.4.355는 이미 스토어에 있던 2026-11-29에 검증되었습니다.

## 자동 감지를 유지하는 조건

### 1. `versionCode`와 `versionName`은 태그에서 리터럴이어야 합니다

레시피는 `UpdateCheckMode: Tags`와 `AutoUpdateMode: Version`을 씁니다. `Tags` 모드에서 `fdroidserver`는 태그된 리비전마다 빌드 파일을 읽어 그 안에서 가장 큰 버전 코드를 고르고, `Version` 모드에서 그 태그를 가리키는 `Builds` 항목을 추가합니다. 이때 읽는 방식이 정규식이라, 두 값은 `defaultConfig`에 리터럴로 직접 적혀 있어야 합니다.

```kotlin
defaultConfig {
    versionCode = 359
    versionName = "1.4.359.202612110"
}
```

파일 위쪽에 `val appVersionCode = 359`를 두고 여기서 `versionCode = appVersionCode`라고 쓰는 방식은 걸리지 않습니다. 그때 봇은 버전을 찾지 못하고, 머지 리퀘스트를 열지 않으며, 레시피는 마지막으로 읽을 수 있었던 버전에 조용히 머물러 있습니다.

v1.4.356부터 v1.4.358까지가 정확히 그랬습니다. v1.4.356(2026-11-25 태그)에서 두 값이 `defaultConfig` 밖 최상위 val로 옮겨지면서 리퀘스트가 만들어지지 않았고, 2026-12-11에도 레시피는 355에 머물러 있었습니다. 커밋 `4e044fc3b`(PR [#385](https://github.com/hanjoongcho/aaf-easydiary/pull/385)·[#386](https://github.com/hanjoongcho/aaf-easydiary/pull/386), 2026-12-11)가 리터럴을 되돌렸고, 그 두 줄에 왜 리터럴이어야 하는지 주석을 남겼습니다.

봇은 `develop`이 아니라 **태그에 있는 그 파일**을 읽으므로, 수정은 그 수정을 담은 태그부터 효력이 있습니다. `v1.4.359.202612110` 태그는 수정 커밋이 포함된 `master`(`82915712d`)로 재지정해 두었습니다.

### 2. `// gms` 블록은 모양을 유지해야 합니다

F-Droid는 구글 라이브러리를 실을 수 없어서, 빌드 전에 빌드 파일에서 지웁니다.

```yaml
prebuild:
  - sed -i -e '/maven.pkg.jetbrains.space/d' ../settings.gradle.kts
  - sed -i -e '/\/\/ gms/,+16d' build.gradle.kts
```

두 번째 명령이 `// gms (for gmsProd, gmsDev, lab)` 줄과 그 뒤 16줄을 지웁니다. 지금은 모두 17줄입니다. 블록 자체 — 주석, `gmsProd`·`gmsDev`·`lab`에 적용하는 구글 아티팩트 여덟 개 목록, 닫는 중괄호 — 와 그 뒤 빈 줄, 다음 절을 여는 `// google components common` 주석까지입니다. 세는 단위가 구조가 아니라 줄 수입니다. 블록 안에서 의존성을 하나 더하거나 빼면 삭제가 모자라거나 다음 절까지 더 먹습니다. 그래서 그 숫자는 의존성 변경과 함께 고쳐야 합니다.

그 숫자는 이 저장소가 아니라 F-Droid 메타데이터에 있습니다. 고치려면 `fdroiddata`에 손으로 머지 리퀘스트를 열어 리뷰를 받아야 하고, 이쪽 변경과 같은 시점에 해야 합니다. `// gms` 표시 줄도 `// gms`로 시작해야 합니다. `sed`가 찾는 문자열이기 때문입니다.

첫 번째 명령은 `settings.gradle.kts`에서 `maven.pkg.jetbrains.space` 저장소를 지웁니다. 프로젝트가 이제 그 저장소를 선언하지 않으므로 명령은 아무것도 찾지 못하고 아무 일도 하지 않습니다. 해가 없어 그대로 두었습니다.

### 빌드 사이의 이동

F-Droid는 자기 키로 APK에 서명하므로 F-Droid 빌드와 Play/GitHub 빌드는 서로를 덮어 갱신하지 못합니다. [홈](Home-(한국어)#google-play-빌드와-foss-빌드)에 적은 것과 같은 이유이고, FOSS 빌드가 보통 한 릴리스 뒤처지는 까닭이기도 합니다.

## 아무 일도 일어나지 않을 때

* **태그 뒤에 머지 리퀘스트가 없다.** 그 태그의 `app/build.gradle.kts`(`git show v1.4.359.202612110:app/build.gradle.kts`)를 열어 `versionCode`와 `versionName`이 각각 자기 줄에 리터럴로 있는지 봅니다. 조용히 실패하는 자리라 가장 먼저 배제해야 합니다.
* **리퀘스트는 열렸는데 머지되지 않았다.** F-Droid 메인테이너가 리뷰하고 머지합니다. 이쪽에서 밀 수 있는 것은 없고, 리뷰 코멘트가 유일한 수단입니다.
* **머지됐는데 스토어 페이지가 그대로다.** 빌드 서버가 아직 도는 중이거나 빌드가 실패했을 수 있습니다. 리퀘스트의 파이프라인과 레시피의 `Builds` 항목이 실제로 어느 버전이 빌드되었는지 말해 줍니다.

---

**[View this page in English →](F-Droid-Release-Tracking)**
