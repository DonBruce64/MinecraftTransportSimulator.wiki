Below is a listing of all animation variables currently supported in MTS.  Note that binary variables (those with a state of either 0 or 1), may be prefixed with a `!` symbol to get the inverted state of them.  For example `!horn` would be 1 if the horn is off, and 0 if the horn is on.

Properties that are marked with * can be modified using variableModifiers too, for more advanced functionality!

# Global Variables
These variables work on anything you create.

### Multiple Value Variables

|Variable|0|1|2|Note|
|-|-|-|-|-|
|`rain_strength`|clear|rain|thunder|Clear includes no visible rain. Ex. Inside a cave.|
|`rain_sin`|clear|rain|thunder|Cycles between 0 and 1 in a sine wave. Value means frequency.|
|`rain_cos`|clear|rain|thunder|Cycles between 0 and 1 in a cosine wave. Value means frequency.|

### Binary Variables

|Variable|0|1|Note|
|-|-|-|-|
|`text_x_present`|No text is present in slot 'x'.|At least 1 character of text is in the slot.|Will return 0 if specified on something that doesn't have text or if the slot index is higher than the number of text slots.|
|`inliquid`|Else|Entity is in liquid||
|`player_interacting`|Else|At least one player is interacting with this entity via a GUI.||
|`player_crafteditem`|Else|A player has just crafted an item in the GUI for this entity.||
|`player_cursor_hovered`|Else|The player has their cursor over this entity.||
|`random_flip`|A random number picked between either 0 or 1, binary instead of analog.|Updates every tick and is separate between serverside and clientside, so AVOID using this for parts animations of any kind.||
|`damage_totaled`|Else|Entity is completely out of health|
|`config_simplethrottle`|simpleThrottle is false|simpleThrottle is true|Read-only variable that reflects the setting in the MTS config menu.  ONLY check for this on clients: servers don't know MTS config menu settings and will crash if you use this.|
|`config_innerwindows`|innerWindows is false|innerWindows is true|Read-only variable that reflects the setting in the MTS config menu.  ONLY check for this on clients: servers don't know MTS config menu settings and will crash if you use this.|
|`radar_detected`|Else|A radar is tracking this vehicle.|
|`radar_X_detected`|Else|Radar X is tracking this vehicle.|This is for only the Xth radar tracking.  If X=2, and you have 1 radar tracking, it will be 0.  If you have 2+ radars tracking, it will be 1.|
|`blockname_NAME`|Else|1 when the specific block name is at this position.|
|`terrain_blockname_NAME`|Else|1 when the specific block name is below.  Essentially a combination of the position of terrain_distance, and the blockname logic of blockname_NAME  See both below.|
|`terrain_blockmaterial_NAME`|Else|1 when the specific block material is below.  Essentially a combination of the position of terrain_distance, and the blockmaterial logic of blockmaterial_NAME  See both below.|


### Analog Variables

|Variable|Value|Note|
|-|-|-|
|`light_sunlight`|Sunlight level / 15|Doesn't include block lights.|
|`light_total`|Total light level / 15|Sum of block and sun lights.|
|`tick`|Number of ticks that have elapsed in the world|Useful for things that need to spin or move at a constant rate.|
|`tick_sin`|sin(`tick`°)||
|`tick_cos`|cos(`tick`°)||
|`time`|Time of day|Same as /time set.|
|`terrain_distance`|Distance to the ground directly below this entity|Slab height is considered.|
|`posX`|The precise X coordinate on this entity||
|`posY`|The precise Y coordinate on this entity||
|`posZ`|The precise Z coordinate on this entity||
|`damage`|Damage accumulated on this entity||
|`damage_percent`|The percentage of damage accumulated on this entity with respect to its health.||
|`collision_X_damage`|Damage accumulated on the Xth collision group of this entity||
|`random`|A random decimal number picked between 0.0 and 1.0|Updates every tick and is separate between serverside and clientside, so AVOID using this for parts animations of any kind.||
|`radar_X_distance`|The distance between the entity this is on, and the Xth radar tracking this vehicle.|||
|`radar_X_direction`|The angle between the entity this is on, and the Xth radar tracking this vehicle.||
|`radar_aircraft_X_distance`|The distance between the entity this is on, and the X nearest aircraft|||
|`radar_aircraft_X_direction`|The angle between the entity this is on, and the X nearest aircraft|||
|`radar_aircraft_X_speed`|The speed of the X nearest aircraft|||
|`radar_aircraft_X_altitude`|The altitude (Y-value) of the X nearest aircraft|||
|`radar_aircraft_X_angle`|The angle between the entity this is on, and the X nearest aircraft, vertically|||
|`radar_ground_X_distance`|The distance between the entity this is on, and the X nearest ground vehicle|||
|`radar_ground_X_direction`|The angle between the entity this is on, and the X nearest ground vehicle|||
|`radar_ground_X_speed`|The speed of the X nearest ground vehicle|||
|`radar_ground_X_altitude`|The altitude (Y-value) of the X nearest ground vehicle|||
|`radar_ground_X_angle`|The angle between the entity this is on, and the X nearest ground vehicle, vertically|||

