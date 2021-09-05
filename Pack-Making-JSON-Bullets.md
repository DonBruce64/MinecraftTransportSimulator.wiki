Bullets are a bit of an odd case, as they're neither a particle, nor a part.  Rather, they're special client-side entities that fly around and hit things.  As such, they're in their own special section.

Bullets are pretty simple.  They only have a few parameters that define their basic properties, as the good chunk of the complex work of actually firing the bullet is done by the [[gun|Pack Making JSON Parts#Guns]].  As to damage dealt, that is dependent on the speed and size of the bullet, and cannot be directly configured in the JSON (though some bullet types will do more damage than others).  As such, you'll likely be making bullets and guns in tandem.  Or you could just use some ready-made ammunition, though it seems like every gun takes a super-special round, so that's less likely than one might think.  All bullet-specific parameters are contained in the `bullet` sub-section:

# Inherited JSON
Bullets inherit the following core JSON sections:
* [[general|Pack Making JSON General]]
* [[definitions|Pack Making JSON Definitions]]
* [[rendering|Pack Making JSON Rendering]]

# Bullet
* types – A list of types describing the bullet.  This defines how it inflicts damage on whatever it hits.  For a normal bullet, you can leave this list empty, but it must be includes to load your bullet into the game! Valid types are:
> * explosive – This bullet doesn't inflict damage directly, rather it explodes on impact, damaging nearby entities and blocks.  Bigger diameters result in bigger explosions.
> * incendiary – Deals normal damage, but also sets entities and blocks on fire.  If this and `explosive` are both used, the explosion will light blocks on fire within its explosion radius.  Highly recommended for jungle warfare.
> * armor_piercing – Deals normal damage, but ignores armor values.  Great for dealing with players in those pesky super-suits mods seem to love nowadays.
> * water – Not really a bullet as it doesn't cause damage, but will extinguish block fires or entities on fire.  Useful for combating those pesky flammenwerfers....
* quantity – How many bullets are in the bullet item crafted at the bullet bench. Because nobody wants to have to craft 500 bullets one by one...
* diameter – The diameter of the bullet.  This determines what guns can fire it, as well as the damage it inflicts.
* caseLength – The case length of the bullet.  This determines what guns can fire it, but does not affect damage.  Units are in mm.
* blastStrength – Only affects explosive bullets.  The damage dealt and size of the blast radius are normally determined by the diameter of the bullet, but you can override that by setting this value. A value of 1 is about equivalent to a single block of TNT. Useful if you want a little more oomph in your explosions, or if you want to tone them down.
* armorPenetration – How much armor this bullet can penetrate.  This allows the bullet to pass through any [[collision boxes|Pack Making JSON CollisionGroups]] with armorThickness set less than this value.  Note that as the bullet slows down, this value will decrease, so a bullet with 100 penetration may not pass through a collision box with 90 armor if it slows down enough prior to contact.
* proximityFuze – Causes the bullet to detonate when it is this many blocks away from either a block, or its target (if it's a guided bullet).  This allows things like missiles and artillery rounds that blow up in the air right above the target or the ground, ensuring that the target receives some of the blast rather than it all going into the ground.
* airBurstDelay – Causes the bullet to explode or despawn after this many ticks. This is a “dumber” cousin of the proximityFuze, but may be useful for anti-aircraft rounds that explode in mid-air.
* slowdownSpeed – How much velocity, each tick, should be deducted from the bullet's velocity.
* burnTime – How long, in ticks, the bullet should keep its initial velocity. This simulates a rocket motor that is present in rockets and missiles. The bullet will not be affected by gravity or slow down until this amount of time has elapsed.
* accelerationTime – How long, in ticks, the bullet should take to accelerate from its initial velocity to its maxVelocity (if maxVelocity is used). Note that if this is greater than burnTime, it will not continue to accelerate once burnTime has expired.
* maxVelocity – The maximum velocity of this bullet, in m/s. If this and accelerationTime are used, the bullet will be spawned with the gun’s muzzleVelocity + the vehicle’s motion, then it will accelerate at a constant rate and reach maxVelocity when the accelerationTime is about to expire.
* turnFactor – If set (any value greater than 0), the bullet will have guided behavior like a missile, and turnFactor will affect how quickly it can turn. When fired, the bullet will try to find an entity or block that the player is looking at, up to 2000 blocks away. While in the air, it will constantly try to turn and fly toward the target it was given at the time of firing. A good baseline turnFactor is 1.0. Higher values will cause the bullet to turn more quickly, while values between 0 and 1 will turn more slowly.
* angleOfAttack – If used, this defines the size of the vertical angle (in degrees), from which a guided bullet will try to approach its target. The bullet will stay level or even climb up to come down on its target on this angle. This works like a Javelin missile in Call of Duty, and it’s useful for making sure that the bullet doesn’t hit the ground before it reaches your target. Note that this only affects bullets where the turnFactor is > 1, and this should be a positive number.
* effects – A optional list of [[effects|Pack Making JSON Potion Effects]] that will be applied to the entity hit by this bullet.