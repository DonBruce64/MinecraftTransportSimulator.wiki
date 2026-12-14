## Player Animations


https://github.com/user-attachments/assets/e91ce717-9652-4609-8197-d820cbbffc2e



Player animations (better said, animations of the players limbs) are defined inside `"rendering":[...]` as `"playerAnimations":[...]`. Entries are evaluated from top to bottom. The upper animations have priority over the lower ones, so temporary actions should be placed above persistent poses.
Works on vehicles and parts.

*** 

<details>
  <summary>Basic Code Example (Door)</summary>

```json
"playerAnimations": [
	//door fl (inside left)
	{
  	  "limb": "armleft",
      "seatSlot": [5,7],
      "initiatingPlayerOnly": true,
  	  "applyAfter": "door_l",
  	  "pos": [0.845929, 0.6875, 2.03125],
      "limbScale": [0.75, 1, 0.75],
  	  "duration": 3,
  	  "oneShot": true,
  	  "lingerDuration": 8,
  	  "triggerOnChange": true,
  	  "activeAnimations": [
    	  {
      	  "animationType": "visibility",
      	  "variable": "door_l",
          "clampMin": 1.0,
          "clampMax": 1.0
      	  
    	  }
  	  ]
	}
  ]

```
</details>

<details>
  <summary>Advanced Code Example (Steering Wheel)</summary>

```json
//steering wheel
    {
      "limb": "armright",
      "seatSlot": [5],
      "applyAfter": "$steeringwheel",
      "pos": [0.189679, 0.81297, 2.13331],
      "limbScale": [0.75, 1, 0.75],
      "duration": 0,
      "gripOverrides": [
        {
          "pos": [0.667582, 0.974058, 2.246106],
          "duration": 3,
          "activeAnimations": [
            {
              "animationType": "visibility",
              "variable": "rudder",
              "clampMin": 15.0,
              "clampMax": 45.0
            }
          ]
        }, //Steer Right
        {
          "pos": [0.470929, 0.582583, 1.971992],
          "duration": 3,
          "activeAnimations": [
            {
              "animationType": "visibility",
              "variable": "rudder",
              "clampMin": -40.0,
              "clampMax": -20.0
            }
          ]
        },// Steer Left - First Grip
        {
          "pos": [0.667582, 0.651881, 2.020515],
          "duration": 3,
          "activeAnimations": [
            {
              "animationType": "visibility",
              "variable": "rudder",
              "clampMin": -45.0,
              "clampMax": -40.0
            }
          ]
        },// Steer Left - Second Grip
        {
          "pos": [0.189679, 0.81297, 2.13331],
          "duration": 3
        } //initial position
      ]
    }, //R - Right Arm
    {
      "limb": "armleft",
      "seatSlot": [5],
      "applyAfter": "$steeringwheel",
      "pos": [0.752179, 0.81297, 2.13331],
      "limbScale": [0.75, 1, 0.75],
      "duration": 0,
      "gripOverrides": [
        {
          "pos": [0.274276, 0.651881, 2.020515],
          "duration": 3,
          "activeAnimations": [
            {
              "animationType": "visibility",
              "variable": "rudder",
              "clampMin": 25.0,
              "clampMax": 45.0
            }
          ]
        }, //Steer Right
        {
          "pos": [0.189679, 0.81297, 2.13331],
          "duration": 3,
          "activeAnimations": [
            {
              "animationType": "visibility",
              "variable": "rudder",
              "clampMin": -45.0,
              "clampMax": -30.0
            }
          ]
        },//Steer Left
        {
          "pos": [0.752179, 0.81297, 2.13331],
          "duration": 3
        } //initial position
      ]
    } //L - Left Arm
```

</details>

<details>
  <summary>Full Code Set (Standard OCP Car)</summary>

