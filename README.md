# Signal — Mobile Gantt for ClickUp (Gen 2 AI)

A single-file, mobile-first Gantt chart (`index.html`) that syncs live with the
**Gen 2 AI Testing** space in ClickUp. No build, no server, no dependencies —
it talks straight to the ClickUp API from your phone's browser.

## Features

- **Live two-way sync** — reads every list in the Gen 2 AI Testing space; drag
  changes save back to ClickUp instantly (with Undo).
- **Touch drag & drop** — tap a bar to select it, then drag to move the whole
  task, or drag the round end-handles to change the start / due date.
- **Manager view** — one chip per team member showing open task count and a red
  overdue count; tap chips to filter the board to that person.
- **Unscheduled tray** — tasks with no dates sit at the bottom; tap →
  "Schedule today" → drag into place.
- **Status changes** — change a task's status from the bottom sheet without
  leaving the chart; "Open in ClickUp" deep-links to the task.
- Day / Week / Month zoom, today line, weekend shading, overdue highlighting,
  done-task toggle, dark mode, auto-refresh every 2 minutes.

## Setup (one time, ~30 seconds)

1. Host `index.html` anywhere static (GitHub Pages: repo **Settings → Pages →
   Deploy from branch**), or just open the file directly.
2. Open it on your phone. It asks for your **ClickUp personal API token**:
   ClickUp → avatar → **Settings → Apps → API Token** → copy → paste.
3. The token is stored only in that browser (localStorage). Use the ⚙ button to
   disconnect.

Add it to your home screen for an app-like fullscreen experience.

`index.html?demo` loads anonymized demo data with no token, if you want to try
the interactions first.

## Pointing it at a different space

Edit two constants at the top of the `<script>` in `index.html`:
`SPACE_ID` (the ClickUp space id) and optionally `LIST_SLOTS` (fixed color per
list id — unknown lists get the next free color automatically).
