# Wall Runner contributor guidance

## Project and implementation

Wall Runner is a collection of body-controlled browser games for children. A phone,
tablet, or laptop with a front camera is sufficient; a projector, TV, and external
webcam are optional. Preserve the ability to play without an account, controller,
installation, or application server.

- `index.html`: public landing page, with inline styles and JavaScript. Includes
  game cards, filters, screenshots, setup instructions, and graphics comparisons.
  `?game=<id>` shows one game (its card video first, small cards of the others, and a
  link to the whole page); each card has a 🔗 Share button and Play opens `play/?game=<id>`.
- `g/<id>/index.html`: one share page per game: Open Graph preview (title, video poster,
  video) and a redirect to `../../?game=<id>`. Add one when you add a game or its video.
- `play/index.html`: the entire game application, with inline CSS and a JavaScript
  module. Contains tracking, input, localization, persistence, audio, game logic,
  Canvas 2D drawing, and optional three.js scenes.
- `play/manifest.webmanifest`: home-screen/fullscreen and landscape preferences.
- `assets/eggs/`, `assets/ultra/`: models, textures, and HDR lighting; preserve the
  relative glTF dependencies and the corresponding `CREDITS.md` files.
- `assets/screens/`: gameplay and graphics comparison images.
- `assets/video/`: a short how-to-play video per game (720p MP4, poster, English captions), played in
  place on the landing page's game cards. Re-record a game's video when its controls change.
- `assets/story/tears-embers-notebook.jpg`: Ieva's original game design.
- `README.md`: current player/setup documentation.
- `docs/WallRunner-session-and-design.md`: historical design and session notes.
  Some details predate the implementation; check the code before relying on them.

There is no package manager, build step, backend, or checked-in automated test
suite. Keep changes compatible with static GitHub Pages hosting under a repository
subpath. Use relative links (`play/`, `../assets/...` as appropriate). Do not add a
framework, bundler, or server requirement for a routine feature or fix.

## Shared implementation rules

- Follow the existing sections and helpers in `play/index.html`. Reuse common
  input, lifecycle, localization, audio, and rendering code across games.
- Preserve the scene flow: startup/loading → menu → game splash → first-use
  calibration when needed → countdown → play → results/menu. Pauses resume through
  the countdown. Use `startCount()`, `pause()`, and `toMenu()` rather than bypassing
  their calibration and activity-saving behavior.
- Keep game simulation and controls consistent across graphics modes. The Canvas
  HUD sits over the optional WebGL canvas. Preserve coordinate alignment with the
  shared sizing values (`W`, `H`, `F`) and off-axis camera helpers.
- Settings and progress live in the `wallrunner` localStorage entry. Preserve
  existing saves and defaults when adding fields; tolerate missing/malformed data
  and storage failures. Save through `persist()`.
- Use frame delta time for simulation and gesture holds. Preserve the frame-time
  cap and existing smoothing/debouncing so slower devices and pose jitter do not
  cause repeated actions or large simulation jumps.
- Load expensive features only when needed: three.js for Good 3D and Ultra, and for the
  3D menu only in Painted on a computer (`menu3D()`; not on phones or in 2D), Ultra
  assets for Ultra, and hand tracking for Music Stage, How Many? and StoryX (its open-hand photo trigger). Asset/model failures must
  leave a usable fallback wherever the current implementation provides one.
- Sound effects and music are synthesized with Web Audio. Preserve separate sound,
  background music, and voice settings and browser user-gesture audio startup.
  The menu makes up a new random tune (`makeMenuSong()`) every time it opens.

## Common UX expectations

### Body-first controls and recovery

- Children should be able to choose, start, play, and leave games with body
  gestures. Keep keyboard controls available for an adult and for camera-free
  play (`K`). Camera/model errors must explain the problem and retain that path.
- In game menus, hold one hand up to select: left = previous, right = next.
  Selection wraps around the game list. The current hold is 0.45 seconds, with
  repeats every 1.1 seconds. Raising both hands must not also change selection.
- Hold both hands up for 1.5 seconds to start from the menu, with visible progress.
  Continue/resume/results actions also use the shared hands event; keep their
  scene-specific delays. Kart Runner and Mega Flight Simulator have a world-selection step; StoryX has a scene-selection step.
- Results screens offer both hands = play the same game again (Kart Runner moves on
  to a newly unlocked world) and one hand = menu, armed only after both hands were
  down once; Enter/Esc and taps do the same, and 60 s idle returns to the menu.
