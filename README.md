# Orbit Escape: 275

A smooth touch-first browser game for iPhone, iPad, and desktop, inspired by a black dot-and-spoke number wheel.

## Play

Rotate the orbit wheel and catch falling numbered dots on matching numbered spokes. Correct catches add points and build combo. Wrong catches hit your lives. Keep the orbit alive as long as possible.

## Features

- Fullscreen responsive layout for phone, iPad, and desktop
- Plain HTML, CSS, and JavaScript, with no build step
- Smooth canvas rendering with device-pixel-ratio scaling
- Touch drag rotation plus on-screen rotate buttons
- Score, combo, lives, best score, pause, restart, and game over states
- Procedural Web Audio sound effects
- Particle bursts, screen flash, shake feedback, and vibration on supported devices
- GitHub Pages deployment workflow included

## Local Run

Open `index.html` directly, or run a tiny local server:

```bash
node server.js
```

Then open:

```text
http://127.0.0.1:4173/
```

## GitHub Pages

This repository includes `.github/workflows/pages.yml`. After pushing to `main`, GitHub Actions deploys the static site from the repository root to GitHub Pages.

If Pages is not enabled yet, open the repository on GitHub, go to **Settings > Pages**, and set the source to **GitHub Actions**.
