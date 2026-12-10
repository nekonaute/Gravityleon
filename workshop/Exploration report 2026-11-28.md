# Gravity Leon: exploration report

28 November 2026. This is a read-only survey of `GravityLeon/`. Nothing in the project was changed, apart from this file and one scratch outline in `.scratch/`.

## In short

- **What it is:** Gravity Leon is a finished, released 2D speed-run platformer written in C++17 with raylib. It is on itch.io, and its source is on GitHub at `nekonaute/Gravityleon`. It is also a documented experiment: the game was "vibecoded" with Claude Code.
- **The game:** one large level, 313 × 634 tiles, played through five timed modes. Past them are a love ending and a secret Solo Run. Finishing Leon's game unlocks a second character, Anna.
- **The code:** 13,800 lines of C++, of which 12,801 are in a single file, `src/main.cpp`. A single `Game` struct takes 5,000 of those lines. The code is heavily commented, has no TODO or FIXME markers, and reads 345 of the 375 live-reloaded settings in `data/params.txt`.
- **The process:** it is unusually well instrumented. There are 399 in-game bug reports, all closed, and 1,189 dated screenshots. Performance work was checked with pixel-exact A/B tests, and a 44-slide deck explains the method.
- **State:** the last code change was on 22 November; the commits since then are documentation only. The binary matches the source (`make -n` reports it up to date).
- **Disk:** the folder weighs 7.9 GB, but the project itself is well under 50 MB. `.scratch/` (3.7 GB) and one release source zip (3.45 GB) account for almost all of it.
- **Findings:** I found a few small inconsistencies between the docs and the code, plus some disk clutter (section 7). None of them blocks anything.

## What I read

- **In full:**
  - the project's own guides: `CLAUDE.md`, `README.md`, `Statement of AI usage.txt`, `Reports/guide_for_AI.txt`, `workshop/DEVNOTES.md`;
  - both optimization reports (`.md`) and both optimization PDFs;
  - the vibecoding deck (`workshop/vibecoding gravity-leon PDF.pdf`, 44 slides);
  - your notebook, `workshop/misc/bloc-notes - gravity leon.txt`, and `testing ground.txt`;
  - every source file except `main.cpp`, plus all of `tools/` and `web/`, and the `Makefile`;
  - the data files, `assets/endcredits.txt` and the pad mappings.
- **`src/main.cpp`:** I outlined it, listing every top-level definition and every `Game` method with its line number. I then read its key sections: the header and palette, `Level` and the map loader, `Game::step`, the report writer, the options parsed by `main()`, and the canvas setup.
- **Measured rather than read file by file:**
  - the map: its size and how many tiles of each kind it holds;
  - the 399 archived reports: their dates, topics, and a sample of their texts;
  - the screenshots: their dates and names;
  - `.scratch/`, by folder;
  - the release zip, from its index;
  - `params.txt`, compared key by key with the code.
- **Images:** I looked at only a few: the README's showcase picture, one engraving frame, and the untracked wrench drawing. The deck showed the hand-drawn specs.
- **Not done:** no build and no game run. A smoke run's window can take the keyboard focus (see section 7).

---

## 1. The game (Side A)

Leon is a white cube with legs, eyes and a top hat. He races the clock through one large map. Each mode starts when he takes a key and ends at a flag, and each has its own clock, music and background pattern.

| Mode | Starts at | Ends at | Music | Background pattern (sketch look) |
|---|---|---|---|---|
| Easy | the start | yellow flag | *Tartopom* (.mod, 1997) | asanoha (hemp leaf) |
| Hard | red key | red flag, back through the red door | *Tartopom* | seigaiha (waves) |
| Dark | green key | green flag | *World of Pistou II* (1998) | ichimatsu (checkerboard) |
| Harder | blue key | blue flag | *World of Pistou II* | yagasuri (arrow feathers) |
| Cameleon | purple key | violet flag | *Dying Respect* (1999) | sayagata (interlocked manji) |

**After the violet flag:**
- A silent corridor leads to the **golden key**, which opens one of two golden doors.
- **The Love door** leads up a tower to Anna, and to the ending:
  - the two glow, smile and sway, with hearts around them;
  - the hat brims beat in time with *Palindrome au piano* (2002);
  - the credits roll, then "Game Over".
