Particles are used to spawn particles.  No big surprise here.  Particles consist of a few different types, each with their own behavior.  However, if you wish to modify that behavior you may do so by specifying one of the optional parameters.  This allows for things like suspended smoke and color-changing effects.
# Required Parameters
* type – Which type of particle to use.  Can be one of the following:
> * `smoke` – The standard smoke particle.  Slowly floats up.
> * `flame` – The standard flame particle.  Slowly gets bigger and floats up a bit.  Also will be rendered bright, even at night.
> * `bubble` – The standard bubble particle.  Slowly floats up in water.  De-spawns when in air.
> * `break` – Block breakage particles, spawned to match the texture of the block below the particle's spawning location.
> * `generic` – A generic particle.  Doesn't have any pre-defined movement except some of the default randomness in initial velocity and age all particles have.  Useful if you want to make particles that have specific movement that doesn't fix existing types.
* activeAnimations - A listing of [[conditions|Pack Making JSON Conditions]] for determining if this particle should spawn.  Particles will only spawn when they first become active, unless spawnEveryTick is set.

# Optional Parameters
* spawnEveryTick - Forces this particle to spawn every tick it is active.  Useful for constant particle flows, like smoke.
* isBright - If true, this particle will ignore lighting and will render bright at all times.  Useful for muzzle flashes and sparks.
* axisAligned - Normally, particles align themselves to face the player.  Set this to true if you want them to not do this and just be aligned as spawned.
* ignoreSpawningObjectRotation - Normally, particles will spawn with their pos relative to the object spawning them.  Setting this true ignore this, allowing for particles that will always spawn at the same position, no matter the rotation of the object they are on.
* randomTexture - Normally, textureList starts with the first texture.  Setting this true starts from a random spot.  If textureDelays is null, then it'll just pick a random texture and stick with it.  Otherwise, it will cycle as normal.
* quantity - How many of this particle to spawn at a time. Defaults to 1.
* duration - How long, in ticks, the particle should remain.  If not set, the age will be auto-calculated the same way it would be if spawned naturally in-game.
* movementDuration - If set, the particle will linearly change its speed from the intialVelocity, to 0, after this many ticks.  If the particle is still present after this, it will not move.  If the particle's duration is less than this value, then the particle will only slow down according to the linear interpolation and will never stop.  Note that movementVelocity and terminalVelocity is still applied if applicable, so the velocity may not follow this exact value if those are present.
* transparency - A number between 0.0 and 1.0 describing how transparent the particle should be.  If this is not set (or has a value of 0), it is assumed to be 1.0.
* toTransparency - Like above, but tells the particle to gradually change from its initial transparency to this value.  If transparency is not set, this value is ignored.  If transparency is set, and this value is not set (or has a value of 0) then this defaults to 1.0.  Otherwise, it is used as-is.
* scale - "How big to spawn each particle.  A value of 1.0 will result in 1 pixel of the particle texture per 1 pixel in-game.  This is the default if this is not set.
* toScale - Like above, but tells the particle to gradually change from its initial scale to this value.  If scale is not set, this value is ignored.  If scale is set, and this value is not set (or has a value of 0) then this defaults to 1.0.  Otherwise, it is used as-is.
* spreadFactorHorizontal - How much off-zero the particle will be when spawned, in the plane perpendicular to the initial velocity.  (e.g, if the initial velocity is up, then the XZ plane, if forwards, then the plane perpendicular to that direction).  Higher values have higher spread.  This is per-particle, so if quantity is 10 they will all have different spread.  A value of 0 will give the particle a default spread akin to Vanilla smoke particles, so if you don't want any spread whatsoever you will need to set it to a very small value like 0.0001.
* spreadFactorVertical - Like spreadFactorHorizontal, just in the direction of the particle's initial velocity.
* texture - Normally particles use built-in textures.  However, one can specify a texture sheet to use if they wish.  Format is packID:path/to/texture.
* textureList - If you want your particle to have multiple textures, you can specify the texture PNG files to use here.  The delay between each texture segment is goverend by the textureDelay variable, if it is set.  If you delay past the last texture, the cycle repeats.
* textureDelay - A list of delays between cycling to the next texture.  If the end of this list is reached, the delay sequence will repeat from the start of the list.
* color - A [[Color Value|Pack Making JSON Colors]] representing the particle's color.  Defaults to white if not set, which essentially does no color modification.
* toColor - Like above, but tells the particle to gradually change from its initial color to this value.  Defaults to be the same as the initial color if not set.
* pos - The position where this particle should be spawned relative to the spawning object.  May be left out if the particle should spawn at the same position.
* rot - The rotation to rotate this particle to.  Has no effect if axisAligned is false, as particles normally rotate to face the player.
* initialVelocity - The initial velocity of the particle, where +Z is straight ahead relative to the thing that is producing it.  May be omitted to make a particle that doesn't spawn with any initial velocity except the velocity of the object spawning it.
* movementVelocity - The velocity to apply every tick to the particle.  This can be used to make smoke float up, oil drip down, etc.  If not set, the default particle velocity is used.
* terminalVelocity - The max velocity this particle can have in any axis.  Used to prevent particles from going to fast if they move a long way.  If not set, velocity will be assumed to be infinite.
* subParticles - A list of subParticle objects.  Each object consists of the following parameters:
> * time - How many ticks after this particle has been active, should the subParticle be spawned.
> * particle - The particle to spawn.  This is the same format as particles, and can include other subParticles itself.