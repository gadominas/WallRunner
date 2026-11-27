# Wall Runner — Session Export, Game Design & Instructions

*Exported 21 November 2026 · Gediminas Siutilas*

Wall Runner is a set of eight body‑controlled games for kids (Coop Chaos, Monster Toss and Wobbly Tower were added later; Monster Toss replaced the earlier Sneeze Monster). It runs on a phone or a laptop with a front-facing camera, which tracks the child's body. A projector (here a Nebula laser projector over HDMI) and an external webcam are optional: they make the picture bigger and let the camera sit apart from the screen. The camera tracks the body, so the child plays by moving: stepping, jumping, squatting, raising hands or a leg. No controller and no install are needed: it's one HTML file that runs in the browser.

- **Repository:** https://github.com/gadominas/WallRunner
- **Website (GitHub Pages):** https://gadominas.github.io/WallRunner/
- **Game:** https://gadominas.github.io/WallRunner/play/
- **Local clone:** `~/playpen/github_gadominas/WallRunner`

---

## 1. Session log

The game was built step by step in one Cowork session. Each request and what was delivered:

| # | Request | Result |
|---|---|---|
| 1 | Projector game: the child moves left/right and jumps to dodge obstacles, Mario Kart style; a webcam watches from the front | Design write‑up (a Claude Doc), setup: laptop → HDMI → projector |
| 2 | "build" | Single‑file HTML5 game: MediaPipe pose tracking, calibration, 3‑lane kart runner, 5 worlds, coins/stars, voice prompts, keyboard fallback |
| 3 | Egg catching game, a small skeleton overlay, camera adjustment | **Egg Catch** game, mini skeleton panel (`B`), camera & movement settings (`A`: zoom, pan, range, centre, smoothing, sensitivity) |
| 4 | Music game controlled by body movement | **Music Stage**: standing zone = chord, hands = instruments, jump = drums, squat = underwater filter |
| 5 | Raised hand/leg changes pitch; standing on one leg changes style; hand movement changes pitch | Hand height = pitch, raised leg = key change, one‑leg hold = next style (pop / rock / disco / lullaby / 8‑bit), fast hand moves = slide whistle |
| 6 | Bird‑scaring game with 2 players and separate scores; background music for eggs | **Shoo, Birds!** (1–2 players), synthesized background songs for Eggs, Birds and later Pac‑Maze |
| 7 | Spotted egg that hatches chicks which follow; a person holding the basket overhead; jump lifts the basket | Farmer with the basket above the head, spotted eggs → chicks that follow, jump lifts the basket |
| 8 | OpenAI TTS commentator: language, player names, style, custom prompt | AI panel (`O`): live commentary (text model + TTS), voice, persona, names, custom instructions, optional camera snapshots |
| 9 | Smaller player, more interesting eggs, hens higher, funnier | Grow, shrink, parachute (slow), rainbow (disco), surprise, chameleon and rotten eggs; hen speech bubbles, farmer reactions, a cow |
| 10 | No subtitles before speech, fewer names, faster speech | Subtitle shown only while the audio plays, a limit on name use, speech speed 1.25× |
| 11 | Farmer at the bottom of the screen | The farmer stands at the very bottom, so eggs fall the full height |
| 12 | How does the motion tracking work / which framework? | Explained: MediaPipe Tasks Vision Pose Landmarker (33 landmarks), in‑browser GPU |
| 13 | Pac‑Man maze: both hands up = up, a leg = down, left/right hand = left/right, absolute directions, find the exit | **Pac‑Maze** with 3 mazes, an on‑screen control pad, absolute directions |
| 14 | Landing page with three.js | 3D floating‑island carousel landing and menu |
| 15 | Egg game in 3D, then all games in 3D | three.js worlds for all five games, aligned with the 2D HUD; 2D fallback |
| 16 | Localization by browser locale | Lithuanian / English from `navigator.languages`, switches live, `T` cycles auto/LT/EN |
| 17 | AI steers the melody in the Music Stage | AI‑composed 4‑bar melodies adapted to the child's movement; built‑in composer without a key; note ribbon; `Y` toggle |
| 18 | How to play on iPhone | Instructions (https hosting, Safari, HDMI adapter, silent switch, Auto‑Lock) |
| 19 | Commit to GitHub, README, screenshots, a real game site | Landing site `index.html`, game in `play/`, README with 7 screenshots, `.nojekyll`; committed locally (pushes are blocked from Cowork, so pushing is done from your own Terminal) |
| 20 | Compact help dialog; pick games with left/right hand instead of side steps | New help card; menu picking by holding one hand up, both hands to start |

