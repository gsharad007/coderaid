# CodeRaid: Architecture (draft v0.1)

Status: PROPOSED. None of this code exists yet.
Game rules: [DESIGN.md](DESIGN.md). Build order: [ROADMAP.md](ROADMAP.md).
Coding standard: the owner's "Coding Standards Pass - God-of-Gods Tier (Rust)" prompt. Section 9 maps it to this repo.

Owner requirements (2026-12-09): BDD, TDD, data-driven, ECS, pure FP. Core game and game systems are separate from the engine. The engine is a glue layer on top, so it can be replaced.

---

## 1. Layers

Dependencies point down only. A lower layer never names a higher one.

```mermaid
graph TD
    CL[client - Bevy adapter, glue only] --> SY[systems - ECS world, schedule, run_raid]
    CLI[cli - files, args, text output] --> SY
    SV[server - later] --> SY
    SY --> CO[core - domain values and pure rules]
    CL --> CO
    CLI --> CO
```

| Crate | One job | May depend on | Must not depend on |
|---|---|---|---|
| `crates/core` | Domain values and pure rules: units, lair, materials, devices, cards, ledger, content parsing | `serde`, `ron`, `thiserror` | Bevy, file/network I/O, clock, threads, RNG crates |
| `crates/systems` | Raid simulation: entity tables, systems, fixed schedule, events, viewer reports | `core` | same list as `core` |
| `crates/cli` | Shell: read files, call `systems`, print text | `core`, `systems`, an arg parser | Bevy |
| `crates/client` | Engine glue: draw snapshots, play replays, map editor input to core commands | `core`, `systems`, `bevy` | - |
| `xtask` | `cargo xtask check`: one entry point for local runs and CI | std, `serde_json` | game crate internals |
| Old code | The Bevy 0.13 prototype, read-only reference: a separate repo if the owner starts fresh, else `legacy/prototype` | outside the workspace | - |

- Engine swap = rewrite `crates/client` only. A fitness test (section 8) fails the build if `core` or `systems` ever pulls in a `bevy*` crate.
- The client holds no game rules. It reads `Snapshot` and `Event` values and sends `EditCommand` values. Rule checks run in `core`.
- Versions (owner decision): latest everything. Rust stable 1.100.1 (VERIFIED: `rustup check`, 2026-12-09), edition 2024 (latest edition, INFERRED: editions ship every 3 years), Bevy 0.20.1 and `avian3d` 0.8.0 (VERIFIED: crates.io, 2026-12-09). Exact pins in `Cargo.lock`; review `cargo update` once per iteration.
- Desktop first (owner decision). The new client uses Bevy's default render backends. The prototype forces Vulkan (`src/main.rs`); the new client does not copy that.

## 2. Core game (pure FP)

- Every domain number is a newtype: `Credits(u64)`, `Percent(u8)`, `Tick(u32)`, `EntityId(u16)`, `CellPos`, `SubPos`, `Velocity`, `MaterialId`, `DeviceKindId`.
- One validating constructor per type. Raw input becomes refined types at the edge (`Percent::try_from(u8)` rejects 101).
- Closed choices are enums: `Orientation` (24 values), `Outcome { Extracted, Destroyed, Captured, Stranded }`, `Cue`, `Condition`, `Action`.
- Functions take values and return values. Effects are data: the core returns `Event` and `LedgerEntry` values; shells write files or databases.
- Each public operation = checked wrapper + pure kernel, same verb. Example: `pub fn settle` parses and checks; `kernel::settle` does only the arithmetic.
- Edit commands are pure: `apply(&Lair, EditCommand) -> Result<Lair, EditError>`. Undo keeps the previous `Lair` value.

## 3. Game systems (ECS)

### 3.1 Model
- **Entities** are dense `EntityId(u16)` values assigned when a raid loads, in a stable order (devices by cell position, then bots by squad slot). Bound: `MAX_ENTITIES` (named const, value `estimate`).
- No spawn or despawn during a raid in I1-I3. "Destroyed" and "captured" are component states. Debris and dropped beacons come later, with ids from a monotonic counter.
- **Components** are plain data in columns: `Column<T>` wraps `Vec<Option<T>>`, indexed by `EntityId`. Starter set: `Body`, `Hull`, `Chassis`, `Program`, `Memory`, `Cargo`, `Mark`, `Device`, `Trigger`, `Captured`.
- **Systems** are pure functions over columns. Each signature lists what it reads (`&Column<T>`) and returns what it writes. No system reads the whole `World`.
- Iteration order = `EntityId` order. No `HashMap` in `systems`.