### Special Variables
* `XXX_YYY_ZZZ_cycle` – This variable cycles between 0 and 1 at the interval specified.  It is unique, in that it has different formatting than most.  The formatting consists of three different numbers: XXX, YYY, and ZZZ.  The first number, XXX, defines how many ticks the variable should be off from the start of the cycle.  The second number, YYY, defines how many ticks the variable should be on in the cycle after the XXX time.  The third number, ZZZ, defines how long the variable should be off before repeating.  As an example, a variable named 5_10_40_cycle would result in a variable that would be off for 5 ticks, then on for 10 ticks, then off for 40 ticks, for a total of a 55-tick cycle time.
* `blockmaterial_NAME` - Returns 1 if the material at this position matches the material specified.  Valid materials are:
> * `clay` `dirt` `glass` `grass` `gravel` `ice` `lava` `leaves` `metal` `sand` `snow` `stone` `water` `wood` `wool`


If the block isn't any of these materials, then it will be `normal`.

# Vehicle Variables
These variables are available only on vehicles.

### Binary Variables

|Variable|0|1|Note|
|-|-|-|-|
|`autopilot_present`*|Else|The vehicle has an autopilot or cruise control option||
|`autopilot_active`*|Else|Autopilot or cruise control is active||
|`door`|Else|Parking brake off AND vehicle unlocked||
|`engines_on`|Else|At least one engine is switched on.|Does not mean the engine is running, just that it is switched on.|
|`engines_starting`|Else|At least one engine has a starter engaged.||
|`engines_running`|No engine running|Any engine running||
|`flaps_moving`|Flaps at setpoint|Flaps moving to setpoint||
|`flaps_increasing`|Flaps at setpoint|Flaps less than and moving to setpoint||
|`flaps_decreasing`|Flaps at setpoint|Flaps greater than and moving to setpoint||
|`fueling`|Else|Vehicle being fueled||
|`gear_present`|Else|Vehicle has landing gear as defined by gearSequenceDuration being non-zero||
|`gear_setpoint`|Down|Up|Current command to the landing gear.|
|`gear_moving`|Landing gear stationary|Landing gear moving|Duration controlled by gearSequenceDuration.|
|`horn`|Horn key released|Horn key pressed||
|`locked`|Vehicle unlocked|Vehicle locked||
|`missile_incoming`|Else|Any missile tracking your vehicle|Useful for making a missile warning system|
|`p_brake`|Parking brake released|Parking brake applied|
|`reverser`|Normal thrust|Reverse thrust activated|
|`reverser_present`|No reverse thrust systems present on the vehicle|Either a propeller can be reversed, the vehicle has a jet engine, or it is a blimp.|

### Analog Variables

