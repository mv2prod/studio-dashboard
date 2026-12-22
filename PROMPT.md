# Studio Dashboard — the "brain"

The remixable prompt behind the [Studio Dashboard](https://mv2prod.github.io/studio-dashboard/). Hand it to any capable AI to rebuild the tool or make your own version. One file, no dependencies, works offline.

---

## Prompt

> Build me a single self-contained `index.html` **studio dashboard** for a creative business — no frameworks, no build step, no network calls, works fully offline, vanilla HTML/CSS/JS. It tracks client **inquiries** through a pipeline.
>
> **Data model:** an array of inquiries, each `{ id, client, project, status, value, received, followup, notes }`. Statuses: **New, Quoted, Booked, Completed, Lost**. Store everything in `localStorage`.
>
> **Landing:** a short intro with "Open the dashboard" and "Load sample data" (ship ~8 realistic sample inquiries with varied stages/values/dates).
>
> **Dashboard:**
> - A header with the title and today's date.
> - **Four stat tiles:** Open inquiries (New+Quoted count), Pipeline value (sum of New+Quoted+Booked), Won (sum of Completed) with a win-rate % (Completed ÷ (Completed+Lost)), and Follow-ups due (count of open inquiries whose follow-up date is today or earlier — make this tile's number the accent color).
> - A **"pipeline by stage"** horizontal bar: one segment per stage sized by its total value, with a legend showing count + value per stage.
> - **Filter chips** (All + each status) and a **search** box (client/project).
> - An **inquiry table:** Client, Project, Stage (a pill — tap to cycle through the statuses), Value (right-aligned, formatted `$1,234`), Follow-up date (turns red/bold if due today or overdue on an open inquiry), and a delete ✕. Every text field is `contenteditable`; value accepts `$`/commas and reformats; dates are lenient text.
> - **+ Add inquiry** (prepends a blank row, focus the client field).
>
> **Behavior:** recompute stats live on every edit. Guard two tabs from overwriting each other (wall-clock revision + tab id; on save, adopt a newer record instead of clobbering; Reset writes a cleared tombstone that other tabs honor). Print rule hides the controls for a clean snapshot. Responsive: stat tiles 2-up and the table collapses to key columns on phones.
>
> **Style:** warm paper background, near-black ink, ONE accent color (used for the key win stage and the "due" state), a serif italic for the title accent, system sans elsewhere (no web-font downloads). Flat — no drop shadows. Clean, editorial, legible.

---

## Make it yours

- Rename the stages or add one (e.g., "Invoiced", "Paid").
- Add fields: source/referral, due date, deposit, contact email.
- Add a monthly/quarterly filter, or group the table by stage.
- Swap the accent color and footer credit for your own.

Built with Claude by [MV2 Productions](https://mv2prod.co).