### 3.2 Schedule (fixed order, one list in code)
1. `sense`: bodies, lair, devices -> observations
2. `decide`: observations, programs, memory -> intents, memory, decision log
3. `steer`: intents, bodies, chassis -> thrust
4. `fire_triggers`: bodies, marks, devices -> activations (each with a cause link)
5. `apply_effects`: activations -> forces, marks, captures, events
6. `integrate`: bodies, thrust, forces, lair -> bodies, bump events
7. `move_cargo`: grab, carry, dock, extract
8. `transmit`: observations -> what reaches the Agent (exit, radio range, black box)
9. `hash_state`: every N ticks (`estimate`)

`tick(&World, &Rules) -> Step { world, events }`. `run_raid(&RaidInput) -> RaidRecord` folds `tick` until every bot has an outcome or `max_raid_ticks` passes.

### 3.3 ADR-001: own entity tables, not `bevy_ecs` or `hecs` (PROPOSED)
- Reason: iteration order is fixed by construction; no engine dependency in `systems`.
- `bevy_ecs` and `hecs` iterate by archetype. Whether that order is stable across versions is UNKNOWN; neither is needed for a few hundred entities (`estimate`).
- Cost: we own the column code (small, `estimate`).
- Revisit when: entity count or system count outgrows the estimate, or profiling shows column cloning costs too much.
- Allocation: I1 allows a new column per tick. No profile exists yet. If one shows a cost, switch to double-buffered columns passed into the kernels.

## 4. Determinism

- Integer math only in `core` and `systems`. No `f32`/`f64` (clippy `float_arithmetic` deny in both crates).
- Own PRNG (SplitMix64, about 15 lines), seeded per raid, passed as `&mut Rng`. No ambient RNG.
- No clock. Time is `Tick`. `tick_hz` is data.
- State hash with a fixed algorithm (FNV-1a). Not `std::hash::DefaultHasher`: its algorithm is unspecified and may change between Rust releases (INFERRED from std docs, not re-read this session).
- Tests: the same input twice gives the same hashes; debug and release builds give the same output (`cargo xtask determinism`).
- Replays are recorded outputs, filtered per viewer. Inputs (lair, programs, seed) stay with the server or the local hotseat runner. The Villain never receives the Agent's program. The Agent never receives the lair.

## 5. Physics kernel (ADR-003, PROPOSED)

Owner wants smooth, thrust-based flight that stays repeatable when traps push, pull, or drop a bot.

### 5.1 Options
| Option | Smooth | Same result on every machine | Trap pushes readable | Effort |
|---|---|---|---|---|
| A. Grid steps, client tween | Looks smooth; motion is stepwise | Yes | Yes | S |
| B. Float physics engine (`avian3d`) | Yes | UNKNOWN: has an `enhanced-determinism` feature (VERIFIED, crates.io), cross-CPU bit-exactness unverified | Spin and friction can look random | S now, risk later |
| C. Fixed-point Newtonian translation, snapped rotation, axis-aligned colliders | Yes | Yes by construction (INFERRED until hashes match on 2 machines) | Yes: forces act along axes, no spin | M |
| D. C plus free rotation (fixed-point quaternions) | Most | Yes if integer | Harder to read | L |

Recommendation: C now. D later as a "pro" chassis if the I2 playtest asks for it. B only for cosmetic client effects (debris).

### 5.2 Rules of option C
- Units: 1 cell = 1024 sub-units (`estimate`, a power of two). Cell index = `pos.div_euclid(1024)`. This floors negative positions, which avoids prototype bug #3 (ROADMAP section 1).
- Body state: position and velocity per axis (`i32`), one of 24 orientations, optional turn in progress.
- Step: velocity += thrust + forces; clamp each axis to `max_speed`; move X, then Y, then Z.
- Collision: the bot is an axis-aligned cube (half-size from chassis data, below half a cell). After each axis move, if the cube overlaps a closed face, clamp it to the face and set that velocity axis to `-v * restitution` (a ratio from data). Emit `Bumped { speed }`.
- `max_speed` stays below 1 cell per tick, so each axis crosses at most one face per tick. This keeps the kernel simple.
- Rotation: a turn takes `turn_ticks` (data). Orientation snaps at the end. Thrusters and sensors stay on the 6 body axes, so the kernel needs no trig and no square roots.
- Device forces: push (constant acceleration along one axis in a zone), launch (set velocity), drop (local gravity), pull (per-axis acceleration toward a point).
- Autopilot: tier-1 programs give intents ("next cell up", "hold", "retrace"). An integer P-controller per axis turns intents into thrust, capped by the chassis. Weak thrusters lose to a strong fan.
- Bot-bot collisions: none in I1-I3 (bots pass through each other). PROPOSED; add AABB separation later.

