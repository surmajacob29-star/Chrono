# Chrono

A circular year calendar for people who feel time differently.

Chrono renders the whole year as one continuous circle — January at 12 o'clock, months proportional to their day counts, seasons tinted, a copper hand pointing at today. Zooming (scroll, or click a month) is a Prezi-style camera move into the same circle: the shape never changes, detail resolves as you approach. Weeks and days open into a standard vertical calendar view via an "unroll" morph, and a button brings you back to the circle.

## Run it

Open `chrono.html` in a browser. That's the whole app — single file, works offline, saves to `localStorage`.

## Features (V3)

- **Year wheel** with proportional month wedges, season tints, week/day rings that fade in as you zoom, today-hand, minimap, and an elapsed-year hub readout
- **Events & goals** packed into concentric lanes that subdivide as you add more; goals render as progress arcs that fill as their window elapses
- **Left sidebar** (`☰` / `S`) with Calendar, To-do, Goals (V4 stub), and Settings tabs
- **To-dos** with optional due dates — they appear as diamonds on the wheel and in the week/day all-day row
- **Week/day vertical views** with Google-Calendar-style interactions: drag empty grid to create, drag a block to move it (across days too), drag its bottom edge to resize
- **Calendar sources**: import any `.ics` export as its own named calendar with a color override and visibility toggle
- **Send events out**: per-event "Open in Google Calendar" links and `.ics` downloads for Apple/Outlook; full `.ics` export of everything
- **Recurrence** (weekly/biweekly/monthly/yearly with until-dates), search that lights up matching arcs, undo on delete, JSON backup/restore, dark & light themes, keyboard shortcuts (`?`)

## Roadmap

- **V4**: Goals tab — milestones, logged progress, streaks
- **Later**: Tauri desktop wrapper (real `.exe`, live calendar-feed sync)
