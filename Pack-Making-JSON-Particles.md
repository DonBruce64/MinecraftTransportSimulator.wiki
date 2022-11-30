Particles are used to spawn particles.  No big surprise here.  Particles consist of a few different types, each with their own behavior.  However, if you wish to modify that behavior you may do so by specifying one of the optional parameters.  This allows for things like suspended smoke and color-changing effects.
# Required Parameters
* type – Which type of particle to use.  Can be one of the following:
> * `smoke` – The standard smoke particle.  Slowly floats up.
> * `flame` – The standard flame particle.  Slowly gets bigger and floats up a bit.  Slso will be rendered bright, even at night.
> * `drip` – The standard water/drip particle.  Falls down until it hits a block, then stops.
> * `bubble` – The standard bubble particle.  Slowly floats up in water.  De-spawns when in air.
> * `break` – Block breakage particles, spawned to match the texture of the block below the particle's spawning location.
> * `generic` – A generic particle.  Doesn't have any pre-defined movement except some of the default randomness in initial velocity and age all particles have.  Useful if you want to make particles that have specific movement that doesn't fix existing types.
* activeAnimations - A listing of [[animations|Pack Making JSON Animations]] for determining if this particle should spawn.  Particles will only spawn when they first become active, unless spawnEveryTick is set.

# Optional Parameters
* spawningAnimations– This is a list of [[animations|Pack Making JSON Animations]] that can be used to move the spawn position of this particle.
* spawnEveryTick - Forces this particle to spawn every tick it is active.  Useful for constant particle flows, like smoke.
* isBright - If true, this particle will ignore lighting and will render bright at all times.  Useful for muzzle flashes and sparks.
* quantity - How many of this particle to spawn at a time. Defaults to 1.
* duration - How long, in ticks, the particle should remain.  If not set, the age will be auto-calculated the same way it would be if spawned naturally in-game.
* transparency - A number between 0.0 and 1.0 describing how transparent the particle should be.  If this is not set (or has a value of 0), it is assumed to be 1.0.
* toTransparency - Like above, but tells the particle to gradually change from its initial transparency to this value.  If transparency is not set, this value is ignored.  If transparency is set, and this value is not set (or has a value of 0) then this defaults to 1.0.  Otherwise, it is used as-is.
* scale - "How big to spawn each particle.  A value of 1.0 will result in 1 pixel of the particle texture per 1 pixel in-game.  This is the default if this is not set.
* toScale - Like above, but tells the particle to gradually change from its initial scale to this value.  If scale is not set, this value is ignored.  If scale is set, and this value is not set (or has a value of 0) then this defaults to 1.0.  Otherwise, it is used as-is.
* texture - Normally particles use the standard particle texture that best fits their type.  However, you can specify a custom texture here for custom particles.  Format is packID:path/to/texture.
* textureList - This allows for a list of textures, rather than a single one.  The delay between each texture is governed by the textureDelay variable.
* textureDelay - The delay between each texture in the textureList.  This list will always have one fewer entry than the textureList, since there won't be any delay for the first texture.
* color - A [[Color Value|Pack Making JSON Colors]] representing the particle's color.  Defaults to white if not set, which essentially does no color modification.
* toColor - Like above, but tells the particle to gradually change from its initial color to this value.  Defaults to be the same as the initial color if not set.
* pos - The position where this particle should be spawned relative to the spawning object.  May be left out if the particle should spawn at the same position.
* initialVelocity - The initial velocity of the particle, where +Z is straight ahead relative to the thing that is producing it.  May be omitted to make a particle that doesn't spawn with any initial velocity except the velocity of the object spawning it.
* movementVelocity - The velocity to apply every tick to the particle.  This can be used to make smoke float up, oil drip down, etc.  If not set, the default particle velocity is used.
* terminalVelocity - The max velocity this particle can have in any axis.  Used to prevent particles from going to fast if they move a long way.  If not set, velocity will be assumed to be infinite.