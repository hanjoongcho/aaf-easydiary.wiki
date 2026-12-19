# Lock Settings

**English** · [한국어](잠금-설정)

**Settings → Lock setting** is the third page of [Settings](Settings). It holds the app lock — a 4-digit PIN and fingerprint — as two switches on one page. What the lock asks for, how it behaves while it is on, and what it does not protect are covered in [Security and Lock](Security-and-Lock); this page is the map of the two cards.

## At a glance

| Card | Kind | Starts at |
| --- | --- | --- |
| **PIN lock setting** | Switch | Off |
| **Fingerprint lock** | Switch | Off |

## PIN lock setting

*Set the PIN to lock the application.*

Off at first. Turning the switch on opens the PIN keypad with the guide **Please enter a number to use as a PIN.** Enter a 4-digit PIN, and the app shows the number back in a confirmation dialog — **Do you want to set the PIN lock number to 「1234」?** Tapping OK saves the PIN and turns the lock on; from then on the app asks for that PIN when it comes to the front.

Turning the switch off is refused while fingerprint lock is on: the app shows **To disable PIN lock, you need to turn off fingerprint lock.** With fingerprint lock off, the switch turns off and the app shows **PIN lock disabled.** The home-screen widget is redrawn at the same moment, because its diary rows are hidden while the app lock is on (issue #440).

The PIN is stored in the app's own private preferences and is not sent anywhere. It is not carried by any backup, and there is no reset for a forgotten PIN — with a backup, the way back is to reinstall (or clear app data) and restore. [Security and Lock](Security-and-Lock) explains the unlock behaviour and why a wrong PIN closes the app.

## Fingerprint lock

*If the device supports fingerprint recognition and has a registered fingerprint, lock the application with the registered fingerprint.*

Off at first. Fingerprint lock needs the PIN lock first: with PIN lock off, turning this switch on only shows **To use fingerprint lock, you need to set PIN first.** With the PIN lock on, the switch opens the fingerprint screen, the device asks for a fingerprint, and the confirmation **Fingerprint lock setting is completed.** turns the lock on.

Turning the switch off shows **Fingerprint lock is off.** and removes the fingerprint unlock; the PIN lock stays as it was.

The fingerprint lock is tied to the fingerprints enrolled on this device. If the device's fingerprint enrolment changes (a fingerprint is added or all are removed), the saved key can no longer be used: the unlock screen offers **Changing to PIN lock mode**, and after unlocking with the PIN the fingerprint lock has to be set again. A restored phone, or a phone whose Keystore was reset, also starts with no fingerprint lock — see [Security and Lock](Security-and-Lock), section 4.

## Where the lock is set — and where it is not

* **Diary encryption** — a 6-digit PIN that protects one entry's title and body — is not on this page. Open the entry, then ⋮ → **Encrypt Diary**.
* **Backup passwords** are asked on the backup cards themselves, or set per schedule — see [Backup and Restore (Device Storage)](Backup-and-Restore-Device) and [Schedule Settings](Schedule-Settings).
* **The app lock never travels in a backup.** A restored phone starts without an app lock; set the PIN and fingerprint again on the new phone.

---

**[한국어로 보기 →](잠금-설정)**
