# Lock Settings

**English** · [한국어](잠금-설정)

This page is a reading mirror. The source of truth (SSOT) is **[docs/manual/settings/lock-settings.en.md](https://github.com/hanjoongcho/aaf-easydiary/blob/master/docs/manual/settings/lock-settings.en.md)** in the repository, and it is updated there first.

**Settings → Lock setting** is the third page of [Settings](Settings). It holds the app lock as two switches, both off at first: **PIN lock setting** (4-digit PIN) and **Fingerprint lock**.

* **PIN lock setting** — turning it on opens the PIN keypad; enter a 4-digit PIN and confirm it. It cannot be turned off while fingerprint lock is on (turn fingerprint lock off first). The PIN is stored only in the app's private preferences, is carried by no backup and cannot be reset — with a backup, reinstall (or clear app data) and restore. The home-screen widget hides its diary rows while the lock is on and is redrawn when the lock changes (#440).
* **Fingerprint lock** — needs the PIN lock first and is tied to the fingerprints enrolled on this phone. If the device's fingerprint enrolment changes, the unlock screen offers **Changing to PIN lock mode**, and the fingerprint lock has to be set again after unlocking with the PIN.
* **Lock settings and backups** — the app's own backup excludes the lock (seven values), and Android's own backup and device transfer exclude `aaf_lock_prefs.xml` since v1.4.358. A restored phone starts without an app lock.
* **Not on this page** — diary encryption (a 6-digit PIN per entry, ⋮ → **Encrypt Diary**) and backup passwords. The app lock is a screen lock, not encryption of the data; see [Security and Lock](Security-and-Lock).

Full details: **[docs/manual/settings/lock-settings.en.md](https://github.com/hanjoongcho/aaf-easydiary/blob/master/docs/manual/settings/lock-settings.en.md)** (baseline `origin/develop` at `4cd8ed1`, 2026-12-23).

---

**[한국어로 보기 →](잠금-설정)**
