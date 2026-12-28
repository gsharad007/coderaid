# CodeRaid: Development Roadmap (draft v0.2)

Status: PROPOSED. Design: [DESIGN.md](DESIGN.md). Tech: [ARCHITECTURE.md](ARCHITECTURE.md).

Strategy:
1. **Vertical slices.** Each iteration ends with something a person can run and judge.
2. **Rules headless first, inside each slice.** Write the scenario, make `systems` pass it, then draw it.
3. **Thin engine.** The Bevy client is glue. It never owns a rule.
4. **Online last.** A server only after the hotseat playtest (I6) shows people want a rematch.

Sizes are S / M / L relative effort. No velocity data exists for this project, so there are no calendar estimates.

---

## 1. Current code state (audited 2026-12-09)

Branch `restarting` = `main` = commit `2c94215` (2024-04-05). About 2,070 lines of Rust in `src/`. Only `docs/` is new (untracked).

### What works
| Item | Evidence |
|---|---|
| Builds on rustc 1.97.1 with Bevy 0.13.0, 17 warnings | VERIFIED: `cargo test --locked` built in 2m42s |
| Face-flag cell model (`cell::Type`, 6 open bits) | VERIFIED: `src/game_cells_plugin.rs` |
| Box-drawing map parser, multi-level via blank lines | VERIFIED: `Cells::from_string` |
| Z-up world, orbit/pan camera (mouse and WASD) | VERIFIED: `src/camera_controller_plugin.rs`, `src/camera_setup_plugin.rs` |
| One bot with wall-follower nav, thrust, brakes on xpbd physics | VERIFIED by reading `src/game_bots_plugin.rs`; not run visually |

### Problems found
| # | Problem | Evidence | Label |
|---|---|---|---|
| 1 | 2 of 7 tests fail: `test_map_load_string_1x4x4`, `test_map_load_string_1x8x8` | `cargo test` output | VERIFIED |
| 2 | Cause of #1: the parser reads lines bottom-up (`.rev()`) and Y flags were swapped (commits `48713bf`, `abafd00`); the tests still expect top-down rows | Code + commit messages | INFERRED |
| 3 | `CellCoords::from_game_coordinates` uses `as_ivec3()`, which truncates toward zero; `-0.6` maps to cell `0`, not `-1`. Likely root of the HACK in `2c94215` | `src/game_coordinates_utils.rs` L37-39 | INFERRED (not tested) |
| 4 | `BotLogicUpdateTimer` ticks inside the per-bot loop; with N bots it ticks N times per frame | `src/game_bots_plugin.rs` L166-167 | VERIFIED (code); effect INFERRED |
| 5 | Random spawn is stubbed; the bot always spawns at (0,0,0) | `generate_random_cell_coords` | VERIFIED (code) |
| 6 | Every wall gets its own mesh, material, and point light | `spawn_wall` in `src/visual_scene_plugin.rs` | VERIFIED (code); cost INFERRED |
| 7 | Map parser has no characters for Z openings; levels cannot connect vertically | `cell_char_to_cell_type` | VERIFIED (code) |
| 8 | Each face is stored twice (once per neighbor cell) and can disagree | `can_move_in_direction` checks both cells | VERIFIED (code) |
| 9 | Dead code: `game_mover_plugin.rs`, `game_nav_plugin.rs` not registered | `src/main.rs` | VERIFIED |
| 10 | Bevy 0.13.0 vs latest 0.20.1; `bevy_xpbd_3d` renamed `avian3d` (latest 0.8.0) | crates.io API, last session | VERIFIED |
| 11 | `derive_more = "*"` and `itertools = "*"` wildcards | `Cargo.toml` | VERIFIED |
| 12 | Vulkan backend forced | `src/main.rs` L61 | VERIFIED (code); effect on non-Vulkan machines INFERRED |
| 13 | Missing cells count as fully open (`get_or_open_all` returns `OPEN_ALL`), so the edge of the map is not a wall | `src/game_cells_plugin.rs` L123-125 | VERIFIED (code); bot leaving the map INFERRED |
| 14 | Bot nav checks only forward, right, left, back; never up or down | `update_navigation_level2_component` L266-271 | VERIFIED |
| 15 | +Z walls are not drawn (call commented out) | `spawn_scene_cells` in `src/visual_scene_plugin.rs` | VERIFIED |
| 16 | Map files use box-drawing characters; the new standard requires ASCII authored files | 40 non-ASCII lines in `src/game_cells_plugin.rs`, 8 in `src/game_scene_plugin.rs` | VERIFIED |