|Variable|Value|Note|
|-|-|-|
|`acceleration`|Change in velocity of the vehicle|
|`aileron`|Current aileron angle, between ±25 degrees|Positive when rolling clockwise.|
|`altitude`|How high this vehicle is, in blocks, above configured sea level. Can be negative|Default sea lvl is 63. Altitude can be negative if below sea level.|
|`autopilot`*|Current auto-pilot (or cruise control) setting for the vehicle|For aircraft, this is the altitude set for holding.  For all other vehicles, this is the speed set for cruise control.|
|`beacon_bearing_setpoint`|The bearing of the selected beacon, in degrees|
|`beacon_bearing_delta`|The delta between the aircraft’s bearing, and the beacon’s bearing, in degrees|
|`beacon_direction`|The angle to the selected beacon, in degrees|
|`beacon_distance`|The distance to the selected beacon, in blocks|
|`beacon_glideslope_setpoint`|The glideslope of the selected beacon|
|`beacon_glideslope_actual`|The glideslope of the vehicle, to the selected beacon|
|`beacon_glideslope_delta`|The difference between the selected beacon glideslope, and the vehicle’s actual glideslope|
|`brake`*|Current brake / Full brake||
|`electric_power`|Current level of electric power in the vehicle|Vehicles start with 12V, but can go up to 14V when running, or 0V when dead.|
|`electric_usage`|Current Electric usage, in V per second|
|`elevator`|Current elevator angle, between ±25 degrees|Positive when pitching up.|
|`flaps_actual`*|Actual flap angle, in degrees|
|`flaps_setpoint`*|Current command to the flaps, in degrees|
|`fuel`|Fuel currently in the vehicle / Total fuel capacity|
|`heading`|Yaw with a different format, between 1 and 360 degrees|Increases in the clockwise direction, like real-world headings. By default, 360 represents South to be in line with the Minecraft “0” heading you see in the F3 screen. To change to the real-world North = 360 system, set north360 to “true” in the config. Use this for text objects representing vehicle heading.|
|`input_aileron`*|Current aileron input, between ±25 degrees|Positive when rolling clockwise.|
|`input_elevator`*|Current rudder input, between ±25 degrees|Positive when pitching up.|
|`input_rudder`*|Current rudder input, between ±45 degrees|Positive when turning right.|
|`lift_reserve`|How much lift this vehicle has, unit-less|Stall occurrs at about -17 when no flaps are deployed, 0 indicates that the plane has no lift at all. In level flight this value will be positive as the plane is generating lift.|
|`mass`|The mass of the vehicle.  This includes all parts, cargo, players, etc.|
|`missile_#_direction`|Direction of an incoming missile relative to the direction the vehicle's heading, in degrees|0 is straight forward, and increases counter-clockwise. The number # is ordered by how close they are to the vehicle, increasing from close to far.|
|`missile_#_distance`|Distance to an incoming missile, in blocks|Using missile distance and direction together allow making a radar-style display that shows multiple missiles’ distance and direction relative to the vehicle|
|`pitch`|Current pitch of the vehicle, in degrees|0 when level and increases when pitching down.|
|`road_angle_front`|The angle between the vehicle, and the road it is on, for the front set of ground devices.|0 when not on a road.|
|`road_angle_rear`|The angle between the vehicle, and the road it is on, for the rear set of ground devices.|0 when not on a road.|
|`roll`|Current roll of the vehicle, in degrees|0 when level and increases when rolling clockwise.|
|`rudder`|Current rudder angle, between ±45 degrees|Positive when turning right.|
|`slip`|The amount of slip the vehicle is experiencing|Returns between -75 and 75 relative to which direction the vehicle is slipping from.|
|`slip_degrees`|The angle of slip the vehicle is experiencing in degrees.||
|`slip_understeer`|Similar to `slip`, but for understeer as the name implies.|Returns between 0.0 and 1.0 depending on how far the rudder is turned.|
|`speed`|Current forward axial speed of the vehicle, in blocks/second|Will return a positive value, even if the vehicle is going backwards.|
|`speed_scaled`|'speed' divided by the speed factor|This variable outputs speed that is scaled with the speed factor, useful for when you want consistency between different speed factors.|
|`velocity`|Current speed of the vehicle, in blocks/second, regardless of direction|Will always return a positive value|
|`velocity_scaled`|'velocity' divided by the speed factor|This variable outputs speed that is scaled with the speed factor, useful for when you want consistency between different speed factors.|
|`speed_factor`|Rather than outputting the current vehicle speed, this variable outputs the server's current _speedfactor_, useful for adjusting and rebalancing things via VMs, or whatever tickles your fancy!|Generally between 0.35 to 1.0. This is technically the Global Speedfactor multiplied by the Pack Speed Factor.|
|`throttle`*|Current throttle / Full throttle||
|`trim_aileron`|Current aileron trim, between ±10 degrees|Same direction as aileron.|
|`trim_elevator`|Current elevator trim, between ±10 degrees|Same direction as elevator.|
|`trim_rudder`|Current rudder trim, between ±10 degrees|Same direction as rudder.|
|`turn_coordinator`|Current change in roll and yaw, unit-less||
|`turn_indicator`|Current change in yaw||
|`pitch_indicator`|Current change in pitch||
|`vertical_speed`|Vertical speed of the vehicle|Can be positive or negative depending on vehicle movement on the Y axis.|
|`yaw`|Current yaw of the vehicle|0 when facing south, increases in the counter-clockwise direction.|
|`thrust`|Current thrust output of all engines on vehicle.|Best used for jet tuning. multiply by 0.4 to get kilonewtons.|
|`vertical_acceleration`|Centrifugal acceleration around pitch axis.|Unit is in M/Sec/Sec|
|`vertical_acceleration_scaled`|Centrifugal acceleration around pitch axis, using scaled speed.|Unit is in M/Sec/Sec|
|`lateral_acceleration`|Centrifugal acceleration around yaw axis.|Unit is in M/Sec/Sec|
|`lateral_acceleration_scaled`|Centrifugal acceleration around yaw axis, using scaled speed|Unit is in M/Sec/Sec|
|`load_factor`|Current amount of Gs being enacted on the vehicle|G as in 1x earth gravity|
|`load_factor_scaled`|Current amount of Gs being enacted on the vehicle, using scaled speed|G as in 1x earth gravity|

One may also use a vehicle-based light as a variable.  These are the lights that come on when the switches in the panel are pressed.  The possible variable names are:
* `navigation_light`
* `strobe_light`
* `taxi_light`
* `landing_light`
* `running_light`
* `headlight`
* `left_turn_signal`
* `right_turn_signal`