- To exit a game, hold both hands up plus one leg lifted for 5 seconds. **Wobbly
  Tower is the exception: both hands up with both feet down**, because balancing
  on one leg is its main action. **Mega Flight Simulator has no exit pose**
  (arms up and a raised leg are flight controls); it shows a Menu button instead. Preserve the countdown ring and short jitter
  grace period (0.35 seconds). `Esc` remains the keyboard route back.
- Calibrate for the first camera-controlled game, then reuse the saved calibration
  across games. `C` recalibrates for a new player or camera placement. Gestures are
  scaled to torso size and smoothed, rather than tied to adult-sized pixel values.
- Preserve tracking-loss pauses and the return-to-frame prompt. Once the player
  returns and is stable, resume through the countdown. Opening settings or the AI
  panel pauses active play.
- Settings use Game, Movement, Camera, and AI tabs, support touch and keyboard input,
  and show a live camera/zone preview where appropriate. The AI tab holds quick
  `S.ai` switches and the key status; the key, models and the photo/camera opt-ins
  stay in the full AI panel (`openAI()`). Keep controls readable
  and reachable in portrait and landscape layouts.

### Clear, playful presentation

- Use large, high-contrast text, obvious icons, immediate movement feedback, and
  short child-friendly instructions suitable for viewing across a room.
- Each game gets a playful splash with its name, author, cartoon gag, loading
  progress, and an explicit explanation of its exit pose. The current splash is
  4.5 seconds and can be skipped with raised hands after the first second.
- Teach controls at the beginning, then give the game the screen. Use `introA()`
  and existing timed hints rather than permanent instructional overlays. In the
  current code the corner exit reminder also fades; the exit countdown appears
  when the gesture is actually held. Do not infer a permanent reminder from older
  README wording.
- Keep consequences playful: splashes, soot, wobbles, silly characters, and brief
  reactions. Preserve each game's recognizable movement mechanic when changing
  its presentation.
- The landing page uses colorful cards, playful animation, filters, and clear
  Play links. Preserve its reduced-motion support and responsive layout.

### Progress and localization

- Long-term progress emphasizes time spent playing and movement, with an age and
  minutes shown per game. In-round points, stars, and unlocks still exist.
- Ages are Stone (0 min), Bronze (5), Iron (15), Castle (30), Golden (60), and
  Space (120). Results show the session time, jumps, steps, hands, and next-age
  progress, including a celebration when advancing.
- Preserve `recordActivity()` on results and early exit, and its guard against
  counting a round twice. Currently `activeT` counts play-state time while a
  tracked person is present, or while keyboard mode is active; it does not measure
  continuous physical motion. Do not describe it as a stricter movement detector.
- Reset only the selected game's progress: three menu jumps (within the existing
  timing window) or `R` twice. Preserve feedback and the repeated-key safeguard.
- The game supports Lithuanian and English, selected from browser language or an
  explicit setting (`T`: Auto/LT/EN). Add both translations through `TXT`/`t()` or
  the existing localized data pattern. The landing page is currently English.

## Game identity and exceptions

Keep the current newest-first order and credits consistent across menu, website,
and documentation. The menu always opens on the newest game (`GAMES[0]`, currently
Banana Guard), except when a shared link names a game (`play/?game=<id>`).

