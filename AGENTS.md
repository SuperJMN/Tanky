# AGENTS.md

Guidance for agents and contributors working on Tanky Reloaded.

## Project

- 2D platformer in **Godot 4.5** (GDScript). The player is Tanky, a self-driven toy tank with
  tracked, physics-based propulsion.
- Design intent:
  - The scene opens with Tanky falling onto the terrain, and the camera follows him.
  - The background is a plain sky colour for now; a parallax background in the style of
    Super Mario All-Stars' SMB2 is planned (#17).
  - Levels evoke classic Mario/Sonic ramps, to show off traction.
  - Projectiles defeat on-screen enemies. The enemies are invented wind-up toys from Tanky's
    world (propeller drones, clockwork mice, spring hoppers, cork guns): funny, but a real threat.
  - Tanky takes 4 hits (shown as battery cells). Losing them all, or falling off the level,
    restarts the level from the beginning.
  - Dark openings in the hills are doors, as in Super Mario Bros. 2: driving into one fades
    to another area. In stage 1 the low opening leads into a brick cave. Tanky cannot climb,
    so rubble platforms take him up to a door that comes out on the hilltops.
  - Reaching the checkered flag at the end clears the stage: fanfare, confetti, a
    "STAGE CLEAR!" banner and a victory dance. Jump then plays the level again. In stage 1 the
    flag stands on the hilltops, so the cave is the way there.
  - Single jump, no double jump.
  - Tanky is a heavy remote-control tank with a life of its own. He should feel weighty and
    jump lower than Mario or Sonic.
- Status: a playable prototype: one complete stage with ramps, a cave, four kinds of enemies,
  damage, level restart and a goal.
