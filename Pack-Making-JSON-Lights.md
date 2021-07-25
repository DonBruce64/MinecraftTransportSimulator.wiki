One of the main things MTS does differently than any other mod is how it renders lights.  Rather than messing with Minecraft lighting and causing lots of lighting updates and chunk re-draws, MTS instead opts for simple OpenGL blending, lighting, and some fancy textures.  All of this is done automatically, with lighting configuration being determined from the data in the JSON file.  Each light entry has the following parameters:

* objectName – The name of the object in the model this light definition will act on.
* emissive – If true, this light will be emissive and render a solid-color of light when on.  If false, only the texture will light up.  Does not affect rendering of blendableComponents.
* covered – If true, this light will have a glass cover rendered over it.  This cover will light-up with the light, so keep this in mind.
* isBeam – If true, this light will be considered a beam and will do beam-blending.  Useful for creating your own custom beam shapes.
* isElectric – Causes the light to automatically dim relative to the electric power of the thing it is on.  Should normally be true to prevent vehicles from having lights with dead batteries.
* color – A hexadecimal color code.  This tells MTS what color this light should be.  Required for emissive lights and lights with blendableComponents.
* brightnessAnimations – A listing of [[animations|Pack Making JSON Animations]] for determining the light brightness.  Leaving this blank or not having any active translation transforms will make for a light that is always on at 100% brightness, which you probably don't want.  Translation transforms (using the y-axis) will adjust the brightness, with 0 being off and 1 being fully bright.  Transforms are multiplied together for the final brightness value.  Inhibitor and activator transforms may be used in conjunction with these for advanced brightness logic.  If you want the light to turn off, set the brightness to 0.  Do NOT us a visibility transform as these have no effect.
* blendableComponents – A listing of blendable components for this light.  Used to allow for multiple flares or beams for a single light object.

## Blendable Components
* pos – The position at which the blendable component will be rendered at.
* axis – The axis that defines the 'front' of the blendable component.  This will be the 'normal' for the flare texture, or the direction of the beam.
* flareHeight – The height of the flare to render.
* flareWidth – The width of the flare to render.
* beamDiameter – The diameter of the beam to render.
* beamLength – The length of the beam to render.