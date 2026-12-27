# Changelog

Notable changes to Clans, in the order they landed on `main`. This file is maintained with
the work: a wave of changes gets an entry under Unreleased before its final commit. Issue
numbers refer to <https://github.com/STRML/clans/issues>. This file records what changed;
`docs/ISSUES.md` records what is still wrong or missing.

The format follows [Keep a Changelog](https://keepachangelog.com). There are no releases or
version tags yet. The project versions its wire format instead (`PROTOCOL_VERSION`), so each
entry notes the protocol it shipped, because a bump requires the client and server to be
redeployed together.

## Unreleased

### 2026-12-27 — CI green again: the full-match suite split out, browser budget raised

#### Changed

- `pnpm test` is a fast unit gate again (about 5 s locally, down from 410 s): the four
  full-match bot acceptance cases (12,000 ticks x seeds at 8v8 and 24v24) are opt-in
  behind `BOT_MATCH=1` and run as `pnpm test:bots`. The three 8v8 cases now share one
  simulated set of three seeds instead of repeating nine identical matches, and CI runs
  the suite in a parallel `bot-match` job (issue #64).
- CI's browser tests get a 180 s per-test budget (local runs keep 60 s). The five-capture
  `hud-screens` spec and the reload-heavy `station-favorites` spec were hitting the old
  60 s cap under SwiftShader, and `menus.spec.ts`'s vehicle-pad walk now steps fixed
  frames directly instead of depending on the wall-clock render loop, which can run below
  1 fps in CI.

### 2026-09-16 — projectile trails: the sampled-path ribbon T2's own emitter draws

#### Added

- Discs and mortar shells grow a trail, T2's mechanism minus the particle system. Torque's
  `ProjectileData::particleEmitter` samples the projectile's movement between frames and emits
  along that sampled path (projectile.cpp; the emitter axis is the inverse velocity); our
  client already holds a per-frame corrected pose for every projectile, so the trail records
  exactly that sampled path -- one sample per frame on movement, 16 samples (~250 ms) -- and
  draws the envelope those particles would occupy: a crossed ribbon, width 0.35 m at the head
  tapering to 0 at the tail, vertex alpha 1 to 0, additive. Discs trail blue (0x7fa8ff, lifted
  from disc.cs's own light 0.175 0.175 0.5), mortar/grenade shells green. A stationary or
  frozen projectile grows nothing; trails dispose with their mesh.

### 2026-09-16 — the disc leaves your gun: launch correction for the jetting shooter

#### Fixed

- Firing while jetting no longer spawns the disc metres behind you. The classic T2 ghosting
  artifact: the server spawns the projectile from its own (lagged) view of a moving shooter,
  and the client's predicted body has already flown on. The client now records its predicted
  muzzle at fire time (the same lastFireEvents drain the audio and hit confirmation use) and,
  when the server's record of that shot first appears, blends the disc's first 250 ms from the
  predicted muzzle onto the authoritative path -- positions only, along the birth sample's own
  wire velocity, so the slide is a straight move down one flight line and aim can never
  mismatch. Measured on the jetting scenario: first visible frame 6.91 m behind the predicted
  muzzle before, exactly at it after, monotone convergence, exact server path from 250 ms.
  Solo mode is untouched (it reads the live sim store and never had the artifact). This is the
  community's own fix shape for the same T2 complaint: client-side cosmetic launch, server
  authority untouched.

### 2026-09-16 — second feel wave: smooth discs, hit feedback, T2 bot behavior

#### Added

- Projectiles interpolate on the snapshot cadence. Discs flew at the wire's rate while players
  interpolated; now each flight carries a two-sample buffer (same stamp-compression clamp and
  extrapolation cap as RemoteBuffer, plus a birth pull-back that puts a freshly seen disc back
  on its flight line near the muzzle instead of freezing it 6 m downrange). A real-sim harness
  measured the old path at frozen on 3 of every 4 frames with a 5.76 m catch-up jump; the new
  path renders every frame at the disc's true 90 m/s (mean 1.493 m/frame at 60 Hz).

- Hit feedback, both directions. Shooter side: a hit sound and a 120 ms reticle marker when the
  sim's own `ProjectileImpactReason.Direct` verdict lands on a shot the local player fired
  (ownership inferred geometrically from our launch states; seq-deduped). Victim side: T2's
  authentic red damage flash, ported formula-for-formula from player.cs:2790-2795
  (`flash += amount*2`, cap 0.75) with T2's own 0.007/tick decay measured out of
  TribesRebirth's playerUpdate.cpp, so the flash is a tint that clears in ~3.4 s, not a blink.
  T2 base had neither shooter-side cue (verified: no hit marker, damage numbers, or enemy
  health anywhere in the base scripts) -- those are ours by request; the victim flash is T2's.

- Nearby-disc impact indicators: a Spinfusor disc landing within 25 m draws a wedge on a ring
  around the screen centre, at the bearing it landed, fading over 1.2 s. The impact record
  carries no shooter, so the cue is judged from the observer's pose -- it doubles as "where is
  that shooter" and "where did my shot land".

- Bots inherit T2's combat memory (t2ds source-verified): a bot that takes damage remembers its
  damager for 5 s and prefers it as a target (dg.cs 812-815's lastDamagedBy + clientDetected);
  a target that breaks line of sight is searched for at its last seen position with a 4 m
  arrival tolerance (aiDefaultTasks.cs:205-247's search-after-LOS-loss); teammate damage writes
  no memory at all (aiCTF.cs:66-76's lastDamageClient clear). Pooled 4-seed 24v24 measurement:
  kills +34% (240 -> 321), both-flags-carried ticks -62%, escort coverage much tighter;
  touches 18 -> 15 within per-seed variance (3-5). Two variants measured worse and were
  reverted with numbers in their comments (a 70 m search gate; clearing sight memory on
  respawn).

### 2026-09-16 — the feel wave: Spinfusor, deaths, reticle, hover health, bot stutter

#### Fixed

- Every one-shot sound was silent: audio.ts's one-shot playback graph connected the
  projection source to the gain node, but the one-shot `play` path never made that
  connection (only the looping path did). This is why the Spinfusor (and every impact,
  explosion, footstep, flag cue) played nothing while looping cues came through. The
  one-shot path now makes the source-to-gain edge, and a self-fire rule raises the local
  player's own Spinfusor launch above distant fire (`SELF_FIRE_GAIN` with a 60 ms glide,
  measured against `spinfusor-fire.m4a`'s -12 dB mean and 20 ms peak).

- The Spinfusor disc now reads at the muzzle: a launch flash at the barrel (60-100 ms
  billboard cross, disc-explosion's existing sprite plumbing) and the disc mesh spawns at
  full size and opacity immediately instead of building in visibility.

- Remote players now render smoothly instead of stuttering. Root cause measured: the old
  RemoteBuffer lerped 100 ms behind but a distant player's snapshot stream carries a
  stale-position repeat every 4th snapshot (server snapshot policy), so with perfect
  cadence 74% of frames rendered a frozen model and the remaining 25% sprinted at up to 5x
  the player's speed to catch up. The buffer now dead-reckons on the last moving sample's
  velocity (320 ms horizon derived from the relevance policy's own silence bound), relaxes
  fresh-data corrections over a 200 ms exponential instead of stepping, clamps backlog
  stamp compression to the protocol's own 64 ms spacing, and wraps yaw corrections the
  short way round. Jittered-arrival harness numbers: worst single-frame step drops from
  3.8 m to 0.15 m for a 12 m/s skier under head-of-line stalls.

- Death has a visible effect: a disc-explosion burst at the body's pelvis height (1.23 m,
  measured on the heavy-light body) on the alive-to-dead edge, firing exactly once per
  real death (the drained-once event stream, with lag-comp rejected hits never reaching
  it), and the corpse persists ~4 s toppled instead of vanishing on the frame.

- The reticle renders at its bitmap's native size with a responsive scale on large
  viewports (was a fixed 30x30 downsample), and hovering the crosshair over an enemy
  within 200 m shows a hover-only enemy health plate (sustained ~100 ms so it never
  flickers; enemy health was already on the wire).

### 2026-09-15 — the 48-bot tick burst is gone

#### Fixed

- Bot perception no longer marches a terrain line of sight for every candidate it can see:
  the scans collect cheap distances, then march only the finalists in (distance, id) order
  with early exit -- provably the same argmin the old per-candidate march computed -- and
  the march itself samples through a shared, allocation-free terrain plane core. The bot
  half of a 24v24 tick drops 57% (mean 0.51 -> 0.22 ms), its p99 75% (2.85 -> 0.72 ms), and
  the worst observed tick is 2.5 ms of the 32 ms budget. Equivalence is pinned by
  byte-identical per-seed match fingerprints and a 24,000-segment differential comparison
  against the old semantics.

### 2026-09-14 — the design spec's remaining client deltas

#### Added

- Snow falls on Katabatic. 320 flakes in a 60x40x60 m box that rides the camera, falling at
  6 m/s with a light wind drift and per-flake jitter, wrapping at the box edges; one
  BufferGeometry stepped per frame with zero per-flake allocations, seeded so tests are
  deterministic. T2's precip bitmap is not among the extracted textures, so the flake is a
  generated radial-gradient sprite (`client/snow.ts`).

- Teammates carry IFF plates: a small triangle marker, their roster name, and a health bar
  over every living teammate within 300 m -- the sensor's own detectRadius, the same figure
  the commander map draws -- anchored above the heaviest armor's bounding box. The plate pool
  is keyed by player id and reused across frames; names come from the protocol-13 roster.
  T2's own marker is engine-rendered (its `hud_playertriangle.png` is not in the extracted
  assets and the dedicated-server script dump holds no client GUI code), so the plate is
  built in the HUD's DOM/CSS idiom (`client/nameplates.ts`).

- The inventory station remembers favorites: the applied armor, weapons and pack persist to
  localStorage and prefill the next visit, with a Clear control. The grenade row is present
  but disabled on purpose: the loadout message (protocol 11) carries no grenade field and
  the sim grants grenades per armor class (5/6/8 by the source's `grenadeCount`), so
  selection would be a protocol change, deferred (`client/stationMenu.ts`).

- Keyboard bindings are data instead of literals: `assets/out/keymap.json` (the client's
  Vite public dir, served at `/keymap.json`, fetched once at boot by
  `packages/client/src/keymap.ts`) maps action names to `KeyboardEvent.code` strings --
  `forward`/`back`/`left`/`right`/`jump`/`grenade`/`pack`/`zoom`/`scoreboard`/`use`/
  `commanderMap`/`voiceMenu`/`cameraToggle`/`escape`/`slot1`..`slot5`. Omitted actions
  keep the built-in defaults (exactly the old W/A/S/D set); an unknown action, a value
  that is not a `KeyboardEvent.code`, or two actions resolved onto one key (including
  onto another action's untouched default) is rejected with a console error and the
  defaults stand. Jet and fire stay mouse buttons, and the number keys keep their
  dialog-selection role in the commander-map and voice menus.

### 2026-09-14 — the Tab scoreboard (protocol 12 to 13)

#### Added

- The scoreboard the original TAB key holds open: press and hold Tab and a translucent
  overlay lists every player in the match per team, sorted kills-descending then name,
  with Kills/Deaths/Ping columns and the local player's row highlighted; release the key
  and it hides (`packages/client/src/scoreboard.ts`, in the HUD's own DOM idiom). The data
  rides a new compact side-message, `MessageType.Roster`, the server broadcasts on join and
  whenever the roster's content changes -- names, kills, deaths, and ping are server
  runtime memory the sim has never modelled (the sim tracks a signed `score` only; ping is
  the per-connection RTT in `net.ts`, 0 for every bot, which is honest: there is no
  connection to measure), so a snapshot field would have bloated every send and fought the
  relevance policy for state that is global and rarely changes. `server/roster.ts` keeps
  the tallies beside the order board as runtime memory: applied from the same
  `pendingDeaths` the PlayerKilled events broadcast from (so a lag-comp-reversed kill never
  counts), pruned on leave, cleared when the next match resets scores. Team kills credit
  the killer's Kills column and the signed score carries the -10, the same split the
  source's own score screen makes.

This ships as **protocol 13**: a new top-level message kind, bumped per the M7/#52 rule so
`WelcomeStatus.VersionMismatch` catches a mixed client/server fleet before an old client
silently renders an empty scoreboard.

#### Changed

- Bare `pnpm dev` now pairs the page with the game server it spawns: the dev script passes
  `VITE_GAME_SERVER` and `main.ts` falls back to it when no `?server=` parameter is given
  (`?server=off`, `pnpm dev:client`, and production builds stay offline-first). Nobody
  should have to hand-type a ws URL to see the bots.

#### Added

- Character models for every remote player: the three armour shapes the sim actually has --
  **light male** (`LightMaleHumanArmor`'s `shapeFile = "light_male.dts"`, `player.cs:1207`),
  medium male (:1461) and heavy male (:1714) -- converted to
  `assets/out/katabatic/players/<body>.glb` (1.2 MB each, 1,600-1,900 vertices, 56-61 nodes)
  with the game's own animation clips attached. The clips live in the game data as external
  `.dsq` files (`light_male_forward.dsq`, `light_male_back.dsq`, `light_male_jet.dsq`, ten
  `die*` clips, and so on: 38-42 clips per body), which are a sequences-only Torque container
  the asset pipeline now reads (`packages/assets/src/dsq.ts`); the exporter renames each clip
  to its file suffix and emits node-transform channels over the biped hierarchy
  (`Bip01 Pelvis ... Bip01 L Foot`) the same way the vehicle models animate. No new wire
  fields: the client picks the body from the snapshot's armour byte and drives the clip from
  velocity, ground, ski and health through a pure `clipFor` state machine whose boundaries are
  cited to `player.cc` (the engine's own action table at :125-133, the fall threshold at :78,
  the takeoff window at :1736-1739, the landing gate at :2688-2701). A death plays `dieslump`
  (the snapshot carries no hit direction, so the ten directional deaths are not selectable);
  an unknown clip falls back to `root`; a failed model load falls back to the old capsule.
  Loading deduplicates per body, and the per-frame pose path is a direct seek, measured at
  1.5 ms for all 47 remotes.

- The commander map now shades its terrain, completing the design spec's command-circuit line
  ("a 2D top-down canvas of the mission area with terrain shading, base assets with power state,
  teammates, and enemy contacts inside your team's sensor coverage"): heights sampled over the
  mission area, lit by the scene's own sun direction with altitude and slope mixed into one
  brightness, rasterized once into a cached offscreen canvas and blitted under the markers
  (`commander-map.ts`'s `terrainShades`).

#### Fixed

- Base turrets regenerate their shield. The shield step spends the turret's energy pool at
  the base's own `energyPerDamagePoint` rate, but nothing restored that pool, so a turret
  that had ever been hit fought the rest of the match unshielded. The T2 datablocks author
  a positive `rechargeRate` beside `repairRate = 0` (`turret.cs:171-174`: Large 0.31,
  `maxEnergy` 150; `sentryTurret.cs:162-164`: Sentry 0.40) and the engine applies it once
  per 32 ms tick capped at `maxEnergy` (`shapeBase.cc:1011`), so a turret now recovers
  energy every tick by its base's rate -- the full Large pool in about 2.6 s -- while hull
  health stays unregenerated and a destroyed turret never recovers
  (`sim/turrets.ts`'s `stepTurretRegen`).

- The first build of those GLBs shipped two clips whose `Bip01 Pelvis` translation channel had
  11 keyframe times but only 2 VEC3 values (the IFL-marker clips `JetFlare`/`Damage` took a
  constant instead of a per-key sampler). three derives a track's stride from
  `values.length / times.length`, and a fractional stride makes `PropertyMixer`'s
  save-original-state copy loop forever -- activating any clip that touches the pelvis froze
  the page's main thread with no error, no exception and no console output. Fixed at the
  source (the exporter now writes one output per key), guarded in the client
  (`sanitizeClip` drops a track whose buffer is not a whole number of keyframes), and pinned
  by a build test asserting every track of every body satisfies
  `values.length === times.length * itemSize`.

#### Verified

- 47/47 remote models load and pose in a live client against a 48-bot server with zero console
  errors; the nearest model sits in the camera frustum at NDC (0.18, 0.09) with its 27 submeshes
  drawn. One honest caveat: headless verification is software-rendered, and at 47 animated
  characters a frame takes about a second, so the *screenshots* of this feature are
  throughput-bound (the glamour shot lost a race with the frame rate); the numbers above are the
  verification. On a real GPU the models are 1,600-1,900 triangles each.

### 2026-09-11 — the four remaining vehicles, and an asset pipeline that builds from source

#### Added

- The four remaining Tribes 2 vehicles as full simulation kinds, each with its own source
  constants cited by script line: **Bomber** (`FlyingVehicleData(BomberFlyer)`, mass 350, 400
  energy, 85 m/s forward cutoff, camera 22/5/1.0), **Havoc** (`HAPCFlyer`, mass 550, 550
  energy, 71 m/s, camera 17/2/8.5), **Tank** (`HoverVehicleData(AssaultVehicle)`, mass 1500,
  floating gravity 4.5, gyro 400, camera 20/3/1.5) and **Mobile Point Base**
  (`WheeledVehicleData(MobileBaseVehicle)`, mass 2000, `maxWheelSpeed` 20, `cantAbandon`),
  with their own models and skins. The physics went from two hardcoded kinds to three classes
  (`stepFlyer`, `stepHover`, and a new `stepWheeled`) with the Shrike and Wildcat proven
  bit-identical across a 900-tick differential before and after. Their armament, passenger
  seats and the Mobile Point Base's deployment landed with them: the Tank's gunner-fired
  chaingun and mortar, the Bomber's fusion bolt and bombs, the Shrike's pilot blaster, each
  script-cited, with a second crew seat on the wire as an optional `passengerId`, protected
  mounts redirecting damage to the hull, and the MPB deploying a working station and its
  `MobileTurretBase` at the script's own mount nodes and mounting them back on undeploy
  (#57).
- A Tribes 2 `.dts` shape reader (`packages/assets/src/dts.ts`) written from the Torque
  engine's stream code with a citation per field group, emitting GLB with the node hierarchy,
  names, transforms and bounds the shipped files had. It reproduces the cached reference
  Wildcat exactly on bounds and triangle count, and it is what builds the four new vehicle
  models from their original sources. Its sequence reading is complete and its animation
  emission is written but not enabled, with the parity table and the three known deviations
  recorded in the function's own doc comment (#57).
- The twelve original recordings whose absence the audio gaps were blamed on: the repair
  beam's own `CloseLooping3d` firing state, its activate one-shot, the chaingun's activate /
  spin-up / spin-down, the hand grenade's detonation, both turret impacts, and the medium and
  heavy armour footstep sets, each mapped from the T2 profile that names it rather than by
  filename (#51, #56).
- All 104 IFL sequence frames across twelve sequences, so the texture sequences animate
  instead of holding frame 0 (#53).
- Per-team seat cap (`--team-size`) and a match clock (`--time-limit`), plus an intermission
  (`--intermission`), so a 24-versus-24 match can be seated and a match can end and be
  replaced without restarting the process (#31, #57).
- A 24-versus-24 case in the bot acceptance harness, which until now measured 8-versus-8
  while the project targets 24-versus-24, and a `hashWorld` fingerprint on the telemetry path
  so a table can be attributed to one world state (#32).

#### Changed

- `MAX_SNAPSHOT_BOTS` is the roster capacity (64) rather than 32, which is what a 48-bot
  match needs: the match used to throw `RangeError: Snapshot bot count exceeds 32` on its
  first snapshot. The count is a u8 on the wire, so no bytes and no protocol bump changed.
- Spawns are seated apart and respawn waves rotate. Twenty-four bots per team on Katakatic's
  two spawn spheres landed 0.05 m apart with 57 pairs inside a capsule's diameter, and a full
  team derived a constant respawn index, so every wave reused one point; the minimum
  same-team distance is now 1.66 m with zero overlapping pairs, and consecutive waves land
  516 m apart.
- The bot stall detector measures net progress toward the goal instead of the absolute change
  in distance to it, which had let a carrier hold one waypoint for 3,020 ticks without
  tripping a single escape. Carrier stall share fell from 59% to 43% at the same match size
  (#32).
- The armour weapon-slot cap is enforced where a client cannot lie about it, and the client
  now refuses the tick that would exceed it rather than letting the simulation silently drop
  the weapon (#55).
- Turret collision uses a shape measured from the source models -- a pedestal cylinder, a
  head cylinder and a barrel capsule read out of the GLB node bounds -- instead of one
  conservative sphere that was 73% phantom volume on the large turret and mis-scored a barrel
  hit by 1.83 m (#54).
- Player repair candidates honour terrain and interior line of sight, which base objects and
  turrets already did (#51).

#### Fixed

- Light armour's default loadout granted four weapons against its own cap of three, because
  the target laser is allowed but must not count against the slot count; defaults are clamped
  to the armour, and the legacy no-station spawn table is clipped the same way (#55).
- The HUD rack's end-to-end expectation was a hand copy of the armour table, so it disagreed
  with the client the moment the slot cap landed; it now derives from the simulation's own
  helper and asserts the visible slot count equals the armour's.

### 2026-09-11 — the source's own shot sides, and audio that hears walls

#### Changed

- The Shrike's blaster alternates between its two mounted image slots the way the source does
  (`%obj.nextWeaponFire` toggling a `PairImage` at x +1.93 and its sibling at -1.93), and the
  simulation now reports which slot fired. The side rides `VehicleFireEvent` and the projectile
  record, so a client presenting a bolt's muzzle uses the shot's own side instead of inferring
  it from how many bolts it has drawn, which misreported the side whenever a recycled id
  rebuilt a mesh. The projectile record grew a byte for it, so this ships as **protocol 12**:
  client and server must be redeployed together, and the version pin's own test carries that
  reason (#53).
- Audio occlusion is now the same two-part rule the simulation uses for sight everywhere else:
  the terrain march plus `segmentBlockedByInteriors`, the shared test turrets, projectiles and
  repair targeting consult, with the force-field half keyed to the listener's own team. A cue
  firing from inside a bunker, or through a powered opposing field, used to sound unobstructed
  (#56).

### 2026-09-11 — the regenerated shapes are back in the basis the shipped ones used

#### Fixed

- `dtsToGlb` writes the Torque-to-glTF basis (`(-x, z, y)`, a half turn about the (0, 1, 1)
  diagonal) that every `.glb` this repository has ever published used, as one node wrapping
  the shape's roots, and `parseDts` publishes the conjugate of each stored node rotation --
  the rotation the engine actually applies, because `QuatF::setMatrix` (`m_quatF_set_matF_C`)
  builds the transpose of the standard rotation matrix. Reading the shapes without either left
  all 21 of them lying on their side and put every non-180-degree node in the wrong place: the
  Shrike's nose-to-heading alignment in `e2e/shrike-spawn.spec.ts` read 0.0054 against the
  >0.98 a correct basis gives, and the vehicle pad's `Mount0` attachment moved 8-10 m, taking
  the spawned station's `usePosition` with it. With both, every shape that has a shipped
  counterpart matches it vertex for vertex (100% of its vertices within 0.02, mean nearest
  5e-5, Draco quantization), all 22 converted shapes carry exactly their `.dts` source's
  triangle count, and `assets/out/katabatic/scene.json` returns to its committed values to
  within 8e-6 m of float32 noise in one coordinate (no protocol change).

### 2026-09-11 — a match cycle: an ended match starts the next one

#### Added

- A match cycle. `sim`'s `resetMatch` (packages/sim/src/match.ts) returns a loaded world to
  its as-loaded state -- clock, outcome, team scores, every player's row, flags, base assets,
  turrets, vehicles, projectiles, and the one-tick event queues -- written as a table of named
  slices, so the reset's implementation and its documented list of responsibilities cannot
  drift apart. The server drives it: when the sim freezes at game over the final state stays
  up for an intermission (`--intermission`, seconds, default 5 -- the stock Torque
  `$Game::EndGamePause`), and then the next match begins on the same map in the same process,
  with the bots stepping again. `--time-limit` (seconds, default the sim's own 25 minutes) sets
  the clock. The reset is sim state, so it is predictable and hashable like every other
  transition: `hashWorld` after a reset equals a freshly created world's at the same tick. No
  new message: the reset reaches clients on the existing snapshot path, as a forced full send,
  and the kill feed clears on the snapshot that reports `gameOver` false again (protocol 11).

### 2026-09-11 — measurement wave on bot captures, Wildcat fixes

#### Added

- Carrier telemetry and a real seed dimension for the bot acceptance harness. Bot matches now
  derive their RNG from the world seed (a hardcoded `0` had made "seeds 1/2/3" the same match
  three times), and `BOT_TELEMETRY=1` prints per-run and per-match carrier data: end reason,
  the killer and its relation, nearby enemies and teammates at the death, closest approach to
  the carrier's own stand, ticks inside the capture radius with the own flag home or out, and
  both-flags-carried ticks. The three existing acceptance thresholds are unchanged (#32).
- Terrain-profile route chains: a long waypoint-graph edge can now follow a graded line across
  the terrain instead of cutting straight over a crest, within a documented length budget.
  The enemy-turret avoidance it was meant to enable is measured to be infeasible on Katabatic,
  and that measurement is recorded at the constant (#32).
- A configurable per-team seat cap: `--team-size` (default 16, the spec's own "16 versus 16")
  raises the cap that both bot seating and the human-join gate read, so `--bots 48
  --team-size 24` seats the 24-versus-24 target match. Omitting the flag leaves every
  existing invocation's seating unchanged, including the startup warning above 32 bots; the
  team-full Welcome refusal (issue #31) now follows whatever cap the match runs (#31,
  protocol 11).
- The original recordings issues #51 and #56 recorded as missing: the Repair Pack's beam loop
  and its Activate one-shot (#51), and the Chaingun's Activate, Spinup and Spindown state
  sounds, the hand grenade's own detonation, the sentry and plasma turret impact samples, and
  the medium and heavy armour footstep sets (#56). Every entry in the audio manifest cites the
  datablock and `stateSound` index it was taken from. The files were in the t2-mapper volume
  the manifest already fetches from; they had simply never been listed, so the beam and every
  turret bolt were mute (#51, #56).

#### Changed

- Cue selection follows those recordings. The repair beam loops and the pack's Activate
  one-shot fire independently (#51); the Chaingun plays Activate/Spinup/Spindown off the sim's
  own weapon state; a hand grenade detonates with `fx/weapons/grenade_explode` rather than the
  mortar's explosion; turret bolts resolve through their barrel script's own recording; and the
  medium and heavy footstep rows resolve to their armour's `soft` (terrain) and `metal`
  (interior) takes. Light armour's recordings are unchanged (#56).

- Carrier policies retuned on a four-seed ablation: the decision-layer hold-fire gate is
  removed (it cost 35 kills for zero arrivals) and the 600-tick staged wait becomes 100 ticks
  (it cost 53 kills and 7828 both-flags-carried ticks for eight saved carriers that never
  converted). Escort threat priority, the own-flag-out stand hold and thief recovery stay.
  Net effect against the previous revision: 69 kills to 121, carrier self-kills 2 to 0,
  both-flags-carried ticks 18199 to 16484 (#32).
- The Wildcat's camera is T2's own. It rests on the model's authored `Eye` node, which is the
  source game's default view (`GameConnection::mFirstPerson` is true), and `X` slides it to
  the datablock's chase end and back at the engine's own traversal speed: Wildcat 5.0 m behind
  and 0.7 m up, Shrike 15 / 2.5, with the trailing end keeping the `cameraLag` smoothing
  (#57).
- The Wildcat's steering controller is critically damped, with the plan's own steering
  constant restored. A held 90-degree input previously overshot by 77 degrees and then
  limit-cycled 65 degrees under it forever; it now closes 90% in 1.47 s with zero overshoot,
  which is what the "handles awkwardly" report was. Parked hover amplitude is 0.000 m.

#### Fixed

- The Wildcat no longer spawns inside its vehicle pad. The pad's deck top sits 2.3 m above the
  pad's own origin, so the old spawn started 0.30 m inside the deck mesh and the hover spring
  dragged the craft down through it. The spawn probes the deck and starts at hover rest
  height, and the hover spring now reads interior decks as well as terrain, since terrain
  alone can never hold a hover vehicle on a pad.
- The station picker, the HUD rack and the never-visited-station spawn table now agree with the
  armor weapon-slot cap the sim enforces. The picker refuses a pick past the armor's own
  `maxWeapons` slots (Light's fourth weapon, previously ticked and then silently dropped on
  Confirm) and shows the slot count as full; the menu and the rack expand the mask-0 "no
  station visit" state to the same clamped default the sim grants; and that legacy spawn table
  is capped too, so a Light spawns on three usable weapons (Spinfusor, Chaingun, Laser Rifle)
  instead of four -- the surplus Blaster is 0-ammo and no longer the spawn slot, while the
  table's infinite Laser Rifle and Medium/Heavy's own sets are unchanged (#55).
- Turret collision now follows the measured assembly instead of one conservative sphere
  (#54). The pedestal is a cylinder at `turret_base_large.glb`'s BaseMain circumscribed
  radius (2.3543 m) up to the base's 1.3260 m post caps; the head is a second cylinder at the
  Arms/Sleeve's measured 1.3130 m radius up to the intact 2.2179 m top; and the barrel is a
  capsule from the mount socket out to its own Muzzlepoint (radius 0.4363 m). Direct hits,
  splash falloff, repair selection and bot threat targeting all read that one shape. The
  sphere this replaces reached y 3.30 -- 1.08 m above anything the model draws -- so it stopped
  shots that passed over the turret, while stopping short of the 2.3543 m base corners it
  should have covered; 44.4% of the new shape's volume lies outside the model's own bounds,
  against the sphere's 73.1%. Sentry turrets collapse to one measured cylinder (r 0.629),
  exact in every yaw. Protocol stays 11. The residuals that remain (the 2.7385 m wing tips,
  and a yawed or elevated mount leaving the barrel capsule) are recorded in `docs/ISSUES.md`.

#### Known gaps

Captures still do not happen: no carrier has reached the capture radius in any measured
configuration, so the capture-refusal rule remains untested by data (#32). The remaining four
T2 vehicles (Bomber, Havoc, Tank, Mobile Point Base) are unbuilt. Details in `docs/ISSUES.md`.

### 2026-09-10 — capture work, vehicle scope, loadouts, audio (protocol 8 to 11)

#### Added

- Authoritative projectile impacts: the sim resolves every projectile end (direct, bounce,
  timeout, world) into a sequence-numbered record, the server broadcasts them, and client
  effects are driven by those records instead of diffing projectile arrays. Protocol 9 to
  10 (#52).
- Full station loadout system: armor, pack and weapon selection with a sanitized carried
  mask, the Energy Pack's recharge, and a networked pack and weapon rack on the HUD.
  Protocol 10 to 11 (#55).
- Spatial audio: equal-power panner routing, a per-frame listener orientation, terrain
  occlusion ducking, armor and surface footstep cues, and loop lifecycle on destruction,
  death, disconnect, power loss and menu transitions (#56).
- Snapshot relevance filtering: players beyond 400 m refresh every fourth snapshot, far
  projectiles and hidden interior objects are omitted, force fields stay. Measured with the
  real encoder on a 31-player distant roster: 1035 to 74 bytes on sparse ticks (#5).
- Interior-aware occlusion for hitscan, turret acquisition and lag compensation, as a
  separate module from the terrain-only line of sight (#21, #49).
- Vehicle-player collision with a two-body shove and closing-speed damage, AA seeker flight
  behavior, and vehicle kill scoring with last-damager attribution (#57).
- A debug readout for network time scaling and a team-full join refusal (byte-compatible,
  no protocol bump) (#7, #31).
- Playwright coverage for turret presentation, plus a 1.6 s to 0.2 s speedup of the spawn
  walk test (#58).

#### Changed

- Movement and armor constants anchored to the leaked T2/V12 engine source where they had
  been guessed: Heavy `jumpSurfaceAngle` 80 to 75, `speedDamageScale` 0.004 to 0.006, with
  the issue's force-based resistance hypothesis disproven and the reasons recorded in code
  (#3).
- Two-sided lag compensation: a live hit that misses in the rewound view is now rejected and
  its damage, kill, score and flag effects are reverted (#10).
- Turret aim limits derive from the mount, and presentation advances in simulated seconds so
  a paused match freezes (#54).
- Bots route on the production Katabatic landmark graph, with clearance-validated edges,
  stepping stones, local avoidance, under-deck pocket escape and fall arrest (#32).
- Vehicle slots survive id reuse and interpolate across recycled ids (#26, #27).

#### Fixed

- Repair: destroyed base objects and stations rebuild from a repair pack, with beam and HUD
  feedback (#50, #51).
- Occlusion and snapshot codec round trips, including shield energy and several malformed
  snapshot rejections (#14, #24, #15, #16, #25, #13).
- A parked vehicle no longer shoves a player standing at its center: the contact rule belongs
  to the vehicle's own swept motion (#57).
- An open station menu no longer re-prefills under the player's click, a bug that silently
  reset a loadout choice every frame (#55).

#### Known gaps

Deliberately not done, with reasons, in `docs/ISSUES.md`: captures still do not land (#32);
IFL texture-sequence frames beyond frame 0 are not committed (#53); the repair beam is silent
because no original sample exists (#51); the terrain texture repeat scale is not verifiable
from committed evidence (#2); the Wildcat's dashboard and cockpit view did not exist yet, its
camera then a trailing chase camera (`client/src/app.ts` `placeVehicleCamera`) — both landed
the next day (see 2026-09-11 above).

### 2026-09-09 — bug waves (protocol 8)

#### Added

- Occlusion-aware line of sight for projectiles, turrets and lag compensation (#21, #49).
- Protocol hardening: shields round-trip, turret target kind, signed projectile owners,
  snapshot count guards, decoded vehicle kind validation, and expanded determinism hash
  coverage (#14, #24, #15, #16, #25, #13).
- Bot navigation on the production Katabatic graph, with obstacle validation and a recovery
  ladder (#32).
- Repair packs rebuilding base assets, with a client repair beam (#50, #51).
- IFL texture-sequence playback for disc and muzzle art, and the source disc plate
  proportions (#53).
- Terrain scale uncertainty documented rather than guessed (#2).

#### Fixed

- Vehicle slot lifetime and interpolation across recycled ids (#26, #27).
- Turret aim limits and presentation timing, so a paused match freezes (#54).
- The unrenderable STL asset tier removed rather than converted (#29).

## 2026-09-07 — M7: command circuit, audio, voice binds, polish (#35)

Command circuit with the commander map, sensor coverage and bot orders; audio and voice
binds; visual polish; the Playwright suite and the GitHub Pages demo.

## 2026-09-07 — M6: bots (#30)

Bot brains: objectives, navigation, combat and vehicle claiming, on the authoritative server
with the same input path a human client uses.

## 2026-09-07 — M5: Shrike and Wildcat vehicles (#23)

Vehicle pads and the station-like spawn menu, mount and dismount, Shrike flight physics and
its blaster, Wildcat hover physics, vehicle shields, collision damage and ejection. Every
number cites `vehicle_shrike.cs` / `vehicle_wildcat.cs` or is marked ours in the plan's
numbers table.

## 2026-09-06 — M4: base assets and power (#11)

Generators and power, inventory stations, base turrets (plasma and AA barrels), sentry
turrets, the large pulse sensor, force fields, and repair.

## 2026-09-06 — M3: weapons, damage, CTF, HUD (#9)

Spinfusor, Chaingun, Mortar, Laser Rifle, Blaster and grenades with the real projectile
types; damage, armor classes and death; CTF with flags, scoring and the match clock; the
original HUD artwork.

## 2026-09-05 — M2: authoritative server, client prediction, interpolation (#4)

The authoritative Node server and the client's prediction and interpolation of remote
entities.

## 2026-09-05 — M1: Katabatic terrain, Light armor skiing and jetting (#1)

Real Katabatic terrain and interiors, Light armor movement: skiing, jetting, jumping and
collision. Plus the debug overlay that made the rest measurable.

## 2026-09-05 — Design spec committed

`docs/superpowers/specs/2026-09-05-clans-tribes2-browser-demo-design.md`: the scope, the
numbers tables and the fidelity bar every milestone is held to.
