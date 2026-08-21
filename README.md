# Rail — Daily Planner

A single-file, no-build daily planner with a time-rail layout. Tasks auto-sort by time, study tasks get one-tap YouTube search links, and it works as a mobile app (via "Add to Home Screen") or a desktop web app from the same file.

## Features

- **Auto-arranging timeline** — add a task with a time and it slots into the correct position automatically, no manual sorting.
- **Chores vs. Study** — color-coded task types with independent filtering.
- **YouTube suggestions** — every study task includes a link that opens a relevant YouTube search.
- **Due-soon / overdue indicators** — tasks glow amber within 15 minutes of their time, and red once overdue.
- **Browser notifications** — optional reminders ~10 minutes before each task (requires notification permission).
- **Persistent storage** — tasks are saved in the browser via `localStorage`, so they survive refreshes and return visits on the same device/browser.
- **Responsive** — a bottom-sheet + FAB on mobile, a persistent sidebar panel on desktop (≥900px width). Same file, both layouts.

## Tech

Plain HTML, CSS, and vanilla JavaScript. No build step, no dependencies, no backend. Fonts are pulled from Google Fonts via CDN.

## Running locally

Just open `index.html` in a browser — no server required. For the best experience (and to avoid any browser quirks with `file://` URLs and notifications), you can also serve it locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploying with GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages** in your repository.
3. Under **Source**, select the branch (usually `main`) and the `/ (root)` folder.
4. Save. GitHub will give you a live URL, typically `https://<your-username>.github.io/<repo-name>/`.
5. It can take a minute or two for the first deploy to go live.

## Notes & limitations

- Data is stored per-browser via `localStorage` — it does not sync across devices. Clearing browser data will clear your tasks.
- Notifications only fire while the site is open in a tab or backgrounded window in that browser; closing the browser entirely stops them, since this is a web app rather than a native app with background push.
- On iPhone, open the deployed link in Safari and use **Share → Add to Home Screen** for a full-screen, app-like experience.

## License

MIT — see [LICENSE](LICENSE).