| ID | Game | Core interaction / exception | Author |
| --- | --- | --- | --- |
| `guard` | Banana Guard | A cheeky monkey in the trees throws things in arcs at a painted monkey's head (`GD_KIND`: banana, golden, coconut, pie, boot, rubber chicken, fish, rubber duck, watermelon 2 punches, bunch that splits into 3 falling bananas); the monkey's arms copy the child's arms (wrists relative to shoulders, scaled by torso, clamped to reach), stepping moves it; swept hit test, a punched thing knocks others (double), golden +5, combo every 5; a bonk is playful (pie face, a hat on the head, squashed banana, the cheeky monkey laughs; no lives) and the timed round goes on; chaos moments about every 14 s (banana rain, wind, giant banana with 5 punches, bunch shower); a faster wave every 20 s; one painted renderer in every graphics mode (`guardArt()` paints the jungle, fur and bananas once, during the splash, in a 1280×720 game space that `gdK()` scales to the screen); K mode: ←/→ move, Q/E punch the nearest banana on that side, mouse/finger moves the fist on its side; state and helpers use the `gd`/`guard` prefix | Gediminas |
| `storyx` | StoryX | Open playground (no score, no timer): scene-selection step (castle, ocean, forest, farm, space, snowland, city; the five newer ones share the `look` data drawer in 2D and 3D); open hand (5 fingers) close to the camera for 3 s → freeze (ice overlay, nothing moves) → 5 s framing screen (or the touch 📸 button → framing screen; jumps and a paper in view do not start it) → white screen flash (~1 s, `drawSxLight()`; torch if the camera has one; the sharpest of 4 frames is kept) → photo, or (after one 4 s extension) no photo when no drawing was seen at the end — a body hidden for 0.7 s counts as a drawing held up; no tracking-loss pause, exit pose or ⏸ during the photo steps and for 4 s after; ✕ Cancel chip or Esc (`sxCancel()`) stops freeze/framing/processing → cutout by the chosen OpenAI image model when the photo opt-in is on (checked against the drawing's place, otherwise or on failure the device cutout; when the device cutout also fails, the unchecked AI result still inside the AI's box, labelled "redrawn"), with a label on the review screen; device cutout (paper removed, colour of the light corrected locally by `sxLumSat()`) otherwise; a box the child draws (marker or coloured pencil, may touch the drawing) around the drawing is found on the device (`sxFrameBox()`), and the photo is cut to its inside before the AI and the cutout (🔲 on the review screen); review with five movement cards (still/roll/walk/fly/swim) and Use/Try again, chosen by a 2 s pointer hover; one hand points, raising the other picks up / puts down; puppets: the drawing is split into parts (wheels, legs, arms, head, wings, tail, crown) that animate by distance moved or time; the AI only suggests parts inside the opt-in photo request and every hint is snapped to the pixels or dropped, a local detector finds wheels and legs, and no confident parts means whole-drawing motion (`D` shows the parts); a new drawing (or one put down next to another) starts a short story: narrator banner, speech bubbles and a connection line between two characters, AI-written or built-in (LT/EN); cap of 12 drawings; K mode: mouse plus `I` to load a picture file; state, helpers and text keys use the `sx` prefix (`STORY` is the splash photos) | Gediminas |
| `flight` | Mega Flight Simulator | Stork or bumblebee. Stork: flap arms to climb, lean to turn and change speed, arms in to dive, lift a leg to land by frogs/fish; world-selection step; 17 worlds unlocked by XP (`P.flightXP`), generated landscape per flight; bumblebee hovers, flaps forward, squats to pollinate, jumps to take off, with Nectar or Race (ten bees, rings) modes; exit via Menu button or `Esc` (no exit pose) | Pavel |
| `zoo` | How Many? | Count the parading animals and show the number with fingers (hand tracking); 1 player vs. Professor Owl or 2 players race; 🖐/`D` hand debug window | Gediminas |
| `faces` | Tears & Embers | Carry crying faces to extinguish fire over lava; 1–2 players share lava and score | Ieva |
| `tower` | Wobbly Tower | Balance on one leg to stack blocks; foot down collapses the tower; special exit pose above | Ieva |
| `toss` | Monster Toss | Catch food with the head, dodge hazards; both hands trigger a throwing burst | Ieva |
| `coop` | Coop Chaos | Step to a side, hands high/low select the shelf; jump to shoo chasing hens | Gediminas |
| `runner` | Kart Runner | Step to steer, jump logs, squat under bars; ten worlds teach steps, jumps, squats, lane holds, raise-either-hand overhead bonuses (worlds 5–10) and combinations; powers, debris, bubble puddles; optional maths gates | Ieva; Kart Runner 2.0 by Pavel |
| `eggs` | Egg Catch | Move the overhead basket under eggs; jump raises it; special eggs change play | Ieva |
| `music` | Music Stage | Position, hands, fingers, legs, jumps, and squats make music; opening curtains/applause | Ieva |
| `birds` | Shoo, Birds! | Touch birds with hands; three garden stages with shared bonus missions; 1–2 players with separate puppets and scores | Ieva |
| `pac` | Pac-Maze | Absolute directions: both hands up = up, leg raised = down, left/right hand = left/right | Gediminas |

Preserve automatic second-player joining/leaving and player identity in Tears &
Embers and Shoo, Birds!, and the 1/2-player choice in How Many? (player 1 is the
child on the left of the screen). Do not assume all games support two players. Preserve
Ieva's notebook story and image when editing Tears & Embers presentation.

## Graphics, mobile, and privacy

- Support Auto, 2D, Painted (a test), Good 3D, and Ultra. Respect an explicit graphics choice;
  automatic adjustments are for Auto, and Auto never picks Painted. Painted draws the games
  in 2D (`gfxFlat()`), but on a computer the game menu stays the 3D islands (`menu3D()`);
  it draws `paintLayer()` over the other games' 2D pictures, the menus and the splashes,
  and `paintMenuBg()` behind the 2D menu cards (phones, or when three.js fails). Keep the FPS warm-up and safeguards against
  oscillating quality levels.