- **The Solo door** leads into a "snail", a square spiral of ice gravity tiles, and on into a dark light. That starts the **Solo Run**:
  - the whole game is played again, without help: no hat, no hint fruits, no golden flies;
  - a single rainbow clock runs;
  - the run ends at the rainbow "black flag", to *Power Plant* (2002).

**Anna:**
- She is unlocked once Leon's game reaches Game Over.
- She has a round body and a sorceress's checkered cone hat, which bends under ceilings and folds band by band.
- She starts with every power and adds a **dash**: 4 tiles in 0.1 s, with a wind-up, a blur and a skid.
- Once both games are finished, the title shows the two of them and Y or X picks who plays. Unlocks last for the session only.

**Mechanics:**
- **Movement:** running with a nonlinear gain, a double jump (from a fruit), and knock-outs from hard ceilings and long falls.
- **Gravity platforms** turn gravity, and the screen with it, by 90° or 180°. The ice variants also deflect the tongue.
- **The tongue:**
  - it is thrown, sticks, and wraps around corners;
  - its slack part is a Verlet rope that sags;
  - Leon can swing and pump on it, chew it back (RT/V) or pay it out (LT/C);
  - it bounces off ice.
- **The hat** takes ceiling bumps by folding like an accordion. Monstermunchs knock it off, and Leon can fetch it back with the tongue.
- **Hazards:**
  - dark matter (spikes): Leon bursts into 16 cubes;
  - **Monstermunchs**: 2×2 monsters with playing-card faces that throw their tongues and eat Leon;
  - a one-hour limit on every clock.
- **Help and objects:**
  - pineapple checkpoints;
  - keys and doors;
  - blocks to push, or drag with the tongue;
  - flies: eaten, a fly comes back out golden and follows Leon;
  - lamps whose golden flies light the dark, and dark air where the light fades with depth.
- **Colour poles** grow balloons that burst into clouds of blue, magenta or gold gas. The colours are colour-blind safe and mix like inks. After swallowing a colour fly, Leon melts into gas of the same colour, and the Monstermunchs lose sight of him.
- **Around the play:**
  - an idle guide arrow;
  - highscore tables with 3-letter initials;
  - cheat keys, a GOD mode, and a suicide combo;
  - Shift+B in-game bug reports (section 5).

**Looks:**
- *Sketch*: ink on paper, with a grid and a faint Japanese pattern for each mode.
- *Engraving*: steampunk after Gustave Doré. A GLSL shader cuts brightness into hatching, the characters are hand-coloured through a second canvas, and the sky shows your cumulus drawing redrawn as an engraving.
- The 8-bit "Yoshi" look was removed on 19 November.

**Audio:**
- The 12 sound effects are synthesised at startup, so no sound files ship.
- The `.mod` music plays through the game's own 4-channel ProTracker player, because raylib's loader hangs on modules that loop.
- The MP3s stream through raylib.

## 2. The code

| File | Lines | Role |
|---|---|---|
| `src/main.cpp` | 12,801 | Everything specific to the game (see below) |
| `src/audio.cpp/.h` | 405 + 31 | Synthesised effects; music fades and switching between MOD and MP3; MP3s streamed from embedded bytes in single-file builds |
| `src/modplayer.cpp/.h` | 220 + 47 | ProTracker player: 4 channels, the standard effects, loops forever |
| `src/input.cpp/.h` | 168 + 30 | Polls every pad (the furthest-pushed stick wins); SDL mappings; dead zone on the stick's length |
| `src/padcheck.cpp/.h` | 209 + 32 | macOS IOKit: lists pads, dumps raw HID input, and decodes the wired Xbox pad's protocol (GIP) by hand |
| `src/params.cpp/.h` | 86 + 24 | `key = value` parser; reloads when the file's modification time changes |
| `src/perf.cpp/.h` | 59 + 11 | CPU % and memory for the debug overlay (macOS, Linux and Windows) |
| `src/embed.h` | 19 | Redirects `fopen` to embedded data in single-file builds |
| `web/` (4 files) | 348 | Browser bridge: frame pacing through Asyncify, highscores in IndexedDB, file downloads |
| `tools/` (6 scripts) | 1,060 | `embed_gen`, `build_web`, `update_dist_highscores`, `make_clouds`, `make_icon`, `remix_power_plant` |