Rows 13-15 were first reported by the alternative plan; re-checked in the source this session.

### Keep as ideas (not code)
- Face-based walls, now stored once (DESIGN 4.2).
- Layered text maps, in a new ASCII format (ARCHITECTURE 6.3).
- Z-up convention, `IBounds3`, orbit camera behavior.
- Leveled components (Brakes L0, Thruster L1, Navigation L2) become the module shop (DESIGN 6.2).

---

## 2. Iterations

```mermaid
graph TD
    I0[I0 Groundwork] --> I1[I1 Flight school - headless]
    I1 --> I2[I2 See it - Bevy viewer]
    I1 --> I4[I4 Credits at risk - headless]
    I2 --> I3[I3 Special Delivery - first duel]
    I3 --> I5[I5 Let someone else build it]
    I4 --> I5
    I5 --> I6[I6 Two seats, one machine]
    I6 --> I7[I7 Drill and blast]
    I6 --> I8[I8 Online async]
    I8 --> I9[I9 Content and parody]
```

Every iteration lists: playable result, build steps, scenarios (the BDD "then"), and the gate.

### I0: Groundwork (S). Needs the project name and owner approval for `AGENTS.md`
Playable: nothing new. `cargo xtask check` is green.
1. New repo (owner is considering it): create it with the workspace below and copy `docs/`; the old repo stays read-only. Same repo instead: `git mv` the old crate to `legacy/prototype/`, outside the workspace.
2. Root workspace: `crates/core`, `crates/systems`, `crates/cli`, `xtask`. Edition 2024. `rust-toolchain.toml` pinned to stable 1.100.1 (installed for msvc, VERIFIED: `rustup check`). `[workspace.lints]`; purity `clippy.toml` in `core` and `systems`.
3. `cargo xtask check`: fmt, clippy `-D warnings`, tests, ASCII scan, dependency-direction test.
4. Scenario runner plus one scenario: an idle bot at the dock does not move in 10 ticks.
5. `AGENTS.md`: build and test commands, project traits, assurance levels, evidence labels, links to `docs/`.

Gate: `cargo xtask check` exits 0 on a clean checkout. Red evidence: adding `bevy` to `core` makes it exit non-zero.

### I1: Flight school (M). Headless
Playable: the CLI flies a bot through a 3-layer lair with a vertical shaft; it grabs cash and docks.
1. `core`: units, `Vec3i`, 24 orientations, lair (carved cells, faces stored once, overrides), ASCII lair format, materials data.
2. `systems`: columns, schedule, physics kernel (thrust, per-axis collision, restitution), snapped turns, autopilot.
3. Gadget Cards v0. Conditions: `always`, `carrying_cash`, `cash_visible`, `bump_ahead`. Actions: `explore` (3D wall-follow, includes up and down), `move_to_cash`, `grab`, `retrace`, `dock`. Decision log.
4. Events, state hash, `run_raid` wrapper.
5. `cli`: `coderaid run <lair> <program> --seed N` prints decisions, events, outcome.

Scenarios:
- Given the stock explorer, when it runs the shaft lair, then it docks carrying the cash.
- Given a bot at max speed toward a wall, when it hits, then it stops at contact and bounces by the data restitution.
- Property: no tick puts a bot inside a closed face (random thrust sequences).
- Property: no per-tick position change exceeds `max_speed` (headless "smooth").
- Same input twice gives the same hashes; debug and release give the same output.

Gate: all green; the CLI run prints a route that uses the shaft.

