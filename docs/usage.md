[Back to the README](../README.md)

# Using Countdown Studio

## What it does

- **Many countdowns at once.** Count down to a date and time in any time zone (optionally every
  year), or run timers you can start, pause, reset and stretch by a minute.
- **One-click presets.** Pomodoro (25 min), Break (5 min), Meeting (30 min), Exam (2 h) and New Year.
- **Stage mode.** One countdown, full screen, as big as the screen allows, with a progress ring.
  The controls hide when the mouse rests.
- **Four themes.** Neon, Minimal, Flip (split-flap cards that really flip) and LED.
- **When time is up:** the original beep (with volume and mute), an optional browser notification
  when you are in another tab, and a burst of sparks. The sparks and the flip animation stay off
  if your system asks for reduced motion.
- **Share by link.** Running timers are shared as their end time, so everyone sees the same countdown.
- **It remembers.** Countdowns and settings are saved in your browser and follow you across tabs:
  open stage mode in a second window on the projector and control it from your laptop.
- **Keeps the screen on** while a timer runs or stage mode is open (Screen Wake Lock).
- **Never drifts.** Every number is worked out from timestamps, so a countdown is still exact
  after your laptop sleeps or the browser slows down a background tab. The alarm still goes off
  on time when the tab is hidden.

## Stage mode

Select a countdown and press <kbd>F</kbd> (or the expand button on its card). Press <kbd>Esc</kbd>
to leave. <kbd>←</kbd> and <kbd>→</kbd> switch between countdowns without leaving the stage.

![Stage mode in the Flip theme: the cards flip from 00:03 to 00:00, then "Time's up!" with sparks](images/stage-flip.gif)

## Keyboard shortcuts

Shortcuts act on the selected countdown (the one with the highlighted border). They pause while
you type in a field, and they leave <kbd>Ctrl</kbd>/<kbd>⌘</kbd> combinations to the browser.
Press <kbd>?</kbd> in the app to see this list.

| Key | What it does |
| --- | --- |
| <kbd>Space</kbd> | Start or pause the selected timer |
| <kbd>R</kbd> | Reset the selected timer |
| <kbd>+</kbd> / <kbd>−</kbd> | Add or take off a minute |
| <kbd>F</kbd> | Stage mode: the selected countdown, full screen |
| <kbd>Esc</kbd> | Leave stage mode or close a dialog |
| <kbd>←</kbd> / <kbd>→</kbd> | Select the previous / next countdown |
| <kbd>N</kbd> | New countdown |
| <kbd>E</kbd> | Edit the selected countdown |
| <kbd>S</kbd> | Share the selected countdown |
| <kbd>T</kbd> | Next theme |
| <kbd>M</kbd> | Sound on / off |
| <kbd>?</kbd> | Show the shortcuts |

## Share links

The share button builds the link for you, but the format is simple enough to write by hand.
Opening a link adds the countdown to the visitor's list (once; opening it again just selects it).

| Parameter | Meaning | Example |
| --- | --- | --- |
| `to` | A wall-clock time, read in `tz` | `to=2027-01-01T00:00` |
| `to` | …or an exact instant (`Z` or `±hh:mm` at the end) | `to=2026-11-04T09:30:00Z` |
| `tz` | IANA time zone for `to`; defaults to the visitor's | `tz=Asia/Taipei` |
| `repeat` | `yearly` rolls over to the same date next year | `repeat=yearly` |
| `for` | A timer length in `d`, `h`, `m`, `s` (instead of `to`) | `for=1h30m` |
| `title` | The label | `title=Launch+day` |

Examples (replace the address with yours):

```text
https://natlee.github.io/countdown-studio/?to=2027-01-01T00:00&tz=Asia/Taipei&repeat=yearly&title=New+Year
https://natlee.github.io/countdown-studio/?to=2026-11-20T09:00&tz=America/New_York&title=Product+launch
https://natlee.github.io/countdown-studio/?for=25m&title=Focus
```

A link with a mistake in it (say `for=soon`) does not break the page: it says what is wrong and
leaves your list alone.

## Themes

Pick one in the header or in Settings, or press <kbd>T</kbd>.

![The same countdowns in stage mode in each theme: Neon, Minimal, Flip and LED](images/themes.png)
