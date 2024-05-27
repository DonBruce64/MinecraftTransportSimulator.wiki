CollisionGroups is a group of collision boxes, each box with it's own parameters. Useful for grouping a set of boxes, for example, having one group for one door, and another for the other door.

# CollisionGroups Parameters
Each collisionGroup contains the following parameters
* isInterior - Normal collision boxes will collide with blocks. If set to true, it only collides with entities. It also significantly improves performance, and as such should most preferably set for all but the essential collision boxes.
* isForBullets - Normally, all boxes block player movement.  If you want a hitbox group to just be there to handle bullet collisions, set this to true as it will let players walk though them, but will stop bullets.
* health - How much health this collision group has.  When the health reaches 0, this collision group will be disabled.  Useful for armor that can only take so many hits, or parts of models that you want to break off when hit.  If this value is 0, then the collision group will always be present, and damage inflicted will be charged to the entity rather than this collision group.
* armorThickness – How much armor this collision box has.  If a [[bullet|Pack Making JSON Bullets]] hits a box with an armor thickness greater than its penetration, then the bullet will be stopped and register a collision.  Note that bullets loose penetration over distance, so this is only valid for point-blank range.
* heatArmorThickness – Like normal armor thickness, but used only if a bullet is a HEAT bullet.
* damageMultiplier - How much to multiply the damage for bullets that hit this hitbox by.  Is 1.0 if not specified.
* collisionTypes - The types of collision for this group.  The valid types are:
> * block - Allows collision with blocks.
> * entity - Allows entities to collide with this box.
> * vehicle - Allows vehicle wheels to ride on boxes in this group.
> * attack - Allows attacking from damage sources.  This includes bullets.
> * bullet - Allows bullet interaction, but not general attacks.
> * click - Allows clicking.
> * effector - Allows effector logic.
* collisions - A list of [Collision Boxes](#collisions)
* applyAfter - If this is set, then this collision group will first use the animations for this object from the rendering section instead of the animations in this one.  If the specified object has applyAfter on it itself, then the animations will be gotten recursively until an applyAfter is not found.
* animations - An optional list of [[animations|Pack Making JSON Animations]] to modify the collision boxes. Translations and Rotations work as expected. Visibility completely disables the collisionGroup if the variable is false or 0.

# Collisions
The collisions parameter is simply a list of boxes that MTS uses to determine the collision points of models. For most cases you can get away with less than a dozen of these, but for larger planes and vehicles with complex shapes you may need to separate them into different groups for better performance.
* pos – An entry of x, y, and z coordinates that define the center point of where this collision box is relative to the center of the vehicle.
* width – The width of this collision box, in meters.  Note that since the pos parameter is the center of the box the box will actually extend ½ the width in the X and Z direction.
* height – Same as width, just for the Y direction.
* collidesWithLiquids – If true, the collision box will behave like a [[ground device|Pack Making JSON Parts#Ground Devices]] set to float.  Note that if you make a boat that uses only these boxes, you'll need one for every corner like you would wheels on a car.  Failing to do so will result in your boat doing a Titanic, just without an iceberg.
* variableName – If set, clicking this collision box will do variable operations.  The exact operation depends on the variableType and variableValue.  Useful for doors, though can be used for any toggle-able variable, not just custom doors.  Note that if the variable contains "door" in the name, then special logic will be performed to turn the variable off when the vehicle starts moving.  Essentially, an auto-close functionality for the door.
* variableType – The type of variable this box represents, and how to act when clicked.  Can be one of the following:
> * toggle – Clicking this box will toggle the variable from 0 to 1, or 1 to 0 depending on current value.
> * set – Clicking this box will set the variable to the defined value.
> * increment – Clicking this box will increment the variable by the defined value.
> * button – Clicking this box will set the variable to the value.  When the player lets go of the mouse button, it will be set back to 0.
* variableValue – The value to set the variable to for `set` types, or the amount to increment by for `increment` types.
* clampMin - The min value for this box to set.  Only used when the variable type is increment.
* clampMax - The max value for this box to set.  Only used when the variable type is increment.