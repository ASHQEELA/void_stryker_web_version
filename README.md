# VOID STRYKER — Browser Edition

This folder is a browser-native port of the original Python/Pygame + PyOpenGL project.
It runs with plain HTML/CSS/JavaScript + Canvas 2D, so it can be hosted free on GitHub Pages, Netlify, Cloudflare Pages, or itch.io.

## Run locally

Open `index.html` directly, or use a local web server:

```bash
python -m http.server 8000
```

Then open http://localhost:8000

## GitHub Pages (free)

1. Create a new GitHub repository, e.g. `void-stryker-web`.
2. Upload all files from this folder to the repository root.
3. In the GitHub repository go to **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select **main** and **/(root)**, then Save.
6. GitHub will publish a URL like: `https://USERNAME.github.io/void-stryker-web/`.

## Controls

- WASD / Arrow keys: move
- Space: shoot
- P / Esc: pause/resume
- Enter: start/restart
- Touch controls are shown on phones/tablets

## Notes

The original PyOpenGL drawing code cannot run directly in a normal browser. This version preserves the core game loop, enemy types, wave progression, boss phases, power-ups, scoring/combo system, particles, HUD, and background music while replacing desktop-only rendering and input with browser APIs.
