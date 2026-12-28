# CodeRaid: Game Design (draft v0.2)

Status: PROPOSED. Nothing in this file is playtested.
Every number marked `estimate` is a tuning placeholder, not a spec.
Owner decisions (2026-12-09) are in section 12. Tech design is in [ARCHITECTURE.md](ARCHITECTURE.md).

Evidence labels: VERIFIED, OBSERVED, INFERRED, PROPOSED, UNKNOWN.

---

## 1. Pitch

Async player-vs-player heist game in space.

- The **Villain** carves a 3D voxel lair into an asteroid. The lair guards a vault of money. The Villain fills it with mazes and absurd, chained traps.
- The **Agent** sends fully autonomous, pre-programmed bots into the lair to steal the money.
- The Agent sees only the outside of the asteroid, plus whatever the bots report back.
- Bots that die or get lost inside pay the Villain. Loot carried out pays the Agent.
- The Agent wins by **extraction**. Finding the money is half the job; a bot must carry it out.
- Nobody acts during a raid. The lair runs without its owner. The bots run without their author.
- Every player is a villain (owner decision 9). Each one guards a lair and raids rivals' lairs. In this file, "Villain" means the player defending and "Agent" means the player raiding. Final role names are pending (12.2).
- Style: 1960s spy parody. Sources: Evil Genius, James Bond, The Saint, Batman (1966 TV), Austin Powers.

## 2. Design pillars

1. **Two hats.** Every player builds lairs and raids lairs.
2. **Both sides program.** Agents program bots. Villains wire trap logic.
3. **Knowledge is loot.** Agents start blind. Map data must be carried out. It goes stale when the Villain rebuilds.
4. **Style pays.** Long, ironic trap chains earn Infamy. Plain, efficient traps protect money. Players trade one for the other.
5. **Failure is funny.** Every bot death should make a replay worth sharing.

## 3. Roles and core loops

### Villain loop
1. Pay for digging and devices from the wallet. The lair's total value must stay at or below the cash in its vault (section 8).
2. Publish a lair version. The publish checks must pass (section 4.3).
3. Get raided while offline. No changes to a lair during a raid.
4. Watch the full replay ("security footage"): which cue the intruder ignored, which room it skipped. Collect salvage and Infamy. The Agent's program stays private.
5. Rebuild, expand, or open another lair.

### Agent loop
1. Pick a target asteroid. See its outside, its vault size band, and your old intel.
2. Build bots in Q-Branch (the gadget shop). Write or pick bot programs.
3. Launch the raid. The server resolves it at once.
4. Watch the mission feed: only what the bots saw and sent back. No piloting, retasking, or patching mid-raid.
5. Keep the loot and intel. Compare what a bot sensed, which rule fired, and what it did. Improve programs. Try again.

### Money flow

```mermaid
graph TD
    W[Player wallet] -->|dig, build, repair| G[Global bank]
    W -->|deposit| V[Vault cash]
    V -->|withdraw above maze value| W
    W -->|buy bots| B[Raid bots - escrowed]
    B -->|destroyed or lost x salvage rate| V
    B -->|salvage remainder| G
    B -->|survive| W
    V -->|loot carried out minus loss| W
    V -->|extraction loss| G
    G -->|stipend, PvE, bounties, loaner bots| W
```

## 4. The lair

### 4.1 Space and grid
- A lair is a box of cells inside an asteroid. Z is up (same as the current code).
- Default material is solid rock. Building means carving cells and placing face items and cell items.
- Starter size: 16 x 16 x 16 cells (`estimate`). Bigger sizes unlock with Infamy.
- Zero gravity by default. Gravity generators create a local "down".

### 4.2 Data model: faces and cells
This extends the current `cell::Type` open-face bitflags in `src/game_cells_plugin.rs`.
Change: each face is stored once (shared by the 2 cells it separates) and holds a type byte instead of 1 bit.

