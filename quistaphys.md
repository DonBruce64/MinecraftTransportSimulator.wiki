# QuistaPhys integration: beta test guide (Minecraft 1.20.1, Forge 47.x)

For testers of the optional QuistaPhys physics integration of Immersive Vehicles (IV). Sources: `STATUS.md`, `DESIGN.md`, `sync/DESIGN.md` in this folder, the per-folder `CLAUDE.md` files, and the code. Where the docs disagree or a claim is not proven in game, the text says so.

## 1. What this is
QuistaPhys is a standalone physics library mod (rigid bodies, joints, collision). With the integration on, it simulates IV ground vehicles as rigid bodies: a hull of exact collision shapes, one carrier body per wheel (suspension, steering, drive), physical doors on hinges, and treads as belts over their rollers. It also simulates placed parts as physical objects, and it moves the network sync of both (library `quista.phys.sync`). IV keeps ownership of everything else: damage, armor, clicks, bullets, engines, fuel, riders, sounds, packs. With the integration off or QuistaPhys absent, IV runs its own physics unchanged (with the option off and QuistaPhys installed, the dev traces of the legacy bench stay byte-identical, per `STATUS.md`).

## 2. What to install
Three jars, on **both client and server**, Minecraft 1.20.1, Forge 47.x:
- the IV jar (this beta build);
- `quistaphys-1.0.0-beta.13.jar`;
- `fluxoquista-0.1.0.jar` (QuistaPhys declares fluxoquista as a mandatory dependency).

Use the QuistaPhys and fluxoquista jars that come with this beta, not a public QuistaPhys release: a release jar has its classes renamed, so IV finds none of the API it uses and runs plain IV (the startup error below). The two beta jars are the libraries' plain jars (QuistaPhys commit `9fc9dbc52`) with only Minecraft's names mapped to SRG, as ForgeGradle's reobf does; the libraries' own build has no such output yet (open item E12 in `STATUS.md`). Do not install mods that embed their own QuistaPhys (MCS does) in the same instance: both copies claim the mod id `quistaphys`.

Without QuistaPhys, IV behaves exactly as before. IV's `mods.toml` lists QuistaPhys as optional (`[1.0.0-beta.4,)`, load order after QuistaPhys), so IV does not check that the installed version is the one it was built against. Instead, at startup IV checks every QuistaPhys class and method it uses; on a mismatch it logs `QuistaPhys is installed but the integration could not start; IV keeps its own physics` and runs plain IV.