---

## 2. Hardware & room setup

- **Minimum:** a phone/tablet or a laptop with a front-facing camera. The device's own screen and camera are enough.
- **Display (optional):** a projector or TV showing the laptop/phone screen. Mirror the display over HDMI.
- **Camera:** the built-in front camera, or an optional external webcam, at chest height, 2–3 m from the player, with the whole body (head to feet) in view.
- **Floor:** about 3–4 m of free space in front of the wall.
- **Light:** a normally lit room; avoid strong light behind the player.
- **Computer:** a laptop from the last few years with Chrome/Edge, or a recent iPhone/iPad with Safari.

### Laptop

1. *(Optional)* Connect to a projector or TV over HDMI.
2. Open https://gadominas.github.io/WallRunner/play/ and allow the camera.
3. Press `F` for full screen.
4. Follow the calibration: stand still → step left → step right → jump.
5. Use `A` to zoom, pan, mirror or move the play zone if the player isn't centred. `B` shows the mini skeleton.

### iPhone / iPad

1. The page must be served over **https**; a file opened from the Files app can't use the camera.
2. Open the game in **Safari** → Share → **Add to Home Screen**.
3. *(Optional, for a projector/TV)* Connect with a **USB‑C to HDMI** (iPhone 15+) or **Lightning Digital AV** adapter. Most Nebula projectors use Chromecast, not AirPlay.
4. Put the phone **sideways** on a tripod; the selfie camera faces the child.
5. Turn the **silent switch off** (otherwise no game sound) and set **Auto‑Lock → Never**.
6. Use an adapter with charge pass‑through. If the phone gets hot, switch off 3D graphics in settings ⚙.
7. Keyboard shortcuts need a Bluetooth keyboard; menus and settings also work by tapping.

---

## 3. Controls

### The player's moves (all games)

| Move | Meaning |
|---|---|
| Step left / right | Change lane / move (inside games) |
| Jump | Jump, lift the basket, drums |
| Squat | Duck, underwater sound |
| **One hand up (hold ~0.5 s)** | Menus: left hand = previous, right hand = next (repeats about every second while held) |
| **Both hands up (hold ~1 s)** | Start a game / continue / back from results |

### Keyboard (for the grown‑up)

| Keys | Action |
|---|---|
| `← →` `↑/Space` `↓` `Enter` `Esc` | Move / jump / squat / start / menu |
| `K` | Keyboard mode (play without a camera) |
| `P` / `F` / `H` | Pause / full screen / help |
| `C` / `A` / `M` | Recalibrate / camera & movement settings / mirror |
| `B` / `D` | Mini skeleton / debug view |
| `N` / `G` / `V` | Sounds / background music / voice prompts |
| `O` / `Y` / `T` | AI panel / AI melodies / language (auto → LT → EN) |
| `+ −` / `[ ]` / `, .` | Speed / round length / jump sensitivity |
| `L` / `S` / `U` | Math gates / free steering / unlock all worlds |
| `Q E` / `Z` / `X` | Music Stage in keyboard mode: hands / leg / style |

Mouse/touch: the ⚙ icon opens settings and the 🎙 icon opens the AI panel. In the 2D menu, tapping left/centre/right means previous/start/next.

---

## 4. Game design

### 4.1 Kart Runner

- **Goal:** drive as far as possible, dodge obstacles, collect coins; earn stars to unlock worlds (6 stars unlock the next world).
- **Worlds:**
  1. Meadow Road (hay bales);
  2. Forest Trail (rocks, logs);
  3. Snow Peak (ice, bars);
  4. Candy City (gifts, balls);
  5. Space Track (asteroids).
  
  Speed rises from world to world.
- **Moves:** step left/right = 3 lanes (or free steering with `S`), jump over logs, squat under bars.
- **Extras:** hearts (lives), shield and magnet power‑ups, optional **math gates** (`L`: run through the correct answer), round length `[ ]` (default 75 s).
- **Look:** a 3D chase camera, low‑poly trees, clouds and kart.

### 4.2 Egg Catch

- **Scene:** 5 hens on a perch at the top of the screen; a farmer at the very bottom holds a basket above his head with both hands.
- **Moves:** walk to move under the eggs; **jump lifts the basket** (catching mid‑jump gives +1); squat.
- **Eggs:**