### I2: See it (M). Bevy glue
Playable: watch I1 raids in 3D with smooth motion.
1. Spike first: latest Bevy (0.20.1, exact pin) opens a window on this machine. If it fails, stop and report; the owner chose latest versions (ADR-004).
2. `crates/client`: one mesh per chunk from faces, a few lights, orbit camera (port the behavior from the prototype).
3. Replay player: step `systems`, interpolate position between ticks, rotate smoothly between orientations; play, pause, speed, scrub.
4. Two views: Villain (everything) and Agent (`AgentReport` only; the module cannot import `World`).
5. Caption cards from events (POW!, DISPATCHED!).

Gate: the owner watches a raid and judges the motion smooth (OBSERVED by owner). Measure frame time and record it; set the frame budget from that first measurement.
Decision after the gate: is snapped rotation enough, or is free rotation (ADR-003 option D) needed?

### I3: Special Delivery (M). The first duel
Playable: the stock program gets stamped, sorted down a shaft, and gift-wrapped. Changing one card lets it extract.
1. Devices in data: Customs Brush, Pneumatic Postmaster, Complimentary Gift Wrapper (cue, trigger, effect, counter; DESIGN 5.2).
2. Trigger and effect systems: marks, launch force, capture, cause links. Chain = distinct devices on one cause path.
3. Sensors v0: position packets, camera snapshots (grid ray, range from data), echo ping (open distance per axis). Lost signal = last-known position.
4. Transmission: exit, radio range (data), black box. `AgentReport` built only from transmitted observations.
5. Cards v1. Conditions: `sees(cue)`, `marked`, `echo_open(dir)`. Actions: `brace`, `avoid_lane`, `inspect`. CPU budget per tick.

Scenarios:
- Given the stock explorer, when it enters the mailroom, then Stamped, Sorted, Captured happen in that order, chain length 3.
- Given a program with `WHEN sees(ribbon) DO avoid_lane`, then the bot extracts.
- Given 3 devices that fire near a bot without causing each other, then the chain length is 1.
- Given a captured bot, when devices fire on it again, then no Infamy is added.
- Metamorphic: changing a chamber no sensor reached leaves the `AgentReport` byte-identical.

Gate: a tester with only the Agent view points to the evidence for their card edit. The same fixture rerun gives the same outcome and event order.

### I4: Credits at risk (S). Headless, can run beside I2-I3
Playable: the CLI prints a ledger for each raid.
1. Accounts: wallet, vault cash, maze value, bot escrow (DESIGN 8.1).
2. `settle` (wrapper + kernel): reserve at raid start; extraction loss; salvage on lost bots; offline when vault cash < maze value.
3. `rules.ron`: `salvage_pct`, `extraction_loss_pct` as `Percent`.
4. One active raid per vault; settlement keyed by raid id.
5. CLI ledger output.

Scenarios: clean win; total loss; scout lost and mule extracts (DESIGN 8.2 example); vault ends below maze value, lair goes offline; second settlement is a no-op; failed raid, raider pays repair to the global bank; successful raid, no auto-repair.
Property: credits are conserved (wallets + vaults + escrow + global bank stay constant).
Gate: all green; the DESIGN 8.2 example reproduces exactly.

### I5: Let someone else build it (L). Editor
Playable: a second person builds and publishes a lair without editing Rust.
1. Layer-slice editor: carve, change layer, place and rotate devices, wire triggers, undo (pure `EditCommand`s in `core`).
2. Live budget bar: maze value vs vault cash.
3. Publish check: cash and dock reachable, budget, every device has a cue; then a private proof run must extract.
4. Save and load with atomic writes; interrupted-write test (`persistent-state` trait).
5. Prefab rooms from data.

Gate: a second person builds a different beatable lair. A sealed lair and an over-budget lair both fail with a reason.

### I6: Two seats, one machine (M). Hotseat playtest
Playable: two local profiles raid each other's unseen lairs.
1. Profiles with wallets.
2. Card editor UI.
3. Separate replays per role; metrics log (raid success, bots lost, replays watched to the end, edits after a raid, money in and out).
4. Starter kit: 3 lairs, 3 programs, short tutorial text.
5. Write findings to `docs/PLAYTEST-1.md`; change only what the evidence supports.

