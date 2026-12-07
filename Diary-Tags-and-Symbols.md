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

The Google Play / GitHub (GMS) build has all nine categories — 297 symbols. **The FOSS build has only the Weather and Task categories**, because the emoji symbols live in the Google-flavoured resources. Entries with a task symbol of TODO or DOING can be floated to the top of the list with **Align the task symbol to the top** (Settings → Basic Settings).

### Filtering by symbol

There are two places where you pick symbols, and they do different jobs.

#### The main list: filter by one symbol

1. In the main list's bottom sheet, tap the symbol button (the symbol picture at the far left).
2. Pick one symbol in the picker and the list keeps only the entries that use it. One symbol at a time.
3. To take the filter off, tap the **X** (clear filter) at the right of the search field, or pick **Not selected** at the front of any category in the picker. The X clears the keyword search as well.

* The symbol filter combines with the keyword search and the tag filter in a single database query (AND), so a query stays fast as the diary grows.
* The **Recently Used** tab at the front of the picker lists only the symbols you have actually used.
* The symbol picture on a diary card and in the reading view is only a label: tapping it does not filter the list.

#### The dashboard's daily symbol tile: pick several symbols

The dashboard's **Daily symbol tile** card draws a year of days with the symbol used that day. The symbol button at the top right of that card opens a picker where you can choose several symbols.

1. The grid at the top lists the symbols you have chosen.
2. Tapping a symbol in a category tab below adds it to the filter; tapping one in the top grid removes it.
3. The last one cannot be removed. Trying to empty the list shows *At least one symbol must be selected.*, and tapping a symbol that is already chosen shows *The selected symbol already exists in the filter list.*
4. Only the check mark at the top right saves the change. Closing with the X discards it.

Five weather symbols (the first five) are chosen at first. A day with none of the chosen symbols shows *N/A* on its tile. This filter decides only what the tile draws; it is separate from the main list's symbol filter.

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

* **Backup history** — the last Google Drive and device-storage backup times
* **Writing streak** — consecutive days with an entry under one of two rules (**Daily** or the **2-day rule**), with the current streak, your best, and a heat map you can step through by date
* **Daily symbol tile** — a year of days coloured by the symbol used, with a **Calendar** entry point to the full heat map. A symbol used more than once in a day is drawn once with `×n` beside it, the kinds are ordered by how often they appear, and a day with more than five kinds takes a `+N` line
* **D-Day (BETA)** — countdown cards you add yourself. Each card states its title, the target date with its weekday, and one status badge coloured by its state — today, a day that has passed, and a day still to come. The section collapses and expands, and on a narrow screen it is limited to four rows with **Show all** / **Collapse**
* **Task sections** — Open Task, DOING, Closed Task and CANCEL, each a short list of the entries in that state
* **On This Day** — entries from the same date in earlier years, hidden automatically when there are none
* **Symbol rankings** — all time, the last 30 days and the last 7 days (the cards are labelled **Lifetime**, **Last Month** and **Last Week**)
* **Statistic cards** — by creation time, all symbols and the tag top ten: the same three charts as the statistics screen
* **Photo highlights** — recent attached photos
* **Future / Previous 100** — entries ahead of today and the last hundred entries

The ranking needs at least four symbol-tagged entries before it shows anything.

### The statistics screen

**Main screen → popup menu (⋮) → Statistics.** It opens on **Statistics by creation time**, and its own menu offers three charts:

* **Statistics by creation time** — the twenty-four hours of a day drawn as one continuous line from 00:00 to 24:00 with the area under it filled, and the hour you write in most stated above it. A tap or a sideways drag on the line reads any hour's count, with the summary above following your finger. On a portrait screen the line's four segments — dawn (00–06), morning (06–12), afternoon (12–18) and night (18–24) — are stated under it with their counts, shares and bars; tapping one moves the line into the busiest hour of that segment and marks the cell, and tapping it again returns to the day's peak hour. While you have no entries yet it says so instead of drawing an empty day
* **All statistics by symbol** — every symbol you have used, one row each with its rank, icon, name and exact count, and a bar measured against the most used symbol (a custom symbol shows its photo as the icon and leaves the name blank). The dashboard card lists as many rows as its height holds and states the rest as `and N more`; its expand icon opens the full screen, where the list scrolls to the last symbol. While no entry carries a symbol yet the chart says what to do
* **Top 10 statistics by tag** — a ring of the ten tags the most entries carry, with rows beside it that name each tag and state its count and its share of the top ten. Tap a slice or a row to hold that tag out — in the ring, in the middle, in its row — and tap it again to go back to the whole top ten. The middle states the total

The dashboard draws the same three charts as horizontally scrolling cards, and the expand icon on a card opens that one chart alone in the statistics screen.

The tag ranking is a ring because ranking is a question of proportion; the day's writing hours read better as one continuous line than as separate bars, and the symbols as one row each, because more than a handful of symbols cannot be read off a single x-axis.

## Symbols, tags and backups

* **A database backup** carries the tag tables (`TAGS` and `DIARY_TAG_CROSS_REF`) and each entry's symbol, so tags and symbols survive a restore. A backup written before tags existed restores with empty tag tables.
* **A full data backup** carries the same data plus the photo files, and with them custom symbol images.
* **Google Drive backup** carries the database (and, as a separate job, the photos).

So there is nothing extra to do: if you back up, your labels go with your entries.

---

**[한국어로 보기 →](일기-심벌-및-태그)**
