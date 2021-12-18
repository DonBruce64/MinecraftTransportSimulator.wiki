# Below is a listing of all animation variables currently supported in MTS.  Note that binary variables (those with a state of either 0 or 1), may be prefixed with a `!` symbol to get the inverted state of them.  For example `!horn` would be 1 if the horn is off, and 0 if the horn is on.

# Global Variables
These variables work on anything you create.
* rain_strength

|0|1|2|
|-|-|-|
|clear|rain|thunder| – This variable is 0 normally, but will become 1 if raining, and 2 when thundering.  Note that this variable will return 0 if it's raining in the world, but no rain is falling at the position where this variable is checked.  Example: inside a cave.
* rain_sin – Like rain, but a sin variable that cycles between a value of 0 and 1 when raining at a frequency of 1 second.  If it's thundering, this frequency reduces to ½ second.
* rain_cos – Like rain_sin, except the cosine value.
* light_sunlight – The amount of sunlight at the position of this model.  0 is no sunlight, 1 is full sun.
* light_total – The amount of light at the position of this model.  This includes both sunlight and block-based light.  0 is no light, 1 is full light.
* tick – A running clock representing the number of ticks that have elapsed in the world. Useful for things that need to spin or move at a constant rate.
* tick_sin – Returns a value between -1 and 1 based on the sine of the current tick.
* tick_cos – Like tick_sin, except the cosine value.
* time – The current time in the world.  This is the same number as you'd get/set via commands.
* ground_distance – How far down the ground is from the object this variable is on.
* damage – How much damage this entity has accumulated.
* collision_X_damage – Like normal damage, but instead for the collision group where X is the group index.
* XXX_YYY_ZZZ_cycle – This variable cycles between 0 and 1 at the interval specified.  It is unique, in that it has different formatting than most.  The formatting consists of three different numbers: XXX, YYY, and ZZZ.  The first number, XXX, defines how many ticks the variable should be off from the start of the cycle.  The second number, YYY, defines how many ticks the variable should be on in the cycle after the XXX time.  The third number, ZZZ, defines how long the variable should be off before repeating.  As an example, a variable named 5_10_40_cycle would result in a variable that would be off for 5 ticks, then on for 10 ticks, then off for 40 ticks, for a total of a 55-tick cycle time.  Note that you may omit the XXX portion and MTS will assume it to be 0.

