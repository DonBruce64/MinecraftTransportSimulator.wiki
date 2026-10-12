# Texture Overlays

Texture Overlays is a section in `rendering` that allows the rendering of other textures onto a model’s normal texture. 
Texture Overlays work with vehicles, parts, ordinary models etc.


```json
"textureOverlays": [
  {
    "texture": "examplepack:textures/vehicles/warning_stripe.png",
    "centerPoint": [16, 32, 0],
    "isBright": true,
    "blendedAnimations": false,
    "animations": [
      {
        "animationType": "translation",
        "variable": "throttle",
        "axis": [64, 0, 0]
      },
      {
        "animationType": "visibility",
        "variable": "engine_on",
        "clampMin": 1,
        "clampMax": 1
      }
    ]
  }
]
```

## Parameters

| Parameter | Function |
|---|---|
| `textureOverlays [...]` | List of texture layers applied over the base texture. |
| `texture` | Pack-relative texture name or full `packID:path/to/texture.png` location. |
| `centerPoint [x, y, z]` | Initial position of the overlay’s top-left corner, measured in base-texture pixels. |
| `animations [...]` | Animations controlling the overlay. Use `[]` for a static overlay. |
| `isBright` | Renders at full brightness, ignoring world lighting. Default: `false`. |
| `blendedAnimations` | Makes visibility values fade the layer smoothly. Default: `false`. |

`[0, 0, 0]` is the base texture’s top-left corner. Positive X moves right, positive Y moves down, and Z is being ignored.

Overlay PNGs retain their native size. A smaller PNG therefore acts as a decal instead of being stretched across the entire base texture. 

## Animations

| `animationType` | Function |
|---|---|
| `translation` | Moves the overlay in texture pixels. The animation `axis` controls direction and distance. |
| `visibility` | Shows or hides the overlay using `clampMin` and `clampMax`. |
| `inhibitor` | Prevents later animations from running while its condition is active. |
| `activator` | Resumes animations after an inhibitor. |

Without `blendedAnimations`, visibility is binary: the overlay is visible while the value is inside the clamp range.

With `blendedAnimations`, `clampMin` represents fully transparent and `clampMax` fully opaque. Values between them are interpolated smoothly. PNG transparency works regardless of this setting.

## Layer Order

Overlays are rendered from the bottom of the list upward:

- The first entry is the topmost layer.
- Later entries appear underneath earlier entries.
- Every overlay appears above the base texture.

The overlay follows the model’s normal position, visibility, and physical animations.


# MudAcc
With TextureOverlays, you can make things like mud overlays that build up over time. These systems are utilised in the official content packs.
In the video below there is an explanation how to create these systems yourself: 
(in multiple parts because GitHub pulled a discord with 10mb upload limit)


https://github.com/user-attachments/assets/3562ddd6-5c63-48c8-bc0b-b856899eb67e

https://github.com/user-attachments/assets/34292b90-fe48-4c91-aaf7-97e5d2625e72

https://github.com/user-attachments/assets/668b6a72-846d-4da5-9de2-01b58f67c538



This is the dirt texture used in the video:

<img width="256" height="256" alt="dirtshit" src="https://github.com/user-attachments/assets/55d516d8-063c-4464-85df-c4e0f7ac3c4b" />




