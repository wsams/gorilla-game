# 🦍 Gorilla Game

[![Play here now](https://img.shields.io/badge/Play%20Here%20Now-▶%20Start%20Game-brightgreen?style=for-the-badge&logo=github)](https://wsams.github.io/gorilla-game/)

![Gameplay Screenshot](screenshot-01.png)

A classic Gorillas-style artillery game, built with pure HTML, CSS, and JavaScript. No build step, no dependencies — just open it and play.

## Features

- Two-player hotseat gameplay on a procedurally generated city skyline
- Adjustable angle and velocity for each throw
- Realistic projectile physics with gravity and randomized wind
- Exploding bananas, an expressive sun, and gorilla victory dances
- Configurable player names, target score, and gravity

## How to Run

Since the game is a single self-contained HTML file, you have a few options:

### Option 1 — Open directly in your browser

Double-click `game.html`, or:

- **Windows (WSL):** `explorer.exe game.html`
- **Linux/macOS:** `open game.html` or `xdg-open game.html`

### Option 2 — Serve locally

```bash
# from the project directory
python3 -m http.server 8000
```

Then visit `http://localhost:8000/game.html`.

## Controls

| Key / Action | What it does |
| --- | --- |
| Angle (0–180°) | Launch angle — 0° is flat toward your opponent, 90° is straight up |
| Velocity (0–360) | Throw power |
| Enter | Submit your throw |
| Wind arrow | Shows wind strength and direction at the bottom of the field |

## How to Play

1. Enter player names, target score, and gravity, then click **Start Game**.
2. Take turns entering an angle and velocity to lob the exploding banana.
3. Account for wind, gravity, and the skyline between you and your opponent.
4. First player to hit the target score wins.

## Deploying

This repo deploys automatically to GitHub Pages on every push to `main` via
[GitHub Actions](.github/workflows/deploy.yml).
