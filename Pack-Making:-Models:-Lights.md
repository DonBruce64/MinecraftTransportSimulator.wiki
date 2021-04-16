One of the main things MTS does differently than any other mod is how it renders lights.  Rather than messing with Minecraft lighting and causing lots of lighting updates and chunk re-draws, MTS instead opts for simple OpenGL blending, lighting, and some fancy textures.  All of this is done automatically, with lighting configuration being determined from the parts in the model.

The first requirement for a light is that the object be prefixed with a &.

The second requirement is that, should you wish to have lens flares, covers, or your light is the type that renders a beam, then all faces MUST consist of squares.  Triangles are only allowed if you're not rendering a beam, flare, or cover.  If you fail to follow this rule at best your lights will be all screwed up and at worst you'll crash the game when you try to render your model.

The final requirement for lights is that you follow the light naming format.  This consists of 4 parts.  The [name](#names).  The [color](#colors), the [blink rate](#blink-rates) (usually for strobe lights and turn signals), and whether to render specific [light elements](#elements).  Because of these requirements, light names follow the format of `&OptionalTextNAME_COLOR_FLASH_ELEMENTS`, where `OptionalText` may be omitted, and is usually used for multiple lights that need to have different [[animations|Pack Making: Models: Animations]] applied to them and can't be part of the same object.  As an example: a vehicle with two headlights would have two squares that are part of an object named &Headlight_FFFFFF_FFFFF_1111.

Do note that when a light is not on MTS will render the face normally.  This means that the light face should be textured appropriately to prevent odd looking lights when they are not active.

Also note that the beam length of lights that have them is determined by the size of the light and cannot be manually set.  Smaller lights having smaller beams, obviously, so make sure your headlights are of sufficient size to actually DO something!

# Names
This is the general name of the light that you want this object to be.  The following lights are supported in MTS:
* NavigationLight – For aircraft.  Comes on when you press NAV.
* StrobeLight – For aircraft.  Comes on when you press STROBE.
* TaxiLight – For aircraft.  Comes on and shines a beam when you press TAXI.
* LandingLight – For aircraft.  Comes on and shines a beam when you press LAND.
* BrakeLight – For cars.  Comes on when the brake is pressed.
* BackupLight – Comes on when in reverse gear.
* LeftTurnLight – Comes on with the left turn signal.
* RightTurnLight – Comes on with the right turn signal.
* LeftIndicatorLight – Like BrakeLight, but only on when LeftTurnLight is off.
* RightIndicatorLight – Like BrakeLight, but only on when RightTurnLight is off.
* RunningLight – For cars.  Comes on when the lights are turned on.
* Headlight – For cars.  Comes on and shines a beam when lights are turned on.
* EmergencyLight – For cars.  Comes on when emergency lights are turned on.
* DaytimeLight – Comes on when any engine is on.
* GenericLight – Always on.  Doesn’t require electricity.  Designed for use with [[animations|Pack Making: Models: Animations]] to allow lights that don't follow any pre-defined on/off situation.

Additionally, the following lights are used for pole-based blocks.
* UnlinkedLight – Used on traffic signals and crossing signals.
* StopLight – Used on traffic signals and crossing signals.
* CautionLight – Only on traffic signals.
* GoLight – Used on traffic signals and crossing signals.
* StreetLight – Only on street lights.

Note that light names are case-insensitive, so you do not have to use CamelCase like the list.  Also note that the Indicator lights turn on only when the turn signals are off.  This means you can combine indicators and turn signals in the same location, and either the brake light will come on, or the signal will override it.  Useful for American vehicles which typically share the same housing for brake and turn signals.  Thank Dr. Professor Luigi for suggesting this one.

# Colors
This section of the light naming convention is for the hexadecimal color of the light.  Just plop whatever code you want in here and MTS will make the light shine this color.  This affects both the light color portion and lens flare portion, if so enabled.

# Blink Rates
This is the hexadecimal value of the bits that control the blink rate.  This is complicated when said like this, but basically it's just a set of 20 bits that are either 1 or 0 that correspond to the 20 ticks that make up a second.  You take these 20 bits, and convert them to hexadecimal and use them here.  For example:

* 11111111111111111111 converts to FFFFF, and tells MTS to have the light be on for every tick in the 1-second span.
* 11111111110000000000 converts to FFC00, and tells MTS to have the light be on for 10 ticks and then off for 10 ticks.

You can use any combination of bits to make any combination of flashing lights.  Useful for things like airplane strobe lights and vehicle turn signals.  In fact, if you stagger the bits (have one light with the first 5 being 1, a second light with 5-10 being 1, etc.) you can make a light that appears to rotate.  This is a great way to get fancy lights for emergency vehicles.

# Elements
These four numbers are either a 1 or 0 and tell MTS what parts of the light to render.
* The first 1 tells MTS to render the lens flare, or the “shiny” bit.
* The second 1 tells MTS to render the color of the light when it's on.  You almost always want this, unless you have a light specifically to render a lens flare.
* The third 1 tells MTS to put a little glass cover over the light to make it fancy.
* The fourth number is optional.  If set, it will override the beam setting for this light to either render (1) or disable (0) the beam.  Useful for interior switches where you don't want a beam, or shining backup lights where you do want one.

Note that if a light has an element of 0000 (or 000 and does not have a beam by default), MTS will assume it's a lighted texture you want and, rather than doing any extra rendering, will simply disable the lighting for the portion you have selected to be this light.  In this case, the color parameter does not matter as it's only the texture that is rendered.  This is useful for things like light-up interiors on buses or tail patterns on aircraft.