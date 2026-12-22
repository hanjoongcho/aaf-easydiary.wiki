# Easy Diary 위키

[English](Home) · **한국어**

Easy Diary는 일기를 내 기기에만 두는 안드로이드 다이어리 앱입니다. 계정도, 가입도, 광고도, 이용료도 없습니다. 2017년부터 [Bulbasaur(@hanjoongcho)](https://github.com/hanjoongcho)가 직접 개발·운영하고 있으며 GPL-3.0 라이선스로 공개되어 있습니다.

| | |
| --- | --- |
| 패키지 | `me.blog.korn123.easydiary` |
| 최소 안드로이드 | 8.0 (API 26) |
| 지원 언어 | 12개 — 독일어, 영어, 스페인어, 프랑스어, 힌디어, 이탈리아어, 일본어, 한국어, 러시아어, 산탈어, 중국어(간체), 중국어(번체) |
| 라이선스 | GPL-3.0 |
| 가격 | 무료, 인앱 결제 없음 |

## 내려받기

* **Google Play** — 스토어에서 Easy Diary를 검색하거나 [플레이 스토어 페이지](https://play.google.com/store/apps/details?id=me.blog.korn123.easydiary)를 엽니다.
* **GitHub Releases** — 플레이 스토어와 같은 앱 빌드를 APK로 직접 설치할 수 있습니다. [Obtainium](https://github.com/ImranR98/Obtainium)으로 자동 업데이트를 받을 때 쓰는 경로이기도 합니다.
* **F-Droid** — [F-Droid 페이지](https://f-droid.org/en/packages/me.blog.korn123.easydiary)에서 구글 라이브러리를 뺀 빌드를 받습니다.

## 여기서 시작하세요

| 하고 싶은 일 | 읽을 문서 |
| --- | --- |
| 일기를 백업하고 새 폰으로 옮기기 | [백업 및 복원](백업-및-복원) |
| 앱 잠금과 일기 암호화 PIN 이해하기 | [보안 및 잠금](보안-및-잠금) |
| 심벌과 태그 쓰기, 대시보드·통계에서 보기 | [일기 심벌 및 태그](일기-심벌-및-태그) |
| 설정 화면 전체와 각 페이지 알기 | [설정](설정) |
| 테마·캘린더·목록 표시 등 기본 설정 바꾸기 | [기본 설정](기본-설정) |
| 폰트·글자 크기·줄간격 바꾸기 | [폰트 설정](폰트-설정) |
| 스케줄 설정과 앱이 요청하는 권한 알기 | [스케줄 및 권한](스케줄-및-권한) |
| 빠르게 답 찾기 | [자주 묻는 질문](자주-묻는-질문) |
| 직접 빌드하기 | [빌드 가이드](빌드-가이드) |
| 데이터 저장 구조 이해하기 | [아키텍처 및 저장소](아키텍처-및-저장소) |
| 풀 리퀘스트 보내기, 릴리스 만들기 | [기여 및 릴리스 규칙](기여-및-릴리스-규칙) |

## Google Play 빌드와 FOSS 빌드

같은 소스로 두 가지 빌드를 만듭니다. 일기 기능은 모두 같고, 구글 서비스가 들어 있느냐만 다릅니다.

| | Google Play / GitHub (GMS) | F-Droid (FOSS) |
| --- | --- | --- |
| 패키지 이름 | `me.blog.korn123.easydiary` | `me.blog.korn123.easydiary` |
| Google Play 서비스 | 포함 | 미포함 |
| 구글드라이브 백업(데이터베이스) | 지원 | 미지원 |
| 구글드라이브 백업(첨부 사진) | 지원 | 미지원 |
| 구글 캘린더 → 일기 스케줄 | 지원 | 미지원 |
| 구글 로그인 | 지원 | 없음 |
| 심벌 | 날씨·감정·일상·할일·음식·여가·풍경·기호·깃발 9종(약 300개) | 날씨·할일만 |
| 날씨 아이콘 | Flaticon "weather-set-2" 벡터 아이콘 10개(날씨 그림은 모두 15개) | `gmsDev` 빌드와 공유하는 2D 플랫 벡터 날씨 심벌 15종 |
| 업데이트 경로 | Google Play, 또는 GitHub Releases/Obtainium의 APK | F-Droid |
| 서명 키 | 개발자 릴리스 키 | F-Droid 자체 키 |

꼭 알아 둘 두 가지:

* **F-Droid 빌드와 Play/GitHub 빌드를 덮어씌워 바꿀 수 없습니다.** 서명 키가 달라 안드로이드가 업데이트를 거부합니다. 먼저 백업하고, 기존 앱을 삭제한 뒤 다른 빌드를 설치하고 복원하세요.
* **새 기능은 GMS 빌드에 먼저 들어갑니다.** FOSS 빌드는 구글 관련 화면을 걷어내고 F-Droid 빌드를 통과해야 해서 한 릴리스 정도 늦을 수 있습니다.

## 릴리스

* 최신 릴리스: [v1.4.361.202612180](https://github.com/hanjoongcho/aaf-easydiary/releases/tag/v1.4.361.202612180) (2026-12-18)
* 다음 릴리스 소식: [이슈 #460 — Upcoming changes in v1.4.362](https://github.com/hanjoongcho/aaf-easydiary/issues/460)
* 전체 릴리스: [github.com/hanjoongcho/aaf-easydiary/releases](https://github.com/hanjoongcho/aaf-easydiary/releases)
* 앱 안의 릴리스 노트: **설정 → 애플리케이션 정보 → 릴리즈 노트**

### 이 위키가 앱을 따라가는 방식

이 위키는 최신 정식 릴리스인 **v1.4.361.202612180**의 앱을 설명하며, 모든 문서를 코드와 대조해 확인했습니다. 이미 배포된 것은 그 릴리스 태그와, 다음 릴리스로 머지된 것은 `develop`과 맞춰 봅니다. 다음 릴리스로 머지된 기능은 어느 버전에 들어오는지 적어 이 위키에 설명하고(검색할 수 있는 **태그 전체** 대화상자와 카드 한 장씩 넘기는 대시보드 줄은 **v1.4.360**, 첫 실행 때 1회 요청하는 알림 권한은 **v1.4.361**, 다중 태그 OR 필터와 전후 3개월 구글 캘린더 동기화는 **v1.4.362**에 그렇게 들어 있습니다), 아직 리뷰 중인 작업은 저장소 상단에 고정된 [다음 릴리스 공지 이슈](https://github.com/hanjoongcho/aaf-easydiary/issues/460)에 무엇이 오는지 정리합니다.

어느 릴리스에서 생긴 기능인지가 중요할 때는 문서에 그 버전을 적어 두므로, 이전 버전을 쓰는 사람도 자기 앱에 무엇이 있는지 알 수 있습니다.

## 문의

* 버그·기능 요청: [이슈 등록](https://github.com/hanjoongcho/aaf-easydiary/issues/new)
* 이메일: hanjoongcho@gmail.com
* 개인정보 처리방침: [PRIVACY_ko.md](https://github.com/hanjoongcho/aaf-easydiary/blob/master/PRIVACY_ko.md) · [English](https://github.com/hanjoongcho/aaf-easydiary/blob/master/PRIVACY.md)

---

**[View this page in English →](Home)**
