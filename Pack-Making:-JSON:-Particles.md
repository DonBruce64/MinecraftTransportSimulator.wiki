Particles are used to spawn particles.  No big surprise here.  Each particle object consists of the following parameters:
* type: A string describing which type of particle to use. Currently this can be `smoke` or `flame`.
* scale: How big to spawn each particle. A value of 1.0 will result in 1 pixel of the particle texture per 1 pixel in-game.
* toScale: Like above, but tells the particle to gradually change from its initial scale to this value. Defaults to 0.0, so it will shrink to nothing if this is not set. Not valid for engines.
* pos: The position where this particle should be spawned relative to the vehicle or bullet.
* velocityVector: The velocity of the particle, where +Z is straight ahead relative to the vehicle, gun, or bullet that is producing it.
* quantity: Integer representing how many of this particle to spawn at a time. Defaults to 1.

The following only affects `smoke` type particles:
* color: A string in hexadecimal format representing the particle’s color.
* toColor: Like above, but tells the particle to gradually change from its initial color to this value. Defaults to be the same as the initial color. Not valid for engines.
* transparency: A number between 0.0 and 1.0 describing how transparent the particle should be
* toTransparency: Like above, but tells the particle to gradually change from its initial transparency to this value. Defaults to 0.0, so it will fade to nothing if not set. Not valid for engines.
* duration: How long, in ticks, the smoke particle should remain. Normally this is around 13, but it can be longer for things like aerobatic smoke trails. Not valid for engines.