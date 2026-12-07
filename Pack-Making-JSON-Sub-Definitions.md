## SubDefinitions

Sub Definitions, what are they? 
Basically another layer of definitions grouped into a group, then overlayed over the vehicles main texture.
These can be anything, but the initial use was to add various customisation options such as applying a white stripe of choice from the "stripe" group to a red vehicle, without having to duplicate its texture to make a car_red_stripe_white texture. Or make the seven billionth variant of the same car.


For this purpose, the Paint Gun has a special set of switches on the left hand side of the model rendering window.
**Up** and **Down** switch groups, and **Left** and **Right** cycle through the options like with normal painthobs.
 
Each subDefinition group includes a **None** option.

| Variable | descrpion |
| --- | --- |
| `name` | The group name shown in the Paint Gun. Set it on both groups and options. |
| `id` | Optional id for the group. Good if youre using long or unhandy names. `name` can also serve as id though, but its recommended to add an id anyway. |
| `texture` | The group’s texture prefix, (like camaro.png is prefix for the definition 'camaro_white.png' Use path/to/texture here. |
| `definitions` | The subgroups options/variants in menu order. This is like normal definitions, but for this group. Distinction is done with `subName`. |
| `description` | Optional text added to the parent item tooltip while the subDef overlay is applied. |
| `extraMaterialLists` | Optional cost for applying the subDef. |

(examples are at the bottom of the page)

The first group in `subDefinitions` renders on top of lower groups. "textureOverlays" renders above `subDefinition` regardless. Think mud overlays via animation having priority over a vanity stripe. Mud is better anyway. I love mud.
`textureNames` is supported and uses the vehicle’s current `textureIndex` value.

### Default paint options

All subDef Groups start with a **None** variant (to facilitate "deselecting" a subdef) unless the base definition variant specifies `defaultSubDefinitions`. 
Put this inside a specific entry in the main `definitions` list. 
```json
"defaultSubDefinitions": {
  "stripes": "_doubleblack"
}
```
The format is "id": "subName", so in the example above, we take the group id "stripes" and that groups "double black stripe" variant, with the subName `_doubleblack`

Defaults subDefs apply when a fresh vehicle is first placed. Players can later change or remove them with the Paint Gun. 

## Code Examples, Yum!
<details>
<summary>Example (OAmP Camaro)</summary>

This would go below `definitions`:, not in definition, below it. Its its own thing.
This one only adds the stripe group, but more groups can be added. 
Textures can be anywhere in vehicles, I just put it in a "subdefs" folder because I dont want five billion overlays to bomb my pc.
```json
"subDefinitions": [
  {
    "id": "stripes",
    "name": "Stripes",
    "texture": "oamp:textures/vehicles/subdefs/camaro_stripe",
    "definitions": [
      {
        "subName": "_doubleblack",
        "name": "Black Double Stripes",
        "extraMaterialLists": [["minecraft:black_dye:1"]]
      },
      {
        "subName": "_doublewhite",
        "name": "White Double Stripes",
        "extraMaterialLists": [["minecraft:white_dye:1"]]
      }
    ]
  }
]
```

<img src="https://media1.tenor.com/m/xN1G7YsHucUAAAAd/tf2-medic-tf2.gif" alt="Paint Gun demo" width="100">

</details>
