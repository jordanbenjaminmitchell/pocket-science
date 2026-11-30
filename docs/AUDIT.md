# Pocket Science: full audit (2026-11-30, version 1.53)

Scope: the folder, the code, the Android build and the gameplay as it stands. Target: a cheap, fun paid game on Android.

Evidence used:
- **Simulated runs:** 32 runs on the current rules, 8 each for the novice, casual, builder and expert bots (`tools/playtest.gd`, seeds from 9100).
- **Screenshots** at a Pixel's 20:9 shape with the phone settings on.
- **Measurements** of the folder, code, export settings and assets.
- **Existing docs:** the release to-do and the playtest reports.

Bots are not people: they aim better than beginners and plan worse than good players. Treat their numbers as direction, not proof.

---

## Verdict

The game has a strong, unusual core: real pool physics with an exact prediction line, plus a roguelike shop. Systems are deep and well tested.

The four things standing between it and a fun mobile game are:
1. **Difficulty.** The current Chalk rule ends almost every run at table 2.
2. **Phone layout.** The bottom of the screen is cut off, and the left panel shrinks its text to unreadable sizes.
3. **First-session overload.** Too much to read before the fun starts.
4. **Store readiness.** The build is an APK only, 101 MB, signed with a personal key.

---

## 1. What's strong

- **The pool itself:**
  - Fixed-step physics, exact guideline and a full forecast of every ball.
  - A fuzz-tested simulator (3,000-shot soak, no stuck balls).
- **Depth of content:**

  | Content | Count |
  |---|---|
  | Elements | 100 |
  | Isotopes | 30 |
  | Catalysts | 30 |
  | Exotic balls | 30 |
  | Side bets | 30 |
  | Cues | 14 |
  | Boards | 42 (with Sharks, moving parts and Discoveries) |
  | Music | 47 tracks |

- **Run structure:** nine tables plus endless, a Daily Challenge, 20 unlock milestones and handicaps.
- **Engineering:**
  - 30 automated test suites and a one-command release.
  - Saves after every shot, with a backup copy and migration.
  - Gamepad and keyboard support, key rebinding, a colour-blind palette and reduced motion.
- **Art direction:** periodic-tile cards, code-drawn so they stay sharp at any size, and characterful Sharks and board pieces.

---

## 2. Gameplay and fun

### 2.1 Difficulty: the Chalk rule makes runs too short (P0)
Current rule: start with 5 Chalk, every shot after the break costs 1, a scratch or early 8 costs 2, a cleared table gives 2 back. That is about 21 shots for nine tables.

| Bot | Wins | Tables cleared (mean) | Shots per run | Balls per shot | Where runs end |
|---|---|---|---|---|---|
| Novice | 0 / 8 | 0.9 | 8.2 | 0.55 | Table 1–2 |
| Casual | 0 / 8 | 1.2 | 9.9 | 0.58 | Table 2 (6 of 8) |
| Builder | 0 / 8 | 2.0 | 11.2 | 0.71 | Tables 2–3 |
| Expert | 0 / 8 | 2.4 | 12.1 | 0.81 | Table 3 (best: 6 cleared) |