| Egg | Effect |
|---|---|
| White | +1 |
| Gold | +5 |
| Orange with brown spots | +3, hatches a **chick that follows the farmer** (up to 14) |
| Purple (grow) | Basket grows for 8 s |
| Grey (shrink) | Basket shrinks for 7 s |
| Parachute | Slow motion for 6 s |
| Rainbow | Disco mode for 8 s, points ×2, chicks dance |
| Surprise "?" | Bursts into a rain of small and golden eggs |
| Chameleon | Flips white/green: +3 if caught white, −3 if green |
| Rotten (green) | −3, don't catch it |

- **Fun:** hen speech bubbles ("Cluck!"), farmer reactions, splat words, a cow passing by, background song.
- **Stars:** 1–3 by the share of good eggs caught (≥50 % = 2 stars, ≥80 % = 3 stars). Round length is 60 s by default.

### 4.3 Music Stage

The body is the instrument; everything is synthesized with Web Audio.

| Input | Sound |
|---|---|
| Standing zone (4 zones) | Chord: C 🌞 · Am 🌙 · F 🌸 · G ⭐ |
| **Left hand** up | Melody (piano / synth by style). Hand height = pitch, or with AI melodies on, plays the composed tune in time |
| **Right hand** up | Bell arpeggio; hand height slides it across 3 octaves |
| Fast hand movement | Slide whistle following the hand |
| Raised leg | Key change: higher leg = higher key (+0/2/4/5/7 semitones) |
| **Stand on one leg ~1.6 s** | Next style: Pop 100 bpm → Rock 118 → Disco 116 → Lullaby 76 → 8‑bit 128 |
| Jump | Cymbal, drum roll, confetti |
| Both hands up | "Hooray!", fireworks, audience cheers |
| Squat | Underwater (low‑pass filter) |

- **Stage:** curtains, spotlights, coloured floor zones, a puppet that follows the child, speakers and an audience.
- **AI melodies** (on by default, toggle `Y` or in the AI panel):
  - Each melody is 4 bars = 32 eighth notes. It uses only the C‑major pentatonic notes (C4–C6), so every note fits every chord.
  - The AI is told the style and bpm, where the child's hands mostly are (high or low), how many jumps and celebrations there were, how many melody notes were played, and the previous melody.
  - It steers the tune: high hands → higher notes; lots of jumping → bouncy short notes; lullaby → long notes; a child who plays few notes → a simpler tune; a child who plays a lot → a livelier one.
  - Each melody plays twice, then the next one swaps in. Changing style asks for a fresh melody straight away.
  - Holding the left hand high adds a sparkle octave.
  - A **note ribbon** shows the tune, the playhead and the notes already played (pink), with a funny title ("🤖 AI composed: …").
  - Without a key, or if a request fails, a built‑in composer writes tunes the same way (motif → motif moved up → motif → cadence).
- **Score:** notes played plus variety (both hands, jump, squat, 3+ zones, leg, style change). Round length is 90 s.

### 4.4 Shoo, Birds!

- **Scene:** a park with a power line, a fence, a hedge and a small town behind.
- **Birds:** pigeon, crow, gull and a **golden bird (5 points)**. They fly in and land. If one sits too long it warns, then **poops** on the ground.
- **Moves:** touch a bird with either hand to scare it away. Combos and hats are rewards.
- **2 players:** two puppets (pink and teal) with separate scores. The AI commentator uses player names.
- **Stars:** fewer poops = more stars. Round length is 75 s.

### 4.5 Pac‑Maze

- **Goal:** take Pac from the start to the green **EXIT** in each of 3 mazes, collecting dots and fruit. Faster = more stars.
- **Absolute directions** (no "turn left" thinking):

| Pose | Direction |
|---|---|
| Both hands up | Up |
| Raise a leg | Down |
| Left hand | Left |
| Right hand | Right |

- A single hand must be held ~0.2 s, so raising both hands doesn't read as left/right first.
- An on‑screen control pad lights up the active direction. There is also a background song.

### 4.6 Common features

- **3D graphics** (three.js) for the landing page, the menu and all games, with an automatic 2D fallback. Can be switched off in settings.
- **Results screen** with stars, records and coins; progress is saved in the browser.
- **Voice prompts** in Lithuanian or English (browser speech) for short cues.
- **Pause** when the player leaves the camera view; the game resumes when they come back.

---

## 5. AI features (optional, your own OpenAI key)

Open with `O` (or the 🎙 icon), paste an API key, then save.