| Face type | Bots move through | Camera sees through | Lidar result | Notes |
|---|---|---|---|---|
| Rock | No (drill and blast later, 4.5) | No | Wall | Default |
| Wall: plaster / steel / titanium | No (blast resistance by tier later, 4.5) | No | Wall | Cost by tier |
| Open | Yes | Yes | Open | |
| Door | When open | When open | Door | Locks: none, keycard, hack, timer |
| One-way door | One direction | Yes | Door | |
| Vent grate | Micro bots only | Yes | Grate | |
| Glass | No | Yes | Wall | |
| Laser grid | Yes, with damage | Yes | Open | Trap face |
| Hologram wall | Yes | Looks like wall | Open | Fools cameras |
| Painted tunnel | No | Looks open | Wall | Looney Tunes gag |

Cell contents: empty, vault, entrance, trap, trigger, gravity generator, conveyor, decoy vault, decor.

### 4.3 The Villain's Code (publish rules)
1. **Budget:** maze value <= vault cash, at publish and to stay online (owner's rule; section 8.2).
2. **Solvable:** a standard bot can reach the vault from an entrance without drilling. Traps do not count as blockers. Check: BFS over faces.
3. **Visible entrance:** at least one entrance on the surface.
4. **Telegraph:** every trap gives off a cue (heat, EM, sound, motion) that at least one bot sensor can detect. No instant death without any counter.
5. **Vault walls cannot be drilled or blasted.** Later drilling (4.5) can skip parts of the maze but cannot open the vault.
6. **Proof run:** before publish, a Villain test bot (stock or own) must extract under normal sensors and live traps. The run stays private. It proves one solution exists, not that a stranger can find it. Super Mario Maker uses a similar upload rule (OBSERVED, genre knowledge, not re-checked).

### 4.4 Outside view (all the Agent sees)
- Asteroid shell, surface entrances (real and decoy), vents, antennas.
- Vault size band ("rich", "very rich", "obscene").
- "Renovation dust" for some hours after the Villain edits the lair (PROPOSED). It tells the Agent that old intel may be stale.
- No x-ray. No inside view.

### 4.5 Drill and blast (later variation, ROADMAP I7)
Not at launch (owner decision 2). Planned as data on each face material:
- `drill`: ticks to drill through, or none. Drilling is loud and wakes listening devices.
- `blast_hp`: damage a face absorbs before it opens, or none.
- Rock types: soft (drillable), hard (blast only), core rock (neither).
- Reinforced walls: higher tiers slow or block both.
- Kamikaze bots (Exploding Pen module) blow a hole and are destroyed. They count as lost, so their value goes to the vault as salvage.
- Vault walls are immune to both. The solvability check still assumes no drilling or blasting.

Repair after a raid (owner decision 8; covers holes and spent devices):
- **Raid failed:** the lair auto-repairs. The raiding player pays the repair cost to the global bank.
- **Raid succeeded:** no auto-repair. The lair stays damaged, and usually offline, because take-it-all can empty the vault. The owner can pay for a one-step full repair, refill the vault, and republish.
- PROPOSED: reserve the worst-case repair cost from the raider at raid start, like bot escrow, so a broke raider cannot leave a debt.
- Open: what counts as "succeeded" (12.2).

## 5. Traps

### 5.1 Three trap parts
Defenders wire traps like a small program:
- **Triggers:** pressure plate, tripwire laser, motion camera cone, sonar listener, metal detector, door sensor, vault-touch, timer, counter (fires on the Nth bot).
- **Logic:** AND, OR, NOT, delay, latch, sequencer.
- **Effects:** the traps below.

Evil Genius facts (OBSERVED: Wikipedia, "Evil Genius (video game)", fetched 2026-12-09):
- Corridors hold traps that deter agents trying to gather evidence, steal money, or sabotage.
- Trap results range from confusion and movement impairment to stat loss and death.
- Catching agents in a combination of traps pays the player money.
- An IGN review quoted there asks for "more useful information about why things happened". The cause-linked replay (5.3) targets that gap.
- Still UNKNOWN: exact trap list and wiring rules (the fandom wiki returned HTTP 403).

### 5.2 Starter trap catalog
Names are original parodies. Mechanics are genre-inspired.
Every device needs a cue a bot can sense, a consequence, and a counter a prepared bot can use.

Mailroom set (first slice, ROADMAP I3; from the alternative plan):

| Device | Effect | Cue | Counter | Chain role |
|---|---|---|---|---|
| Customs Brush | Paints `EXPRESS` on a passing bot; other devices react to the mark | Brush extends before contact | Back away or take the unstamped lane | Starter |
| Pneumatic Postmaster | Launches marked bots into the shaft it points at | Rollers turn, arrow lights up | Brace, or leave the marked lane | Redirect |
| Complimentary Gift Wrapper | Captures a bot delivered between its ribbons; prints a receipt for the Villain | Ribbon visible across the chute | A bot looking sideways sees it before committing | Finisher (capture) |
| Applause Sign (later) | Hears echo pings; closes an iris | Meter reacts to sound | Camera-led bot crosses quietly | Sensor trap |
| Executive Revolving Office (later) | Rotates the room's signs; shows a false exit | Room turns | Compare own orientation with the recorded route | Info attack |

General catalog:

| Trap | Effect | Counter | Chain role | Homage |
|---|---|---|---|---|
| Giant Fan | Pushes bot along an axis until it hits something | Anchor clamps, heavy chassis | Chain starter | Evil Genius genre (from memory) |
| Spring Boxing Glove | Punches bot 1-3 cells | Bump sensor and timing | Redirect | Batman '66, Looney Tunes |
| Space Airlock | Blows bot out of the asteroid | Magnetic boots, tether | Finisher. The bot floats past the Agent's own outside camera | Bond in space |
| Laser Grid | Damage while crossing | Smoke shows beams; timing | Area denial | Bond |
| Slowly Descending Laser | Slow cut, big Infamy, escapable | Laser-watch cutter | Monologue trap | Goldfinger: "No, Mr. Bot, I expect you to segfault" |
| Space Shark Tank (with lasers) | Zero-g water sphere, sharks bite | Bot-Shark Repellent | Finisher | Austin Powers, Batman '66 |
| Trash Compactor | Walls close in | Brace module, speed | Finisher | Star Wars |
| Electromagnet | Pulls metal bots to one cell | Ceramic chassis | Gathers bots for a crusher | Bond villains |
| Tesla Coil Floor | Stun; electronics off for N ticks | Faraday armor | Holds bot for a slow trap | 60s sci-fi |
| Rust Mist | Slow corrosion | Wax coat | Attrition. Joke: the only thing in the lair written in Rust | Coder humor |
| Conveyor of Doom | Carries bot slowly to a buzz saw | Reverse thrust | Monologue trap | Serial cliffhangers |
| Gravity Well | Creates "down"; bot falls into a pit | Thrusters | Redirect | |
| Rotating Room | Room turns 90 degrees; bot's compass is wrong | Gyro compass | Info attack | Batman '66 villain sets |
| Teleporter Pad | Moves bot; corrupts its map | Beacon triangulation | Info attack | 60s sci-fi |
| Cage Drop / Net | Captures bot; Agent may pay ransom | Cutter | Capture | Batman '66 cliffhangers |
| Glue Floor | Stuck for N ticks | Heat lance | Hold | Home Alone |
| Bowling Ball Run | Rolling ball pushes along a corridor | Dodge into side room | Redirect | Indiana Jones |
| Decoy Vault | Fake loot (chocolate coins) fills cargo | Metal detector, scale | Wastes cargo | Bond |
| Hologram Wall | Camera says wall; it is open | Lidar | Info | |
| Painted Tunnel | Camera says open; it is rock | Lidar, bump | Info and slapstick | Looney Tunes |
| Radio Jammer | Blocks bot transmissions | Relay bots, black box | Intel denial | Spy genre |
| Signal Spoofer | Sends fake map data to the Agent | Cross-check sensors | Intel poisoning | Spy genre |
| Mirror Maze | Lasers bounce; cameras confused | Lidar | Combo with lasers | Bond, Enter the Dragon |
| Henchbot Patrol (later) | Mobile guard | EMP, stealth | Dynamic threat | Evil Genius minions |

### 5.3 Chains, combos, Infamy (PROPOSED formulas; numbers are `estimate`)
- **Chain:** device A changes the bot (mark, push, turn), and that change makes device B fire. Example: the Customs Brush stamps the bot, the stamp makes the Postmaster launch it, the launch delivers it to the Gift Wrapper. Chain length 3.
- The sim stores a cause link on every device event. Devices that fire near a bot without causing each other add nothing. (Replaces the 5 s window of v0.1.)
- Repeat triggers on a bot already captured or destroyed pay nothing.
- The Villain's replay shows the full chain. The Agent sees only links its instruments witnessed.
- **Infamy per captured or destroyed bot** = device base value x chain multiplier x style bonuses.
- **Style bonuses:**
  - Irony: bot killed by its own tool, or knocked into its own team.
  - Monologue: a slow trap ran its full countdown.
  - Variety: no trap type repeats in the chain.
  - Rube Goldberg: chain of N or more links.
- Infamy counts only in real raids, never in self-tests (stops farming).
- **Trade-off:** slow, showy traps pay more Infamy but give bots time to escape. Fast, plain traps keep more money but pay little Infamy. This is the yin-yang.
- **Monologue text:** the Villain writes a short speech. It plays in the replay while a Monologue trap runs. Needs a text filter.

## 6. Bots

### 6.1 Movement (6DOF)
Owner decision 1: smooth, thrust-based flight, and trap pushes must repeat exactly. PROPOSED model (ARCHITECTURE section 5, ADR-003):
- **Translation is Newtonian.** Position and velocity are integers (1 cell = 1024 sub-units, `estimate`). Thrusters accelerate the bot. Zero gravity: a pushed bot slides until a face stops it.
- **Rotation is snapped.** 24 cube orientations. A turn takes a few ticks (`estimate`); the client draws it as a smooth rotation. A bot can fly sideways through a hatch while its camera points at a suspicious machine.
- **Collisions are simple.** The bot is a small cube; walls are axis-aligned faces. A hit clamps the bot to the wall and reflects velocity by a restitution ratio from data. No spin, no friction, so pushes are readable.
- **Autopilot.** Programs give intents ("next cell up", "hold", "retrace"). A deterministic controller turns them into thrust, capped by the chassis. Weak thrusters lose to a strong fan; heavy chassis resist it.
- **Trap forces:** push (constant acceleration along one axis), launch (set velocity), drop (local gravity), pull (toward a point, per axis).
- **Repeatable:** integer math, fixed tick, fixed system order. Same raid input, same result (INFERRED until the hash test passes on two machines).
- Later option: free rotation as a "pro" chassis, if the ROADMAP I2 playtest asks for it.

### 6.2 Chassis and modules
This reuses the "leveled component" idea in the current code (`update_brakes_level0_component`, `update_forward_thruster_level1_component`, `update_navigation_level2_component`).

| Slot | Modules |
|---|---|
| Propulsion | Brakes L0, Thruster L1 (both exist as prototypes), 6-axis RCS, magnetic boots, tether |
| Navigation | Wall-follower L2 (exists as prototype), breadcrumb return, A* on the intel map |
| Sensors | Bump, camera (cone), lidar (true shape, short range), sonar ping (long range, but sonar listeners hear it), thermal, metal detector |
| Tools | Drill, laser-watch cutter, hacking probe, EMP, smoke, Bot-Shark Repellent, magnet grapple |
| Comms | Radio (range), relay beacon (drop-off), black box (sends last log on death) |
| Body | Armor, cargo pod (loot capacity), battery (raid time), CPU (program budget) |

Sizes: micro (fits vents, tiny cargo), standard, heavy (armor, slow; drill later).
Bot cost = sum of modules. Salvage rate x that cost goes to the vault if the bot is lost.

Roles: Evil Genius agents are investigators (evidence), saboteurs (damage), thieves (money), and soldiers (combat) (OBSERVED, same Wikipedia page as 5.1). CodeRaid squads mirror them: Scout, Saboteur (drill, Exploding Pen; later), Mule (cargo), Bodyguard (against henchbots; later).

### 6.3 Fog of war and intel
- The Agent keeps an **Intel Map** per target lair version. Per face and cell: unknown, seen, bumped, lidar-confirmed, suspected trap, confirmed trap. Each entry stores time and source bot.
- Data reaches the Agent only three ways:
  1. The bot exits.
  2. A radio link to the outside (direct, or through a relay chain).
  3. A black box sends the last log when the bot dies.
- Sensor trade-offs: cameras can be fooled (hologram, painted tunnel). Lidar cannot be fooled but has short range. Sonar has long range but sets off listeners.
- Each sensor answers one question:
  - Position packet: where was I?
  - Camera snapshot: what was in front of me?
  - Echo ping: how far is open space in each direction? (Not "a gift wrapper is behind this wall".)
  - Bump: did I hit something?
- A lost signal leaves a last-known position, not a moving marker.
- Boundary test: change a chamber no sensor reached; the Agent's report must not change (ARCHITECTURE 7.3).
- Lair edits make intel stale. The Agent does not learn which parts changed.

## 7. Bot programming

**Tier 1 (MVP): Gadget Cards.** An ordered rule list; the first matching rule runs. Gladiabots uses a similar visual rule system (OBSERVED, genre knowledge). Programs are data, not code: safe to run on a server, deterministic, easy to build a UI for.

```text
WHEN carrying_loot             DO return_by_breadcrumb
WHEN sees(trap: laser_grid)    DO deploy(smoke)
WHEN bump_ahead                DO turn(right)
WHEN loot_visible              DO move_to(loot)
ALWAYS                         DO follow_wall(right)
```

- The replay highlights, for each decision, the observation and the rule that won.
- Programs may remember (visited cells, breadcrumb route). They cannot ask the game for the route to the vault.
- Each card check costs CPU; the CPU module sets the budget per tick (`estimate`).

**Tier 2 (later): Q-Script.** Text scripts with `on_tick(sensors) -> action` and an instruction budget per tick set by the CPU module.
Candidates:
- Rhai: Rust-native, has an operation limit (INFERRED from memory of its docs; check before choosing).
- WASM with fuel metering (wasmtime).
Decide after ROADMAP I6, with its own ADR. Server sandboxing is required for both.

**Swarms:** bots share map data over radio and take roles (scout, relay, mule).

## 8. Economy

### 8.1 Accounts (PROPOSED, ADR-005; from the alternative plan)
Kept separate so one credit cannot buy a trap, back a vault, and pay a prize at once.
- **Wallet:** the player's spendable money.
- **Vault cash:** money at risk in one lair. A player may own several lairs.
- **Maze value:** what the lair's digging and devices cost. Sunk; it sets the budget.
- **Bot escrow:** what the Agent paid for the squad, held during the raid.

### 8.2 Rules
1. Maze value <= vault cash, to publish and to stay online. (Owner's rule.)
2. Digging and devices are paid from the wallet. Deposits move wallet to vault.
3. Withdraw only vault cash above maze value, and only with no active raid. This is how vault money pays for this lair or other lairs. (Owner's rule; mechanism PROPOSED.)
4. **Salvage:** a destroyed or stranded bot pays salvage rate x bot value into the vault. The rate is tunable data, default 100% (owner decision 3). Below 100%, the rest goes to the global bank.
5. **Take it all:** no per-raid loot cap. Bots carry out what their cargo holds (owner decision 4).
6. **Extraction loss:** a tunable share of carried-out loot is lost in transit. Owner range 10-20%; default 15% (`estimate`). Loss = floor(carried x rate / 100). The loss goes to the global bank (owner decision 7).
7. **Settle once:** reserve vault cash at raid start; settle at raid end; a second settlement of the same raid changes nothing.
8. **Offline, not deleted:** if settlement leaves vault cash < maze value, the lair goes offline. Blueprint and parts stay. The owner tops up or publishes a cheaper version. Gag option: after N days the "Bank of Evil" repossesses the cheapest device. PROPOSED.
9. One active paid raid per vault.

Illustrative ledger (not balance targets): vault 100, maze value 60, extraction loss 15%. A scout worth 12 is lost; the mule carries out 70.
- Loss = floor(70 x 15 / 100) = 10. Agent wallet: +60.
- Vault: 100 - 70 + 12 = 42.
- 42 < 60, so the lair goes offline intact.
- 10 credits go to the global bank.

### 8.3 Money supply: closed loop through the global bank
Owner decision 7 sends extraction loss to a global bank. PROPOSED extension: every sink pays the bank and every faucet draws from it, so total money stays constant.
- **Into the bank:** dig and build costs, repairs, device rearm, upkeep (scales with maze value, `estimate`), extraction loss, salvage below 100%.
- **Out of the bank:** Infamy stipend, PvE contracts (NPC lairs), bounties on top lairs, new-player grant, loaner bots.
- Consequence (INFERRED): the conservation test is exact. Wallets + vaults + escrow + bank = constant.
- UNKNOWN until playtest: the bank's starting reserve, and what happens when it runs low. Log all money flows from the first playtest.

### 8.4 Exploits and risks

| Risk | How it happens | Mitigation (PROPOSED) |
|---|---|---|
| Snowball | Rich lair attracts more failed raids and gets richer | Bounties on top lairs; upkeep scales with maze value; take-it-all raids can empty any vault |
| Alt-account farming | Alts take new-player grants and throw bots into the main account's lair | Grants locked for N days; lower salvage from new accounts |
| Unsolvable lair | Sealed vault | Validator, then clear check |
| Turtling | Villain edits after every raid so intel is always stale | Edit cooldown; renovation dust visible outside; edit costs money |
| Salvage denial | Agent self-destructs bots | Self-destruct counts as lost: full salvage |
| Dogpile | Many raids at once | One raid at a time per lair; shield window after a raid (1-4 h, `estimate`) |

### 8.5 Showmanship and bankruptcy (PROPOSED, later; from the alternative plan)
- A ranked entry fee funds a capped showmanship bonus. Distinct devices that cause a capture earn more of it, plus Infamy.
- Friend challenges and self-tests pay nothing.
- Infamy unlocks props and titles, not stronger traps.
- Broke players get loaner bots for Agency training contracts, separate from ranked salvage.
- Match ranked raids by stake and equipment class. Watch whether rich players win by design or by buying more attempts.

## 9. Async PvP flow

```mermaid
sequenceDiagram
    participant A as Agent player
    participant S as Server
    participant V as Villain player
    A->>S: Pick target (outside view and own intel)
    A->>S: Submit bots and programs, pay bot cost
    S->>S: Lock lair version, run sim with seed
    S->>V: Salvage and Infamy to vault
    S->>A: Loot and intel to wallet
    S-->>A: Agent replay (transmitted observations only)
    S-->>V: Security footage (inside the lair, no program source)
    V->>S: Edit lair, publish new version
```

- A raid uses the lair version from launch time. The Villain cannot change it mid-raid.
- The server runs the whole raid deterministically, faster than real time. The result is final at once. The replay is the show.
- Raid inputs (lair version, programs, seed, sim version) stay on the server. Replays sent to players are recorded outputs, filtered per viewer. (Changed from v0.1: a client that could re-simulate would need the hidden lair or the private program.)
- Agent replay: only transmitted observations. Villain replay: everything inside the lair, but not the Agent's program source.
- The server re-runs a raid to check it; state hashes every N ticks must match.

## 10. Tone and parody bible

### Rules
- Use original names. Parody; do not copy logos, character names, or theme music. (Not legal advice. Check with a lawyer before a commercial release.)
- Mix 1960s spy jokes with programmer jokes.

### Names (PROPOSED)
- Agency: **C.O.D.E.R.A.I.D.** = Covert Operations Department for Extremely Risky Asteroid Infiltration & Disassembly.
- Villain league: **S.P.A.G.H.E.T.T.I.** = Secret Planetary Alliance of Grandiose Henchmen, Evil Traps, Taxes & Intimidation.
- Gadget master: Professor Q-bit. Agency chief: Commander K-Null.
- Villain avatars: Dr. No-Op, Goldfunction, Baron von Segfault (and his white cat, Null Pointer).
- Bot line: Double-O-Null series. First bot: Agent 0x07.
- Raid titles: "You Only Compile Twice", "Live and Let Panic!()", "From Russia With Lag", "The Bot Who Loved Me", "Never Say Null Again", "Quantum of Malloc".

### Presentation
- **Batman '66:** comic hit cards on damage (POW! ZAP! SEGFAULT!), tilted camera in villain rooms, a breathless narrator ("Meanwhile, deep inside asteroid 4-B..."), cliffhanger end card when bots are captured ("Same bot-time, same bot-channel!"), labels on everything ("Bot-Shark Repellent").
- **Bond:** gun-barrel-style intro wipe (seen through a drill bore), Q-Branch shop, big 60s lair sets (concrete, gold, control panels, as in Ken Adam's Bond set designs), villain monologues.
- **The Saint:** a successful heist leaves a calling card in the vault: a stick-figure bot with a halo. It stays in the lair until the Villain pays to scrub it off.
- **Evil Genius:** lair building, trap chains, Infamy, minions (henchbots, later).

### Awards
- Shaken, Not Stirred: heist with zero traps triggered.
- Overkill: one bot hit by 5+ traps.
- Monologue Victim: bot killed by a Monologue trap after the full speech.
- Clean Hands: heist with no bots lost.

## 11. Tech architecture
Moved to [ARCHITECTURE.md](ARCHITECTURE.md): layers, crates, ECS model, physics kernel, determinism, data formats, BDD/TDD, coding standard.

Rendering notes kept here (PROPOSED):
- One mesh per chunk (16^3 cells, `estimate`) from face data. No point light per wall.
- Villain view: full color, 60s lair style.
- Agent view: only reported faces, drawn as a cyan "blueprint hologram".
- Asteroid exterior: noise-displaced sphere around the lair bounds first; surface nets or marching cubes later.

## 12. Decisions

### 12.1 Owner answers (2026-12-09)
| # | Question | Answer | Applied in |
|---|---|---|---|
| 1 | Movement | Smooth, thrust-based; must stay repeatable when traps push, pull, or drop | 6.1; ARCHITECTURE 5 |
| 2 | Drilling | Not at launch. Later: drillable and undrillable rock, reinforced walls, kamikaze blast bots | 4.2, 4.5; ROADMAP I7 |
| 3 | Salvage rate | Tunable | 8.2 rule 4 |
| 4 | Loot cap | None, take it all; 10-20% lost in transit, tunable | 8.2 rules 5-6 |
| 5 | Platforms | Desktop first | ARCHITECTURE 1 |
| 6 | Engineering | BDD, TDD, data-driven, ECS, pure FP; engine is a glue layer over core and systems | ARCHITECTURE |
| 7 | Extraction loss | Goes to the game's global bank | 8.2 rule 6, 8.3 |
| 8 | Repair | Failed raid: auto-repair, raider pays. Successful raid: no auto-repair; owner may pay a full repair and refill | 4.5 |
| 9 | Roles | Every player is a villain who guards a lair and raids others | 1 |
| 10 | Versions | Latest everything: Rust stable, edition, Bevy, all crates | ARCHITECTURE 1, ADR-004 |

### 12.2 Open (none blocks I0 or I1)
1. Project name, role names, global bank name. Blocks the I0 repo setup (names go into crate names).
2. What counts as a successful raid for repair: any loot carried out, or the whole vault? Blocks I4.
3. Global bank starting reserve and low-reserve behavior. Blocks I6.
