# Studio Dashboard — QA / flaw-hunt script

You are reviewing a free, offline, single-file web tool before launch. Open it, work through every case, and report what's broken. **Goal: find flaws** — wrong numbers, lost data, layout breaks. A business owner will trust these figures, so the stats must be correct.

- **Live tool:** https://mv2prod.github.io/studio-dashboard/
- **Source:** https://github.com/mv2prod/studio-dashboard/blob/main/index.html

For each issue: **Input / steps → Expected → Actual**, plus the source line if you can. Rank most-severe first; say clearly whether to **hold launch**. Test in a real browser. Note any console errors.

## How it works
Click **Load sample data**. Each row is an inquiry with a stage (New/Quoted/Booked/Completed/Lost), a value and a follow-up date. Tap any field to edit; tap the stage pill to cycle it; **+ Add inquiry** adds a row. Everything is stored in `localStorage`.

## 1 · Stat accuracy (the whole point)
Verify each tile against the rows:
- **Open inquiries** = count of New + Quoted.
- **Pipeline value** = sum of value for New + Quoted + Booked.
- **Won** = sum of Completed value; the win-rate = Completed ÷ (Completed + Lost), rounded.
- **Follow-ups due** = count of New/Quoted/Booked rows whose follow-up date is **today or earlier**. Change a follow-up date to yesterday and to next week — does the count (and the red date) update correctly?
- **Pipeline by stage** bar + legend: counts and values per stage match the table, and segment widths are proportional to value.
Edit a value (try `$12,500`, `12500`, `12.5k`), change a stage, delete a row — do all stats recompute immediately and correctly?

## 2 · Editing & stages
- Tap each field (client, project, value, follow-up) and change it; reload — does it persist?
- Tap a stage pill repeatedly — does it cycle New→Quoted→Booked→Completed→Lost→New and restyle (Booked red, Completed dark, Lost struck-through)?
- Value formatting: typing `2500` should display `$2,500`; clearing it shows `$0`/blank and counts as 0.

## 3 · Filter & search
- Each filter chip shows only that stage; "All" shows everything; the empty state reads sensibly.
- Search by client and by project; partial, case-insensitive. Does clearing search restore all rows? Do stats stay global (not filtered) while the table filters?

## 4 · Add / delete
- **+ Add inquiry** adds an editable blank row and focuses it; fill it in, reload — persists?
- Delete a row — stats update; reload confirms.

## 5 · Two tabs & reset
- Open two tabs. Edit in A; confirm B doesn't silently revert A. **Reset** in A (two taps) — does B also clear instead of resurrecting old data? A stale tab must not overwrite a newer state.

## 6 · Print / PDF
- Print / Save PDF: a clean snapshot (stats + pipeline + list), with the filter chips, search, add button, delete ✕ and toolbar hidden.

## 7 · Mobile & volume
- At 320 and 390 px: no horizontal scroll; stat tiles stack 2-up; the table stays readable (key columns). Add ~40 inquiries — anything slow, overflowing, or misaligned?

## 8 · Empty / junk
- Reset to empty, then **Open the dashboard** — stats read 0 / $0 with no crash; empty state guides the user. Weird values (negative, huge, text in value) handled gracefully.

Report everything you find.