```json
"playerAnimations": [
    //hood
    {
  	  "limb": "armright",
  	  "range": 2.5,
      "initiatingPlayerOnly": true,
  	  "applyAfter": "hood",
  	  "pos": [-0.0, 0.469309, 4.244112],
  	  "duration": 3,
  	  "oneShot": true,
  	  "lingerDuration": 25,
  	  "triggerOnChange": true,
  	  "activeAnimations": [
    	{
      	  "animationType": "visibility",
      	  "variable": "door_hood",
          "clampMin": 1.0,
          "clampMax": 1.0
    	}
  	  ]
	},
	//trunk R
    {
  	  "limb": "armright",
  	  "range": 2.2,
      "initiatingPlayerOnly": true,
  	  "applyAfter": "trunk",
  	  "pos": [-0.875, 0.71875, -0.875],
  	  "duration": 3,
  	  "oneShot": true,
  	  "lingerDuration": 35,
  	  "triggerOnChange": true,
  	  "activeAnimations": [
    	{
      	  "animationType": "visibility",
      	  "variable": "door_trunk",
          "clampMin": 1.0,
          "clampMax": 1.0
    	}
  	  ]
	},
	//trunk L
    {
  	  "limb": "armright",
  	  "range": 2.2,
      "initiatingPlayerOnly": true,
  	  "applyAfter": "trunk",
  	  "pos": [0.875, 0.71875, -0.875],
  	  "duration": 3,
  	  "oneShot": true,
  	  "lingerDuration": 35,
  	  "triggerOnChange": true,
  	  "activeAnimations": [
    	{
      	  "animationType": "visibility",
      	  "variable": "door_trunk",
          "clampMin": 1.0,
          "clampMax": 1.0
    	}
  	  ]
	},
    
    //door fl (outside front left)
    {
  	  "limb": "armleft",
  	  "range": 2.0,
      "initiatingPlayerOnly": true,
  	  "applyAfter": "door_l",
  	  "pos": [1.0625, 0.578125, 0.90625],
  	  "duration": 3,
  	  "oneShot": true,
  	  "lingerDuration": 14,
  	  "triggerOnChange": true,
  	  "activeAnimations": [
    	{
      	  "animationType": "visibility",
      	  "variable": "door_l"
    	}
  	  ]
	},
	//door fr (outside front right)
    {
  	  "limb": "armright",
  	  "range": 2.0,
      "initiatingPlayerOnly": true,
  	  "applyAfter": "door_r",
  	  "pos": [-1.0625, 0.578125, 0.90625],
  	  "duration": 3,
  	  "oneShot": true,
  	  "lingerDuration": 14,
  	  "triggerOnChange": true,
  	  "activeAnimations": [
    	{
      	  "animationType": "visibility",
      	  "variable": "door_r"
    	}
  	  ]
	},
	
	
	//door fl (inside left)
	{
  	  "limb": "armleft",
      "seatSlot": [5,7],
      "initiatingPlayerOnly": true,
  	  "applyAfter": "door_l",
  	  "pos": [0.8125, 0.375, 1.625],
      "limbScale": [0.75, 1, 0.75],
  	  "duration": 3,
  	  "oneShot": true,
  	  "lingerDuration": 8,
  	  "triggerOnChange": true,
  	  "activeAnimations": [
    	  {
      	  "animationType": "visibility",
      	  "variable": "door_l",
          "clampMin": 1.0,
          "clampMax": 1.0
      	  
    	  }
  	  ]
	},
	//door fr (inside right)
	{
  	  "limb": "armright",
      "seatSlot": [6,8],
      "initiatingPlayerOnly": true,
  	  "applyAfter": "door_r",
  	  "pos": [-0.8125, 0.375, 1.625],
      "limbScale": [0.75, 1, 0.75],
  	  "duration": 3,
  	  "oneShot": true,
  	  "lingerDuration": 8,
  	  "triggerOnChange": true,
  	  "activeAnimations": [
    	  {
      	  "animationType": "visibility",
      	  "variable": "door_r",
          "clampMin": 1.0,
          "clampMax": 1.0
      	  
    	  }
  	  ]
	},
	
    //key turn
    {
      "limb": "armright",
      "seatSlot": [5,6],
      "initiatingPlayerOnly": true,
      "applyAfter": "key",
      "pos": [0.375, 0.53125, 2.3],
      "limbScale": [0.75, 1, 0.75],
      "duration": 4,
      "activeAnimations": [
        {
          "animationType": "visibility",
          "variable": "engine_starter_1",
          "clampMin": 1.0,
          "clampMax": 1.0
        }
      ]
    },
    
    //shifter
    {
      "limb": "armright",
      "seatSlot": [5,6],
      "initiatingPlayerOnly": true,
      "applyAfter": "$gearshift",
      "pos": [-0.03125, 0.296875, 1.9375],
      "limbScale": [0.75, 1, 0.75],
      "duration": 4,
  	  "lingerDuration": 10,
  	  "oneShot": true,
      "activeAnimations": [
        {
          "animationType": "visibility",
          "variable": "engine_clutch_downshift_1",
          "clampMin": 1.0,
          "clampMax": 1.0
          
        }
      ]
    },
    {
      "limb": "armright",
      "seatSlot": [5,6],
      "initiatingPlayerOnly": true,
      "applyAfter": "$gearshift",
      "pos": [-0.03125, 0.296875, 1.9375],
      "limbScale": [0.75, 1, 0.75],
      "duration": 4,
  	  "lingerDuration": 10,
  	  "oneShot": true,
      "activeAnimations": [
        {
          "animationType": "visibility",
          "variable": "engine_clutch_upshift_1",
          "clampMin": 1.0,
          "clampMax": 1.0
        }
      ]
    },
    
        
    {
      "limb": "armright",
      "seatSlot": [5],
      "applyAfter": "pedal_handbrake",
      "pos": [-0.0625, 0.1293, 1.774179],
      "duration": 2,
  	  "oneShot": true,
  	  "lingerDuration": 8,
  	  "triggerOnChange": true,
      "activeAnimations": [
        {
          "animationType": "visibility",
          "variable": "p_brake",
          "clampMin": 1.0,
          "clampMax": 1.0
        }
      ],
      "gripOverrides": []
    }, //pbrake (handle)
    
    //glovebox (front seats)
	{
  	  "limb": "armright",
      "seatSlot": [5,6],
      "initiatingPlayerOnly": true,
  	  "applyAfter": "gloveboxdoor",
  	  "pos": [-0.46875, 0.6875, 2.3125],
      "limbScale": [0.75, 1, 0.75],
  	  "duration": 3,
  	  "lingerDuration": 15,
  	  "triggerOnChange": true,
  	  "activeAnimations": [
    	  {
      	  "animationType": "visibility",
      	  "variable": "player_interacting_11",
          "clampMin": 1.0,
          "clampMax": 1.0
      	  
    	  }
  	  ]
	},
	
    
    //light
    {
      "limb": "armleft",
      "seatSlot": [5],
      "applyAfter": "switch_light",
      "pos": [0.842804, 0.59375, 2.328125],
      "limbScale": [0.75, 1, 0.75],
      "duration": 1,
  	  "oneShot": true,
  	  "lingerDuration": 5,
  	  "triggerOnChange": true,
      "activeAnimations": [
        {
          "animationType": "visibility",
          "variable": "headlight"
        }
      ]
    },

	//look back hand on seat 
	{
      "limb": "armright",
      "seatSlot": [5],
      "applyAfter": "body",
      "pos": [-0.3, 0.8, 1.1],
      "limbScale": [0.75, 1, 0.75],
      "duration": 5,
      "activeAnimations": [
        {
          "animationType": "visibility",
          "variable": "seat_rider_yaw_6",
          "clampMin": -180.0,
          "clampMax": -100
        }, //looking back
        {
          "animationType": "visibility",
          "variable": "part_present_7",
          "clampMin": 1,
          "clampMax": 1
        } //only active when a seat is installed
      ]
    },
    
    //steering wheel
    {
      "limb": "armright",
      "seatSlot": [5],
      "applyAfter": "$steeringwheel",
      "pos": [0.238437, 0.529863, 2.138892],
      "limbScale": [0.75, 1, 0.75],
      "duration": 0,
      "gripOverrides": [
        {
          //turn right
          "pos": [0.682887, 0.706518, 2.186226],
          "duration": 3,
          "activeAnimations": [
            {
              "animationType": "visibility",
              "variable": "rudder",
              "clampMin": 15.0,
              "clampMax": 45.0
            }
          ]
        },
        {
          //turn left 1
          "pos": [0.682887, 0.353207, 2.091557],
          "duration": 3,
          "activeAnimations": [
            {
              "animationType": "visibility",
              "variable": "rudder",
              "clampMin": -40.0,
              "clampMax": -26.0
            }
          ]
        },
        {
          //turn left 2
          "pos": [0.682887, 0.706518, 2.186226],
          "duration": 2,
          "activeAnimations": [
            {
              "animationType": "visibility",
              "variable": "rudder",
              "clampMin": -45.0,
              "clampMax": -40.0
            }
          ]
        },
        {
          //Initial
          "pos": [0.238437, 0.529863, 2.138892],
          "duration": 3
        }
      ]
    },
    {
      "limb": "armleft",
      "seatSlot": [5],
      "applyAfter": "$steeringwheel",
      "pos": [0.761563, 0.529863, 2.138892],
      "limbScale": [0.75, 1, 0.75],
      "duration": 0,
      "gripOverrides": [
        {
          //turn left
          "pos": [0.317113, 0.353207, 2.091557],
          "duration": 3,
          "activeAnimations": [
            {
              "animationType": "visibility",
              "variable": "rudder",
              "clampMin": 25.0,
              "clampMax": 45.0
            }
          ]
        },
        {
          //turn right
          "pos": [0.238437, 0.529863, 2.138892],
          "duration": 3,
          "activeAnimations": [
            {
              "animationType": "visibility",
              "variable": "rudder",
              "clampMin": -45.0,
              "clampMax": -23.0
            }
          ]
        },
        {
          //initial
          "pos": [0.761563, 0.529863, 2.138892],
          "duration": 3
        }
      ]
    },
    
    {
      "limb": "legright",
      "seatSlot": [5],
      "applyAfter": "pedal_gas",
      "pos": [0.284991, -0.067428, 2.474404],
      "duration": 4,
      "activeAnimations": [
        {
          "animationType": "visibility",
          "variable": "throttle",
          "clampMin": 1.0,
          "clampMax": 1.0
        }
      ],
      "gripOverrides": []
    },//gas
    {
      "limb": "legright",
      "seatSlot": [5],
      "applyAfter": "pedal_brake",
      "pos": [0.466241, -0.076426, 2.481916],
      "duration": 5,
      "activeAnimations": [
        {
          "animationType": "visibility",
          "variable": "brake",
          "clampMin": 1.0,
          "clampMax": 1.0
        }
      ],
      "gripOverrides": []
    },//brake
    
    {
      "limb": "legleft",
      "seatSlot": [5],
      "applyAfter": "pedal_clutch",
      "pos": [0.716241, -0.076426, 2.481916],
      "duration": 5,
      "activeAnimations": [],
      "gripOverrides": []
    }//clutch

  ],
```

