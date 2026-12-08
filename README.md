# AI Invaders

An 8-bit Space Invaders-style browser game. You play as Claude and shoot down waves of ChatGPT, then face GPT-∞ and a final super level against GPT and Gemini.

**[Play in your browser](https://whyuxavier.github.io/ai-invaders/)**

<p>
  <img src="screenshots/desktop.png" alt="Gameplay on desktop" width="72%">
  <img src="screenshots/mobile.png" alt="Gameplay on a phone" width="24%">
</p>

## Screenshots

| Start instructions | Settings |
|---|---|
| <img src="screenshots/intro.png" alt="Controls shown at the start of the first game" width="100%"> | <img src="screenshots/settings.png" alt="Settings panel with character color, sound and about tabs" width="100%"> |

## Gameplay

The game has three enemy waves, a boss, and a super level.

1. **Waves 1–3: GPT-3.5, GPT-4, GPT-5.** Four rows of ChatGPT invaders move side to side and drop a row each time they reach the edge. They fire back at random. Each wave is faster than the last.
2. **Boss: GPT-∞.** A single boss moves across the top of the screen and fires three projectiles at a time. Once it is hit enough times it goes into a faster "rage" mode.
3. **Super level: GPT + Gemini.** Two bosses share the screen. They take turns swapping sides every few seconds, with an "ОБМІН!" warning before each swap. Your lives are restored at the start of this level.

If an invader reaches your row, or you run out of the three lives, the game is over. Beat the super level and Claude wins.

**Scoring:** 10 points per invader, 5 per boss hit, 500 for destroying a boss. Your best score is saved on the device.

## Controls

| Action | Keyboard | Mouse | Touch |
|---|---|---|---|
| Move | `←` `→` or `A` `D` | — | ◀ ▶ buttons |
| Fire | `Space` or `Enter` | Click the playing field | FIRE button or tap the playing field |
| Pause / settings | `P` or `Esc` | ⚙ button | ⚙ button |
| Toggle sound | `M` | Sound button in settings | Sound button in settings |
| Start | Any key | Click the field | Tap the field |

On a computer with a mouse or keyboard, the on-screen buttons are hidden. On touch devices they appear under the playing field.

## Features

- **Leaderboard.** The top 10 scores are shared online through Firebase Realtime Database. Each player name keeps only its best score. Names are limited to 12 characters and a short list of banned words is blocked.
- **Offline fallback.** If the leaderboard cannot be reached, scores are saved locally and the table is labelled "My records (offline)".
- **Character color.** Eight colors for your Claude ship, chosen in settings.
- **Sound toggle.** On or off, saved on the device.
- **Start instructions.** The controls are shown on the first launch and disappear as soon as you press a key or tap.
- **Installable.** It works as a Progressive Web App. Chrome and Edge offer an install button in settings; on iPhone use Share → Add to Home Screen.
- **Responsive.** The playing field scales to the window, and the layout works on phones, tablets and large monitors.

## Running locally

The whole game is one file, `index.html`. HTML, CSS and JavaScript are all inside it, and there is no build step.

Open it with any static file server, for example:

```bash
cd ai-invaders
python3 -m http.server 8000
```

Then go to `http://localhost:8000`. Opening the file directly with `file://` works for playing, but the service worker (offline caching and installation) only runs over `http://` or `https://`.

## Project structure

```
ai-invaders/
├── index.html            # the whole game: markup, styles and script
├── sw.js                 # service worker: offline cache for the PWA
├── manifest.webmanifest  # PWA metadata (name, colors, icons)
├── icon-192.png          # app icons
├── icon-512.png
└── screenshots/          # images used in this README
```

## Technical notes

- **Rendering:** a single `<canvas>` of 400 × 500 logical pixels, drawn with `requestAnimationFrame`. Sprites are 10 × 8 and 12 × 10 pixel grids, drawn as filled rectangles. `image-rendering: pixelated` keeps them sharp when scaled.
- **Game loop:** the update step uses a time step capped at 50 ms, so the game does not jump after the tab has been in the background.
- **Input:** keyboard events, pointer events for the on-screen buttons and the canvas, and a `visibilitychange` listener that pauses the game when the tab is hidden.
- **Sound:** generated with the Web Audio API (oscillator beeps), so there are no audio files.
- **Storage:** `localStorage` keys
  - `cvg_best`: best score on this device
  - `cvg_lb`: offline leaderboard
  - `cvg_name`: last player name
  - `cvg_color`: chosen ship color
  - `cvg_sound`: sound on or off
  - `cvg_seen`: whether the start instructions have been shown
- **Leaderboard:** the game reads and writes a Firebase Realtime Database over its REST interface. The database URL is in the source. Access depends on the database security rules, so keep write rules restricted in your Firebase project.
- **Service worker:** network-first for same-origin GET requests, with the cache as fallback. Firebase and other external requests are not cached.
- **Unfinished code:** the script contains an optional "auto-fire" unlock path that is turned off in this build (its payment and check URLs are empty). It is not reachable from the interface.

## Deployment

The site is published with GitHub Pages from the `main` branch. Because the game is a single static file, no server or build is needed.
