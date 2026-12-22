<p align="center">
  <img src="docs/images/cover.png" alt="Countdown Studio: a big glowing 14:32 inside a progress ring, next to four theme swatches" width="100%">
</p>

# Countdown Studio

[![Deploy to GitHub Pages](https://github.com/NatLee/countdown-studio/actions/workflows/deploy.yml/badge.svg)](https://github.com/NatLee/countdown-studio/actions/workflows/deploy.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-34f5d0)](LICENSE)
![React 19](https://img.shields.io/badge/React-19-61dafb)
![TypeScript](https://img.shields.io/badge/TypeScript-6-3178c6)
![Tailwind CSS 4](https://img.shields.io/badge/Tailwind_CSS-4-38bdf8)

Countdown Studio keeps several countdowns running side by side: to a moment in any time zone
(a launch, an exam, New Year) or for a length of time (a pomodoro, a meeting). Put any of them
on a full-screen stage with digits you can read from the back of the room, send it to someone
as a link, and get the beep when time is up. There is no account and no server: everything runs
and stays in your browser.

**Live demo: <https://natlee.github.io/countdown-studio/>**

![Six countdowns in the Neon theme: New Year, a running Focus timer, a launch in New York, a paused exam, a ready tea timer and a finished standup](docs/images/studio.jpg)

## What it does

- **Many countdowns at once**: a date in any time zone, or a timer you can start, pause and stretch.
- **Stage mode**: one countdown, full screen, readable from the back of the room.
- **Four themes**: Neon, Minimal, Flip (split-flap cards that really flip) and LED.
- **Share by link**: running timers are shared as their end time, so everyone sees the same countdown.
- **Never drifts**: still exact after your laptop sleeps, and the alarm goes off on time in a hidden tab.
- **It remembers**: control the projector's window from your laptop's, no account needed.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/stage-flip.gif" alt="Stage mode with the Flip theme" width="100%">
      <br><b>Stage mode</b><br>Full screen, with a progress ring or flip cards
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/themes.png" alt="The four themes: Neon, Minimal, Flip and LED" width="100%">
      <br><b>Themes</b><br>Neon, Minimal, Flip and LED
    </td>
  </tr>
</table>

## Quick start

Open the [live demo](https://natlee.github.io/countdown-studio/). That's it.

To run it on your machine you need [Node.js](https://nodejs.org/) 22.13 or newer:

```bash
git clone https://github.com/NatLee/countdown-studio.git
cd countdown-studio
npm ci
npm run dev        # http://localhost:5173
```

You can also [host it with Docker or on any static host](docs/hosting.md#quick-start).

## Documentation

| Page | What's in it |
|---|---|
| [Using it](docs/usage.md) | Every feature, stage mode, keyboard shortcuts, share links, themes |
| [Hosting it](docs/hosting.md) | Docker, static hosts, moving from flask-simple-countdown |
| [Development](docs/development.md) | How it stays exact, project layout, checks |

## License

[MIT](LICENSE)
