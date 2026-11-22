# Light Objects
<img width="854" height="490" alt="2026-10-14_18 27 15" src="https://github.com/user-attachments/assets/0fbf5680-dda5-4964-a949-9d4a1539fcb9" />


One of the main things MTS does differently than any other mod is how it renders lights.  Rather than messing with Minecraft lighting and causing lots of lighting updates and chunk re-draws, MTS instead opts for simple OpenGL blending, lighting, and some fancy textures.  All of this is done automatically, with lighting configuration being determined from the data in the JSON file.  Each light entry has the following parameters:

* objectName – The name of the object in the model this light definition will act on.
* emissive – If true, this light will be emissive and render a solid-color of light when on.  If false, only the texture will light up.  Does not affect rendering of blendableComponents.
* covered – If true, this light will have a glass cover rendered over it.  This cover will light-up with the light, so keep this in mind.
* isBeam – If true, this light will be considered a beam and will do beam-blending.  Useful for creating your own custom beam shapes.
* isElectric – Causes the light to automatically dim relative to the electric power of the thing it is on.  Should normally be true to prevent vehicles from having lights with dead batteries.  This essentially multiplies the final brightness value of the brightnessAnimations.
* color – A [[Color Value|Pack Making JSON Colors]].  This tells MTS what color this light should be.  Required for emissive lights and lights with blendableComponents.  This may be overriden by a brightnessAnimation that is a rotation type.
* brightnessAnimations – A listing of [[animations|Pack Making JSON Animations]] for determining the light brightness (and potentially color).
> * Visibility transforms will turn the light on or off.
> * `translation` animations with the y-axis will add the variable value to the light brightness.
> * `translation` animations with the x-axis will multiply the light by the current light value.
> * `translation` animations with the z-axis will set the light brightness to that value, overriding any prior transform operations.
> * For all cases, the light brightness calculation starts at 0, so a set of animations that only multiply will just result in multiplying by 0 and a light that doesn't show up.
> * Leaving this blank or not having any active translation transforms will make for a light that is always on at 100% brightness, which you probably don't want.
> * Rotation transforms will set the color with the value corresponding to the XYZ parameters, overriding the color parameter.  These values are from 0.0-1.0, which correspond to 0-255 for RGB.  Note that the value of the variable for this operation will be multiplied by the value of the variable.  This allows for gradual color changes.  Also note that all rotation animation are added together to produce the final color, clamped to 1.0 for each axis, and support offsets.  This allows for individual R, G, or B control via three rotation blocks.  Or setting the R and G parameters with the first block, and then modifying the B parameter by the second block with only the B axis defined.
> * Inhibitor and activator transforms may be used as usual with these for advanced brightness logic.
* blendableComponents – A listing of blendable components for this light.  Used to allow for multiple flares or beams for a single light object.

## Blendable Components
* pos – The position at which the blendable component will be rendered at.
* axis – The axis that defines the 'front' of the blendable component.  This will be the 'normal' for the flare texture, or the direction of the beam.
* flareHeight – The height of the flare to render. No effect on dynamicLight.
* flareWidth – The width of the flare to render. No effect on dynamicLight.
* beamDiameter – The diameter of the beam to render. Classic cones only, does not have an effect on dynamic light!
* beamLength – The length of the alpha blending beam to render. Classic cones only, does not have an effect on dynamic light!
* hideWhenDynLightActive - Used for hiding specific blendableComps when dynamic lights  (or shaders) are active. (think fallback classic beams)

## Dynamic Lights:
<img width="854" height="490" alt="2026-10-25_00 05 03" src="https://github.com/user-attachments/assets/58243f35-3368-4d3b-afba-1292ead7351b" />

Dynamic Lights represent the next generation of MTS lighting. Unlike traditional beams, these light up blocks and cast shadows properly.
| Parameter | Function |
|---|---|
| `isDynamicLight` | when true, makes this component a dynamic light which lights up the world and casts shadows. |
| `lightPreset` | A couple of light shape presets: `headlight_low`, `headlight_high`, `brake_light`, `reverse_light` |
| `color` | Color of this instance of light, overriding the lights color.|
| `beamIntensity` | Dynamic Light / Beam brightness. |
| `beamSoftness` | Cone edge softness, from 0.0001 (hard) to 1 (soft). 0 defaults to 0.4. |
| `lightReach` | How far the light reaches, in blocks. |
| `lightAngle` | Full cone angle in degrees. If not defined, it uses auto calculated value based on beamLength & - Diameter. 0 makes it a point light.|
| `bloomIntensity` | Intensity / size of the generated bloom of a dynamic light object. Use 0.0001 if no bloom should be visible, 0 defaults to 1.|
| `lightBeamLength` | (0–1): length of visible cone till lightReach. 1.0 would mean the cone is visible to 100% / the very end.|
| `shadowStartDistance`| In blocks, nothing closer to the lamp than this casts a shadow for it (model geometry, bodies, blocks)|

It is important to note that when BeamWidth and BeamLenght are used in a blendable component together with "isDynamicLight", the beams will be hidden and only appear as classic cones when dynamic lights are disabled in the config / when a shader is active. These parameters have no effect on the dynamic light beam!

An example:
```json
      //This is a dynamic light source
          {
            "pos": [0.0,0.0,0.0],
            "axis": [0.0,0.0,1.0],
            "flareHeight": 0.01,
            "flareWidth": 0.01,
            "isDynamicLight": true,
            "lightAngle": 60,
            "lightReach": 48,
            "beamIntensity": 1.75,
            "bloomIntensity": 1.2,
            "color": "fdc674"
          }
```

### Dynamic Lights on particles:
A particle can be made light source by adding `"light": {...}` to its code.
Example:
```json
"light": { 
        	"isDynamicLight": true, 
        	"color": "FF8C00", 
        	"beamIntensity": 1.5, 
        	"lightReach": 10 
        	},
```
This would make a particle a point light with 10 block radius of light and a brightness of 1.5.
Brightness scales with transparency of parent particle