</details>

***

### Animation parameters

| Parameter | Function |
| --- | --- |
| `limb` | Required. Limb to animate: `armleft`, `armright`, `legleft`, or `legright`. |
| `seatSlot` | Part-slot index of the applicable seat. May be a single number or an array such as `[6, 7, 8]` for multiple valid seats. Required for seated animations and omitted for exterior (range based) animations. |
| `applyAfter` | Required. Input any modelObject a limb needs to follow. `partSlot_X` can also be put here for the limb to follow a part. `pos` becomes relative to that parts xyz0. |
| `pos` | Required. Coordinate relative to the vehicle. The exact center of the hand or foot end face reaches this point. Coordinates also follow the animatedObject, they are not static if the applyAfter entry is animated.|
| `limbScale` | Scales the limb along its local X, Y, and Z axes. Default is `[1, 1, 1]`. Scaling remains anchored at the hand or foot end-face center, so the attachment point remains the same. |
| `stretchingFactor` | How much the limb stretches during animation. 1 means it stays attached to the body and stretches, 0 means the limb stays rigid and is detached from the body while sticking to its model object. Anything in-between, eg 0.4, is a mix of the two.|
| `range` | Maximum distance in blocks between a defined `pos` and the player. "Exterior" entries require `range` instead of `seatSlot`. |
| `activeAnimations` | Normal IV animation list controlling whether the entry is active. If not included, the entry is always active. |
| `duration` | Reach and release interpolation time in ticks. Defaults to `10`. Use `0` for immediate movement. Once attached, the limb follows `applyAfter` directly without transition lag. |
| `lingerDuration` | Number of ticks the limb remains attached after a normal entry becomes inactive. For a `oneShot` entry, this is the resting time after the reach finishes. Defaults to `0`. |
| `oneShot` | If `true`, triggers once when the entry changes from inactive to active. The limb reaches over `duration`, rests for `lingerDuration`, and then returns even if the variable remains active. It re-arms after becoming inactive. Defaults to `false`. |
| `triggerOnChange` | When used with `oneShot`, triggers on both activation and deactivation. This allows one entry to handle both states of a toggle, such as opening and closing a door. Initial loading does not count as a change. Defaults to `false`. |
| `initiatingPlayerOnly` | Plays only for the player whose authenticated action caused the animation state to change. Useful for shared controls such as parking brakes. Defaults to `false`; leave it disabled for controls that all applicable occupants should hold, such as shared yokes. Generally you want this on most animations though, since if omitted, it might result in multiple players reaching for a door when its opened for example. |
| `gripOverrides` | Ordered alternative attachment targets. The first active override is priotizied and replaces the parent values it defines. If empty, the parent target is always used. |

### Grip override parameters

| Parameter | Function |
| --- | --- |
| `pos` | Required. Attachment coordinates relative to the vehicle. |
| `applyAfter` | Replacement animated-object name. Defaults to the parent entry’s `applyAfter` value. |
| `limbScale` | Replacement local X, Y, and Z limb scale. Defaults to the parent entry’s `limbScale` value. |
| `activeAnimations` | Normal IV animation list controlling this override. If omitted, the override is always active. Overrides are evaluated from top to bottom. |
| `duration` | Transition time for entering or leaving this grip. Defaults to the parent entry’s `duration` value. |
| `lingerDuration` | Linger time, or resting time when the override uses `oneShot`. Defaults to the parent entry’s `lingerDuration` value. |
| `oneShot` | Enables one-shot behavior for this grip override. Defaults to the parent entry’s `oneShot` value. |
| `triggerOnChange` | Makes the one-shot grip trigger on both activation and deactivation. Defaults to the parent entry’s `triggerOnChange` value. |


Vehicle player animations are client-side and controlled by the existing `playerTweaks` config