## 3. How to turn it on
- Option: `general.externalVehiclePhysics`, boolean, default **false**, in `config/mtsconfig.json` (IV's main config; the file stores it as `"externalVehiclePhysics": {"value": true, ...}` inside `general`). Only the **server's** value matters (the integrated server in singleplayer). Edit the file and restart; a runtime toggle is not covered by a command and is only exercised by the dev bench (unverified in normal play).
- Option: `general.externalVehicleTowing`, default true. Today it changes nothing: QuistaPhys does not offer carried or hitched towing, so every tow chain stays on IV's physics whatever this says (see section 9).
- With the option off, QuistaPhys is loaded but unused; the only active code is a mixin that answers like a plain entity.
- Option on but no usable provider (QuistaPhys missing or integration failed): IV logs `externalVehiclePhysics is on, but no physics provider is registered. Vehicles use the built-in physics.`

Login gate (one physics on every side): a server with QuistaPhys **and** the option on refuses every client that has no QuistaPhys or whose native library did not load. The check is a Forge channel `quistaphys:required` in the QuistaPhys namespace, so the refused player sees Forge's mod-mismatch screen with `quistaphys:required` missing; the bench observed "Connection closed - mismatched mod channel list" (the adapter docs call it "Incompatible mod set"; the exact wording is not fixed by IV). The server log has one INFO line at start: `login gate: external vehicle physics is on, clients without QuistaPhys are refused at login`. With the option off, clients without QuistaPhys join and run plain IV. A client with QuistaPhys joining a server without it is accepted.

Quick check that it is active (server or singleplayer, option on):
1. `logs/latest.log` has `IV mixin check: PhysCollidable.isAssignableFrom(BuilderEntityExisting) = true` and `login gate: the channel quistaphys:required is registered`, and no `integration could not start` error.
2. A placed scout or ft17 rests on springs; with F3+B on, the green library shapes are drawn instead of IV's collision boxes.
3. After a restart with the option off, the same vehicle shows IV's own boxes again.

## 4. How it works (what you will see)
- **Who simulates.** A vehicle with a driver in a controller seat: the driver's client simulates it and reports its pose and wheel, door and impact facts each tick; the server follows those reports and relays them to other clients. A driverless vehicle: the server simulates, clients show a smoothed stream. Hand-over happens on seating and dismounting (about 0.4 s after the seat, about 0.8 s after the dismount in the two-process bench). The library decides the roles, IV does not. The driver's own control inputs still round trip through the server (input latency is the same as IV's legacy client physics).
- **Layouts.** X: a simulated body (hull + wheel carriers + door bodies). P: a prescribed body that follows IV's own movement, with wheels as rigid pieces and no doors, so other vehicles and objects still collide with it. Vehicles that stay on IV's physics and are in P: aircraft, blimps, `noclipVehicles`, road-locked vehicles and any vehicle in a tow chain. A vehicle the engine refuses or fails on has no body at all and stays on IV's physics for good. The server decides the mode per vehicle (`external_physics` variable).
- **Wheels.** Every wheel on a pack slot hangs on a spring and damper. A slot with no `suspension` JSON (all Official Pack V29 slots) gets a vertical slider with travel, spring and damper derived from wheel size and static load. Steering knuckles, step ramps over kerbs and slabs (library step bridging), anti-roll bars and differentials come from the pack fields in section 5.
- **Drive.** IV keeps the engine, starter, fuel, gear selection and pedals. The tractive force is computed by a drive law (a copy of MCS's, golden-tested) at IV's usual gearing, so top speed, 0 to 10 m/s and RPM should match IV's physics within the bench tolerances (for example +-5 % top speed); the bench rows for these are not recorded in `STATUS.md`.
- **Treads.** A tread slot becomes one belt over its physical rollers, driven at belt speed; tanks pivot with skid steering. If the geometry does not allow a belt (bad rollers, travel above about 0.1 m, belt length change over 3 %), it falls back to driven rigid cylinders and logs a note.
- **Doors.** A collision group whose animation rotates around a hinge with a variable containing `door` becomes a physical door: it swings, stops at its limit, latches, pops open on a hard hit and catches when swung shut. The visual follows the physical angle. Opening and closing by click is unchanged. New computed variables: `<doorvariable>_angle`, `<doorvariable>_latched` (section 6).
- **Impacts.** Hull and wheel contacts become impact reports (floor, block, vehicle, entity) that go into IV's own crash code: crash damage, part removal, block breaking and wheel damage run at IV's thresholds and config gates, on the server. A rigid hull stopped by a wall pole-vaults, so the hull's gained pitch/roll rate and lift are cut to 25 % on hits of 3 m/s or more. New variables for pack sounds, particles and animations (`impact*`, wheel `ground_*`, `engine_*`, `flood_level`): section 6.
- **Entities.** On the server, for an X vehicle (and the server's copy of a client-driven vehicle), the library, not IV's collision cells, pushes mobs out of the hull and carries them standing on it; closed doors stop mobs. Riders are never pushed. A server-side player is pushed by nobody: the player's own client moves it (IV's cells there), and the server does not stop or carry a player against an X vehicle.
- **Vehicle against vehicle.** Vehicles with bodies collide with each other (IV's own physics has no vehicle-to-vehicle collision). Tow partners pass through each other.
- **Physical objects.** A placed part whose JSON has `generic.hasPhysicsBody` becomes a free dynamic body: it falls, rests, slides, is pushed, and a dropped item or armor stand can rest on it. Server simulates, clients follow the stream. A part dropped from a moving vehicle takes the vehicle's velocity.
- **F3+B.** With QuistaPhys on a vehicle or object, the hitbox view draws what the library collides with: hull pieces, wheel colliders, door pieces (green, `0x33FF4D`). Click and action boxes stay IV's (orange, `0xFFA600`). Treads show as rollers, not belts. Collision-type boxes of IV are not drawn while the library's shapes are.

## 5. New pack (JSON) parameters
All fields are optional unless stated. 0, false or null means "not set": defaults are derived from the vehicle. Units are SI (m, m/s, kg, N, kW, degrees). "QP only" = has an effect only with QuistaPhys active; "both" = also used by IV alone. Part slot numbers (`linkedParts`) are 1-based.

### Both (mesh collision, work without QuistaPhys)
| Class | Field | Type | Default | Meaning | Use |
|---|---|---|---|---|---|
| vehicle, part, decor, pole, road (`AJSONMultiModelProvider`) | `collisionModel` | string | none | Model file (no extension) that boxes with `objectName` take shapes from. Without it, the visual OBJ model is used. | both |
| same | `collisionModelType` | `OBJ` / `BEDROCK` | `OBJ` | Format of `collisionModel`. A BEDROCK model's front faces -Z. | both |
| `JSONCollisionBox` | `objectName` | string | none | The box takes its shape from this OBJ object or Bedrock bone; `pos`, `width`, `height` are then not required and ignored. A missing object skips the box and logs an error. | both |
| `JSONCollisionGroup` | `cellSize` | float, blocks | 0.25 ENTITY, 0.5 VEHICLE/BLOCK, 1.0 EFFECTOR (also the minimum) | Size of the generated cubes that stand in for model-shaped boxes against blocks, entities, wheels and effectors. Hits, clicks and bullets use the exact shape. | both |

`collisionGroups` moved from `AJSONInteractableEntity` to `AJSONMultiModelProvider` (decor, poles and roads can have them); packs are unaffected. The `restricted` description in `JSONConnection` was corrected (documentation only).

### Vehicle (`JSONVehicle.motorized`), QP only
| Field | Type | Default | Meaning |
|---|---|---|---|
| `centerOfMass` | point, m | computed from masses | Centre of mass relative to the vehicle origin. |
| `steeringType` | `ACKERMANN` / `SKID` / `CLUTCH_BRAKE` | SKID with treads or `hasPermanentSkidSteer`, ACKERMANN with steered and unsteered wheels, else SKID | How the vehicle steers. ACKERMANN without both kinds of wheel falls back to SKID with a log note. |
| `pivotSpeed` | float, m/s | pivots at 45 deg/s | Side speed when pivoting in place (SKID, CLUTCH_BRAKE). |
| `steeringLimits` | list of `{speed, factor}` | from `steeringForceFactor`, `steeringForceIgnoresSpeed` | Share of full steering kept at a speed (interpolated). |
| `maxGroundSpeed` | float, m/s | from RPM, gearing, wheel size | Speed the drive does not push past. |
| `maxAcceleration`, `maxDeceleration` | float, m/s^2 | none (engine, brakes, grip limit) | Caps on drive and brake. |
| `differentials` | list of `{name, linkedParts, linkedDifferentials, lockVariable, isLocked}` | library splits power | Drive split. `linkedParts` required unless `linkedDifferentials` is set. |
| `antiRollBars` | list of `{linkedParts (required), stiffness}` | stiffness suits the vehicle | Links two sprung parts (an axle pair). Only parts with suspension count. |
| `disableStepBridging` | bool | false | Turns off the ramps that carry wheels over kerbs and slabs. |
| `minStepHeight`, `maxStepHeight`, `maxClimbHeight`, `minRampLength`, `maxRampLength`, `minRampSpeed`, `maxRampSpeed` | float, m or m/s | library values; `maxStepHeight` = largest `climbHeight`, up to 3 | Step and ramp tuning. |
| `floodedDensity`, `floodTime`, `floodConditions` (`{floodTime, floodingVariables (required)}`) | float, list | none | Flooding. Validated and stored in the spec, but no code of the integration passes them on; **no effect today**. |

### Parts
| Class | Field | Type | Default | Meaning |
|---|---|---|---|---|
| `JSONPartDefinition` (slot) | `suspension` | `JSONSuspension` | wheels: vertical SLIDER with derived numbers; other parts fixed | Hangs the part on a spring. Type `RIGID` fixes a wheel on purpose. |
| same | `maxSteeringAngle` | float, deg | from vehicle steering | Angle at full steering for `turnsWithSteer` parts. |
| same | `treadRollers` | list of `{objectName (required), suspension, mass}` | rollers fixed | Per-roller suspension or mass (mass is taken from `emptyMass`). |
| `JSONSuspension` | `type` (required) | `RIGID` / `SLIDER` / `ARM` | none | Kind of travel. |
| same | `axis` | point | SLIDER: Y, ARM: X | Slide direction or arm axis. |
| same | `pivot` | point, m | on the centreline at the part's height and length | ARM pivot. Arm length = distance to the part. |
| same | `minTravel`, `maxTravel` | float, m | library values | Travel limits (negative = down). |
| same | `stiffness`, `damping`, `maxForce` | float, N/m, N*s/m, N | derived from load (spring), spring (damper), no limit | Spring, damper and force cap. |
| `JSONPartEngine` | `maxPower` | float, kW | none = legacy force law from `fuelConsumption`, `maxRPM`, `idleRPM` | Peak power; builds an authored torque curve with the fields below. |
| same | `peakTorqueRPM`, `isDiesel`, `inertia`, `frictionFactor` | int, bool, kg*m^2, fraction | 75 % of red-line (55 % diesel), false, from `revResistance`, 0.20 | Only used if `maxPower` is set. |
| same | `torqueConverterStallRatio`, `torqueConverterCouplingRatio` | float | none (direct coupling); library coupling | Torque converter (needs stall ratio above 1). |
| same | `gearboxEfficiency` | float 0..1 | 0.95 | Share of power reaching the wheels. |
| `JSONPartGroundDevice` | `rollingResistance` | float | 0 | Typical 0.015 wheels, 0.03 treads. |
| same | `flatMotiveFriction`, `flatLateralFriction`, `flatRollingResistance` | float | a tenth of the normal friction; `rollingResistance` | Values while the part is flat. IV's own physics never reads them. |
| same | `thickness` | float, m | library value | Tyre or tread band thickness; the rest is a hard core. |
| `JSONPartGeneric` | `hasPhysicsBody` | bool | false | A placed part (needs `canBePlacedOnGround`) becomes a physical object with the part's mass and its collision shape. Else `fallsToGround` as before. |

### Collision groups and modifiers
| Class | Field | Type | Default | Meaning | Use |
|---|---|---|---|---|---|
| `JSONCollisionGroup` | `mass` | float, kg | share by size (doors) or volume | Mass of the group, carved out of `emptyMass`. | QP only |
| same | `centerOfMass` | point, m | centre of the group's shape | Centre of the group's mass. | QP only |
| same | `disableDoorPhysics` | bool | false | The group is never a physical door; it animates as before. | QP only |
| same | `doorTorque`, `doorDamping` | float, N*m; N*m*s/rad | derived from mass and size | Swing torque; resistance to free swing. | QP only |
| same | `latchAngleRange` | float, deg, 0.5 to 30 | 2 | Angle from closed that still counts as latched. | QP only |
| same | `latchTorque` | float, N*m | derived from the door torque | Torque needed to pop a closed door open. | QP only |
| `JSONVariableModifier` | `isPhysicsEmulation` | bool | true for `body_roll`, `body_pitch`; else unset | The modifier fakes physics (body roll). While QuistaPhys moves the vehicle it is skipped and its variable is held at 0. | QP only |

### Config (`mtsconfig.json`, `general`)
`externalVehiclePhysics` (default false) and `externalVehicleTowing` (default true), see section 3. A dev aid: with `general.devMode` on, IV writes `mts_dev/_physics/spec.*.json` (what the engine was told, with every warning) and `perf.log` in the game folder.

## 6. Animation and logic variables
All are ordinary pack variables (animations, sounds, particles, conditions, text). A part reads a vehicle variable with the prefix `vehicle_` (for example `vehicle_impact_speed`). Without QuistaPhys every name below still exists and reads 0 (the door pair reads the door command, see its row), so one pack works both ways. "Interp." = interpolated between ticks. "Unsaved" = not written to NBT. QuistaPhys active = the vehicle is in layout X (section 4).

### Vehicle
| Variable | Value | Non-zero when | Saved / synced | Without QuistaPhys |
|---|---|---|---|---|
| `external_physics` | 0 or 1 (also on a placed physical object) | 1 while QuistaPhys simulates it; 0 for layout P, aircraft, tow chains | saved; the server writes it, clients follow (`PacketVehiclePhysicsMode`; a placed part syncs it as a variable) | 0 |
| `flood_level` | the library's number, 0 = dry | whatever the library reports for the body. IV only shows it and sends no flood setting (section 5), so expect 0 | saved; set from the state on each side | 0 |
| `thrust` (changed) | IV force units | QuistaPhys active: net propeller and jet thrust the body got along its heading (newtons divided by the force scale). Otherwise IV's sum of `addToForceOutput` of engines and propellers | unsaved, not interp. | IV's sum, unchanged |
| `impact` | 0 or 1 | 1 for one tick per hit that passed the debounce (below) | unsaved; no packet, each side sets it from its own state | 0 |
| `impact_speed` | IV blocks per second, 0 or more | speed before the contact of the strongest hit of that tick: m/s divided by the speed factor (`carSpeedFactor` times the pack factor, default 0.35), the unit of IV's crash thresholds | as `impact` | 0 |
| `impact_floor`, `impact_block`, `impact_vehicle`, `impact_entity` | 0 or 1 | kind of the hit: landing (never damages, its speed can be only the part into the ground); hull or wheel blocked by a block above its climb height (the only kind that breaks blocks); another vehicle; a non-rider entity | as `impact` | 0 |
| `impact_blockmaterial_<MATERIAL>` | 0 or 1 | the surface of the hit, upper-case `BlockMaterial` name (`DIRT`, `GLASS`, `GRASS`, `GRAVEL`, `ICE`, `LAVA`, `LEAVES`, `METAL`, `SAND`, `SNOW`, `STONE`, `WATER`, `WOOD`, `WOOL`, `NORMAL`); any case is the same variable; up to 4 per tick; only when the material is known | as `impact` | 0 |

Impact pulses: a solver reports a touch on every step, so `ImpactDebounce` keeps the strongest touch per party per tick (ground = floor and block together, vehicles, entities). A party gives an event only if it had none in the last 20 ticks, or the touch is 1.5 blocks or more from the places of its events still in that window; a scrape along a wall stays one event. The variables are cleared when the next state is read, so a sound or particle triggered by `impact` fires once per hit. Touches with a closing speed of 0.05 m/s or more are reported, so light taps pulse too: condition sounds on `impact_speed`. The simulating side sees every hit; a mirroring client gets one pulse (kind, speed, material) per state.

### Doors (vehicle)
| Variable | Value | Non-zero when | Saved / synced | Without a door body or QuistaPhys |
|---|---|---|---|---|
| `<doorvariable>_angle` | fraction open: 0 closed, 1 the open angle of the hinge animation; up to 5 degrees of overtravel above 1 | the door swings; follows the physical angle | computed, unsaved, interp. | the value of the command `<doorvariable>` |
| `<doorvariable>_latched` | 0 or 1 | 1 while the latch holds the door shut | computed, unsaved, not interp. | 1 while the command is closed, else 0 |

`<doorvariable>` is the variable of the hinge animation without a leading `!`. The pair exists only for such a hinge variable of this vehicle (not aircraft or blimps) while QuistaPhys is allowed (server: option on; client: provider present); any other `x_angle` is an ordinary saved variable. A hinge is the first ROTATION animation on the chain of a collision group (the `applyAfter` objects, then the group's own) that has `centerPoint`, a non-zero `axis` and a variable containing `door` in any case; the group must not set `disableDoorPhysics`. To get a body the door also needs at least 1 degree of range and its hinge within 3 blocks of its pieces; else the pair reads the command. The command variable stays the saved, clickable one: a latch that pops writes 1 to it (the inverse for a `!` hinge), a catch writes 0, on the server, unless the variable is computed.

### Wheels and engines (parts, QuistaPhys active)
| Variable | On | Value | Interp. | Without a report |
|---|---|---|---|---|
| `ground_suspension_travel` | ground device (wheel) | blocks, positive = compressed (wheel sits higher on the vehicle); a tread slot reports 0, its rollers move in the model | yes | 0 |
| `ground_steer_angle` | ground device | degrees, positive = right (like `rudder`); full lock should be the slot's `maxSteeringAngle` (default 45), IV does not clamp the report | yes | 0 |
| `ground_slip` | ground device | m/s, 0 or more: speed of the hub across the wheel's own heading | no | 0 |
| `engine_torque` | engine | N*m as the library reports it (sign convention not defined in IV code) | no | 0 |
| `engine_power` | engine | kW | no | 0 |
| `engine_load` | engine | 0 to 1, how hard the engine works against its limit | no | 0 |

All six are unsaved and 0 unless the library reported that part within the last 3 ticks. `ground_skidding` keeps its name, but under QuistaPhys it means a driven wheel spinning under torque (not a brake lock-up), and `ground_rotation`, `ground_angular_velocity` follow the reported surface speed. `ground_slipping` stays IV's flag.

### Read from packs by the integration
- The door hinge variable (name contains `door`, above) is the command that sets the door's target angle each tick.
- `differentials[].lockVariable`: the differential is locked while the variable is above 0 (or `isLocked`).
- `isPhysicsEmulation` on a `variableModifiers` entry (vehicle or part): while QuistaPhys simulates the vehicle the modifier is skipped and its variable is set to 0 every tick; in layout P, for legacy vehicles and without QuistaPhys it runs as always. It is true by default only for the variables `body_roll` and `body_pitch`; an explicit `false` keeps one running. `PartGun` skips flagged `gun_yaw` and `gun_pitch` modifiers the same way.

## 7. How the 3D collision works
"Mesh collision" means a box with `objectName`: it takes its shape from a model object instead of `pos`, `width` and `height`. Fields are in section 5; this section is what the game does with them.

### 7.1 IV alone (no QuistaPhys)
- **Source of the shape.** The OBJ object or Bedrock bone of the `collisionModel` (type `collisionModelType`, default OBJ), else of the visual OBJ model (the object must then exist in every variant model; a Bedrock visual model needs a `collisionModel`). OBJ numbers are used as they are (blocks, IV frame: +Y up, +Z front, +X left). Bedrock numbers are pixels, divided by 16; the file's front is -Z (point `(x,y,z)` becomes `(x,y,-z)`), so a model that faces +Z must be turned 180 degrees about Y before export. A bone brings its cubes, its `poly_mesh` and its child bones, except child bones another box of the same definition names, so a door bone under a body bone is not also body. Bone rotations are applied. Names match exactly, or by case if only one object fits; same-name OBJ objects merge; faces before the first `o` line belong to the object `model`; use objects, not groups.
- **Shape types.** An OBJ object that is a closed rectangular box (12 triangles on 8 corners, in any rotation) becomes one oriented box; every other object stays triangles, convex or concave, closed or an open sheet. Bedrock cubes are oriented boxes (half extent at least 0.002 block, so flat cubes stay solid). Vertices within 1e-5 block are welded; a closed surface has an inside, an open sheet (a door panel modelled as one plane) has none.
- **Two forms per box.** The exact shape (rotated with the vehicle and the group's animation) serves the types `ATTACK`, `BULLET`, `CLICK`. Blocks, entities, wheels and effectors only handle axis-aligned boxes, so the other types use generated cubes:

| Collision type of the group | Gets | Used for |
|---|---|---|
| `ATTACK`, `BULLET`, `CLICK` | the exact shape | damage rays and bullets, clicks, explosion distance (nearest point of the shape, `ATTACK` boxes), bullet proximity fuze, `internalEntityDamage` touch tests, the explosion test in `hurt`; interact packets carry group and box index |
| `BLOCK` | cubes, default 0.5 | the vehicle against blocks: crash, block breaking |
| `ENTITY` | cubes, default 0.25 | pushing and carrying entities, `externalEntityDamage` zones |
| `VEHICLE` | cubes, default 0.5 | wheels riding on it |
| `EFFECTOR` | cubes, default 1.0 | effector parts |

- **Cubes.** A grid centred on the shape's bounds; a cube is kept if the solid touches it, and the inside of a closed surface is filled (ray crossing parity per closed component, overlapping parts do not cancel). A shape smaller than a cube gets one centred cube; a thin sheet gets one cube of thickness. Size = the larger of the type's default and `cellSize`, rounded up to 1/32 block; smaller `cellSize` values are ignored (one log warning). If a group needs more than 256 cubes for a type, the size doubles (up to 2.0) until it fits. Several cubes touching one block count it once per tick (crash, block breaking); effectors visit each block once per round.
- **Animation.** Exact shapes follow the group's animation with full rotation. Cubes follow the entity and the animation only by centre; they stay axis-aligned and are not recomputed. Groups hidden by a visibility animation or out of `health` drop out as before.
- **Limits.** No size limit on the model and no convexity requirement. The grid for cubes is capped at 8 million cells (the cubes are then enlarged). Scale of the entity applies; the shape itself is unscaled bind pose.
- **Errors.** At pack load, each problem is one log line with pack, part, group number, box number and the first 30 available object names. A missing object, an object without geometry or an empty name skips that box (it stays as an inert stand-in, so indices of later boxes do not move); an object missing in one variant model skips it too. A file that is missing or does not parse (bad OBJ line, bad Bedrock JSON, duplicate bone name) fails every `objectName` box of that definition. Loading continues.
- **Cost.** Shapes and cube sets are shared by content, so identical objects cost once. Rays use a bounding-volume tree. With `general.devMode` on, IV warns above 1024 cubes on one entity: raise `cellSize` or drop collision types.
- **F3+B.** Exact shapes are drawn (green for collision, orange for click or action); cubes are not drawn.

### 7.2 With QuistaPhys
- **What enters the body.** Every collision group of the vehicle and of its parts (placed by the slot pose) that has `BLOCK`, `ENTITY` or `VEHICLE`, is currently active (not destroyed or hidden; the spec is rebuilt when that changes) and is not a door. All its boxes become shapes, and the body treats the three types alike: V29's `ENTITY`-only interior groups still collide with the world. The type only decides who pushes entities (below). Groups with only `ATTACK`, `BULLET`, `CLICK` or `EFFECTOR` stay IV's. A group moved by a non-door animation is a rigid piece in its authored, unanimated pose.
- **Pieces.** A hand-made box or a single box object is a BOX piece. Anything else (a Bedrock bone with several cubes, any non-box OBJ object) is one triangle mesh, which the library splits in convex hulls: connected parts first, then concave parts are cut along face planes where it saves hull volume (tolerance 2 pixels = 1/8 block, at least 3 % saving, up to 32 hulls per mesh, the smallest merged if more). A fully flat mesh becomes one slab box of its bounds.
- **Cap.** A body holds 32 pieces for all its groups. Above that, pieces of one group are merged (cheapest first, while the merged hull adds at most 15 % volume), then the smallest are dropped. A warning is logged above 24 pieces and when the cap acts. Wheels and door pieces are not counted.
- **Minimum thickness.** The library widens BOX and CYLINDER colliders to a half extent of at least 1/16 block (so at least 1/8 block thick). Hull pieces are not widened (library source at `9fc9dbc52`; not covered by tests in this repository).
- **Wheels.** Not from collision groups: each ground device slot is a cylinder from `ground.height` (diameter) and `ground.width`, scaled with the part, on its own carrier body; treads are rollers under a belt. `thickness` sets the tyre or tread band, the rest is a hard core. Layout P has rigid wheel pieces in the hull body.
- **Doors.** Each physical door is its own body with pieces from its groups of `BLOCK` or `VEHICLE` type, else its `ENTITY` groups (same 32 cap, warning above 24). A door whose thinnest extent is over 0.15 m and at most 0.6 of the second thinnest has its axis-aligned boxes cut to a 0.15 m slab. The hinge must be within 3 blocks of the pieces.
- **Entities.** The library pushes mobs out of, and carries them on, the hull pieces whose group has `ENTITY`, plus the `ENTITY` pieces of each door body (section 4 for limits). IV's `ENTITY` cubes do not act on an X vehicle.
- **What stays IV's.** Hits, clicks, bullets, explosions and the proximity fuze use the exact shapes (7.1) at the visual pose, never the split, merged or widened pieces. IV's cubes act only for vehicles on IV's physics (layout P: aircraft, tow chains and the like); for an X vehicle IV skips its ground collision.
- **F3+B.** Green: hull pieces, wheel colliders, door pieces. Orange: click and action boxes. Nothing drawn for cubes or for IV's collision-type boxes of that vehicle.

### 7.3 Authoring tips
- Make each object a closed, welded mesh. Open sheets have no inside (no filled cubes, ray normals face the viewer) and a gap wider than 1e-5 block opens a mesh.
- A rectangular part should be a plain cube object or Bedrock cube: it stays one exact box in IV and one BOX piece with QuistaPhys.
- Use few, mostly convex objects, one per solid part. Concavity deeper than 1/8 block is cut into extra hulls and the body has 32 pieces; model such parts as separate convex objects to control the count.
- Keep parts that must collide at least 1/8 block thick: with QuistaPhys thinner BOX pieces are widened to that (the library's reason: a wafer-thin box lets a contact pass in one step), so a thin plate collides thicker than it is drawn.
- Give groups with small details a larger `cellSize` (0.5 to 1) to stay under 256 cubes and 1024 per vehicle.
- Do not rely on animating collision for QuistaPhys: only door rotations move physically.
- Use one `collisionModel` for several variants. Name objects uniquely; mind case; no groups in OBJ.
- Check with F3+B and the log: the error lines, `cellSize` warnings and `mts_dev/_physics/spec.*.json` (devMode) list what was dropped or merged.

### 7.4 Example
```json
{
  "collisionModel": "mytruck_collision",
  "collisionModelType": "OBJ",
  "collisionGroups": [
    {
      "collisionTypes": ["BLOCK", "ENTITY", "VEHICLE", "ATTACK", "BULLET"],
      "cellSize": 0.5,
      "collisions": [{"objectName": "body"}, {"objectName": "cab"}]
    },
    {
      "collisionTypes": ["BLOCK", "ENTITY", "ATTACK", "CLICK"],
      "mass": 25,
      "animations": [{"animationType": "rotation", "variable": "door_left", "centerPoint": [0.9, 1.0, 0.4], "axis": [0, 70, 0]}],
      "collisions": [{"objectName": "door_left"}]
    }
  ]
}
```
The second group is a physical door under QuistaPhys (variable contains `door`); its `mass` is carved from `emptyMass`.

## 8. What to test
Proven means: passed in the dev bench or a user play run on this branch (singleplayer unless stated). Everything else is open and is what the beta is for.

Release jars on a dedicated Forge 1.20.1-47.1.47 server (no dev environment, the three jars plus Official Pack V29, option on): QuistaPhys loads its native library, the IV mixin check is true, the provider and the login gate register, the server ticks 30 s without an error and stops cleanly. A client started from the Modrinth App's own Forge 1.20.1-47.4.20 install (its Java, libraries and assets; the same four jars; offline account) loads with the mixin check true, passes the login gate and joins; a V29 scout summoned by command (no parts, so no wheels) is simulated by QuistaPhys on the server (`external_physics` 1 in the saved world) and comes to rest on its hull, with no error on either side. Not seen: the client's picture, a placed vehicle with wheels, driving.

Dev bench on this build (2026-11-12, QuistaPhys `9fc9dbc52`, `-PphysBench=qp`, scout and ft17; pass A = IV's physics, pass B = QuistaPhys):
- PASS: S0 rest (both), S2 top speed (both), S2 RPM at 10 m/s (scout), S6 half-block step (scout), S11 physical crate (fall, rest, sleep, client copy, armor stand on top), S22 wall at 15 m/s (B rise 0.10-0.12 m), the log scan; 402 unit tests of the integration.
- FAIL, open: S2 scout 0 to 10 m/s takes 4.25 s in B against 3.10 s in A (+37 %; tolerance 20 %), and the RPM at 5 m/s in first gear is 14 % higher in B. S6 ft17 crosses the step in both passes, but rises 0.94 m in B against 1.19 m in A. Whether these two are new with this QuistaPhys build is not known (no older library jar was left to compare).
- Bench artifacts, not physics: in a full session S22 pass A can drive through the freshly placed wall (IV's `knownAirBlocks` cache remembers the cells as air from the S2 drive over the same ground; run alone it stops dead), and S11's client copy can miss its `external_physics` flag (the handshake race in section 9); both pass when run alone.

1. **Placing.** Place scout, ft17 (tank), gmcbrig (10 wheels) from the Official Pack V29: each should settle on its suspension without popping or bouncing (proven: rest within 0.02 m over 100 ticks, bench S0; a pop at placement was fixed in the last commit and bench S25 exists for it, its result is not recorded in `STATUS.md`). Also place facing different directions and next to a wall.
2. **Driving a car.** Throttle, brake, reverse, steering at low and high speed, a half-block step, slopes. Compare with the option off: top speed, acceleration, stop distance (+30 % at 15 m/s is a known bench deviation), yaw rate. Proven in game: only the suspension rows (rest travel under 0.01 m, braking and slab-climb travel in range, scout and gmcbrig); the speed, acceleration, circle and reverse rows (S2, S4, S5) have no recorded result.
3. **Tank.** ft17 drive, pivot turn in place, climb a block, tread animation. Treads are proven natively (rests at 0.000 m, belt speed exact, pivots 220 deg in 4 s) and at rest in game; a long in-game drive and its frame cost are **not** proven.
4. **Crashes.** Drive at a wall at 5, 10 and 15 m/s (stone and obsidian), into a tree line, off a ledge. Expect IV's usual crash damage, part loss and block breaking; the hull should not pole-vault (proven: rise 0.14 m at 15 m/s into obsidian, borderline once at 0.21). Crash damage amounts and broken-block sets in game are **not** proven.
5. **Doors.** Click doors and hoods of a car: they should swing, stop, latch; hit one hard and it pops open; swing it shut and it catches. Drive with a door open and slam it by braking. **Not proven in game** for V29 vehicles (native tests only).
6. **Riders.** Enter and leave as driver and as passenger; dismount while moving. Proven: in singleplayer, the role and hand-back rows (no jump over 0.3 block at take-over, dismount and server hand-back); with a dedicated server plus one client, the client takes over 0.38 s after the seat, the server follows and takes the vehicle back 0.8 s after the dismount, no exception.
7. **Standing on a moving vehicle** (flatbed, hull top) and mobs next to or on a vehicle; closed doors stopping a mob. **Not proven in game** (see section 9, library fact 1).
8. **Vehicle against vehicle.** Push a parked vehicle with another; reverse into one. **Known failing:** bench S23, after about 44 ticks of pushing the driven vehicle can drive through the parked one.
9. **Towing.** Hitch a trailer, drive, release. Expected: both vehicles run on IV's physics (no QuistaPhys simulation) and behave as before; after release they return to QuistaPhys. Check that nothing teleports or freezes at the switch.
10. **Aircraft.** They fly on IV's physics but have a prescribed body. The aircraft bench (S1, S13) was not completed (the client process ended once during S13), so this is **not proven**. Check take-off, landing and parking next to cars.
11. **Physical objects.** Place a part whose pack sets `hasPhysicsBody` (the bench parts `bench_crate`, `bench_crate_cells` exist only in the dev bench pack; whether any Official Pack part sets it is unverified). Proven: falls from 4 m, rests, sleeps, an armor stand rests on top, client copy within 0.1 m.
12. **Multiplayer, two clients (one driving, one watching).** Watch for smoothness of the vehicle on the second client, hand-over when the driver leaves, engine sound and door state on both. **A second observer client is not proven.**
13. **Client without QuistaPhys on a QuistaPhys server.** Option on: refused at login (proven). Option off: joins and plays plain IV. Also a QuistaPhys client on a server without QuistaPhys: joins.
14. **Option off.** Set `general.externalVehiclePhysics` to false and restart: vehicles must behave as in plain IV.
15. **F3+B.** With the option on, hitboxes show hull pieces, wheel colliders and door pieces, steady (no flicker) while still and while driving; with the option off IV's own boxes (proven in a user play run).
16. **Packs other than V29.** Anything with odd collision, many parts, trailers, or very large vehicles. The hull is capped at 32 pieces per body (merged, then smallest dropped, warning at 24).

## 9. Known limitations and open items
Library build facts (QuistaPhys commit 9fc9dbc52, 2026-11-12):
1. What the library carries (a mob standing on a server-simulated vehicle, anything standing on a physical object, including a player on a client) follows the support's translation only, not its turn, because IV does not yet give the library its shape frame (`PhysShaped.shapeFrame()`). A player standing on a vehicle is moved by IV's own collision cells on the client, as before.
2. The library widens every box and cylinder collider to a half-extent of at least 1/16 block (thickness 1/8 block), so very thin IV collision boxes are thicker for the physics body; hull pieces are not widened (section 7.2).
3. The library's new off-thread server step is not used while IV is installed: IV's cadence reads the world, so `PhysCadence.offThread` stays false. This costs nothing and gives no speed-up.
4. The library's "axis gear" mode is not used; IV stays on the rig gear.
5. When the library gives an entity back to IV's cells (the vehicle leaves X), the library's ride lets go only on the entity's next move: for one tick both may move it, and the turn share of the ride becomes its motion. A clean hand-over needs a small public "let go" call in the library.

IV side (from `STATUS.md` and the folder `CLAUDE.md` files):
- **Towing is not simulated by QuistaPhys.** Any vehicle in a tow chain, and aircraft, blimps, road-locked and `noclipVehicles` vehicles, use IV's physics. `externalVehicleTowing` has no effect yet. Carried vehicles and hitch joints are later stages.
- **Vehicle through vehicle (S23):** open bug, see item 8. FPS drops while two vehicles collide (user report, not measured).
- **Server copy trails a client-driven vehicle** by about 9 ticks after a client hitch (bench S24 `follow`, `STATUS.md`); gameplay effect: block breaking and entity hits by a client-driven vehicle use a pose about 0.45 s old. `sync/CLAUDE.md` says the library has since changed how it handles such a hitch; whether it is closed in beta.13 is unverified.
- **First engine sound stalls the client** (the OGG decode runs on the client tick, about 0.8 s for the scout engine); this is what starts the trail above.
- **Drawn pose is per client tick** (D7), so rare slow frames show a step (bench S24 `drawn`, 6 to 32 of about 3000 frames). The driver's own inputs round trip through the server (D8).
- **Claims are stubbed:** nobody takes over a vehicle or object by contact. A driver's client sees other vehicles and objects as followed copies, and only the server's copy moves a real object.
- **Doors on a client-driven vehicle:** the server's followed copy has no door bodies, so a closed door stops no mob there. Door contacts never become crash damage.
- **Entities:** a server-side player is pushed by nobody (client authority); in-game scenarios for mobs pushed by a hull and entities carried across mode changes are not run. Item drops are never served by the library; an object with no collision group lets them fall through.
- **Treads:** travel above about 0.1 m falls back to rigid cylinders; live ground-grip changes reach a belt only through a gear rebuild (rate limited); F3+B shows rollers, not belts. The ft17 time budgets (rigid 3.5 ms, sprung 9 ms) are not measured in game.
- **Flooding fields** `floodedDensity`, `floodTime`, `floodConditions` do nothing (section 5).
- **A variable set in the first ticks of a new IV entity can be lost on a client** (existing IV handshake race); once seen as a physical object that stayed at its spawn height.
- **Several engines** share the pedal law by summed force (approximate).
- **Not done:** per-frame pose for the whole multipart, local prediction of the driver's inputs, a release jar with QuistaPhys keep rules, CI builds with the integration (a stock CI jar has none), more than one observer client, dedicated server with many objects.

## 10. How to report a problem
Send:
- `logs/latest.log` (client, and server if any). Relevant lines: loggers `QuistaPhysIv` and QuistaPhys; the startup line `IV mixin check: PhysCollidable.isAssignableFrom(BuilderEntityExisting) = true` (false or missing means the integration did not start); any `QuistaPhys is installed but the integration could not start` error; the line `login gate: ...`; lines containing `physics engine failed`.
- Vehicle pack and name (and the part, for a part problem), the IV, QuistaPhys and fluxoquista jar names, singleplayer or dedicated server (and whether the option was on).
- An F3+B screenshot of the vehicle when the problem is about collision, wheels, doors or tread shape.
- Steps to reproduce: what you did, speed, surface, what you expected, what happened. Say if it also happens with the option off.
- Optional: with `general.devMode` on, `mts_dev/_physics/spec.*.json` of the vehicle. To profile, the library can log timings with the JVM arguments `-Dquistaphys.debug=true -Dquistaphys.telemetry=true` (into `logs/debug.log`).