| Setting | Notes |
|---|---|
| Commentator on/off | Short spoken lines about what's happening, motivating and funny |
| Language | Same as the game, Lithuanian or English |
| Voice | alloy, ash, ballad, coral, echo, fable, nova, onyx, sage, shimmer, verse, marin, cedar |
| How often | Rarely / normal / often |
| Player 1 / 2 names | Used sparingly |
| Style | Sports commentator, funny cartoon buddy, friendly coach, pirate, robot, grandma, custom |
| Custom instructions | Free text, e.g. "mention our cat Murkis sometimes" |
| Let the AI see the camera | Every third comment sends a small snapshot |
| AI melodies | Music Stage melody composer |
| Advanced | Text model (default `gpt-5.4-mini`), TTS model (`gpt-4o-mini-tts`), speaking speed (1.25×), volume |

- The key is stored only in this browser (`localStorage`) and sent only to `api.openai.com`.
- Game music is turned down while the commentator speaks. The subtitle appears together with the voice.
- If speech fails, the browser voice is used instead.
- `gpt-4o-mini-tts` is scheduled to be retired on 6 January 2027. After that, set a newer TTS model under Advanced.

---

## 6. Technical architecture

- **One file:** `play/index.html` contains all the HTML, CSS and JS, about 320 KB. Libraries load from a CDN:
  - MediaPipe Tasks Vision 0.10.14 (`pose_landmarker_lite`, GPU delegate with CPU fallback, up to 2 poses);
  - three.js 0.187.0.
- **Layers:** a WebGL canvas (`#c3`, 3D worlds) under a 2D canvas (`#c`, HUD and effects). An off‑axis camera maps the z=0 plane to screen pixels, so 2D and 3D line up.
- **Tracking pipeline:**
  1. Pose landmarks (mirrored as an option) pass through One‑Euro smoothing.
  2. Calibration records the centre, left and right positions, the torso length and the jump threshold.
  3. Gestures are measured relative to torso length, so they work for both kids and adults.
- **Gestures:**
  - lanes with hysteresis;
  - jump = hip rise against a rolling baseline;
  - squat = hip drop;
  - hands‑up event = both wrists above the nose for 1 s;
  - per‑hand height and speed;
  - leg lift = ankle/knee height difference.
- **Menus:** body side‑steps are ignored in menus. One raised hand (> 0.3 of full height, held 0.45 s, repeats every 1.1 s) moves the selection; both hands lock single‑hand picking until both are lowered.
- **Audio:** a Web Audio scheduler (25 ms tick, lookahead) for the music engine and the background songs; synthesized drums, bass, pads, leads and sound effects.
- **Storage:** `localStorage['wallrunner'] = { settings, progress }`.
- **Localization:** `TXT.lt` / `TXT.en`, `detectLang()` from `navigator.languages`, live `languagechange`.
- **Privacy:** the camera picture is processed on the device. Only the optional AI snapshot leaves it.

### Repository layout

```
index.html            game website (GitHub Pages landing page)
play/index.html       the game (single self-contained HTML file)
assets/screens/       screenshots: title, menu, runner, eggs, music, birds, pac
README.md             project README with screenshots
.nojekyll             serve files as-is on GitHub Pages
```

---

## 7. Publishing & updating

GitHub pushes are blocked from Cowork, so push from your own Terminal:

```bash
cd ~/playpen/github_gadominas/WallRunner
git push
```

- **Turn on GitHub Pages (once):** Settings → Pages → Deploy from a branch → `main` / root.
- **Update the game:** replace `play/index.html`, then commit and push. Pages refreshes within a minute or two.
- **Run locally:** `python3 -m http.server 8000`, then open http://localhost:8000/play/. The camera works on `localhost` or https.
- **Security:** don't paste GitHub tokens into chats. Revoke any token that was shared and use a fresh one, or the GitHub CLI / SSH.

---

## 8. Troubleshooting

| Problem | Fix |
|---|---|
| "I can't see you" | Whole body in frame, better light, `C` to recalibrate |
| Wrong left/right | `M` toggles the mirror |
| Lanes too sensitive or not sensitive enough | `A` → range, centre shift, hysteresis |
| Jumps not detected / false jumps | `,` `.` jump sensitivity |
| Lag or heat | Switch off 3D graphics in settings; close other tabs |
| No sound on iPhone | Silent switch off; tap once to unlock audio |
| AI silent | Check the key and status in the AI panel (`Test` button); the browser voice is the fallback |
| Camera blocked | The page must be https or localhost; allow camera permission |

---

## 9. Ideas for later

- A back‑camera option and on‑screen buttons for the keyboard shortcuts on iPhone.
- Keep the screen awake automatically (Wake Lock API).
- More two‑player modes (Egg Catch race, Music duet).
- Chess move projector, a separate project on the same projector and webcam setup.