## Connection
Connection (hitch and hookup) variables follow a slightly different format, as the connection system allows for multiple connections per vehicle.  The specific format is in the form of `connection_groupIndex_connectionIndex_animation`, or you can use `connection_groupIndex_animation` if you don't care about the specific connection in a group (in which only the first, or active one, will be chosen).  This is parsed as follows:
* connection - Required, but does nothing outside telling the animation system this is a connection animation.
* groupIndex - The index of the connectionGroup to use in the list of [[connectionGroups|Pack Making JSON Connections]] defined in this vehicle's JSON.
* connectionIndex - The index of the connection inside the connectionGroup to use.
* animation - the animation requested for this connection, one of the following:
> * present – 1 if this entity has a connection group of this index present, 0 if not.  This does not take into account connection indexes.
> * connected – 1 if the connection is connected, 0 if not.
> * pitch – The pitch angle between this vehicle and the connected vehicle, or 0 if nothing is connected.
> * roll – The roll angle between this vehicle and the connected vehicle, or 0 if nothing is connected.
> * yaw – The yaw angle between this vehicle and the connected vehicle, or 0 if nothing is connected.
> * In addition to the above, there is also a `connection_requested` variable.  This variable represents the group index of the connection that will either be connected or disconnected (if it's already connected), next tick.  Setting this variable to a non-zero number will cause the corresponding group's connections to be requested for connecting.  After this operation, the variable will be set back to 0.

# Part Variables
These variables are used on parts.  The part to use them on must be specified as defined according to the [[Variable Hierarchy|Pack Making JSON Animations#Variable Hierarchy]].  Each variable is prefixed by the part type that uses it.  Parts may also use any vehicle variable.
## All Parts
### Binary Variables

|Variable|0|1|Note|
|-|-|-|-|
|`part_present`|Specified part empty|Specified part installed||
|`part_ismirrored`|Part not Mirrored|Part Mirrored|A part is mirrored if it is mounted on the -X axis of a vehicle. If the part's slot on the parent has `inverseMirroring` set to true, this value will be inverted.|
|`part_isonfront`|Part z position in JSON is <= 0|Part z position in JSON > 0||
|`part_isspare`|Part is not a Spare|Part is a Spare|A part is spare when the part slot it is in has the `isSpare` definition.|
|`part_onvehicle`|Else|Part is on a vehicle|This checks if the part is on a vehicle at all.  So it will be 1 if the part is on a part, but that part is on a vehicle.|
|`part_added_vehicle`|Else|Part was just added to a vehicle by a player.|
|`part_removed_vehicle`|Else|Part was just removed from a vehicle by a player.|
|`part_added_ground`|Else|Part was just set onto the ground by a player.|
|`part_removed_ground`|Else|Part was just removed from the ground by a player.|

## Engines
### Binary Variables

|Variable|0|1|Note|
|-|-|-|-|
|`engine_clutch_upshift`|Else|Engine shifting up|It stays at this value for the duration of clutchTime as specified in the engine.  If clutchTime is 0, then this variable will always return 0.|
|`engine_clutch_downshift`|Else|Engine shifting down|It stays at this value for the duration of clutchTime as specified in the engine.  If clutchTime is 0, then this variable will always return 0.|
|`engine_isautomatic`|Else|Engine shifts automatically|If the engine has an automatic gearbox rather than a standard one, this variable will return 1. Otherwise this variable will always return 0.|
|`engine_badshift`|Else|Engine attempted to shift in the wrong direction and was unsuccessful.|
|`engine_reversed`|Engine in forward gears|Engine in reverse gear|A more continent way to do animations for reversing things instead of clamped gear checks.|
|`engine_magneto`|Magneto off|Magneto on|For engines without their own magneto button, this will return 1 when the key is in the ON position.|
|`engine_starter`|Starter off|Starter on||
|`engine_starter_hand`|Else|Engine is crank-started by hand||
|`engine_running`|Engine off|Engine running and consuming fuel||
|`engine_powered`|Engine stationary|Engine spinning||
|`engine_shift_up`*|Else|Engine needs to try to up-shift this tick|Is set to 0 after the tick (and possible up-shift operation) completes.|
|`engine_shift_down`*|Else|Engine needs to try to down-shift this tick|Is set to 0 after the tick (and possible down-shift operation) completes.|
|`engine_shift_neutral`*|Else|Engine needs to try to shift into neutral this tick|Is set to 0 after the tick.|
|`engine_jumper_cable`|Else|Engine connected to another engine via a jumper cable||
|`engine_backfired`|Else|Engine has backfired this tick|Is set to 0 after the tick.|

### Analog Variables

|Variable|Value|Note|
|-|-|-|
|`engine_rotation`|Current engine rotation, in degrees|A constantly-increasing number that matches the engine RPM designed for things that need to rotate with the engine speed, such as fans and output shafts.|
|`engine_sin`|sin(`engine_rotation`°)|Useful for reciprocating parts that move back and forth. Can be suffexed with `_#` to shift the _input_ to the trig function.|
|`engine_cos`|cos(`engine_rotation`°)|Useful for reciprocating parts that move back and forth. Can be suffexed with `_#` to shift the _input_ to the trig function.|
|`engine_driveshaft_rotation`|engine_rotation x gearing x axleRatio|Useful for driveshafts and things that don't turn at the raw engine RPM.
|`engine_driveshaft_sin`|sin(`engine_driveshaft_rotation`°)|Useful for reciprocating parts that move back and forth. Can be suffexed with `_#` to shift the _input_ to the trig function.|
|`engine_driveshaft_cos`|cos(`engine_driveshaft_rotation`°)|Useful for reciprocating parts that move back and forth. Can be suffexed with `_#` to shift the _input_ to the trig function.|
|`engine_rpm`|Current RPM of the engine||
|`engine_rpm_max`|The max RPM of the engine||
|`engine_rpm_idle`|The RPM at which this engine idles at||
|`engine_rpm_start`|The RPM at which this engine starts up when its magnetos are on||
|`engine_rpm_stall`|The RPM at which this engine is running too slow and stalls out||
|`engine_rpm_revlimit`|The max rev limiter RPM of the engine|Reports -1 if engine does not have a rev limiter.|
|`engine_rpm_percent`|`engine_rpm` / `engine_rpm_max`|This value should be between 0 and 1.|
|`engine_rpm_percent_safe`|`engine_rpm` / `engine_rpm_safe`|Allows showing unsafe RPM percentages as those greater than 100%. This value should be roughly between 0 and 1.1.|
|`engine_rpm_percent_revlimit`|`engine_rpm` / `engine_rpm_revlimit`|If this engine does not have a rev limiter, it will report the value of `engine_rpm_percent_safe` instead.|
|`engine_fuel_consumption`|The amount of fuel this engine consumes, in millibuckets/tick||
|`engine_supercharger_fuel_consumption`|The amount of fuel this engine's supercharger consumes, in millibuckets/tick||
|`engine_supercharger_efficiency`|The efficiency of this engine's supercharger||
|`engine_fuel_flow`|The fuel flow to the engine, in buckets/minute||
|`engine_fuel_remaining`|The percentage of rocket fuel left in this rocket.  0 for non-rocket engines.||
|`engine_temp`|The engine temperature, in Celsius|30C /86F is the cold start temp, under which revving an engine fast will cause damage. 115.5C/240F is the overheat temp #1 at which point engine damage starts to occur and smoke starts forming. 121.1C/250F is the point at which larger smoke appears and engine damage becomes more rapid. At 132C/270F engines experiences critical failure and blow up.|
|`engine_temp_ambient`|The ambient temperature of the biome this engine currently resides in||
|`engine_pressure`|The current pressure, in PSI|For combustion engines, this is the oil pressure, with values before 40PSI causing damage. For steam engines, this is the boiler pressure.|
|`engine_gear`|The current gear of the engine|Valid only for engines that have gears (not aircraft).  Will be 0 if the vehicle is in neutral, and -1 if the vehicle is in reverse.|
|`engine_hours`|The number of hours accumulated on the engine||
|`engine_starter_power`|How much the engine's starter will increase the RPM every 4 ticks||
|`engine_jet_power_factor`|Current jetPowerFactor on this engine||
|`engine_bypass_ratio`|Current bypassRatio on this engine||
### Special Variables

* `engine_gearshift` - Is always 0 degrees when in neutral gear.  Is -5 degrees when in reverse for manuals, -15 for automatics.  For automatics, is +15 degrees when in forwards gear.  For manuals, increments 5 degrees for every gear.  e.g., gear 4 is 20 degrees.
* `engine_gearshift_hvertical` – Used to rotate the gearshift forwards and backwards for H-pattern shifters.  Ranges from -15 to 15 depending on the selected gear and number of gears in the transmission.  Is 0 degrees when in neutral gear.
* `engine_gearshift_hhorizontal` – Used to rotate the gearshift left and right for H-pattern shifters.  If an engine with only two gears (R, N, 1) is present, this will always be 0.  Otherwise, 5 degrees will be put between all columns, except when there's only 3 or 4 gears, in which case it will be 10.  So for a 5-speed this will range from -5 to 5, with a stop at 0 for gears 3 and 4.  Is 0 degrees when in neutral gear.
* `engine_piston_X_Y_Z_crank` – This variable divides the crankshaft rotation (`engine_rotation`) into Y sectors, and is '1' when the crank is in sector X (otherwise returns '0'). Z is the angle you want to offset this rotation. For example, `engine_piston_2_3_0_crank` will return `1` when the crank shaft is between 1/3 and 2/3 rotation. Replacing `_crank` with `_cam` will return this value for the camshaft (1/2 crankshaft rotation).

## Guns
### Binary Variables

|Variable|0|1|Note|
|-|-|-|-|
|`gun_inhand`|Else|Gun is a hand-held variant and is currently in the hands of a user|Useful for activating cameras that should only be available in hand-held mode.|
|`gun_controller_firstperson`|Else|The controller of the gun is the current client player, and they are in first-person.|This should never be used on something that can check for this variable on the server, as it checks for the client player.|
|`gun_inhand_equipped`|Else|Like gun_inhand, but this variable delays tick from the time the gun is put in the hand, and turns off a tick before the gun is removed.  Designed for sounds/particles that need to play during gun equipping/holstering.||
|`gun_inhand_sneaking`|Else|Like gun_inhand, but only active if the player holding the gun is sneaking.||
|`gun_inhand_aiming`|Else|Like gun_inhand, but only active if the player holding the gun is aiming the gun.||
|`gun_active`|Else|Gun is active (selected)|Guns without controllers cannot be active as there's nobody controlling them.|
|`gun_firing`|Else|Gun is trying to fire bullets|A gun will still be marked as firing even if there are no bullets to fire.|
|`gun_lockedon`|Else|Gun is currently locked-on to any entity|Only valid when this gun contains a bullet with lock-on functionality.|
|`gun_pitching`|Gun stationary|Gun changing pitch||
|`gun_yawing`|Gun stationary|Gun changing yaw||
|`gun_fired`|Else|Gun fires a bullet in this tick|Useful for triggering sounds when a bullet is fired.|
|`gun_muzzleflash`|Else|On when gun_fired is true, but only for 1/2 a tick.  Used mainly for rendering muzzle flashes.|
|`gun_cooldown`|Gun ready to fire|Gun cooling down||
|`gun_windup_complete`|Gun still winding up|Gun’s windup is complete|Does not mean the gun will fire, such as if it’s out of bullets.|
|`gun_reload`|Gun can be fired|Gun has just started reloading||
|`gun_reload_windup`|Else|Gun is performing the reload windup.||
|`gun_reload_main`|Else|Gun is performing the main reload.|If the gun is reloading multiple bullets in clipless form, this variable will be 0 for 1 tick while the gun switches from reloading one bullet to the next.  Useful for triggering the same animation for every bullet.|
|`gun_reload_winddown`|Else|Gun is performing the reload winddown.||
|`gun_ammo_x_loaded`|Else|The ammo number x is loaded into this gun.|This is a digital variable linked to gun_ammo_count, but usable animation blocks for movement since it's 0/1 state.|
|`gun_bullet_present`|Gun has not fired a bullet yet, or the bullet is no longer in the world|Gun has fired a bullet and it is in the world|This tracks only the most recent bullet.  So if you fire a second bullet after the first, but that second bullet de-spawns before the first, this variable will be 0, despite the first bullet still existing|

### Analog Variables

|Variable|Value|Note|
|-|-|-|
|`gun_pitch`|Current gun pitch, in degrees|
|`gun_yaw`|Current gun yaw, in degrees|
|`gun_windup_time`|Current gun windup time value|Goes from 0 to the gun’s set windup time as the gun winds up.|
|`gun_windup_rotation`|Rotational value for windup|Incremented by the current gun_windup_time every tick. For example, a gun with a windupTime of 20 will have this variable increment by 20 each tick when fully wound-up. Useful for animating the rotating barrel of wound-up guns.|
|`gun_ammo_count`|Current gun ammo count|Does NOT take ammo stored in crates in the vehicle that this gun could pull from into account. This is only the gun's internal ammo count.|
|`gun_ammo_count_reloading`|How much ammo is being loaded into the gun|Does NOT equal to `gun_ammo_count`, and is 0 when the gun is not reloading.|
|`gun_ammo_percent`|`gun_ammo_count` / Total ammo capacity||
|`gun_lockedon_x`|The x coordinate of where the gun is currently locked-on to.|
|`gun_lockedon_y`|The y coordinate of where the gun is currently locked-on to.|
|`gun_lockedon_z`|The z coordinate of where the gun is currently locked-on to.|
|`gun_lockedon_direction`|The horizontal angle of the locked on target, in degrees, relative to where the gun is pointed|
|`gun_lockedon_angle`|The vertical angle of the locked on target, in degrees, relative to where the gun is pointed|
|`gun_lockedon_leadpoint_direction`|The horizontal angle of the point to aim to to hit the locked on target, in degrees, relative to where the gun is pointed.|
|`gun_lockedon_leadpoint_angle`|The vertical angle of the point to aim to to hit the locked on target, in degrees, relative to where the gun is pointed.|
|`gun_lockedon_leadangle_x`|The angle, in degrees, in the global xz plane you need to lead to hit the target.|
|`gun_lockedon_leadangle_y`|The angle, in degrees, in the global y-axis you need to lead to hit the target.|
|`gun_lockedon_distance`|The straight-line distance between the gun and it's locked target.|
|`gun_bullet_x`|The x-position of the bullet just fired, in the gun's coordinate system.|
|`gun_active_muzzlegroup`|Current active muzzle group on this gun|Incremented as muzzle groups are cycled though. Will just stay at 1 for guns with only one muzzle group.|
|`gun_bullet_x`|The x-position of the bullet just fired, in the gun's coordinate system.|
|`gun_bullet_y`|The y-position of the bullet just fired, in the gun's coordinate system.|
|`gun_bullet_z`|The z-position of the bullet just fired, in the gun's coordinate system.|
|`gun_bullet_yaw`|The yaw difference between the gun's yaw and the bullet's yaw.|
|`gun_bullet_pitch`|The pitch difference between the gun's pitch and the bullet's pitch.|

### Text Variables

|Variable|Value|Note|
|-|-|-|
|`gun_lockedon_name`|The name of the entity the gun is currently locked-on to, or a blank string if the gun isn't locked-on to any entity.|


## Interactables
### Binary Variables

|Variable|0|1|Note|
|-|-|-|-|


### Analog Variables

|Variable|Value|Note|
|-|-|-|
|`interactable_count_stacks`|The amount of stacks in this interactable's inventory|If the interactable does not have an inventory, or is a tank, then 0 is returned.|
|`interactable_count_items`|The amount of stacks items in this interactable's inventory|If the interactable does not have an inventory, or is a tank, then 0 is returned.|
|`interactable_percent`|Slots occupied / Total inventory slots **OR** Fluid count / Tank capacity|Does not check how full the stacks are in the inventory, only if they are present. Therefore, a value of 1 is returned for an inventory that contains 7 stacks of dirt with only one dirt per stack.|
|`interactable_capacity`|The inventory units for this inventory||
|`interactable_furnace_fuel`|How long this interactable has left to keep burning, in ticks|Only for furnaces|
|`interactable_furnace_remaining`|How long this interactable's current item has until smelted, in ticks|Only for furnaces|

## Propellers
### Analog Variables

|Variable|Value|Note|
|-|-|-|
|`propeller_pitch_deg`|Current propeller pitch, in degrees|
|`propeller_pitch_in`|Current propeller pitch, in inches|
|`propeller_pitch_percent`|Current propeller pitch / Max pitch|Will return a negative value for negative pitch if reverse thrust is activated.|
|`propeller_rotation`|Current rotation of the propeller, in degrees|This takes the engine gearing into account so it may not match the engine RPM.|
|`propeller_rpm`|Current RPM of the propeller|This takes the engine gearing into account so it may not match the engine RPM.|

## Ground Devices
### Binary Variables

|Variable|0|1|Note|
|-|-|-|-|
|`ground_onground`|Ground device in the air|Ground device on the ground||
|`ground_isflat`|Ground device operational|Ground device is flat||
|`ground_striking`|Else|Ground device has just struck a block|More formally, this happens when the ground device changes RPM suddenly, like when an airplane lands and the wheels start turning. Only valid for ground devices flagged as isWheel.|
|`ground_skidding`|Else|Ground device is turning, but slips on the block below it|Used for skidding animations for burnouts.|
|`ground_slipping`|Else|Ground device is trying to steer the vehicle, but slips on the block below it|Used for slipping animations on turns.|
|`ground_blockname_XXXXX`|Else|Ground device is on the specified block.|Like blockname_XXXXX, but for the block the ground device is on.  See blockname for details.|
|`ground_blockmaterial_XXXXX`|Else|Ground device is on the specified material.|Like blockmaterial_XXXXX, but for the block the ground device is on.  See blockmaterial for details.|

### Analog Variables

|Variable|Value|Note|
|-|-|-|
|`ground_rotation`|Current rotation, in degrees|0 for non-wheels, negative for mirrored wheels.|
|`ground_position`|Current rotation, in degrees|Limited between 0 and 359, or 0 and -359 for mirrored wheels.|
|`ground_distance`|Current distance between this wheel and the ground.  Like `terrain_distance`, but this uses the ground device's local center rather than the vehicle it is on.|

## Seats
### Binary Variables

|Variable|0|1|Note|
|-|-|-|-|
|`seat_occupied`|Seat is empty|Seat has a rider||
|`seat_occupied_client`|Else|Seat is being ridden by the current client player|May NOT be used on servers, so don't put this in part-movement animations.  Rather, this may only go in animations inside [[rendering|Pack Making JSON Rendering]] sections.|

### Analog Variables

|Variable|Value|Note|
|-|-|-|
|`seat_rider_yaw`|Current yaw of the rider of this seat relative to the seat itself, in degrees|Allows things like cameras that aren’t tied to a gun, or moving spotlights.|
|`seat_rider_pitch`|Current pitch of the rider of this seat relative to the seat itself, in degrees|Allows things like cameras that aren’t tied to a gun, or moving spotlights.|

## Effectors
### Binary Variables

|Variable|0|1|Note|
|-|-|-|-|
|`effector_active`|Effector disabled|Effector active||
|`effector_operated`|Else|Effector did a thing this tick.  Can be removing snow, planting seeds, plowing dirt, etc.||
### Analog Variables

|Variable|Value|Note|
|-|-|-|
|`effector_drill_broken`|How many blocks this effector has broken|Only works on drills.|
|`effector_drill_max`|How many blocks this effector can break|Only works on drills.|
|`effector_drill_percentage`|effector_drill_broken / effector_drill_max|Only works on drills.|

# Block Variables
These variables are used on blocks like decor and poles.  Each variable is specific to a specific block type, as listed below.

## All Blocks
### Binary Variables

|Variable|0|1|Note|
|-|-|-|-|
|`redstone_active`|Unpowered|Decor receiving redstone signal||
### Analog Variables

|Variable|Value|Note|
|-|-|-|
|`redstone_level`|Redstone signal strength being provided to this decor|

## Decors
### Binary Variables

|Variable|0|1|Note|
|-|-|-|-|
|`clicked`|Else|Decor is clicked this tick||
|`activated`|Decor is clicked an odd number of times since it's placed|Think Vanilla levers.|

## Poles
### Binary Variables

|Variable|0|1|Note|
|-|-|-|-|
|`linked`|Signal is unconnected|Signal is linked with a signal controller|Only valid for traffic signals.|
|`slab_present_up`|Else|A top-slab block is above this block||
|`slab_present_down`|Else|A bottom-slab block is below this block|

The following variables are <axis>-based, and can have the following suffixes: up, down, north, south, east, west, northeast, northwest, southeast, southwest.

|Variable|0|1|Note|
|-|-|-|-|
|`neighbor_present_<axis>`|Else|Another pole block is present at this axis relative to the block||
|`matching_present_<axis>`|Else|The same type of pole block is present at this axis relative to the block||
|`solid_present_<axis>`|Else|A block with a solid face is present at this axis relative to the block|Note that the entire block may not be solid; this is only for the face.  Sideways stairs are one such block that may return 1 here sometimes depending on orientation.|

## Fuel Pumps
### Binary Variables

|Variable|0|1|Note|
|-|-|-|-|
|`fuelpump_active`|Pump idle|Pump connected to a vehicle||
|`fuelpump_free`|Pump charges a price for fuel|No prices set for pump||

### Analog Variables

|Variable|Value|Note|
|-|-|-|
|`fuelpump_stored`|Amount of fuel currently stored in the fuel pump, in mb||
|`fuelpump_dispensed`|Amount of fuel dispensed from the fuel pump, in mb||
|`fuelpump_purchased`|Amount of fuel currently purchased from this pump|Stays at this level until all the purchased fuel is used from the pump, resets to new purchases.  Much like gas pumps in real-life where they show the last transaction until a new one is started.|

### Text Variables

|Variable|Value|Note|
|-|-|-|
|`fuelpump_fluid`|The name of the fluid currently stored in the fuel pump, or a blank string if no fluid is in the pump.|

## Fluid Loaders/Unloaders
### Binary Variables

|Variable|0|1|Note|
|-|-|-|-|
|`tank_loading_active`|Not loading|Loading fluid into a tank||
|`tank_unloading_active`|Not unloading|Unloading fluids from a tank||
|`tank_buffer_active`|Nothing in the tank buffer|Liquid in the tank buffer|This is likely to be 0 if using as an unloader as liquid will be removed from the buffer immediately once unloaded.  If it's not, then the unloader isn't connected right.  For loaders, the buffer will be full if not loading.  If the buffer is empty on a loader, it means no liquid is going to it from connected sources.  So this works as a good status indicator for loader/unloader connections.  Hint hint...|


## Chargers
### Binary Variables

|Variable|0|1|Note|
|-|-|-|-|
|`charger_active`|Charger idle|Charger connected to a vehicle||
|`charger_free`|Charger charges a price for energy|No prices set for charger||

### Analog Variables

|Variable|Value|Note|
|-|-|-|
|`charger_dispensed`|Amount of energy dispensed from the charger, in mb (don't ask)||
|`charger_purchased`|Amount of energy currently purchased from this charger|Stays at this level until all the purchased energy is transferred from the charger, resets to new purchases.  Much like gas pumps in real-life where they show the last transaction until a new one is started.|
|`charger_vehicle_percentage`|Percentage full the battery of the connected vehicle is, up to 1 when completely full.|Is 0 when no vehicle is connected.|

# Radio variables
These variables are used on all radios.  Be them on vehicles or blocks.
### Binary Variables

|Variable|0|1|Note|
|-|-|-|-|
|`radio_active`|Radio idle|Radio playing audio||

### Analog Variables

|Variable|Value|Note|
|-|-|-|
|`radio_volume`|The volume of the radio|From 0 to 10. No, it does not go to 11.|
|`radio_preset`|The currently-selected preset|-1 if no preset is selected.|

# Bullet Variables
These variables are used on bullets.  Mainly for spawning hit particles.
### Binary Variables

|Variable|0|1|Note|
|-|-|-|-|
|`bullet_hit`|Bullet flying|Bullet hits something|This can be a block, entity, vehicle, etc.|
|`bullet_hit_block`|Else|Bullet hits a block|At this time the bullet will be considered to be at the location of the block, which puts it at the very bottom of it due to how block coordinates are structured.  Therefore, any particles spawned should have at LEAST a y-offset of 1, and likely more.|
|`bullet_hit_entity`|Else|Bullet hits an entity|This does not include vehicles, only mobs and players and other "soft" targets.|
|`bullet_hit_vehicle`|Else|Bullet hits a vehicle or a part on a vehicle||
|`bullet_hit_armor`|Else|Bullet hits an armor box on a vehicle||
|`bullet_hit_burst`|Else|Bullet has timed out and is performing its air-burst logic. |This is not the standard age timeout, rather, this is the JSON-defined parameter.|
|`bullet_hit_penetrated`|Else|Bullet has hit armor and completely penetrated.|Does not detect how much armor, just if it made it through.|
### Analog Variables

|Variable|Value|Note|
|-|-|-|
|`bullet_burntime`|The amount of burn time left on the bullet||

