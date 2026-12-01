# Wall Runner — Session Export, Game Design & Instructions

*Exported 21 November 2026 · Gediminas Siutilas*

Wall Runner is a set of ten body‑controlled games for kids (Coop Chaos, Monster Toss, Wobbly Tower and Tears & Embers were added later; Monster Toss replaced the earlier Sneeze Monster). It runs on a phone or a laptop with a front-facing camera, which tracks the child's body. A projector (here a Nebula laser projector over HDMI) and an external webcam are optional: they make the picture bigger and let the camera sit apart from the screen. The camera tracks the body, so the child plays by moving: stepping, jumping, squatting, raising hands or a leg. No controller and no install are needed: it's one HTML file that runs in the browser.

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
| 21 | New game from a design document: Tears & Embers; credit who made each game; funny loading screens; an on-screen hint for leaving a game | **Tears & Embers** (see 4.6); author credits (Ieva; Coop Chaos and Pac‑Maze by Gediminas) on the menu and loading screens; a loading screen with a cartoon gag per game; an exit reminder in every game |
| 22 | Hints must not stay on screen; calibrate only once; Tears & Embers: catch a crying face and use it to put out fire faces, add size-changing dynamics; Pac‑Maze and Coop Chaos flat | Every how-to hint fades after the first seconds; calibration is reused; Tears & Embers reworked (lava only, carry the crying face, merging, mega split, 🍄 🧪 🧊 🐌 🌶️); Pac‑Maze and Coop Chaos drawn in 2D |
| 23 | Looping game menu; reset one game's score by jumping 3 times or with the keyboard; kid-friendly achievements (active minutes → ages) instead of scores | Menu loops both ways; 3 jumps or `R R` resets the selected game; minutes of moving per game climb Stone → Bronze → Iron → Castle → Golden → Space Age, shown on the menu and the results screen with jumps, steps and hands counts |
| 24 | Possibility to play in two | Tears & Embers co-op for 2 players: each child carries their own crying face, shared lava and score; player 2 joins or leaves by stepping in or out of the picture |
| 25 | Update the site, newest games first, light mobile mode | Site cards, README and the in-game menu list the newest games first (Tears & Embers, Wobbly Tower, Monster Toss, Coop Chaos, then the originals) and the menu opens on the newest game; new screenshots of the flat Coop Chaos and Pac-Maze and of the 3D menu; on phones/tablets (coarse pointer, or `?mobile=1`) three.js is not loaded, every game is 2D and the menu is a still tap grid |
| 26 | Wobbly Tower fixes, Music Stage opening | Wobbly Tower: the balancing pose (hands up + one leg) no longer triggers the exit — there the exit is hands up with both feet down; foot down makes the tower fall apart (−2); wobble is more sensitive. Music Stage: front curtains sweep open with applause when the show starts |
| 27 | Music Stage: track fingers | MediaPipe Hand Landmarker (loaded only for Music Stage) runs on a crop around each wrist, one hand per frame; finger count: left = pitch in pentatonic steps, right = instrument (drum, flute, piano, 8-bit, buzzy, bells); hands up wide/close = tempo ×1.45 … ×0.7; keyboard 0–5 = instrument |
| 28 | Ieva's notebook as the game story | Photo of Ieva's Tears & Embers notebook design added to the website card, README and the game's loading screen (pinned polaroid) |
| 29 | Modern, dynamic website | Site rebuilt: animated hero (bouncing title letters, floating game characters, mouse-tilted screenshot), game marquee, compact card grid with filters (balance, catch, music, 2 players, by author), featured newest game with Ieva's story and quick facts, scroll reveals, emoji bursts on clicks; reduced-motion respected |
| 30 | Ultra graphics + better settings | Graphics level 2D / Good 3D / Ultra (GTAO ambient occlusion, bloom, MSAA, 4K PCF-soft shadows, RoomEnvironment reflections, smooth shading) with Auto that follows the FPS until the user picks a level; settings rebuilt with tabs (Game · Movement · Camera), touch-sized buttons and a layout that fits phones and desktops |
| 31 | Settings layout pass | One control column per settings tab (same width and right edge for toggles, arrows and action buttons); long values are fitted between the arrows; Recalibrate / Reset get real buttons |
| 32 | All games rebuilt for Ultra with real assets | Shared Ultra "skins": each 3D world lists Poly Haven CC0 textures, an HDRI and models that load only on Ultra, swap in over the drawn materials (keeping their tiling and scrolling) and swap back on Good; models replace stubs fitted to their boxes; the auto tuner waits while they load. The 2D games get photo textures painted over their shapes. Fixed a shadow on the kids' heads that looked like a beard. Website: drag-to-compare Good vs Ultra demo for all nine games |
| 33 | Play again after a game | Results screen: both hands up replays the same game (the kart goes on to the world it unlocked), one hand up goes to the menu (only after both hands were down once), Enter / Esc and tappable buttons; the hands+leg exit gesture no longer runs there |
| 34 | How Many? (counting race) | New game: animals parade (hats, a hiding bush, sneezes); kids answer by showing fingers – the hand model now reads up to two children, one raised hand per camera frame in turn, from crops around each wrist. First stable right answer wins; wrong answers lock briefly; the leader holds longer. One child races Professor Owl, whose speed adapts. The game computes every answer; the AI only picks twist, animal and a joke (whitelisted) and never hears the answer before the reveal |
| 35 | How Many?: 1 or 2 players + hand debug | Start screen: left hand / tap / key 1 = one child vs Professor Owl, right hand / key 2 = two children (waits for both, player 1 = the child on the left, swapped before any points). D or the 🖐 button opens a hand window: the 224 px crop the hand model sees per raised hand, its 21 points and bones, open (green) / folded (red) fingers, the number and the hit rate; Music Stage shows the same window |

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
- **3D look (realistic redesign):** CC0 assets from Poly Haven in `assets/eggs/` (see `CREDITS.md`):
  - the *Noon Grass* HDRI gives image-based lighting, and a 90° slice of the same panorama is the photo backdrop (on a cylinder around the camera, so the perspective matches);
  - glTF models: wicker basket (the farmer's basket), wooden bucket, crate, tree stump, ferns and grass clumps;
  - PBR textures: leafy grass ground, dirt path, weathered planks for the fence, perch and barn.

  The hens, eggs and farmer stay procedural, since the game and the child's body animate them. Four small custom shaders are patched into the standard materials, so shadows and tone mapping still work:
  - a speckled eggshell with a translucent warm rim;
  - scalloped feathers with sheen;
  - wind sway on the grass and ferns;
  - ground that fades into the photo with distance.

  The world builds immediately with stand-ins and swaps in the models as they load (about 7 MB, once). If the assets fail to load, it still works.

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

### 4.6 Tears & Embers

*by Ieva.* **Origin:** Ieva designed it in her notebook — faces on a fallen log over a pit marked LAVA, and the Lithuanian game words DEGA (it burns), GESINA (puts it out), VERKETS (crying), LAVA (photo: `assets/story/tears-embers-notebook.jpg`, also shown on the game's loading screen and on the website).

The player runs along a fallen log over a **lava** canyon. **Fire faces** and **crying faces** fall from the sky.

- **Running:** the calibrated walking range maps onto the log, which has 5 zones.
- **Lava:** a thermometer from 0 % to 100 % (it starts at 15 %). A fire face that falls in raises it (a tiny one +10 %, a normal one +18 %, a mega one +30 %). At 100 % the lava overflows the log: "TOASTED!", game over. Below 40 % the points are doubled.
- **Fire is too hot to touch.** Raising your hands under a fire face only gets "Too hot! Catch a crying face first!".
- **Catch a crying face:** raise your hands under it. It rides above your hands while they are up, or sits on your head when they are down, with a brave face and one tear-drop for each fire it can still put out (1, 3, or 5 for a big one).
- **Put out the fire:** move the crying face into a fire face. It hits with a big TSSSS steam cloud (+50, or +80 for a mega face, lava −3 %). Each hit uses one tear; when they run out, the crying face smiles and pops (+20).
- **Bigger:** catching more crying faces while holding one merges them, and the face grows (up to 9 tears).
- **A crying face that falls in** cools the lava a little (−8 %). It never floods you.
- **Mega fire faces** are 1.5× bigger and split into two little fire faces that fly apart when you hit them.
- **Magic items** (from 0:20) take effect when they reach your head or your crying face:

| Item | Effect |
|---|---|
| 🍄 Mushroom | You become big for 8 s: longer reach, bigger target |
| 🧪 Potion | You become tiny for 6 s (avoid it) |
| 🧊 Ice cube | Lava −25 % |
| 🐌 Snail | Everything falls at half speed for 6 s |
| 🌶️ Hot chili | Lava +15 % and you breathe fire (avoid it) |

- **Phases:**

| Time | Waves | Fall time | New |
|---|---|---|---|
| 0:00 | 1 every 3.2 s | 5.5 s | Fire and crying faces |
| 0:20 | 1 every 2.6 s | 4.8 s | Tiny fire, big crying faces, 🍄 🧊 🐌 |
| 1:00 | 2 every 2.2 s | 4.2 s | Mega fire faces, 🌶️ 🧪 |
| 1:50 | 2 every 1.7 s | 3.6 s | Wind pushes fire faces one zone sideways |

  A crying face is always sent when you have none and none is falling.
- **Score:** 10 points a second (20 below 40 % lava) plus the bonuses above. The round ends at 3:00 ("YOU SURVIVED!") or when the lava overflows. Stars: 1, +1 at 1:00, +1 at 2:00 or for surviving. Coins = points ÷ 100.
- **Sound and look:** a whoosh for fire, a "waaah" for crying faces, a hiss and a chime for every fire put out, a volcanic gloomph when fire falls in. The tune speeds up 15 % above 60 % lava. It is drawn in 2D.
- **Keyboard:** ← → move a zone, hold ↑ or tap Space for hands up.
- **Two players together (co-op):**
  - **Joining:** a second child steps into the camera picture and joins ("Player 2 joined!"). For the first seconds a "👥 Player 2 – step into the picture" hint shows.
  - **Players:** each child keeps their number (1 green, 2 orange, a badge by the head) by where they stand, as in Shoo, Birds!. Each child catches and carries their own crying face, and items like 🍄 🧪 🌶️ affect only the child who caught them.
  - **Shared:** both share the lava, the score and the round. With two players the log maps onto the whole camera width, and a few more faces fall.
  - **Leaving:** if player 2 walks away for 3 s, the game carries on with one player.
  - **Results:** the screen shows 👥 2.
  - **Keyboard:** controls player 1 only.

### 4.7 Common features

- **Graphics levels:** 2D, Good 3D and Ultra (post-processing chain on the same single `rd.render` call per frame: GTAO, soft bloom, MSAA, output pass; each scene is upgraded on first Ultra draw and restored when the level drops). Auto starts at Good 3D (2D on phones), goes up to Ultra after 8 s above 56 FPS, down to Good below 42 FPS and to 2D below 26 FPS; a manual pick stops it.
- **Order and mobile:** games are listed newest first and the menu opens on the newest one. On phones and tablets everything is 2D (three.js is never downloaded) and the menu is a still grid of tiles: tap to pick, tap again to play; raised-hand picking still works.

- **Authors:** each game shows who made it, on the menu cards, the 3D menu panel and the loading screen. Coop Chaos and Pac‑Maze are by Gediminas; all the others are by Ieva.
- **Loading screen** before every game (about 4.5 s; Enter, a tap, or both hands up skip it after 1 s): the game's name, its author, a looping cartoon gag (a kart bonking a hay bale, an egg splatting on a head, a boot from the monster, a tower tipping into jelly, two faces making steam, a pigeon pooping…), a progress bar with silly loading lines, and a large box explaining how to leave the game.
- **Exit reminder:** at the start of every round a pill in the bottom-left corner shows 🙌 + 🦵 5 s → menu (or "Esc – menu" in keyboard mode).
- **Full screen for the game:** how-to hints only show in the first seconds of a round and then fade. This covers the exit pill, the mini skeleton, the Pac‑Maze control pad, the Music Stage labels and moves list, Wobbly Tower's "lift a leg", the player‑2 hint in Shoo, Birds!, the Coop Chaos 🙌/👇 icons and the Tears & Embers intro strip. The game then uses the whole screen.
- **Looping menu:** left from the first game goes to the last game, and right from the last goes to the first.
- **Reset one game:** in the menu, jump 3 times within a few seconds; a card shows 🦘 ● ● ○ as you jump, then "<game> starts fresh". On the keyboard, press `R` twice within 3 s. This resets that game's minutes, stars and best (Kart Runner also re-locks its worlds); other games and coins stay.
- **Ages instead of scores:** each game counts active minutes (`P.act[game]`, seconds while the player is in view). They climb 🪨 Stone Age → 🥉 Bronze 5 min → ⚔️ Iron 15 → 🏰 Castle 30 → 👑 Golden 60 → 🚀 Space 120. The menu cards and the 3D panel show the age and minutes. The results screen shows time moved, 🦘 jumps, 👣 steps and 🙌 raised hands (plus 💨 fires out in Tears & Embers), and an age bar that fills up; reaching a new age gets a 🎉 and a spoken "New age!". Shoo, Birds! with two players still shows both scores. Coins are still earned in the background.
- **Calibration once:** the first game calibrates; later games reuse it. `C` (or the settings) recalibrates for a different child or a moved phone.

- **3D graphics** (three.js) for the landing page, the menu and most games, with an automatic 2D fallback. Pac‑Maze, Coop Chaos and Tears & Embers are flat 2D. Can be switched off in settings.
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
play/index.html       the game (one HTML file; most 3D models are generated in code)
assets/eggs/          Egg Catch 3D assets (CC0, Poly Haven), loaded on demand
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
