# Diary Symbols and Tags

**English** · [한국어](일기-심벌-및-태그)

Easy Diary gives you two ways to label an entry: **one symbol** that sets its mood or weather, and **any number of tags** that say what it is about. Both show up throughout the app — on cards, in the dashboard, and in charts — and both travel with your backups.

## Symbols

### What a symbol is

Each entry carries exactly one symbol, chosen from a picker in the editor (the ▼ next to the symbol name above the title). It is the little picture you see on the diary card, in lists, and in the calendar.

The symbols are grouped into categories:

| Category (as the picker names it) | What is in it |
| --- | --- |
| Weather | sunny, cloud and sun, rain, bolt, snow, rainbow, moon, night rain, umbrella, stars, dust, dust storm, temperature |
| Emotion | happy, sad, angry, tired and the rest of the faces |
| Daily life&Things | work, study, shopping, cleaning, everyday objects |
| Task | the to-do marks, including TODO and DOING |
| Food&Beverage | meals, coffee, sweets |
| Leisure life | music, games, travel, exercise |
| Landscape&Building | mountains, sea, city, buildings |
| Symbol | hearts, signs, marks |
| FLAG | country flags |
| Custom (사용자) | nothing at first — the pictures you add yourself (v1.4.359) |

The Google Play / GitHub (GMS) build comes with 297 symbols in its nine built-in categories. **The FOSS build has built-in symbols only in the Weather and Task categories**, because the emoji symbols live in the Google-flavoured resources; its other seven tabs open with no built-in symbol in them, and the `Custom` tab starts empty in both builds. Entries with a task symbol of TODO or DOING can be floated to the top of the list with **Align the task symbol to the top** (Settings → Basic Settings).

The main toolbar reports the same thing the other way round: while an entry with a TODO or DOING symbol exists, a chip in the toolbar states how many there are (**Incomplete Tasks: N**), and tapping it opens those entries alone; with none, the toolbar subtitle reads **No tasks in progress** instead (v1.4.359).

### Filtering by symbol

There are two places where you pick symbols, and they do different jobs.

#### The main list: filter by one symbol

1. In the main list's bottom sheet, tap the symbol button (the symbol picture at the far left).
2. Pick one symbol in the picker and the list keeps only the entries that use it. One symbol at a time.
3. To take the filter off, tap the **X** (clear filter) at the right of the search field, or pick **Not selected** at the front of any category in the picker. The X clears the keyword search as well.

* The symbol filter combines with the keyword search and the tag filter in a single database query (AND), so a query stays fast as the diary grows.
* The **Recently Used** tab at the front of the picker lists only the symbols you have actually used.
* The symbol picture on a diary card and in the reading view is only a label: tapping it does not filter the list.
* The main bottom sheet's **Future** button to the right of **TODAY** shows or hides diaries dated after today; it is highlighted while they are shown. Since v1.4.362 it is the only switch for this — the hide-future toggle that used to sit in Quick Settings was removed with it.

#### The dashboard's daily symbol tile: pick several symbols

The dashboard's **Daily symbol tile** card draws a year of days with the symbol used that day. The symbol button at the top right of that card opens a picker where you can choose several symbols.

1. The grid at the top lists the symbols you have chosen.
2. Tapping a symbol in a category tab below adds it to the filter; tapping one in the top grid removes it.
3. The last one cannot be removed. Trying to empty the list shows *At least one symbol must be selected.*, and tapping a symbol that is already chosen shows *The selected symbol already exists in the filter list.*
4. Only the check mark at the top right saves the change. Closing with the X discards it.

Five weather symbols (the first five) are chosen at first. A day with none of the chosen symbols shows *N/A* on its tile. This filter decides only what the tile draws; it is separate from the main list's symbol filter.

### Custom symbols

**New in v1.4.359.** Up to v1.4.358 a custom symbol was an unfinished experiment: it was hidden behind a debug mode, and the pictures were kept as the attached photos of a reserved `Easter Egg` entry. Since v1.4.359 every category tab — `Weather` through `Flag`, and `Custom` (사용자) — ends with a `+` tile, and a picture you add is an ordinary symbol that any entry can use.

#### Adding one

1. In the editor of an entry (or a new one), tap the symbol button above the title to open the picker.
2. Choose the tab the picture belongs in. `Custom` holds nothing but the pictures you add, so it is the tab to use when none of the others fits.
3. Tap the `+` tile at the end of that tab.
4. Pick a picture in the system photo picker. The app keeps its own copy — a square PNG of at most 256 pixels, with the transparency of the original kept — in `CustomSymbols/` inside the app's storage; the picture you picked is neither moved nor changed. Nothing asks for a storage permission, because the photo picker hands back just the one picture.
5. Type a name if you want one. The name is optional: a symbol saved without one is drawn with no label under it.
6. Tap the check mark at the top right. The picker comes back on the tab the symbol was added to, its tile in place and ready to pick.