### 5.3 Smooth on screen
- The sim runs at `tick_hz`. The client renders at frame rate and interpolates position between ticks and rotation between orientations.
- Headless check for smoothness: no per-tick position change exceeds `max_speed` (scenario assertion in I1).

## 6. Data-driven content

### 6.1 Files
| Path | Holds |
|---|---|
| `content/rules.ron` | `tick_hz`, `max_raid_ticks`, `salvage_pct`, `extraction_loss_pct`, sensor ranges |
| `content/materials.ron` | Face materials: passable, see-through, echo result, later drill and blast values |
| `content/devices.ron` | Device kinds: cue, trigger, effect, cost, counter |
| `content/chassis.ron`, `content/modules.ron` | Bot parts and costs |
| `lairs/*.ron` | Hand-made lairs |
| `programs/*.ron` | Gadget Card programs |
| `scenarios/**/*.ron` | BDD feature scenarios (section 7) |

### 6.2 Loader rules
- One loader: `core::content::parse(&str) -> Result<T, ContentError>`. Shells read the file; the core parses text.
- `#[serde(deny_unknown_fields)]` everywhere. IDs parse into newtypes. Errors name the file, path, and field.
- Cross-reference check in the same loader: IDs resolve, no duplicates, no orphans.
- A `version` field in every file; migrations are explicit.
- `cargo xtask check` parses every shipped data file.
- No comments in data files (standard: comment rules cover config). Units and meanings live in this document.

### 6.3 Lair text format (ASCII only)
The prototype map format uses box-drawing characters (VERIFIED: 40 non-ASCII lines in `src/game_cells_plugin.rs`). The standard requires ASCII authored files, so the new format is new:

```ron
Lair(
    version: 1,
    layers: [
        [
            "#####",
            "#D..#",
            "###.#",
            "#####",
        ],
        [
            "#####",
            "####.",
            "###.#",
            "#####",
        ],
    ],
    faces: [],
    devices: [],
)
```

- `#` rock, `.` carved, `D` dock on the surface, `$` vault cash. More symbols come with devices.
- Faces between a carved cell and rock are walls. Faces between two carved cells are open. `faces` lists overrides (doors, glass, thin walls).
- Layers list bottom (z = 0) first. In a layer, the first row is the highest y (north-up map). One fixture test pins both orders, so the prototype's row-order bug (ROADMAP problems 1-2) cannot return silently.

## 7. BDD and TDD

### 7.1 Test levels
| Level | Form | Location | Drives |
|---|---|---|---|
| Feature scenario | RON file: given, when, then | `scenarios/**/*.ron`, one runner | `systems::run_raid` wrapper |
| Unit behavior | `#[test] fn given_x_when_y_then_z`, table cases with `rstest` | next to the code | wrappers and kernels |
| Property / metamorphic | `proptest` | `crates/*/tests/` | kernels: physics, ledger, report filter |

Scenario example (PROPOSED format):

```ron
Scenario(
    given: (lair: "lairs/special_delivery.ron", squad: ["programs/stock_explorer.ron"], seed: 1),
    when: RunToEnd,
    then: [
        EventsInOrder([Stamped(bot: 0), Sorted(bot: 0), Captured(bot: 0)]),
        ChainLength(bot: 0, length: 3),
        Outcome(bot: 0, Captured),
    ],
)
```

- The runner turns each file into one named test. Candidate: `rstest` `#[files]` (INFERRED from memory of its docs; check the current version first).
- Adding a scenario needs no Rust change.

### 7.2 Red, green, blue
1. Red: write the scenario or test; run the narrowest command; see it fail for the intended reason.
2. Green: smallest change that passes.
3. Blue: refactor with the suite green; run `cargo mutants` on the changed file.
4. One behavior per cycle. Record the red output in the commit or PR evidence.

### 7.3 Properties to hold from day one
1. A bot never overlaps a closed face.
2. The same raid input gives the same state hashes.
3. Credits are conserved: wallets + vaults + escrow + global bank stay constant.
4. Settling the same raid twice changes nothing the second time.
5. Changing a chamber no sensor reached leaves the Agent report byte-identical.

### 7.4 Information boundary in types
- The Agent view in the client receives only `AgentReport`. That module cannot import `World` (checked by a fitness test).
- Property 5 checks the same boundary at runtime.

## 8. Fitness functions (`cargo xtask check`)

