The `variableModifiers` section appears in any JSON that uses animation variables. VMs are used to modify variables (these variables are noted with an * by their name), and follow a similar structure to [Light Objects](https://github.com/DonBruce64/MinecraftTransportSimulator/wiki/Pack-Making-JSON-Lights). Each VM entry has the following parameters:

* `variable` - The variable to be modified. [Motorized Variables](https://github.com/DonBruce64/MinecraftTransportSimulator/wiki/Pack-Making-JSON-Vehicles#Motorized) and [Part Variables](https://github.com/DonBruce64/MinecraftTransportSimulator/wiki/Pack-Making-JSON-Parts) marked with an astrisk can be modified with VMs, along with most [Animation Variables](https://github.com/DonBruce64/MinecraftTransportSimulator/wiki/Pack-Making-JSON-Animation-Variables) similar to Collision Boxes with Variable Names.
* `addValue` - The value to add to the specified variable.
* `setValue` - The value to set the specified variable to.  Overrides the current variable value and the addValue portion.  Does NOT override supplemental translation animations that may apply on top of this value.
* `minValue` - The min value the variable will be assigned, after all operations are complete.
* `maxValue` - Like minValue, but max.
* `animations` - A listing of [animations](https://github.com/DonBruce64/MinecraftTransportSimulator/wiki/Pack-Making-JSON-Animations) for determining the value of the variable to be modified.
  * Valid `animationType`s are `rotation`, `translation`, `visibility`, `inhibitor`, and `activator`.
  * `translation` animations with the x-axis will multiply the variable value by the current modified variable value.
  * `translation` animations with the y-axis will add the variable value to the modified variable.
  * `translation` animations with the z-axis will set the modified variable to that value, overriding any prior transform operations.
  * `translation` animations with the x-axis AND y-axis will multiply the variable raised to the power of y value by the current modified variable value.
  * `translation` animations with the y-axis AND z-axis will add the variable value raised to the power of z by the current modified variable value.
  * `visibility` animations will completely disable the modifier if they are false.
  * `inhibitor` and `activator` work the same as in normal animations.
  * `rotation` animations will multiply the current modified variable value by `xsin(V+X) + ycos(V+Y) + ztan(V+Z)` where `[x, y, z]` is the axis, `[X, Y, Z]` is the centerPoint, and V is the variable value.  Adding an `"inverted": true` will inverse the trig functions.

Translation Examples. 

`C` is the 'current' value (think of a running total). 
`V` is the `variable` for a specific animation. 
`x`, `y`, and `z` are the axis values

|axis|Value|
|-|-|
|`"axis": [x, 0, 0]`|C * xV|
|`"axis": [0, y, 0]`|C + yV|
|`"axis": [0, 0, z]`|zV|
|`"axis": [x, y, 0]`|C * (xV)^y|
|`"axis": [0, y, z]`|C + (yV)^z|