#### Editing, moving and deleting

A stored custom symbol carries a small pencil mark in the top-right corner of its tile. Tap the mark, or long-press the symbol, to open its editor:

* **Name** — change it, or clear it to have the symbol drawn without a label.
* **Tab** — pick another tab to move the symbol there. The number an entry stores does not change, so every entry that uses it keeps showing the same picture.
* **Delete symbol** — the confirmation states how many entries use it. Deleting removes the symbol and its picture; the entries themselves stay and are drawn without a symbol.

#### Where a custom symbol shows up

* **The picker opens on the symbol's own tab.** Editing an entry that carries a custom symbol opens the picker on the tab that symbol was added to, with its tile on screen — a picture added to `Weather` opens `Weather`, not the last `Custom` tab (v1.4.359, #356). A built-in symbol opens the category its number belongs to, and the empty symbol or an entry with no symbol opens the first page — `Recently Used`, once you have used a symbol.
* **`Recently Used`** lists it, under the name you gave it.
* **The filter picker** — the main list's symbol filter and the dashboard's daily symbol tile — shows the same tabs with the same symbols, but without the `+` tile, because a filter cannot add a symbol to the entry being edited.
* **Statistics, the PDF export and the home-screen widget** draw its picture, and statistics and the PDF print its name where they print a symbol's name.

#### Symbols made before v1.4.359

The pictures added through the old debug mode were stored as the photos of a reserved `Easter Egg` entry and addressed by their position in that list. On the first launch after updating, the app copies each of those photos into `CustomSymbols/`, keeps the number it already answered to (`10001` and up) and lists it in the `Custom` tab, so an entry written with one shows exactly the same picture and the `diaries` table is not rewritten. The old photos stay where they are, the migration runs once, and a symbol it creates carries no name (the old ones never had one) — give it a name if you want one in the lists.

The `Easter Egg` symbol itself (number `10000`) is no longer offered in the picker. An entry that already carries it keeps drawing its photo, and the editor lets you replace such a photo but not remove it.

#### Custom symbols and backups

* **A database backup** stores the symbol list under the `CUSTOM_SYMBOL` key (since v1.4.359), so the names, tabs and numbers come back with the entries that use them — but not the picture files.
* **A full data backup** carries the list and the pictures of `CustomSymbols/`; this is the backup to move symbols to another phone.
* **A Google Drive backup** carries the list and, since v1.4.359, the pictures too: the photo job copies `CustomSymbols/` as well as `Photos/`, so **Backup attached photos** and **Recover attached photos** move the pictures. The rows come with the database and the pictures with the photo job, so a restore from Drive uses both.
* **A database backup written before v1.4.359** has no `CUSTOM_SYMBOL` key. Restoring one clears the symbol list of this device and rebuilds it from the `Easter Egg` photos the restored entries point at, so those entries keep their pictures; symbols added after that backup was written are not part of it.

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
* The tag filter bar at the top of the main bottom sheet — one scrolling row of the tags you actually use, with **All** fixed at the front and a search chip at the end. Each tag chip toggles its tag in or out of the filter; an entry stays in the list when it carries **any one** of the selected tags (OR, v1.4.362), and **All** clears the whole selection. The search chip opens **All tags**, a dialog that lays every tag out in wrapping lines under a search field: type to narrow the list, and tap chips to toggle several tags in a row while the dialog stays open; close it with the Close button, a tap outside it or the back key. The row scrolls a newly added tag into view (v1.4.360, v1.4.362).

The selected tags carry over when you open the reading view from a filtered list, so you can swipe through the entries that carry any of them.

### Managing tags

**Settings → Basic Settings → Manage tags**

* Every tag with the number of entries that use it
* **Rename** a tag inline — if the new name already exists, the app offers to **merge** the two tags instead (entries stay as they are, only the label changes)
* **Delete** a tag after a confirmation that tells you how many entries it will be removed from — the entries themselves are kept
* **Add tag** creates a tag before you have an entry to attach it to

## The dashboard and statistics

### Dashboard sections

The dashboard (the icon at the top of the main screen) collects the overview:

* **Backup history** — the last Google Drive and device-storage backup times
* **Writing streak** — consecutive days with an entry under one of two rules (**Daily** or the **2-day rule**), with the current streak, your best, and a heat map you can step through by date
* **Daily symbol tile** — a year of days coloured by the symbol used, with a **Calendar** entry point to the full heat map. A symbol used more than once in a day is drawn once with `×n` beside it, the kinds are ordered by how often they appear, and a day with more than five kinds takes a `+N` line
* **D-Day (BETA)** — countdown cards you add yourself. Each card states its title, the target date in the stored date format with its weekday, and one status badge coloured by its state — today, a day that has passed, and a day still to come. The card is a flat primary-tinted card, its title follows the app font size, and the date and badge take 70% of it (v1.4.361). The section collapses and expands, and on a narrow screen it is limited to four rows with **Show all** / **Collapse**
* **Task sections** — Open Task, DOING, Closed Task and CANCEL, each a short list of the entries in that state
* **On This Day** — entries from the same date in earlier years, hidden automatically when there are none
* **Symbol rankings** — all time, the last 30 days and the last 7 days (the cards are labelled **Lifetime**, **Last Month** and **Last Week**)
* **Statistic cards** — by creation time, all symbols and the tag top ten: the same three charts as the statistics screen
* **Photo highlights** — photos of the same day in earlier months and years
* **Future / Previous 100** — entries ahead of today and the last hundred entries

A ranking card ranks the four symbols the period used most and shows a guide card instead while the period has three symbols or fewer.

**Photo highlights in detail.** The banner lines up one photo day for each of the last eleven months and one for each year back to the oldest entry, labelled **3 Months Ago**, **2 Years Ago** and so on. The target day — the same date N months or N years ago — wins whenever it holds a photo; when it does not, the nearest photo day within three days is shown, and of two days the same distance away the earlier one wins, so an anniversary that falls between two entries shows the closer memory rather than nothing. Days are counted as calendar days, so the hour a scan runs cannot change the result, and a day whose entries carry no photo does not take the line from a neighbouring one. The banner is drawn on the main screen and on the dashboard, and Settings → Basic Settings turns each on separately (**Attached photo highlights (Main Screen)** and **(Dashboard)**); with no yearly or monthly photo for today's date nothing is drawn. The calendar-day rule is merged on `develop` for v1.4.360, where an entry is placed on the day the app shows for it.

### The statistics screen

**Main screen → popup menu (⋮) → Statistics.** It opens on **Statistics by creation time**, and its own menu offers three charts:

* **Statistics by creation time** — the forty-eight half hours of a day drawn as one continuous line, with the area under it filled, and the half hour you write in most stated above it. A tap or a sideways drag on the line reads any half hour's count, with the summary above following your finger. On a portrait screen the line's four segments — dawn (00–06), morning (06–12), afternoon (12–18) and night (18–24) — are stated under it with their counts, shares and bars; tapping one moves the line into the busiest half hour of that segment and marks the cell, and tapping it again returns to the day's peak half hour. The x-axis marks 00:00, 06:00, 12:00, 18:00 and 23:30, and while you have no entries yet the chart says so instead of drawing an empty day (the half-hour reading arrived in v1.4.359)
* **All statistics by symbol** — every symbol you have used, one row each with its rank, icon, name and exact count, and a bar measured against the most used symbol (a custom symbol shows its picture as the icon and the name you gave it, or no name if you gave none). The dashboard card lists as many rows as its height holds and states the rest as `and N more`; its expand icon opens the full screen, where the list scrolls to the last symbol. While no entry carries a symbol yet the chart says what to do
* **Top 10 statistics by tag** — a ring of the ten tags the most entries carry, with rows beside it that name each tag and state its count and its share of the top ten. Tap a slice or a row to hold that tag out — in the ring, in the middle, in its row — and tap it again to go back to the whole top ten. The middle states the total

The dashboard draws the same three charts as a row of paged cards, one card per page, and the expand icon on a card opens that one chart alone in the statistics screen. The rows of backup history, ranking and statistic cards all page one card at a time the way the diary cards do, so a swipe moves to the next card instead of leaving two of them half cut off (v1.4.360).

The tag ranking is a ring because ranking is a question of proportion; the day's writing hours read better as one continuous line than as separate bars, and the symbols as one row each, because more than a handful of symbols cannot be read off a single x-axis.

## Symbols, tags and backups

* **A database backup** carries the tag tables (`TAGS` and `DIARY_TAG_CROSS_REF`), the custom symbol list (`CUSTOM_SYMBOL`) and each entry's symbol, so tags and symbols survive a restore. A backup written before tags existed restores with empty tag tables.
* **A full data backup** carries the same data plus the photo files and the pictures of `CustomSymbols/`.
* **Google Drive backup** carries the database (and, as the same photo job, the attached photos and the custom symbol pictures).

So there is nothing extra to do: if you back up, your labels go with your entries.

---

**[한국어로 보기 →](일기-심벌-및-태그)**