| Check | How | Fails when |
|---|---|---|
| Dependency direction | `cargo metadata` | `core` or `systems` depends on `bevy*`, `tokio`, `rand`, or each other in the wrong direction |
| Purity | `clippy.toml` in `core` and `systems`: `disallowed-methods` (`Instant::now`, `SystemTime::now`, `std::env::var`, `std::fs::*`), `disallowed-types` (`std::fs::File`, `std::net::TcpStream`, `std::collections::HashMap`) | any use |
| Size and complexity | clippy `too-many-lines-threshold = 20`, `cognitive-complexity-threshold = 15`, `too-many-arguments-threshold = 5` (standard's hard caps) | over a cap |
| ASCII | byte scan of authored files | any byte outside 0x20-0x7E plus tab and line endings |
| Content | load every shipped data file | parse or cross-reference error |
| Determinism | run all scenarios in debug and release, compare output | any difference |
| Agent view isolation | scan `crates/client/src/agent_view` imports | `World` imported |

## 9. Standard adoption

### 9.1 Project traits (to declare in `AGENTS.md` after owner approval)
| Trait | Applies | Evidence |
|---|---|---|
| `many-entities` | Yes | Bots, devices, triggers per raid |
| `deadline` | Client only | Frame loop; replay stepping must fit a frame |
| `persistent-state` | From I5 | Saved lairs, programs, replays, wallets |
| `work-contract` | From I3 | Per-bot CPU budget per tick for card evaluation |
| `external-io` | From I8 | Server, network |
| `performance-claims` | No | No published numbers |
| `safety-critical`, `certification` | No | Game |

### 9.2 Assurance levels (PROPOSED)
| Crate | Level | Gates |
|---|---|---|
| `core` | L2 | clippy, property tests, fuzzed loaders, `cargo-mutants` |
| `systems` | L2, plus L3 determinism harness | above, plus debug/release replay comparison |
| `core::ledger` kernel | L3 target | the standard puts money at L3 minimum |
| `cli`, `client`, `xtask` | L0 | clippy `-D warnings`, fmt, doc-clean |

### 9.3 Rules with large effect on this repo
- No source comments except `HACK:`/`WORKAROUND:`, algorithm references, and rare `WHY:` lines. No `///` doc comments; rustdoc comes from external files via `#[doc = include_str!(...)]`.
- Functions: target 8 lines, cap 20. Parameters: target 3, cap 5. Files: target 200 lines, cap 500.
- Every loop and input has a named bound: `MAX_ENTITIES`, `MAX_SQUAD`, `MAX_CARDS`, `MAX_RAID_TICKS`, `MAX_LAIR_DIM`.
- Debug builds crash on a broken invariant. Release builds end the raid with a declared safe outcome (all bots `Stranded`, no money moves) and log the cause.
- Gadget Cards are an interpreter of typed enums, not strings. The standard requires an ADR for any embedded interpreter: ADR-002 below. Q-Script (Rhai or WASM) needs its own ADR.

### 9.4 Not adopted yet (reason, remaining risk)
| Item | Reason | Risk |
|---|---|---|
| Lean 4 proofs | No safety-critical claim | Ledger conservation rests on property tests only |
| Loom / Shuttle | The sim is single-threaded | None until threads appear |
| Fuzzing | No loaders exist yet; start in I1 | Loader bugs until then |
| `cargo-deny`, `cargo-vet`, `cargo-audit` | No public build yet; start before I8 | Supply-chain issues unchecked until then |

### 9.5 Conflict: the prototype
The old code breaks several rules: `///` comments, non-ASCII map files, functions over 20 lines, `unwrap_used` only at warn. Resolution: keep it outside the workspace gates (separate repo or `legacy/prototype`). Port ideas, not lines.

## 10. Decision log

| ID | Decision | Status | Reason | Revisit when |
|---|---|---|---|---|
| ADR-001 | Own entity tables in `systems` | PROPOSED | Fixed order; engine-free | Section 3.3 |
| ADR-002 | Gadget Cards = typed enums run by `systems`; no string expressions | PROPOSED | Standard requires an ADR for interpreters | Q-Script tier |
| ADR-003 | Fixed-point Newtonian translation, snapped rotation | PROPOSED | Owner wants thrust feel and repeatable traps | After the I2 playtest |
| ADR-004 | New thin client on latest Bevy; latest versions everywhere; prototype frozen | Accepted by owner 2026-12-09 | Client is glue only; avoids porting twice | Bevy spike fails |
| ADR-005 | Separate wallet, vault cash, maze value, bot escrow | PROPOSED | Budget rule stays non-circular | I4 ledger tests |
