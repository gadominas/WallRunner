# 🏃 Wall Runner

**Body-controlled games for kids.** Play on a phone or a laptop with a front-facing camera — or project the game onto a wall for the big version. You play by moving: step, jump, squat, raise your hands or stand on one leg. Everything runs in one browser tab — no controller, no install, no server.

### ▶ [Play now](https://gadominas.github.io/WallRunner/play/) · 🌐 [Game site](https://gadominas.github.io/WallRunner/)

![Wall Runner title screen](assets/screens/title.png)

## The games

![Game menu with floating 3D islands](assets/screens/menu.png)

| | |
|---|---|
| ![Kart Runner](assets/screens/runner.png) | **🏎 Kart Runner** — race through five worlds (meadow, forest, snow, candy city, space). Step left/right to change lanes, jump over logs, squat under bars. Collect coins and stars to unlock worlds; optional maths gates. |
| ![Egg Catch](assets/screens/eggs.png) | **🥚 Egg Catch** — the farmer holds a basket overhead; walk under falling eggs and jump to lift the basket. Spotted eggs hatch into chicks that follow you; magic eggs grow/shrink the basket, slow time or start a disco. |
| ![Coop Chaos](assets/screens/coop.png) | **🐔 Coop Chaos** — eggs roll down four shelves (two left, two right, high and low). Step to a side and raise or lower your hands to hold the basket at the right shelf. All the Egg Catch eggs are here, plus a blue "!" egg that turns the chicks into big cross hens that chase you — jump to shoo them. |
| ![Monster Toss](assets/screens/toss.png) | **🍎 Monster Toss** — a furry monster throws things high into the air. Walk under the food and catch it with your head (apples, bananas, oranges, strawberries, watermelon, golden apples); dodge fireballs, rocks and old boots — they cost points, make you sad and leave soot on you. Raise both hands and the monster gets so happy it throws a huge burst at once: risky, but fruit counts double. |
| ![Wobbly Tower](assets/screens/tower.png) | **🧱 Wobbly Tower** — stand on one leg and a numbered wooden block drops onto the tower every second. Wobble and the tower sways; wobble too much and it tips into a giant strawberry jelly or chocolate pudding — SPLOSH! Twelve blocks is sky high: balloons carry the tower away. |
| ![Music Stage](assets/screens/music.png) | **🎵 Music Stage** — the body is the instrument. Standing position picks the chord, the left hand plays melody, the right hand bells, a raised leg shifts the key, standing on one leg changes style (pop, rock, disco, lullaby, chiptune), jumping fires the drums. With AI on, the left hand plays melodies the AI composes live. |
| ![Shoo, Birds!](assets/screens/birds.png) | **🐦 Shoo, Birds!** — touch landing birds with your hands before they start pooping. 1 or 2 players, each with their own puppet and score. |
| ![Pac-Maze](assets/screens/pac.png) | **🍒 Pac-Maze** — find the exit of three mazes. Absolute directions: both hands up = up, raise a leg = down, left hand = left, right hand = right. |

## How it works

- **Pose tracking:** [MediaPipe Pose Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker) (33 body landmarks, up to 2 people) runs in the browser on the GPU. The camera picture never leaves the device.
- **Gestures:** measured relative to the player's torso length, so they work for kids and adults; a short calibration (stand, step left, step right, jump) adapts to the room. One-Euro filtering smooths the motion.
- **Graphics:** [three.js](https://threejs.org) 3D worlds with an off-axis camera so the 2D HUD lines up with the 3D scene; automatic 2D fallback.
- **Sound:** all music and effects are synthesized live with the Web Audio API.
- **Languages:** Lithuanian and English, following the browser language (<kbd>T</kbd> to switch).

## Optional AI (your own OpenAI key)

Open the AI panel with <kbd>O</kbd>, paste an OpenAI API key, and enable:

- **🎙 Live commentator** — short spoken comments on what's happening (text model + TTS), with selectable voice, persona (sports, cartoon, coach, pirate, robot, grandma), player names and custom instructions.
- **🎼 AI melodies** — in the Music Stage the AI composes 4-bar pentatonic tunes and adapts them to the child's movement (hand height → register, jumping → rhythm, how many notes they play → complexity). A built-in composer is used without a key. Toggle with <kbd>Y</kbd>.

The key is stored only in the browser (`localStorage`) and sent only to `api.openai.com`.

## Setup

**Hardware:** a phone/tablet or a laptop with a front-facing camera, and ~3 m of free floor. That's all you need.

**Optional:** a projector or TV for a bigger picture, and an external webcam if the laptop has no built-in camera or you want to place the camera separately.

1. *(Optional)* Connect the laptop to a projector or TV over HDMI.
2. Open the [game](https://gadominas.github.io/WallRunner/play/) in Chrome/Edge (https is required for the camera) and allow camera access.
3. Put the laptop/phone (or webcam) at chest height, 2–3 m from the player, with the whole body in view.
4. Go full screen: tap the ⛶ button (bottom right), or on a phone/tablet just tap the screen; <kbd>F</kbd> on a laptop.
5. Pick a game. A short calibration (stand still with hands up, step left, step right, jump) runs before **every** game, so it fits whoever is playing and wherever the phone stands. A grown-up can press *Skip* or <kbd>Esc</kbd> to reuse the last one.

**iPhone/iPad:** open the game in Safari → *Add to Home Screen*, hold the phone sideways with the selfie camera facing the player (optionally connect a projector or TV with a USB‑C/Lightning to HDMI adapter), turn the silent switch off and set Auto-Lock to *Never*.

### Body controls in menus

- **One hand up:** pick the previous/next game or world.
- **Both hands up:** a progress bar fills for 1.5 s, then the game starts.
- **Both hands up + one leg lifted for 5 s:** leave the game and go back to the menu. A ring with a countdown shows the progress.

### Keyboard (for the grown-up)

| Keys | Action |
|---|---|
| <kbd>←</kbd> <kbd>→</kbd> <kbd>Enter</kbd> <kbd>Esc</kbd> | Menu; with <kbd>K</kbd> (keyboard mode) arrows/space/↓ also play |
| <kbd>C</kbd> / <kbd>A</kbd> / <kbd>M</kbd> | Recalibrate / camera & movement settings / mirror |
| <kbd>B</kbd> / <kbd>D</kbd> | Mini skeleton / debug view |
| <kbd>O</kbd> / <kbd>Y</kbd> / <kbd>T</kbd> | AI panel / AI melodies / language |
| <kbd>N</kbd> / <kbd>G</kbd> / <kbd>V</kbd> | Sound / background music / voice prompts |
| <kbd>P</kbd> / <kbd>F</kbd> / <kbd>H</kbd> | Pause / full screen / help |
| <kbd>+</kbd> <kbd>−</kbd> · <kbd>[</kbd> <kbd>]</kbd> · <kbd>,</kbd> <kbd>.</kbd> | Speed · round length · jump sensitivity |
| <kbd>Q</kbd> <kbd>E</kbd> <kbd>Z</kbd> <kbd>X</kbd> | Music Stage in keyboard mode: hands, leg, style |

## Project layout

```
index.html          game website (GitHub Pages landing page)
play/index.html     the game – a single self-contained HTML file
assets/screens/     screenshots
```

To run locally, serve the folder over http(s) (the camera needs a secure context or `localhost`):

```bash
python3 -m http.server 8000   # then open http://localhost:8000/play/
```

## Hosting

GitHub Pages: *Settings → Pages → Deploy from a branch → `main` / root*. The site appears at `https://gadominas.github.io/WallRunner/`.