- Under the previous rules (balance pass 2, 13 Nov) the expert won 33% and cleared about 6 tables. The Chalk change cut that to 0%.
- Most failed tables end at 50–90% of the target, so near-misses, not blowouts.
- A run lasts about 10 shots, roughly 3–5 minutes for a person.
- **What this means:** players rarely reach the shop more than once or twice, so the 100 Elements, Catalysts and boards, the game's best part, are mostly never seen.
- **Options**, all keeping Chalk as "your shots":
  - Start with 7 instead of 5.
  - Give back 3 per cleared table.
  - Make shots that sink a ball free (pool's "keep shooting while you sink").
  - Lower targets on tables 2–4.

  The last two are closest to real pool. This needs your call; it was your design.

**Update (same day): the Chalk rule was changed** at the user's direction:
- Clearing a table gives exactly 1 Chalk, with no bonus for clearing a rack.
- Every shot after the break costs 1 and a scratch costs 2; an early 8 now costs its shot plus the points.
- The Pro Shop sells Chalk at $3, then $2 more each time ($3, $5, $7...) for the rest of the run.

Rerun of the same 32 simulated runs, with the bots buying Chalk when they hold under 4:

| Bot | Wins | Tables cleared (mean) | Where runs end | Chalk bought (8 runs) |
|---|---|---|---|---|
| Novice | 0 / 8 | 0.9 | Table 1–2 | 4 |
| Casual | 0 / 8 | 1.0 | Table 2 (all 8) | 11 |
| Builder | 0 / 8 | 1.6 | Tables 2–3 | 9 |
| Expert | 0 / 8 | 2.9 | Table 3 (best: all 8 cleared) | 16 |

The scarcity works as intended (every shot matters, Chalk gets bought), but table 2's target of 120 is still out of reach for most runs. If the run should usually reach the middle tables, the knob that keeps "1 per table, 1 per shot" intact is the **targets on tables 2–4** (for example 120 → 90, 215 → 170, 270 → 230), or **starting Chalk** (5 → 7).

**Update 2: targets on tables 2–4 lowered** (120 → 90, 215 → 170, 270 → 230), same 32 runs:

| Bot | Wins | Tables cleared (mean) | Before | Where runs end |
|---|---|---|---|---|
| Novice | 0 / 8 | 1.4 | 0.9 | Tables 0–2 |
| Casual | 0 / 8 | 1.2 | 1.0 | Table 2 (6 of 8) |
| Builder | 0 / 8 | 1.8 | 1.6 | Tables 2–4 |
| Expert | 0 / 8 | 2.9 | 2.9 | Tables 3–5 |

A small gain. Runs end because the shots run out, not because the targets are too high:
- The bots sink about 0.4–0.8 balls per shot.
- With 1 Chalk per cleared table, each table after the first gets about two shots, plus whatever Chalk is bought.
- Lost tables usually end at 50–100% of the target after 4–6 shots.

Further levers, from least to most change to the rule:
1. A cheaper first Chalk in the shop ($2) or a flatter price rise (+$1).
2. More money per cleared table, so buying Chalk is the main use of money.
3. Starting with 7 Chalk.

**Update 3: cheaper shop Chalk** ($2, then $1 more each time: $2, $3, $4...), same 32 runs:

| Bot | Tables cleared (mean) | Before | Wins | Chalk bought (8 runs) |
|---|---|---|---|---|
| Novice | 1.1 | 1.4 | 0 / 8 | 7 |
| Casual | 1.5 | 1.2 | 0 / 8 | 16 |
| Builder | 1.9 | 1.8 | 0 / 8 | 10 |
| Expert | 3.2 | 2.9 | 0 / 8 | 16 |

Another small gain: half the casual runs now pass table 2, and the expert reaches table 7 in two runs. The novice change is within the noise of 8 runs.

### 2.2 Early game teaches too much at once (P1)
- A first table shows, at once:
  - the table rule;
  - a side bet with Bet / Peek / Pass;
  - a Discovery;
  - Target, Chain and Heat meters;
  - Chalk, money, the Hustler's Kit and the rack tray;
  - fine aim, plan-a-pause and move-cue-ball buttons;
  - a coaching banner.
- The first shop offers 10 cards, each with a paragraph of text.
- For a cheap mobile game the first 60 seconds must be "drag, shoot, balls go in, number goes up".
- **Fixes:**
  - Hide side bets, Discoveries and the Kit until table 2 or 3, using the existing intro flags.
  - Show 3 Elements and 2 Isotopes in the first shop.
  - Shorten card text to the tile's one-line stat, with the full text on hover or long-press.

### 2.3 Scoring readability (P1)
Chain × Heat × multipliers is shown in a score sum that is good once learned. On a phone it scrolls past fast, and the "why did I score that" link is weak. Fixes:
- A short end-of-shot summary chip: "+142 (3 balls · Chain 2.5 · Heat ×1.5)".
- Keep the full sum on tap.

### 2.4 Variety vs. sameness (P2)
- **42 boards:** good, but several tier-1/2 rules are still "every sink ×1.5" or "+0.5 Chain". The brainstorm's remaining reworks would make every board feel different: Event Horizon, Kepler Orbit, Coriolis, Gulf Stream and Escape Velocity.
- **Shop items that go unused:** Pythagorean Triple, Inertia and Wall get almost no use in bot runs. Absolute Zero and Zero Friction were reworked after that data, so recheck them before cutting anything.

### 2.5 Retention hooks (P2)
- **What exists:** Daily Challenge and milestones.
- **What's missing:**
  - Android haptics (no vibration anywhere).
  - A visible "next unlock" goal on the title screen.
  - Run history highlights.
  - A daily streak.

  Haptics are a 1-hour job and add a lot to pool on a phone.

---

## 3. Mobile UX

| Issue | Severity | Detail |
|---|---|---|
| Bottom of the screen cut off on Pixel | P0 | The Wide layout uses all 900 canvas units of height and ignores the bottom safe-area inset (the gesture bar), so "Next table" and "Move cue ball" sit under it. Only the camera cutout on the short edges is handled. |
| Left panel text unreadable | P0 | `_shrink_panel_to_fit` scales the whole left panel down when its content is too tall, so on a phone it becomes very small text. The panel holds too much: rule, side bet, Discovery, meters, Chalk, money, Kit, tray, fine aim, power and four buttons. |
| Right column mostly empty | P1 | On phones the Elements column takes a quarter of the width and is empty for the first tables. It could hold the Kit and the side bet, emptying the left panel. |
| Touch targets | P1 | Several buttons (Run info, Menu, ON/OFF, Peek and Pass) are under the ~48 dp guideline. |
| No haptics | P1 | Covered in 2.5. |
| Frame rate uncapped | P1 | `frame_cap` defaults to Unlimited, which on phones means heat and battery drain. Default to 60 on mobile. |
| Forecast budget | P2 | The prediction runs up to 12 ms per frame. On a low-end phone that halves the frame rate while aiming. Use 6 ms on mobile. |
| Quit button on Android | P2 | Android apps don't usually quit themselves. Hide "Quit" on mobile, or keep it and make sure the save is written. |

---

## 4. Tech and performance

- **Code size:**
  - `main.gd` is 5,331 lines (204 functions) and `tile_art.gd` is 4,294 lines.
  - Everything works and is tested, but `main.gd` mixes the HUD, shop, input, overlays and run flow, so every change risks collisions (two chats edited it at the same time this month).
  - Split into `hud.gd`, `shop.gd`, `input.gd`, `overlays.gd` and `run_flow.gd` over time, not all at once.
- **Physics:** solid, with fixed 240 Hz steps.
  - Above 240 Hz displays, frames can repeat a step (P2 in the release to-do).
  - Balls are now drawn slightly ahead, which helps.
- **Saves:** robust, with an atomic write, a backup and validation.
- **Tests:** 30 suites plus a simulated playthrough run before every release. Headless runs print resource-leak warnings at exit, which is expected but noisy.

---

## 5. Android build and store readiness

| Item | Now | For a store release |
|---|---|---|
| Package | APK, signed with a personal key | The Play Store needs an **AAB** (`gradle_build/use_gradle_build=true`) and Play App Signing. |
| Size | **101 MB** | Two architectures are included (arm64 and x86_64). Phones only need arm64; dropping x86_64 saves ~30–40 MB. Music is 45 MB, 47 tracks, several for retired boards. Re-encoding at a lower bitrate and removing unused tracks could reach ~45 MB in total. |
| Target SDK | Godot default | Check it meets Play's current minimum (API 35). Edge-to-edge is forced at API 35, which is the likely cause of the cut-off bottom. |
| Icon | Adaptive icon set present | OK |
| Splash | Default Godot boot splash | Add a branded splash. |
| Store listing | None | Screenshots, a short video, a description, a privacy policy (no data collected) and a content rating. |
| Monetisation | None (paid) | Fine for "cheap paid". Consider a free demo (tables 1–3) with a one-time unlock if you want reach. |

---

## 6. Folder health

- **Tracked:**
  - 222 asset files (46 MB), 76 source files, 61 test files, 34 tools.
  - 110 doc files (9.3 MB, mostly preview sheets).
  - Git history is 165 MB.
- **Untracked bulk** (ignored, fine): `export/` (556 MB of builds), `.godot/` (187 MB of import cache) and `shots/` (34 MB).
- **Stale docs:**
  - `RELEASE_TODO.md` still describes the pre-redesign systems and lists touch controls as a future item.
  - `README.md` says 26 boards (it's 42).
  - The title screen footer says "9 boss tables + endless".
  - `SPRINT_PLAN.md`, `PERK_PASS.md` and `ITEMS_BRAINSTORM.md` describe finished or abandoned work.

  **Fix:** one `STATUS.md` that's kept current, with old plans moved to `docs/archive/`.
- **Unused music:** tracks for retired boards (Old Slate, The Iron Rack, Frozen Lake, The Hump, Rotation Night, Lights Out) are still shipped. Two are reused for Game of Life and the Cat. The rest can go, or be reassigned to boards that share music.

---

## 7. Roadmap

### Phase 1: ship-blockers for Android (1–2 days)
1. Respect the bottom safe area, with a user-adjustable edge margin. Fixes the cut-off.
2. A phone HUD pass:
   - Move the Kit and side bet to the right column.
   - Stop shrinking the left panel.
   - Bigger touch targets.
3. Default 60 FPS on mobile and a 6 ms forecast budget.
4. A difficulty decision on Chalk (2.1), then rerun the bots.
5. Drop x86_64 from the Android export, and switch to an AAB for the Play Store.
6. Fix stale text: the title footer and the README.

### Phase 2: first-session fun (2–3 days)
1. Introduce systems over the first tables:
   - Table 1: pool only.
   - Table 2: shop with fewer cards.
   - Table 3: side bets and the Kit.
   - Table 4: Discoveries.
2. Short card text, with the full text on long-press.
3. An end-of-shot summary chip.
4. Haptics on hits, sinks, scratches and table clears.
5. A next-unlock goal on the title screen.

### Phase 3: depth and polish (ongoing)
1. Finish the board reworks (2.4) and the rest of the new boards.
2. Rework or cut the unused Catalysts.
3. Split `main.gd`.
4. A branded splash, a store page and a smaller audio set.
5. Human playtests: 5 people, 3 runs each, watching the first 5 minutes.
