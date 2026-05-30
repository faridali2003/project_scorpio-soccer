# Project Scorpio: Soccer Stadium

Standalone browser **7v7 3D soccer match** from the [Project Scorpio](https://github.com/faridali2003/project_scorpio) series.

**Slug:** `project_scorpio__soccer`

## Screenshots

| Pre-match screen | Live 7v7 match |
|------------------|----------------|
| ![Pre-match](docs/screenshots/02-stadium.png) | ![Match](docs/screenshots/01-match.png) |

## Features

- FIFA-scale stadium (GLB arena)
- 7v7 teams with AI teammates and opponents
- Offside, set pieces, match phases
- Xbox controller + keyboard support
- Day/night stadium lighting
- Built with **React + Three.js**

## Run locally

```bash
npm install
npm start
```

Open **http://localhost:3000** on your machine.

## Controls

- **WASD / left stick** — move
- **Shift / RB** — sprint
- **Space / B** — pass / tackle context
- **E / X** — shoot
- **Q / Y** — switch player
- See in-game **Controls** panel for the full map

## Tech highlights

- Stadium loaded from `public/games/soccer/stadium.glb`
- Match director, set pieces, and goalkeeper AI modules
- FIFA-style camera and possession system
- Procedural pitch overlay + day/night lighting

## Part of Project Scorpio

| Repo | Role |
|------|------|
| [project_scorpio](https://github.com/faridali2003/project_scorpio) | Full storefront platform |
| **project_scorpio-soccer** (this repo) | Standalone soccer game |

## Security

- No backend required — browser-only
- No secrets or `.env` needed
- Do not commit personal files or API keys

## Author

**faridali2003** — portfolio / game dev demo. Not affiliated with EA, FIFA, or Steam.
