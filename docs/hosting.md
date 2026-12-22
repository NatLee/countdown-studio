[Back to the README](../README.md)

# Hosting Countdown Studio

## Quick start

### Use it online

Open the [live demo](https://natlee.github.io/countdown-studio/). That's it.

### Run it on your machine

You need [Node.js](https://nodejs.org/) 22.13 or newer (CI uses the version in `.nvmrc`).

```bash
git clone https://github.com/NatLee/countdown-studio.git
cd countdown-studio
npm ci
npm run dev        # http://localhost:5173
```

### Host it yourself with Docker

```bash
docker compose up --build              # http://localhost:8000
PORT=3000 docker compose up --build    # pick another port
```

The image builds the site and serves it with nginx (about 94 MB, no Node.js inside).

### Put it on any static host

```bash
npm run build      # writes the site to dist/
```

Upload `dist/` anywhere. Asset paths are relative, so it works at the root of a domain or under a
sub-path such as `/countdown-studio/` without any setting.

## Coming from flask-simple-countdown?

This repository used to be `flask-simple-countdown`: a Flask server and a jQuery page that
counted down to New Year. Countdown Studio replaces it and keeps what it did. The New Year
countdown is still there on a first visit (now in your time zone rather than the server's),
the tab title still shows the time left, and the same `beepbeep.mp3` plays at the end.
`docker compose up` still serves it on port 8000. The `/end-time-of-year` JSON endpoint is gone
with the server; the page works the number out itself.
