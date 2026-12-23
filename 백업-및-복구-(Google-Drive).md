# 백업 및 복구 (Google Drive & Calendar)

[English](Backup-and-Restore-GMS) · **한국어**

이 페이지는 열람용 미러입니다. 정본(SSOT)은 저장소의 **[docs/manual/settings/backup-and-restore-gms.ko.md](https://github.com/hanjoongcho/aaf-easydiary/blob/master/docs/manual/settings/backup-and-restore-gms.ko.md)**이며, 내용은 그 파일에서 먼저 고칩니다.

**설정 → 백업 및 복구 (Google Drive & Calendar)**는 [설정](설정)의 네 번째 페이지이며 Google Play / GitHub 빌드(GMS)에만 있습니다. F-Droid 빌드(FOSS)에는 구글 라이브러리가 없어 [백업 및 복구 (디바이스 저장소)](백업-및-복구-(디바이스-저장소)) 페이지뿐입니다.

| 카드 | 하는 일 |
| --- | --- |
| **구글계정 연결** → **구글드라이브 연동계정 정보** | 구글드라이브 백업과 캘린더 동기화를 위해 한 번 로그인합니다. 로그인하면 연동된 계정을 보여 줍니다 |
| **구글 연동계정 초기화** | Easy Diary가 가진 구글 토큰을 지웁니다 |
| **다이어리 백업하기** | 첨부사진을 제외한 데이터베이스 ZIP을 구글드라이브에 올립니다. 선택적 AES-256 비밀번호 |
| **다이어리 복구하기** | 구글드라이브의 데이터베이스 ZIP을 내려받아 복구합니다 — **현재 데이터를 교체** |
| **다이어리 첨부사진 백업하기** / **다이어리 첨부사진 복구하기** | `Photos/`와 `CustomSymbols/`를 별도 베타 작업으로 백업·복구합니다(포그라운드 서비스, 진행률 알림) |
| **구글캘린더 동기화** | 구글캘린더 일정으로 일기를 만듭니다. 기간은 오늘 전후 3개월(v1.4.362부터, 그전에는 앞뒤 30일)이며 이미 동기화한 일정은 다시 만들지 않습니다 |

* **다이어리 백업 (구글드라이브)**과 **구글 캘린더 일정 동기화** 스케줄은 GMS 전용입니다. F-Droid 빌드에서는 숨겨지고, 복원한 백업에 이런 유형이 있으면 스케줄을 끄고 알림으로 알립니다. 봉인된 비밀번호를 열 수 없는(새 폰·Keystore 초기화) 스케줄 백업은 암호화하지 않은 압축 파일을 쓰는 대신 실행을 건너뛰고 스스로 꺼지며 알림을 띄웁니다.
* **구글캘린더 동기화**를 뺀 모든 카드는 시작 전에 알림 권한을 확인합니다(Android 13 이상). 진행 상황과 결과가 알림으로 오기 때문입니다.

전체 안내: **[docs/manual/settings/backup-and-restore-gms.ko.md](https://github.com/hanjoongcho/aaf-easydiary/blob/master/docs/manual/settings/backup-and-restore-gms.ko.md)** (기준 `origin/develop` `4cd8ed1`, 2026-12-23). 모든 백업 경로의 비교는 [백업 및 복구 (디바이스 저장소)](백업-및-복구-(디바이스-저장소))에 있습니다.

---

**[View this page in English →](Backup-and-Restore-GMS)**
