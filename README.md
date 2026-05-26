# pomo — Focus Timer

A clean, minimal Pomodoro timer with configurable sessions, audio cues, and daily session history.

## Running Locally

**Option 1 — No install needed (fastest):**

Open `index.html` directly in your browser. That's it. The entire app is a single HTML file with no build step or dependencies.

```bash
# macOS
open index.html

# Linux
xdg-open index.html

# Windows
start index.html
```

**Option 2 — Local dev server (if you prefer one):**

```bash
npx serve .
# then open http://localhost:3000
```

Or with Python:

```bash
python3 -m http.server 8080
# then open http://localhost:8080
```

## Features

- Configurable focus and break durations (1–99 min)
- Start / Pause / Resume / Reset controls
- Spacebar to start/pause, R to reset
- Progress bar drains in real time
- Audio cue (via Web Audio API — no files) when a cycle ends
- Auto-transitions: focus → break → focus
- Daily session history persisted in localStorage
- History clears automatically on a new calendar day
- Fully responsive down to 360px

## Stack

Vanilla HTML, CSS, and JavaScript — no frameworks, no build tools, one file.