Gate: after swapping roles, each player names one change from their own replay. At least 1 defend-raid-rebuild-raid cycle per player.

### I7: Drill and blast (M). Owner's later variation
1. Material data: `drill` and `blast_hp` per face (DESIGN 4.5).
2. Reinforced wall tiers.
3. Drill module: slow and loud; wakes listening devices.
4. Exploding Pen module: the bot blows itself up; faces in range take blast damage.
5. Publish check: vault walls immune; solvability still assumes no drilling.

Scenarios: a kamikaze opens plaster but not titanium; its value goes to the vault as salvage; drilling wakes a listener.

### I8: Online async (L)
1. Server (axum + SQLite are candidates; choose at I8).
2. Immutable lair and program versions; one raid worker runs `systems`.
3. Clients receive only their permitted report.
4. Notifications ("Your lair was raided by Agent 0x07").
5. Supply-chain gates (`cargo-deny`, `cargo-audit`) before any public build.

Gate: a defender edit cannot change an accepted raid; a worker retry cannot pay twice; an Agent download contains no unseen rooms.

### I9: Content and parody (L, ongoing)
- More device families: Applause Sign, Executive Revolving Office, Giant Fan, Space Airlock, Slowly Descending Laser.
- Henchbots; PvE "Agency Training Asteroid" as the tutorial.
- Narrator lines, monologues, Saint-style calling card, award screens, music stingers.
- Free-rotation chassis if I2 asked for it. Q-Script only with its own ADR.

---

## 3. Alternative plan: what was adopted

| Topic | Alternative plan | This roadmap | Reason |
|---|---|---|---|
| First duel | Special Delivery | Adopted as I3 | Small, funny, tests the core question |
| Before the duel | Starts with Special Delivery | I1 flight and I2 viewer first | Owner's movement answer: thrust flight must work and look smooth before traps push it |
| Engine | Keep locked Bevy 0.13; upgrade separately | New thin client on latest Bevy; no fallback | Owner chose latest everything; the client is glue only |
| Chains | Causal links | Adopted; replaces the 5 s window | Rewards design, not proximity |
| Information | Reports from observations; unseen-chamber test | Adopted; also enforced by module imports | Two checks for the main rule of the game |
| Money | Wallet, vault, bot value; settle once; offline if underfunded | Adopted, plus tunable salvage and extraction loss | Owner answers 3 and 4 |
| Money timing | After two seats | I4, beside I2-I3 | Small headless work; the hotseat needs stakes |
| Movement | Cell steps first, free flight later | Fixed-point thrust now, snapped rotation | Owner wants physics feel |

## 4. Playtest rules

| Iteration | Question | Signal |
|---|---|---|
| I2 | Does flight look smooth and the push readable? | Owner can predict where a pushed bot ends up |
| I3 | After losing, can each player name one thing to change? | They name it without help |
| I3 | Is watching a bot fail funny? | People laugh or ask to watch again |
| I5 | Do builders chain devices or place the single best one? | Chain length in saved lairs |
| I6 | Do players rebuild and retry? | Edits after raids; second raid on the same lair |

- Change one thing per replay.
- If Agents cannot explain a loss, fix the cue or the report before adding devices.
- If builders make long empty corridors, change dig cost or chain scoring.
- If nobody wants a rematch, try another encounter before writing network code.

## 5. Working loop per behavior
1. Write the scenario or `given_when_then` test. Run it; see it fail for the intended reason (red).
2. Smallest change in `core` or `systems` that passes (green).
3. Refactor with the suite green; scoped `cargo mutants` (blue).
4. Only then draw it in the client.
5. Commit per behavior, with the red and green commands in the evidence.

## 6. Not now
- Server before I6 data exists.
- Q-Script before Gadget Cards are fun.
- Free rotation before the I2 playtest asks for it.
- Bot-bot collisions before squads exist.
- Art polish before replays are readable.
- Web build (owner: desktop first).