**Layout of `main.cpp`:**

| Lines | Contents |
|---|---|
| 1–260 | Palette and constants (40 px tiles, fixed 120 Hz physics step), helpers |
| 266–823 | `Tune`: the 345 settings read from `params.txt` |
| 863–1287 | `Level`: map parsing (about 45 tile codes) and checkpoint ordering along the level's route |
| 1291–1469 | Small structs: `Particle`, `Crate`, `Piece`, `Fly`, `Monster` |
| 1470–6498 | `Game`, with about 200 methods: physics in a rotating gravity frame, the tongue rope, blocks, the hat, knock-outs, Monstermunchs, gas, death and respawn, the golden run, the ending, Anna's dash, the camera, and saving and restoring report state |
| 6499–6960 | Background pattern drawn from one GPU vertex buffer (16 MiB budget, falling back to stroke-by-stroke drawing) |
| 6961–7390 | Engraving sky and cloud shaders (desktop OpenGL and WebGL 2) |
| 7391–9726 | All drawing, all of it procedural: level, Leon and Anna, hats, tongue, Monstermunchs, poles and gas, fruits, flags, keys |
| 9727–10027 | Bug-report box, reading and writing reports, screenshots |
| 10028–10886 | Highscores, HUD, initials entry, credits (in a small Markdown dialect), title screen |
| 10887–12801 | Off-screen canvases; `main()` with its 56 command-line options and the main loop |

**Design traits:**
- **One file:** a single-file monolith with global state. The comments are long, in the same voice as DEVNOTES: 1,453 lines are comments only, and 2,801 lines carry a comment.
- **Deterministic testing:**
  - `--seed` and scripted input (`--smoke-*`);
  - `--from-report`, which puts the game back in the exact state a report recorded;
  - `--frame-log` and `--no-vsync` for benchmarks.
- **Live tuning:** `params.txt` is re-read twice a second. You record changes as new "Now: …" lines rather than editing old ones, because the file is never shrunk (a project rule).
- **Portability:**
  - macOS is the main platform; Linux and Windows (MinGW) are also targets;
  - the browser build uses Emscripten 4.0.20 with raylib 6.0 and WebGL 2;
  - desktop GL and WebGL 2 share their shader logic.

## 3. Level 01

- **Size:** 313 × 634 tiles (12,520 × 25,360 px). About 87 % of the tiles are solid rock. There are 18,445 open tiles and 4,918 tiles of dark air.
- **Contents:**
  - 34 Monstermunchs;
  - 11 pineapples;
  - 30 lamps (10 lit from the start);
  - 22 colour poles (11 balloon poles, 11 fly poles);
  - 1,824 ice tiles and 286 dark-matter tiles;
  - about 390 gravity tiles, 300 of them ice gravity (mostly the snail);
  - 2 blocks;
  - one of each key and each coloured door, and two golden doors;
  - one each of the double-jump fruit, the tongue fruit, the banana, the kaki and the double cherry.
- **Growth:** according to my notes from earlier sessions, the map grew six times at its top (544 → 634 rows, between 15 and 17 November). Older reports need their y coordinates shifted to be replayed.

## 4. Building and shipping

- **Make targets:**
  - `make` and `make run`;
  - `make dist`: a macOS single file, with resources embedded and obfuscated and raylib linked statically;
  - `dist_mac`: an app bundle with an ad hoc signature;
  - `linux_dist` and `windows_dist` (MinGW);
  - `web`, `web-run` and `web-dist` (the itch.io zip).
- **Current state:** `./gravityleon` was built on 22 Nov at 17:52, after the last source edit. `make -n` reports it up to date, and raylib 6.0.0 is installed.
- **`dist/`:** the macOS single file (13 MB, 22 Nov 19:17), the web build, and `game-web.zip` (11.6 MB).
- **`Release/release 2026-11-22_18h00/`:**
  - the macOS app;
  - Linux (13.6 MB) and Windows (14.3 MB) executables;
  - macOS and web zips;
  - a **3.45 GB "sources" zip** (see section 7).