- Phones/tablets use a swipe strip of game cards: swipe (or tap a side card or a dot)
  to select, tap the middle card or ▶ Play to play. They
  default to 2D without downloading three.js; stronger devices can opt into 3D.
  Every visible control also works by touch and mouse: a ⏸ button in every game except
  Mega Flight Simulator (its Menu button), Continue/Menu buttons on the pause screen, a
  Back chip on the selection steps, the clickable corner exit reminder, clickable menu
  cards/dots, and in StoryX tap/click-as-pointer and a 📸 photo button. `touchUI()`
  only changes the wording of hints. StoryX AI failures show an orange banner with a
  reason (`sxAiWarn()`); keep failures visible, never silent. StoryX shows corner
  status icons (🔊 AI voice, 📷 AI photo, or 💻 on this device; `aiAvail()`), and a click
  opens the AI panel at its guide card (`openAI(true)`, recommended models button).
  `?mobile=1` and `?mobile=0` force the layout for checking it.
- How Many?, Tears & Embers, Coop Chaos, and Pac-Maze remain flat 2D games; Ultra adds photo
  textures to their drawings. Banana Guard is always its painted 2D scene (in every
  mode; only the menu island is 3D). Other games have optional 3D scenes. Preserve a
  complete 2D experience when adding visuals.
- Keep local assets and their CC0 attribution records intact. Ultra realism is
  for environments/materials; preserve the cartoon character style.
- Pose and hand tracking run in the browser. Optional AI uses the user's own key,
  stored in this browser and sent only to `api.openai.com`. Never embed a key.
- AI commentary and remote melody composition are optional. Core games work
  without a key, and Music Stage has a built-in composer fallback.
- StoryX drawing photos are a second, separate, default-off AI setting (`S.ai.storyCam`).
  If an adult turns it on, StoryX sends each drawing photo to OpenAI for a label, a box
  and a suggested movement. Without it (or without a key, or when the call fails), the
  cutout runs on the device only and the movement defaults to Stand still.
- StoryX stories (`S.ai.tales`, on by default) send only character names, kinds and
  recent story lines to OpenAI, and only when a key is set. Built-in stories are the
  fallback. StoryX AI voices (`S.ai.taleVoice`, on by default) send only the story lines
  to make speech; the browser voice is the fallback. `S.ai.sxHints` and `S.ai.sxRobot` (both default on) let the
  browser voice speak StoryX hints and read stories without an AI voice; StoryX speaks hints only
  through `sxSpeak()`. With `S.ai.storyCam` on, the image
  model in `S.ai.img` cuts out the drawing (empty = on the device only). The AI panel's
  key check calls `/v1/models` and one tiny chat request.
- Model choices (`S.ai.model`, `S.ai.tts`, `S.ai.img`) are drop-downs filled from
  `/v1/models` (cached in `S.ai.models`). A `gpt-realtime…` voice model speaks through the
  Realtime API (`/v1/realtime/client_secrets`, then a WebSocket, from the browser);
  `/v1/audio/speech` models shut down on 6 Jan 2027. Both paths go through `aiVoiceBuf()`.
- Game AI profiles (`AI_PROFILES`, user edits in `S.ai.profs`, switch `S.ai.prof`) are
  applied at game start (`aiApplyProfile()`, also from `startCount()`) into `AIX`; read
  the effective settings with `ai()`, never write profiles into `S.ai`. A profile can only
  turn a feature off, never on, and never touches `storyCam` or `cam`.
- Camera snapshots are a separate, default-off AI setting. If enabled, the
  commentator can send small images to OpenAI. Preserve explicit opt-in and do
  not claim camera images never leave the device without noting this exception.
- Commentary subtitles appear while the corresponding speech plays. Preserve
  language/persona settings, limited name repetition, and nonblocking AI failures.

## Verification and documentation

Serve the repository locally with `python3 -m http.server 8000`, then open
`http://localhost:8000/` and `/play/`. Camera access needs HTTPS or localhost;
external libraries/models still require internet. A manifest does not imply
offline support; there is no service worker here.

For behavior changes, check the affected game and shared flow using keyboard
mode; check real or simulated poses when changing tracking/gestures. The existing
`window.__wr` hook exposes state, `emit`, `feed`, `feedAll`, graphics controls, and
`skipCount()` for browser checks. Check relevant mobile/desktop layouts, 2D/3D
paths, and both languages. Check progress survives reload and early exit when
changing lifecycle or persistence. Do not claim camera/device checks you did not
perform, and do not introduce a test framework solely for a small static edit.

Update README and landing-page instructions/cards when changing visible controls,
games, credits, or setup. Update screenshots when their appearance materially
changes. Keep this file focused on shared expectations and meaningful exceptions.
