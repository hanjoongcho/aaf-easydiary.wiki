# Diary Symbols and Tags

**English** · [한국어](일기-심벌-및-태그)

Easy Diary gives you two ways to label an entry: **one symbol** that sets its mood or weather, and **any number of tags** that say what it is about. Both show up throughout the app — on cards, in the dashboard, and in charts — and both travel with your backups.

## Symbols

### What a symbol is

Each entry carries exactly one symbol, chosen from a picker in the editor (the ▼ next to the symbol name above the title). It is the little picture you see on the diary card, in lists, and in the calendar.

The symbols are grouped into categories:

| Category | Examples |
| --- | --- |
| Weather | sunny, cloudy, rain, snow |
| Emotion | happy, sad, angry, tired |
| Daily | work, study, shopping, cleaning |
| Tasks | to-do related marks |
| Food | meals, coffee, sweets |
| Leisure | music, games, travel, exercise |
| Landscape | mountains, sea, city |
| Symbols | signs, hearts, marks |
| Flags | country flags |

The Google Play / GitHub (GMS) build has all nine categories — about 300 symbols. **The FOSS build has only the weather and tasks categories**, because the emoji symbols live in the Google-flavoured resources. Entries marked with a task symbol of TODO or DOING can be floated to the top of the list with **Align the task symbol to the top** (Settings → Basic Settings).

### Filtering by symbol

* In the main list, open the bottom sheet and use the symbol filter. Each symbol you pick is added to the filter; tapping a selected one removes it (the app will not let you remove the last remaining symbol).
* Filtering by symbol combines with the keyword search, the date range and the tag filter — the app asks the database for the intersection, so a query stays fast as the diary grows.
* Tapping a symbol on a card or in the reading view is another way to jump to everything that shares it.

### Custom symbols (experimental)

A custom symbol category exists but is unfinished: long-pressing the **Open Source Licenses** card in Settings → Application Information turns on a debug mode, which reveals a `Custom` category in the symbol picker, next to a reserved `Easter Egg` symbol. The custom images are kept as the attached photos of the reserved entry, which is why they are carried by a full data backup. Treat this as a work in progress, not as a documented feature.

## Tags

### What tags are

A tag is a short label — `#travel`, `#family`, `#work` — and an entry can carry as many as you like. Unlike the symbol, which is one per entry, tags are free-form and many-to-many: one entry can have several, and one tag can be on hundreds of entries.

### Adding and removing tags

**Open an entry → ⋮ (top-right menu) → Tags**

* The tag picker opens with the entry's current tags selected. Type to filter the existing tags, or type a new name and choose **Add '…'** to create it.
* Tap a tag to select or deselect it; **Done** saves immediately — there is no separate save step — and the chips on the reading screen refresh.
* Tags are added from the **reading view**, not from the editor. Editing an entry's text keeps its tags.

### Tag names

The app treats two names as the same tag when they differ only in case or spacing, so `'Trip'`, `'trip'` and `'  TRIP  '` are one tag, stored once with the spelling you first used. Names are trimmed, repeated spaces are collapsed, and names longer than 24 characters are cut. Chips show the tag with a `#` in front.

### Where tags appear

* Reading view, below the entry, as chips (wrapping onto a second line when needed)
* Diary cards in the main list, the bottom sheet, the dashboard and the calendar's day list
* The tag filter bar at the top of the main bottom sheet — one scrolling row of the tags you actually use, with **All** at the front

Tapping a chip filters the list by that tag; entering the reading view from a filtered list keeps the same tag, so you can swipe through that tag's entries.

### Managing tags

**Settings → Basic Settings → Manage tags**

* Every tag with the number of entries that use it
* **Rename** a tag inline — if the new name already exists, the app offers to **merge** the two tags instead (entries stay as they are, only the label changes)
* **Delete** a tag after a confirmation that tells you how many entries it will be removed from — the entries themselves are kept
* **Add tag** creates a tag before you have an entry to attach it to

## The dashboard and statistics

### Dashboard sections

The dashboard (the icon at the top of the main screen) collects the overview:

* **Backup history** — the last local and Google Drive backup times
* **Writing streak** — consecutive days with an entry, with a heat map you can step through by date
* **Daily symbol tile** — a year of days coloured by the symbol used, with a **Calendar** entry point to the full heat map. A symbol used more than once in a day shows `×n` beside it, and a day with more than five kinds of symbol gets a `+N` line **(v1.4.358 반영 예정)**
* **D-Day (BETA)** — countdown cards you add yourself; the section collapses and expands, and on a narrow screen it is limited to four rows with **Show all** / **Collapse**
* **On This Day** — entries from the same date in earlier years, hidden automatically when there are none
* **Symbol rankings** — lifetime, last month and last week
* **Top 10 charts** — by symbol, and by tag
* **Photo highlights** — recent attached photos
* **Future / Previous 100** — entries ahead of today and the last hundred entries

The ranking needs at least four symbol-tagged entries before it shows anything.

### The statistics screen

Open it from the reading view's ⋮ menu; it opens on the symbol Top 10 chart, and the menu offers:

* **Top 10 statistics by symbol**
* **Top 10 statistics by tag** — a donut chart with a colour legend; tap a slice or a legend entry to highlight it, and the centre shows the total or the selected tag's count
* **Statistics by creation time** — which hours of the day you write in
* **All statistics by symbol**
* Weight and stock line charts, if you record them in entries

The tag chart is a donut because ranking is a question of proportion; the time-of-day chart stays a bar chart because a trend reads better as bars.

## Symbols, tags and backups

* **A database backup** carries the tag tables (`TAGS` and `DIARY_TAG_CROSS_REF`) and each entry's symbol, so tags and symbols survive a restore. A backup written before tags existed restores with empty tag tables.
* **A full data backup** carries the same data plus the photo files, and with them custom symbol images.
* **Google Drive backup** carries the database (and, as a separate job, the photos).

So there is nothing extra to do: if you back up, your labels go with your entries.

---

**[한국어로 보기 →](일기-심벌-및-태그)**