# Vehicle Variables
These variables are available only on vehicles.
* acceleration – The change in velocity of the vehicle.
* aileron – The current aileron angle, in degrees.
* altitude – How high this vehicle is, in blocks.  Affected by the config setting seaLvlOffset, which will reduce this value so 0 is at sea level.
* autopilot – The current auto-pilot (or cruise control) setting for the vehicle.  For aircraft, this is the altitude set for holding.  For all other vehicles, this is the speed set for cruise control.
* beacon_bearing_setpoint – The bearing of the selected beacon, in degrees.
* beacon_bearing_delta– The delta between the aircraft’s bearing, and the beacon’s bearing, in degrees.
* beacon_direction – The angle to the selected beacon, in degrees.
* beacon_glideslope_setpoint – The glideslope of the selected beacon.
* beacon_glideslope_actual – The glideslope of the vehicle, to the selected beacon.
* beacon_glideslope_delta – The difference between the selected beacon glideslope, and the vehicle’s actual glideslope.
* brake – The brake of the vehicle.  0 is no brake, 1 is full brake.
* door – This variable toggles states only if the vehicle's parking brake is on and the vehicle isn't locked.  If so, it has a value of 1.  Otherwise 0.
* electric_power – The current level of electric power in the vehicle. Vehicles start with 12V, but can go up to 14V when running, or 0V when dead.
* electric_usage – The usage of electricity, in V per second.
* elevator – The current elevator angle, in degrees.
* enginesOn – 1 if any engine has the switch in the ON position, 0 if none do.  This does not mean the engine is running, just it *could* be running.
* enginesRunning – 1 if any engine is currently running and providing power.  0 if none are.
* flaps_actual – The actual flap angle, in degrees.
* flaps_setpoint – The current flap setpoint, in degrees.
* flaps_moving – 1 if the flaps are moving to their set-point.  0 if the flaps are at their setpoint.
* fuel – The fuel currently in the vehicle. 0 is no fuel, 1 is fully-fueled.
* fueling – 1 if the vehicle is being fueled by a fuel pump, 0 otherwise.
* gear_setpoint – The current command to the landing gear.  0 is down, 1 is up.
* gear_moving – 1 if the gear is moving from up to down.  0 if it's stationary (in either the up or down position).
* heading – Similar to yaw, but formatted to be a value between 1 and 360, increasing in the clockwise direction, like real-world headings. Use this for text objects representing vehicle heading. Note that by default, 360 represents South to be in line with the Minecraft “0” heading you see in the F3 screen. To change to the real-world North = 360 system, set north360 to “true” in the config.
* horn – The horn status.  0 is off, 1 is on.
* lift_reserve – How much lift this vehicle has.  A unit-less number with stall occurring at a value of about -17 when no flaps are deployed.  A value of 0 indicates that the plane has no lift either positive or negative.  This is not the same as a stall.  In level flight this value will be positive as the plane is generating lift.
* locked – The locked (key) status.  0 if un-locked, 1 if locked.
* missile_incoming – Returns 1 if a missile is tracking your vehicle, or 0 otherwise. Useful for making a missile warning system
* missile_#_direction – Returns the direction of an incoming missile relative to the direction the vehicle is pointing, in degrees. 0 is straight forward, and it increases counter-clockwise. The number allows displaying the direction to multiple missiles. The numbers are ordered by how close they are to the vehicle. missile_1 is the closest missile, missile_2 is the next closest, etc.
* missile_#_distance – Like above, but for distance to the missile, in blocks. Using missile distance and direction together allow making a radar-style display that shows multiple missiles’ distance and direction relative to the vehicle.
* p_brake – The status of the parking brake.  0 is off, 1 is on.
* pitch – The pitch of the vehicle, in degrees.
* roll – The roll of the vehicle, in degrees.
* reverser – 0 normally, and 1 when reverse thrust is activated.
* rudder – The current rudder angle, between ±45 degrees.  Invert for steering wheels.
* slip – The amount of slip the aircraft is experiencing.  A unit-less value that normally bounces between the limits of -1 and 1.
* speed – The speed of the vehicle, in blocks/second.  Will return a positive value, even if the vehicle is going backwards.
* throttle – The throttle of the vehicle.  0 is no throttle, 1 is full throttle.
* trim_aileron – The current aileron trim, in degrees.
* trim_elevator – The current elevator trim, in degrees.
* trim_rudder – The current rudder trim, in degrees.
* turn_coordinator – The current change in roll and yaw.  Unit-less.
* turn_indicator – Like the above, but in this case it's only the current change in yaw.
* vertical_speed – The vertical speed of the vehicle.  Either positive or negative depending on vehicle motionY.
* yaw – The yaw of the vehicle, in degrees.

One may also use a vehicle-based light as a variable.  These are the lights that come on when the switches in the panel are pressed.  The possible variable names are:
* navigation_light
* strobe_light
* taxi_light
* landing_light
* running_light
* headlight
* left_turn_signal
* right_turn_signal

