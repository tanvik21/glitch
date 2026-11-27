# GLITCH: Outrun the System — README

## Overview

**GLITCH: Outrun the System** is a futuristic sci-fi action game developed for the Intel AI PC retail experience. It targets Gen Z walk-in customers at stores such as Croma, Reliance Digital and Vijay Sales in India.

The player escapes the corrupted city of NEON-7 with CORE (a personal AI companion) while being hunted by NEXUS (a corrupted AI controlling the city). Actual on-device AI inference runs throughout the experience, demonstrating the value of local AI processing in a way that is engaging and intuitive — without lecturing the player.

---

## Quick Start

No build tools or npm required. Run directly with Python:

```
cd glitch
python -m http.server 8003 --bind 127.0.0.1
```

Open **http://127.0.0.1:8003** in Chrome or Edge (Chromium recommended).

Press **F11** for full screen in a retail kiosk setting.

---

## Controls

| Key / Input         | Action              |
|---------------------|---------------------|
| W / ↑               | Move forward        |
| A / ←               | Move left           |
| S / ↓               | Move backward       |
| D / →               | Move right          |
| SPACE               | Jump                |
| SHIFT               | Sprint              |
| C                   | Dodge               |
| Left Click          | Fire weapon         |
| E                   | Interact / Activate |
| Q                   | Scan route          |
| F                   | Use imported power  |
| R                   | Activate Overdrive  |
| ESC                 | Pause / Resume      |

Arrow keys are supported as an alternative to WASD for first-time players.

---

## Game Modes

- **Quick Run** (~90 seconds): Intro → Tutorial → NEXUS Pursuit → Hardware Shift → Reality Import → Extraction → Reality Check
- **Full Experience** (~180 seconds): All of the above with extended combat, more enemy encounters, and an expanded final confrontation

---

## Runner Classes

| Class              | Speed | Special Ability                     |
|--------------------|-------|-------------------------------------|
| Student            | 7.5   | Vision duration ×2 (8 seconds)      |
| Creator            | 7.5   | Rewrite cooldown −40%               |
| Gamer              | 10    | Speed +30%, fire rate +25%          |
| Professional       | 7.5   | Regenerating shield (30 HP)         |
| Everyday Explorer  | 8.5   | Reduced damage, aim assist          |

---

## AI Features (Actual, Not Simulated)

### Movement Predictor (Brain)
- 4→8→4 MLP with ReLU hidden layer
- Trained on synthetic movement sequences
- Runs actual JS inference at every 0.4-second interval
- Output directly influences NEXUS Hunter interception logic
- Online adaptation: updates weights from real player behaviour during play

### ONNX Runtime Web (Reality Import)
- Loaded from CDN: `onnxruntime-web@1.19.2`
- Attempts SqueezeNet 1.1 from ONNX Model Zoo
- Execution backends tried in order: WebGPU → WASM
- Falls back to colour analysis if model unavailable
- All inference runs locally — no data uploaded

### Hardware Shift (Local AI Demo)
- Triggers actual JS neural net inference
- Reports real measured latency in milliseconds
- Demonstrates that the AI task completes without a network request

---

## Project Structure

```
glitch/
├── index.html      — Main HTML shell (all screens)
├── style.css       — Complete professional dark sci-fi UI
├── game.js         — Game controller, loop, input, HUD, screens
├── scene.js        — Babylon.js 3D scene engine (CDN loaded)
├── ai.js           — Brain MLP, ONNX recognizer, color fallback
├── config.js       — Classes, budgets, recommendations, DNA
├── sw.js           — Service worker (offline caching)
├── test.js         — 24 unit tests (Node.js)
├── icon.svg        — Custom GLITCH favicon
└── README.md       — This file
```

---

## Running Tests

```
node test.js
```

Expected output: **24 passed, 0 failed**

---

## Deployment

See **DEPLOYMENT.md** for complete deployment instructions including Netlify, Vercel, and self-hosted options.

---

## Known Limitations

See **KNOWN_LIMITATIONS.md** for a complete list of verified and unverified features.

---

## Version

v5 — Complete redesign. Babylon.js 3D rendering, ONNX Runtime Web, full gameplay loop, cinematic intro, character selection, tutorial, mission system, HUD, Reality Import, Hardware Shift, extraction, Reality Check, and Intel recommendations.
"# glitch" 