- Backlog: GitHub issues, ordered in the roadmap issue
  [#29](https://github.com/SuperJMN/Tanky/issues/29). Work through them one at a time and
  reference the issue in commits.

## Toolchain

- Use **Godot 4.5.x** (4.5.2 is verified). `project.godot` declares the `4.5` feature.
  Opening the project with 4.6 or newer migrates it. Do not do that without an explicit
  decision; mention any engine bump in the commit message.
- Commands assume a `godot` executable on `PATH`. If you use the flatpak, replace `godot`
  with `flatpak run org.godotengine.Godot`.
- The bundled `addons/godot-git-plugin` loads on editor start and sets
  `core.filemode=true` in `.git/config`. If every file suddenly shows as modified with no
  content change, it is the executable bit, not real edits. Fix the file permissions
  (`chmod 644`) and do not commit mode changes (see #27). Exports leave it out through the
  `exclude_filter` of every preset in `export_presets.cfg` (#35).

## Commands

Run these from the repository root:

```bash
godot --path . -e                        # open the editor
godot --path .                           # run the main scene (scenes/main.tscn)
godot --headless --path . --import       # import assets and parse every script
godot --headless --path . --quit-after 300   # run the main scene for 300 frames, no window
```

To bootstrap a stage from an existing Tiled map (one-off; Tiled is not our level editor):

```bash
godot --headless --path . --script res://tools/tmx_to_godot.gd -- <map.tmx> <stage_name> [<tileset_name>]
```

It writes `scenes/stages/<stage_name>.tscn`, and the tileset plus its atlas if they do not
exist yet. It never overwrites a stage: after the import, stages are edited in Godot. Tiles
with a collision object become solid, and tiles whose `retrosharpCollision` property is
`Platform` become one-way platforms. The map's `backgroundcolor` becomes the stage's sky.

To start from a picture instead (a mock-up, or a ripped map as with the cave), first turn it
into a Tiled map with [ImageToTiled](https://github.com/SuperJMN/ImageToTiled), then mark the
collisions in the `.tsx` and import it as above:

```bash
ImageToTiled.Cli <stage.png> -o <dir> -n <tileset_name> --empty-mode gid0 --no-retrosharp
```

The exit code of the headless commands is not reliable. Read their output and treat any line
with `SCRIPT ERROR`, `ERROR:` or `Parse Error` as a failure. In headless mode, `main.gd` and
`tanky.gd` skip music and cosmetic timers on purpose.

## Layout

| Path | Contents |
|---|---|
| `project.godot` | Project settings, input map, main scene. Single source of truth for configuration. |
| `icon.png` | Application icon (`config/icon`): Tanky from `sprites/tanky.png`, scaled ×8 (nearest) to 256×256. Used for the window, the Linux packages and, with no `launcher_icons/*` set, the Android launcher icon (it has no safe margin, so round adaptive masks crop it). |
| `export_presets.cfg` | Export presets. DotnetDeployer builds its release presets from the first preset of each platform, so keep `addons/godot-git-plugin/*` in every `exclude_filter`: the plugin is editor-only and the exported game fails to load it. The Android package name comes from `deployer.yaml`. Never store keystore paths or passwords here. |
| `scenes/main.tscn` + `scripts/main.gd` | Playfield: sky, stage areas, doors, enemies, Tanky, music. |
| `scenes/tanky.tscn` + `scripts/tanky.gd` | Player rig and controller. |
| `scenes/projectile.tscn` + `scripts/projectile.gd` | Bullet (`Area2D`, own gravity). |
| `scenes/hud.tscn` + `scripts/hud.gd` | On-screen health battery, stage-clear banner and fade to black. |
| `scenes/door.tscn` + `scripts/door.gd` | Doorway trigger; its `exit` marker says where Tanky comes out. |
| `scenes/goal.tscn` + `scripts/goal.gd` | End-of-level flag; emits `reached` and bursts into confetti. |
| `scenes/enemy_drone.tscn` + `scripts/enemy_drone.gd` | Propeller drone: patrols while hovering; with `bomb_cooldown` it drops bombs ahead of Tanky. |
| `scenes/enemy_windup_mouse.tscn` + `scripts/enemy_windup_mouse.gd` | Clockwork mouse: walks, turns at walls and ledges, winds up and dashes at Tanky. |
| `scenes/enemy_spring_hopper.tscn` + `scripts/enemy_spring_hopper.gd` | Spring hopper: squashes, then hops to land on Tanky. |
| `scenes/enemy_popgun.tscn` + `scripts/enemy_popgun.gd` | Cork gun: aims and lobs corks at Tanky when he is in range. |
| `scenes/bomb.tscn`, `scenes/cork.tscn` | Enemy projectiles (`projectile.gd`). |
| `scenes/puff.tscn` + `scripts/puff.gd` | Small dust puff for harmless impacts. |
| `scripts/enemy_kit.gd` | Helpers shared by enemies: find Tanky, hit flash, death explosion, on-screen sounds. |
| `scripts/hurtbox.gd` | Tanky's damage sensor. |
| `scenes/explosion.tscn` + `scripts/explosion.gd` | One-shot explosion effect with SFX. |
| `scenes/stages/` + `scripts/stage.gd` | Stage areas: a `Stage` (`stage.gd`: sky colour, ceiling, bounds) with `TileMapLayer`s (16 px tiles at scale 3, so 15 rows fill the 720 px screen). `Terrain` holds the ground; `Overlay` draws in front of it. `stage_1_cave` is stage 1's cave. |
| `scenes/stages/tilesets/` | Shared `TileSet`s. `smb2_overworld` includes slope tiles (45° and 27°, row 3 of its atlas) generated from its grass and dirt; `smb2_underground` holds the cave's bricks, waterfall, rubble and doors. |
| `sprites/tilesets/` | Tileset atlases. |
| `sprites/enemies/`, `sprites/goal/`, `sprites/hud/` | Pixel art drawn for this project. Frames are laid out horizontally (`hframes`); world sprites use scale 2. |
| `tools/tmx_to_godot.gd` | Tiled map importer (see Commands). |
| `sprites/`, `sounds/` | Imported art and audio, with their `.import` files. |
| `audio/default_bus_layout.tres` | Audio buses. |

- Scenes with a script keep it under `scripts/`, with the same name in `lower_snake_case`.
  New stages go under `scenes/stages/`.
- Commit the `.import` and `.uid` files together with their assets and scripts. Never edit
  them by hand.
- `.godot/` is editor cache and is not committed.

## Architecture

### Units and tuning

- Scale: **100 px = 1 m**. Gravity is 980 px/s² (`project.godot`), i.e. 9.8 m/s².
- Tanky's body is 0.5 m (50 px) long. The constants at the top of `scripts/tanky.gd` are the
  source of truth for tuning:
  - speed from `MIN_SPEED` 150 px/s up to `MAX_SPEED` 500 px/s, reached over `ACCEL_TIME`;
  - `JUMP_HEIGHT` 150 px; every body of the rig takes off at `sqrt(2·g·h)` (damping leaves
    the real peak at ~135 px);
  - projectile speed 700 px/s; shot cooldown 0.35 s (`ShootTimer`);
  - `MAX_HEALTH` 4 hits; after a hit, `INVULNERABLE_TIME` 1.5 s of blinking and
    `HIT_STUN_TIME` 0.35 s without control while `HIT_KNOCKBACK` pushes him away;
  - cannon range −60° … 10°.
- None of these values is fixed by the design: the gameplay is still being explored. Tune
  them freely towards the "heavy tank" feel, keep the code comments in sync with the values,
  and write down the before/after numbers (see Validation).

### Tanky rig (`tanky.tscn`)

```
Tanky (Node2D, tanky.gd)
├─ RigidBody2D            chassis, mass 50, collision layer 2
│  ├─ Body                Hull, HeadRig (Head, Eye, Antenna), Cannon (CannonSprite, Muzzle)
│  ├─ BodyCollision       capsule raised so only the wheels touch the ground
│  ├─ BodyAnim            track sprite (visual only)
│  ├─ GroundCastFront / GroundCastRear (RayCast2D)
│  ├─ Hurtbox             Area2D (hurtbox.gd), layer 5, detects enemies
│  └─ JumpPlayer / ShootPlayer / CannonMovePlayer / HurtPlayer
├─ RearWheel / FrontWheel (RigidBody2D, mass 8)
├─ FrontJoint / RearJoint (PinJoint2D chassis ↔ wheels)
├─ FollowCamera (Camera2D, moved to the chassis every physics frame)
└─ ShootTimer
```

- Movement is force-based: torque on both wheels, plus a horizontal force on the chassis
  towards the target speed. Velocities are never set directly. In the air, a PD controller
  keeps the chassis level.
- In the air Tanky keeps his momentum (Super Mario Bros. 3 style): with no input only the
  bodies' linear damping slows him down, and input only steers at `AIR_ACCEL`, up to the current run speed. The
  motors keep the wheels rolling at the chassis speed, so landing does not brake him.
- Ground contact comes from the two raycasts (`_is_grounded()`): the surface normal must be
  close to "up" and Tanky must not be rising fast.
- The wheels are separate rigid bodies held by joints, siblings of the chassis. Never nest a
  physics body inside another one: the child gets teleported through the scene tree. Anything
  that teleports Tanky must move the chassis and both wheels, and reset their velocities:
  use `Tanky.teleport(target)`, as doors do.
- Visual effects such as the track compression on jump move sprites only, never the bodies.
- `tanky.gd` gets its children through `@export_node_path` properties set in the scene.
  Keep that pattern in that script. Other scripts may use `$Child`; follow whatever the file
  you are editing already does.
- Tanky always faces right for now. Whether he can turn around is pending decision #21.

### Combat contract

- A projectile (`projectile.gd`) hits whatever its mask overlaps. If the target has a
  `hit_by_projectile(projectile)` method, it calls it, then spawns its `impact_scene` and frees
  itself. It has two exceptions: it ignores its `shooter`, and it ignores terrain while
  moving upward (#14). Tanky's shots, bombs and corks all use it.
- Enemies implement `hit_by_projectile`, join the `enemies` group and manage their own death
  (`EnemyKit.flash` / `EnemyKit.explode`). They find Tanky through the `player` group
  (`EnemyKit.player`), and aim at `Tanky.target_position()`.
- Tanky gets hurt in two ways, both through his `Hurtbox`: enemy projectiles hit it (it has
  `hit_by_projectile`), and any `enemies` body or area overlapping it hurts on contact.
  `Tanky.take_hit(source)` ignores hits while he blinks, celebrates or goes through a door.
- `Tanky.kill(explode)` ends a life and emits `died`; `main.gd` then restarts the level by
  reloading the scene. `main.gd` also kills Tanky when he falls below the bounds of the area
  he is in.
- When the `Goal` emits `reached`, `main.gd` stops the music, plays the fanfare, calls
  `Tanky.celebrate()` (no control, no damage, victory hops), freezes `World/Enemies` and shows
  the banner. After the fanfare, jump reloads the level.

### Areas and doors

- A level can have several areas, each one a `Stage` under `World` (stage 1: `Stage` outdoors
  and `Cave`, placed to the right of the outdoor bounds so neither shows in the other's
  camera). `main.gd` frames the camera to the current area's bounds (also at the top when
  `has_ceiling`), paints the sky with its `sky_color` and sets the fall limit below it.
- A `Door` is a trigger, usually over a doorway drawn in the tiles. When Tanky touches it,
  `main.gd` plays the door sound, holds Tanky (`Tanky.set_traveling`: no control, no damage),
  fades to black, switches to the area that contains the door's `exit` marker, teleports Tanky
  there and fades back in.
- Place each `exit` marker on the floor, about 24 px up and clear of every door (a door whose
  trigger overlaps the exit sends Tanky straight back). In stage 1 the doors and their exits
  live in `World/Doors`, in pairs, so every doorway works both ways.

### Collision layers

The layers have no names in `project.godot`. These are their meanings:

| Layer (bit value) | Used by |
|---|---|
| 1 (1) | Terrain tiles |
| 2 (2) | Tanky chassis and wheels |
| 3 (4) | Projectiles |
| 4 (8) | Enemies |
| 5 (16) | Tanky's hurtbox |
| 6 (32) | Enemy projectiles (bombs, corks) |

Tanky's projectiles use mask 9 (terrain + enemies); enemy projectiles use mask 17 (terrain +
Tanky's hurtbox); the hurtbox uses mask 8 (enemies); walking enemies use mask 1. Keep the table
up to date when adding layers, or give the layers names in `project.godot`.

### Input map (`project.godot`)

| Action | Keyboard | Gamepad |
|---|---|---|
| `move_left` / `move_right` | A / D, ← / → | D-pad ← / →, left stick X |
| `jump` | W, Space | Button 0 (A / Cross) |
| `shoot` | Z, X, Enter | Button 2 (X / Square) |
| `aim_up` / `aim_down` | ↑ / ↓ | none yet (#15) |

Always read input through actions (`Input.get_axis`, `Input.is_action_*`), never through raw
keys.

### Audio

- Buses: `Master`, `Music` (background track `sounds/ladynavigation.mp3` and the stage-clear
  fanfare `sounds/stage_clear.wav`, an original chiptune), `SFX` (all effects, including the
  original door swoop `sounds/door.wav`).
- Every new player must go to `Music` or `SFX`. If a new bus is needed, add it to
  `audio/default_bus_layout.tres` and document it here.
- Enemies play their sounds through `EnemyKit.play_sound`, which stays silent off screen.
- Quitting while any sound plays makes Godot report "resources still in use at exit". That is
  an engine shutdown race, not a leak in the game: when it shows up in a headless check, see
  whether a sound was playing at the last frame.

## Coding style

- GDScript for Godot 4.5, tab indentation, lines under ~100 characters, static typing
  (`:=`, typed parameters and return values).
- Naming:
  - classes and scenes in PascalCase;
  - functions and variables in snake_case, with a `_` prefix for private ones;
  - constants in SCREAMING_SNAKE_CASE;
  - resources with descriptive snake_case names (`tanky_frames.tres`).
- Do not name a local variable after a property of the node, such as `scale`, `position` or
  `rotation`. It hides the property and produces a warning.
- Load dependencies with `preload("res://...")`; never use paths outside `res://`.
- Comments in English.

## Validation

1. Run the headless import and the headless run (see Commands), and check that neither
   prints any errors.
2. Play `scenes/main.tscn` and try moving, jumping, shooting and aiming with the keyboard and
   with a gamepad.
3. For physics changes, write down the before/after values (heights, speeds, times) in the
   commit or PR.

An agent with an editor-side Godot MCP (see "Local-only tooling") can also play the scene and
check the result: take screenshots and read live node properties of the running game. Use a
normal play: a play with `quiet` parks the window off-screen, and its screenshots can come
out frozen.

## Git, commits and pull requests

- The default branch is `master`.
- Commits: imperative mood, with a Conventional Commits prefix as in recent history
  (`fix: scale enemy drones and face patrol direction`, `feat: add enemy drones`). Add a short
  body when the reason is not obvious, and reference the issue (`Fixes #12`).
- Only stage what belongs to the change. Use `git add -p` for `project.godot`
  (see "Local-only tooling").
- PRs: what changes for the player, which scenes and scripts change, and how it was validated
  (command output, screenshots or GIFs).
- Repository content (commits, issues, PRs, docs, code comments) is written in English.
- Do not credit AI agents anywhere: no `Co-Authored-By` trailers, no "generated with" notes.

## Assets

- Art goes in `sprites/` and audio in `sounds/`. Commit them with their `.import` files.
- Note the source and license of every third-party asset in its commit message.
- Some current assets are placeholders taken from Nintendo games: the Super Mario Bros. 2
  tilesets (overworld and underground) and the SMW/NSMB sound effects (the hurt sound is SMW's
  pipe). They cannot ship in a public release (#26).

## Local-only tooling

On some machines the **Beckett** Godot MCP is installed for agent use (inspect scenes, run the
game, take screenshots). It is deliberately **not** part of the repository:

- These files must never be committed: `addons/beckett/`, `.beckett/` (it holds an auth
  token) and `.mcp.json`. They are listed in `.git/info/exclude`.
- Enabling the plugin also edits `project.godot`: an `[autoload]` section with
  `BeckettRuntime`, a `[beckett]` section and `[editor_plugins]`. Leave those changes out of
  every commit.
- The MCP server runs inside the editor. Keep an editor open (`godot --path . -e`) while
  using it.
