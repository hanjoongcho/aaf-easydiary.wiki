# Font Settings

**English** · [한국어](폰트-설정)

This page is a reading mirror. The source of truth (SSOT) is **[docs/manual/settings/font-settings.en.md](https://github.com/hanjoongcho/aaf-easydiary/blob/master/docs/manual/settings/font-settings.en.md)** in the repository, and it is updated there first.

**Settings → Font setting** is the second page of [Settings](Settings). It holds the typeface, text size, line spacing, TTF fonts you add, and bold titles — every change is saved as you make it.

| Card | What it sets | Range | Starts at |
| --- | --- | --- | --- |
| **Font setting** — built-in fonts (NanumPen, NanumBrush, CircleL, Device setting font) and added TTF fonts | Typeface | — | Device setting font |
| **Font line spacing** | Space between lines | 0.2 – 1.8 in 0.1 steps | 1.0 |
| **Set font size** | Text size | 10.0 – 35.0 sp in 0.5 sp steps | 15.0 sp |
| **Add TTF font** — `.ttf` only, copied to `AAFactory/EasyDiary/Fonts/` | Own font file | — | — |
| **Boldface configuration** — diary titles and timeline time | On / off | — | Off |

* The built-in font list holds the four entries above in Korean and English UI; other app languages show only the device setting font. Added fonts are listed by file name without `.ttf`, and there is no button to delete an added font.
* **Backups:** a full data backup (and the Full backup external-folder schedule) carries `Fonts/`; a database backup and a Google Drive backup carry the font settings but not the font files; Android's own backup carries neither.

Full details: **[docs/manual/settings/font-settings.en.md](https://github.com/hanjoongcho/aaf-easydiary/blob/master/docs/manual/settings/font-settings.en.md)** (baseline `origin/develop` at `4cd8ed1`, 2026-12-23).

---

**[한국어로 보기 →](폰트-설정)**
