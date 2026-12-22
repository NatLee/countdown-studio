[Back to the README](../README.md)

# Development

```bash
npm run dev        # dev server with hot reload
npm test           # Vitest + Testing Library
npm run lint       # ESLint
npm run build      # type-check, then build to dist/
npm run check      # all of the above, as CI runs it
```

The code is small and split by job:

- `src/lib/` holds plain functions with their tests: time-zone math (`zoned.ts`), the countdown
  model (`countdown.ts`), share links (`share.ts`), saving (`storage.ts`) and shortcuts.
- `src/state/` is the reducer for the countdown list and settings.
- `src/hooks/` connects to the browser: the clock tick, the finish alarm, wake lock and keys.
- `src/components/` is the interface; themes live in `src/index.css`, one block of CSS variables each.
- `docs/images/cover.html` is the source of the cover image.

Pull requests run lint, tests, the build and a Docker smoke test. Every push to `main` is
published to GitHub Pages.

## How it works

Nothing on the screen is counted by a timer. The page stores *when* each countdown ends and
works out what to show from the current time, so it cannot drift.

```mermaid
flowchart TD
  saved["Saved in this browser<br/>(localStorage)"] --> state
  link["Share link<br/>?to=… or ?for=…"] --> state
  tabs["Changes made in other tabs"] -->|storage event| state
  state["Countdowns and settings<br/>(end times, not seconds left)"] --> snap
  tick["Clock tick: 4 times a second,<br/>and when the tab comes back"] --> snap
  snap["snapshot(countdown, now)<br/>what to show at this instant"] --> screen["Cards, stage mode, tab title"]
  state --> alarm["One timeout for the soonest end"]
  alarm --> done["Beep, notification, sparks"]
```

A countdown to a moment is stored as a wall-clock time plus a time zone (for example
`2027-01-01T00:00` in `Asia/Taipei`), and the browser's own time-zone data turns that into an
exact instant, daylight-saving changes included. Browsers slow repeating timers down in hidden
tabs (Chrome to once a minute after five minutes), so the finish alarm does not ride on the
screen refresh: it sets a single timeout for the soonest end, which browsers do not throttle
that way.