- **Shipped highscores:** each character ships with the best time per mode. All of them are MYR's.

## 5. The method (Side B)

**Origin:** the game started on 10 October 2026 from two hand-drawn pages in French. They describe "Gravity Max", a cube with legs, a nonlinear run gain, and a delayed camera that keeps him within half the screen's area. The first screenshot is `20261010_1821_first-run.png`, and the hero became Leon on 17 October.

**Kinds of prompt, from the deck:**
1. Long text prompts with architecture guidelines. The deck's lesson: "do not leave room for interpretation".
2. Hand-drawn prompts: level maps, the Monstermunch, Anna's dash and the colour poles. They live in `workshop/specs and corrections/` (24 images).
3. Annotated screenshots: "check file … Implement correction".
4. **In-game reports.** Shift+B freezes the game, takes a picture and opens a text box. The report records your text, then the full game state, then a copy of `params.txt` (653 lines in the deck's example). Claude is then asked to "address open reports".

**The reports, in numbers:**
- **Volume:** 399 reports from 25 October to 22 November, on 20 different days. All are closed and archived in `workshop/Archive_reports/`.
- **Pace:** the busiest days were 8 November (74 reports), 16 November (53) and 10 November (44). The median text is 101 characters.
- **Topics:**
  - map edits: 132;
  - the hat: 111;
  - colour poles and gas: 75;
  - flies, lamps and the dark: 66;
  - flags and scores: 45;
  - the tongue: 44;
  - checkpoints: 43;
  - Monstermunchs: 35.

  A report can touch several topics.
- **Players:** 27 reports were filed while playing Anna.
- **History:**
  - 261 reports carry an old-style "addressed" note, a practice forbidden since 16 November;
  - 3 reports lost their data in the 16 November overwrite incident.

  `CLAUDE.md` and the AI guide now make reports read-only: closing one means renaming it, nothing else.

**Screenshots:** 1,189 dated PNGs over 21 days (10 October to 19 November). The busiest day was 18 November (168). The most frequent subjects are hat, monstermunch, tongue, spike and title.

**Performance work (18 November):**
- **The guide:** a profiling guide (PDF) found that the hard-mode wave pattern took 81.5 % of the frame time.
- **The optimization:**
  - one GPU buffer for the pattern;
  - batched ink lines;
  - tighter culling;
  - off-screen canvases without depth buffers.

  Hard mode dropped from 15.67 to 0.64 ms of work per frame (60 fps → the vsync cap). At 720p, memory fell by 14–27 MB in the cloud, engraving and dark scenes. **Every comparison was pixel-identical** (180+ frames).
- **The review:** a second PDF found three issues: the ending MP3s were missing in single-file builds, the pattern buffer had no size limit, and a cache could go stale after a map reload. All three were fixed the same evening.

**The rules this project sets for an AI:**
- `README.md` is yours alone; technical documentation goes in `workshop/DEVNOTES.md`.
- Reports are read-only.
- `params.txt` only ever grows.
- Screenshots are never deleted.
- The keywords TIPSI and TIPTSI are honoured.

**The deck's closing advice:** a minimalist approach, minimise room for interpretation, incremental changes, multimodal prompts, a configuration file for fine tuning, "make a plan → review → do it", lots of testing, and watching others play without interrupting.

**Credits:** 13 testers are listed. MYR holds every shipped highscore, Leon's and Anna's.

## 6. Disk and repository

| Folder | Files | Size | Notes |
|---|---|---|---|
| `.scratch/` | 30,710 | 3.7 GB | Emscripten SDK and raylib for web builds (2.0 GB); optimization A/B harness (1.15 GB); Anna A/B harness (239 MB); dash frames; audio checks; report backups; at its top level, 187 text files (test rigs, map backups), 131 pictures and 38 scripts |
| `Release/` | 12 | 3.3 GB | Almost all of it is the 3.45 GB sources zip |
| `.git/` | 293 | 499 MB | |
| `workshop/` | 984 | 260 MB | Specs, deck, DEVNOTES, archived reports, screenshot selections, original music modules, highscore backups |
| `screenshots/` | 1,190 | 174 MB | The visual history |
| `dist/` | 7 | 36 MB | Current single-file and web builds |
| `assets/` | 14 | 11 MB | Music, cloud drawing, making-of pictures, credits, pad mappings |
| `src/`, `tools/`, `web/`, `data/`, `levels/` | 38 | about 1.4 MB | The project proper |

**Git:**
- 27 commits, from 20 to 24 November 2026, under two author identities.
- The remote is `github.com/nekonaute/Gravityleon`, which the Statement of AI usage describes as public.
- 2,216 files are tracked, 1,988 of them screenshots and archived report files.
- The working tree is clean except for one untracked file, `workshop/specs and corrections/cle_a_molette.png`: a drawing of an adjustable wrench, dated 26 November. It is the newest file in the folder and has no note beside it.

## 7. Findings

None of these needs urgent action. They are listed from most to least visible.

1. **The bug-report key is named two ways.**
   - The code uses **Shift+B** (`shiftShortcut(KEY_B)`, `src/main.cpp:11676`), and `CLAUDE.md`, DEVNOTES and the AI guide agree.
   - `README.md`, `Statement of AI usage.txt` and the deck (slides 3 and 21) say **Ctrl+B** ("CTL+B").
   - The README is yours to edit, so this is only flagged.
2. **DEVNOTES says playtest screenshots and reports "stay local"** (line 28). In fact:
   - commit `b011390` force-added all 1,189 screenshots;
   - the 399 reports, each with its game state and a copy of `params.txt`, are tracked in `workshop/Archive_reports/`;
   - both are in the public repository.

   `.gitignore` still excludes `/screenshots/*`, so new screenshots will not be added unless they are forced.
3. **Three settings in `params.txt` look active but are ignored by the code:**
   - `monstermunch_numb_swell` (line 515);
   - `title_scores_time` and `title_scores_fade` (lines 37–38), which DEVNOTES says `title_scores_switch_time` and `title_scores_scroll_time` replaced.

   Changing these values has no effect. Eight other retired keys are already marked as unused in their comments: `death_fade`, `death_wait`, `ending_feet_rate`, `tongue_chew_interval`, `fruit_text_distance`, `hat_brim_spring_freq`, `hat_brim_spring_time` and `title_fade_time`. Under your rule, nothing would be removed; a "(no longer used)" comment could be added if you want.
4. **A stale comment in `params.txt`:** line 10 says Shift+S cycles "sketch, 8-bit, engraving", but the 8-bit look is gone; line 8 has the current wording.
5. **`Gravity Leon - Optimization Results.md` points to the wrong place for the test flags.** It says they are documented in "README, test section", but they are now in the Smoke run section of DEVNOTES.
6. **Disk clutter:**
   - **The sources zip:** `Release/…/_sources/2026-11-22_18h00 - GravityLeon.zip` (3.45 GB) is a copy of the whole folder. 3.9 GB of its 5.1 GB of uncompressed content is `.scratch/`, plus 426 MB of `dist/` and 353 MB of `.git/`. A source release built from git would be a fraction of that.
   - **`.scratch/`:** the 2 GB SDK can be downloaded again by `make web`. The 1.15 GB optimization harness has served its purpose.
   - **Keep:** `.scratch/anna/`, as long as further work could touch Leon. Its `ab.py` is what proves Leon's game stays pixel-identical.
7. **Smoke runs can take the keyboard.** The game never opens its smoke window unfocused. The idle guide arrow reads the real keyboard, and the Fixes Report notes that typing once moved the arrow during a test. Keystrokes typed elsewhere can therefore leak into a test run.
8. **No test record for two release builds.** I found no record of testing the Linux and Windows executables in `Release/`. The 18 November reports say Linux had not been built at that point; the Makefile targets came on 22 November.
9. **A monolith.** All of the game's logic is in one 12,800-line file, and `Game` alone has about 200 methods. The deterministic tests keep this manageable, but every new feature means editing that file. Splitting it would be a large refactor, and only worth it if development resumes.