## Connection
Connection (hitch and hookup) variables follow a slightly different format, as the connection system allows for multiple connections per vehicle.  The specific format is in the form of `connection_groupIndex_connectionIndex_animation`.  This is parsed as follows:
* connection - Required, but does nothing outside telling the animation system this is a connection animation.
* groupIndex - The index of the connectionGroup to use in the list of [[connectionGroups|Pack Making JSON Connections]] defined in this vehicle's JSON.
* connectionIndex - The index of the connection inside the connectionGroup to use.
* animation - the animation requested for this connection, one of the following:
> * connected – 1 if the connection is connected, 0 if not.
> * pitch – The pitch angle between this vehicle and the connected vehicle, or 0 if nothing is connected.
> * roll – The roll angle between this vehicle and the connected vehicle, or 0 if nothing is connected.
> * yaw – The yaw angle between this vehicle and the connected vehicle, or 0 if nothing is connected.
In addition to the above, there is also a `connection_requested` variable.  This variable represents the index of the connection that will either be connected or disconnected (if it's already connected), next tick.  Setting this variable to a non-zero number will cause the corresponding connection to be requested for connecting.  After this operation, the variable will be set back to 0.

# Part Variables
These variables are used on parts.  The part to use them on must be specified as defined according to the [[Variable Hierarchy|Pack Making JSON Animations#Variable Hierarchy]].  Each variable is prefixed by the part type that uses it.  Parts may also use any vehicle variable.
## All Parts
* part_present – 1 if the part specified is present, 0 if not.

## Engines
* engine_rotation – The current engine rotation, in degrees.  This is a constantly-increasing number that matches the engine RPM designed for things that need to rotate with the engine speed, such as fans and output shafts.
* engine_sin - Returns a value between -1 and 1 based on the sine of the current engine  angle.  Useful for reciprocating parts that move back and forth.
* engine_cos – Like engine_sin, except the cosine value.
* engine_driveshaft_rotation – Like engine_rotation, but in this case it takes gearing into account, should the engine have gears, and the axleRatio of cars if the engine is on a car.  Useful for driveshafts and things that don't turn at the raw engine RPM.
* engine_driveshaft_sin – Returns a value between -1 and 1 based on the sine of the current driveshaft angle.  Useful for reciprocating parts that move back and forth.
* engine_driveshaft_cos – Like driveshaft_sin, except the cosine value.
* engine_rpm – The current RPM of the engine.
* engine_rpm_max – The max RPM of the engine.
* engine_rpm_safe – The max safe RPM of the engine.
* engine_rpm_percent – The current RPM divided by the max RPM of the engine. This value should be between 0 and 1.
* engine_rpm_percent_safe – Like above, but divided by the max safe RPM of the engine. This allows showing unsafe RPM percentages as those greater than 100%. This value should be roughly between 0 and 1.1.
* engine_fuel_flow – The fuel flow to the engine, in buckets/minute.
* engine_temp – The engine temperature, in Celsius.  30C /86F is the cold start temp, under which revving an engine fast will cause damage.  115.5C/240F is the overheat temp #1 at which point engine damage starts to occur and smoke starts forming.  121.1C/250F is the point at which larger smoke appears and engine damage becomes more rapid. At 132C/270F engines experiences critical failure and blow up.
* engine_pressure – The current pressure, in PSI of the engine.  For combustion engines, this is the oil pressure, with values before 40PSI causing damage.  For steam engines, this is the boiler pressure.
* engine_gear – The current gear of the engine.  Valid only for engines that have gears (not aircraft).  Will be 0 if the vehicle is in neutral, and -1 if the vehicle is in reverse.
* engine_gearshift – Is always 0 degrees when in neutral gear.  Is -5 degrees when in reverse for manuals, -15 for automatics.  For automatics, is +15 degrees when in forwards gear.  For manuals, increments 5 degrees for every gear.  e.g., gear 4 is 20 degrees.
* engine_gearshift_hvertical – Used to rotate the gearshift forwards and backwards for H-pattern shifters.  Ranges from -15 to 15 depending on the selected gear and number of gears in the transmission.  Is 0 degrees when in neutral gear.
* engine_gearshift_hhorizontal – Used to rotate the gearshift left and right for H-pattern shifters.  If an engine with only two gears (R, N, 1) is present, this will always be 0.  Otherwise, 5 degrees will be put between all columns, except when there's only 3 or 4 gears, in which case it will be 10.  So for a 5-speed this will range from -5 to 5, with a stop at 0 for gears 3 and 4.  Is 0 degrees when in neutral gear.
* engine_clutch_upshift – This variable is normally 0, but goes to 1 whenever the engine is shifted up.  It stays at this value for the duration of clutchTime as specified in the engine.  If clutchTime is 0, then this variable will always return 0.
* engine_clutch_downshift – Like engine_clutch_upshift, but for downshifting.
* engine_reversed – 1 if the engine is in a reverse gear, 0 if not.  Basically, a more continent way to do animations for reversing things instead of clamped gear checks.
* engine_magneto – Current magneto state.  0 if off 1 if on.  For engines without their own magneto button, this will return 1 when the key is in the ON position.
* engine_starter – Current starter state.  0 if off 1 if on.
* engine_starter_hand – Like above, but for the hand-cranked starter only.
* engine_shift_up – 1 if the engine needs to try to up-shift this tick.  Is set to 0 after the tick (and possible up-shift operation) completes.
* engine_shift_down – 1 if the engine needs to try to down-shift this tick.  Is set to 0 after the tick (and possible down-shift operation) completes.
* engine_shift_neutral – 1 if the engine needs to try to shift into neutral this tick.  Is set to 0 after the tick.
* engine_running – 1 if the engine is running, 0 if it is not.
* engine_jumper_cable – 1 if the engine is connected to another engine via a jumper cable.  0 if it's not.
* engine_hours – The number of hours accumulated on the engine.
* engine_oilleak – 1 if the engine has an oil leak, 0 if not.
* engine_fuelleak – 1 if the engine has a fuel leak, 0 if not.
* engine_piston_#_%_cam – This variable becomes 1 based on the total number of engine pistons (%), relative to the specified piston number (#).  It does this only for 1 cam cycle, with each cam cycle being the "section" the piston takes relative to the engine's speed.  For example: `engine_piston_1_2` tells MTS this is piston 1 of a two-piston engine, and that for each revolution of the engine, the particle can spawn in half of it.

## Guns
* gun_inhand – 1 if the gun is a hand-held variant and is currently in the hands of a user.  Useful for activating cameras that should only be available in hand-held mode.
* gun_active – 1 if the gun is active (selected), 0 it it's not.  Note that guns without controllers cannot be active as there's nobody controlling them.
* gun_firing – 1 if the gun is firing bullets, 0 it it's not.  Note that a gun will still be marked as firing even if there are no bullets to fire, as it's trying to fire bullets. 
* gun_fired – 1 on the tick the gun fires a bullet, 0 otherwise.  Useful for triggering sounds when a bullet is fired.
* gun_lockedon – 1 if the gun is currently locked-on to any entity.  Only valid when this gun contains a bullet with lock-on functionality.
* gun_pitch – Current gun pitch, in degrees.
* gun_yaw – Current gun yaw, in degrees.
* gun_pitching – 1 if the gun is changing pitch, 0 if it's not.
* gun_yawing – 1 if the gun is changing yaw, 0 if it's not.
* gun_cooldown – Current gun cooldown value.  A value of 1 indicates the gun has just fired a shot, a value of 0 indicates it could fire a shot this tick.
* gun_windup_time – Current gun windup time value.  This goes from 0 to the gun’s set windup time as the gun winds up.
* gun_windup_rotation – Rotational value for windup.  This value is incremented by the current gun_windup_time every tick.  For example, a gun with a windupTime of 20 will have this variable increment by 20 each tick when fully wound-up.  Useful for animating the rotating barrel of wound-up guns.
* gun_windup_complete – 1 if the gun’s windup is complete, 0 if not.  Note that this does not mean the gun will fire, such as if it’s out of bullets.
* gun_reload – Current gun reload value.  A value of 1 indicates the gun has just started reloading, a value of 0 indicates it is not doing any reloading and can be fired.
* gun_ammo_count – Current gun ammo count.  Note that this does NOT take ammo stored in crates in the vehicle that this gun could pull from into account.  This is only the gun's internal ammo count.
* gun_ammo_percent – Like above, but instead a value from 0-1 representing the current ammo versus the capacity.
* gun_active_muzzlegroup – Current active muzzle group on this gun.  This is incremented as muzzle groups are cycled though.  Will just stay at 1 for guns with only one muzzle group.


## Interactables
* interactable_count – The count of items in this interactable's inventory.  If the interactable does not have an inventory, or is a tank, then 0 is returned.
* interactable_percent – The percentage of slots occupied in this interactable's inventory, or the percentage the tank is full.  Note that this does not check how full the stacks are in the inventory, only if they are present.  Therefore, a value of 1 is returned for an inventory that contains 7 stacks of dirt with only one dirt per stack.
* interactable_capacity – The inventory units for this inventory.
Propellers:
* propeller_pitch_deg – Current propeller pitch, in degrees.
* propeller_pitch_in – Current propeller pitch, in inches.
* propeller_pitch_percent – Current propeller pitch.  Ranges from 0 to no pitch to 1 for max pitch.  Will return a negative value for negative pitch if reverse thrust is activated.
* propeller_rotation – The current rotation of the propeller, in degrees.  This takes the engine gearing into account so it may not match the engine RPM.

## Ground Devices
* ground_rotation – Current rotation, in degrees.  0 for not-wheels.
* ground_position – Like ground_rotation, but limited between 0 and 359.
* ground_onground – 1 if the ground device is on the ground, 0 if in the air.
* ground_inliquid – 1 if the ground device is in liquid, 0 if not.
* ground_isflat – 1 if the ground device is flat, 0 if not.
* ground_striking – 1 if the ground device has just struck a block.  More formally, this happens when the ground device changes RPM suddenly, like when an airplane lands and the wheels start turning.  Only valid for ground devices flagged as isWheel.
* ground_skidding – 1 if the ground device is turning, but slipping on the block below it.  Used for skidding animations for burnouts.
* ground_slipping – 1 if the ground device is trying to turn the vehicle, but slipping on the block below it.  Used for slipping animations on turns.

## Seats
* seat_occupied – 1 if the seat has a rider, 0 if it doesn’t.
* seat_occupied_client – 1 if the seat is being ridden by the current client player.  May NOT be used on servers, so don't put this in part-movement animations.  Rather, this may only go in animations inside [[rendering|Pack Making JSON Rendering]] sections.
* seat_rider_yaw – Current yaw of the rider of this seat relative to the vehicle, in degrees. This allows things like cameras that aren’t tied to a gun, or moving spotlights.
* seat_rider_pitch – Like above, but for pitch.

## Effectors
* effector_active – 1 if the effector is active, 0 if not.
* effector_drill_broken – How many blocks this effector has broken, if it is a drill.
* effector_drill_max – How many blocks this effector can break, if it is a drill.
* effector_drill_percentage – A percentage of how many blocks the effector has broken, as a drill, compared to the max number of blocks it can break.


# Block Variables
These variables are used on blocks like decor and poles.  Each variable is specific to a specific block type, as listed below.

## All Blocks
* redstone_active – 1 if any redstone is being provided to this decor, 0 if none is.
* redstone_level – The actual redstone signal strength being provided to this decor.

## Decors
* clicked – 1 if this decor was clicked this tick.  Otherwise 0.
* activated – 1 if this decor was clicked.  Stays 1 until the decor is clicked again.  Think Vanilla levers.

## Poles
* linked – Only valid for traffic signals.  1 if the signal is linked with a signal controller, 0 otherwise.
* slab_present_up – 1 if a top-slab block is above this block, 0 otherwise.
* slab_present_down – 1 if a bottom-slab block is below this block, 0 otherwise.

The following variables are <axis>-based, and can have the following suffixes: up, down, north, south, east, west, northeast, northwest, southeast, southwest.
* neighbor_present_<axis> – 1 if another pole block is present at this axis relative to the block.
* matching_present_<axis> – 1 if the same type of pole block is present at this axis relative to the block.
* solid_present_<axis> – 1 if a block with a solid face is present at this axis relative to the block.  Note that the entire block may not be solid; this is only for the face.  Sideways stairs are one such block that may return 1 here sometimes depending on orientation.

## Fuel Pumps
* fuelpump_active – 1 if pump is connected to a vehicle, 0 if not.
* fuelpump_stored – The current amount of fuel stored in the fuel pump, in mb.
* fuelpump_dispensed – The amount of fuel dispensed from the fuel pump, in mb.
* fuelpump_free– Returns 1 if this fuel pump is free (has no prices set).  0 otherwise.
* fuelpump_purchased – Returns the current amount of fuel purchased from this pump.  Note that this goes down as the pump fills up with fuel, to eventually be 0 when the pump has pulled-in all the purchased fuel.

# Radio variables
These variables are used on all radios.  Be them on vehicles or blocks.
* radio_active – 1 if radio is playing, 0 if not.
* radio_volume – The volume of the radio, from 0 to 10.  No, it does not go to 11.
* radio_preset – The currently-selected preset.  Or -1 if no preset is selected.

# Bullet Variables
These variables are used on bullets.  Mainly for spawning hit particles.
* bullet_hit – 1 when the bullet hits something.  This can be a block, entity, vehicle, etc.
* bullet_burntime – The amount of burn time left on the bullet.
* bullet_hit_block – 1 when the bullet hits a block.  Note that at this time the bullet will be considered to be at the location of the block, which puts it at the very bottom of it due to how block coordinates are structured.  Therefore, any particles spawned should have at LEAST a y-offset of 1, and likely more.
* bullet_hit_entity – 1 when a bullet hits an entity.  This does not include vehicles, only mobs and players and other "soft" targets.
* bullet_hit_part – 1 when a bullet hits a part on a vehicle.  This can be an engine, tire, wheel, etc.
* bullet_hit_armor – 1 when a bullet hits an armor box on a vehicle.
* bullet_hit_burst – 1 when a has timed out and is performing its air-burst logic. 
 This is not the standard age timeout, rather, this is the JSON-defined parameter.