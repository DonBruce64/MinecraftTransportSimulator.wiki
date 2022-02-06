Sometimes, you just want to have something shiny to place in the world that can't be driven away by a pesky thief.  In this case, decor is the go-to choice.  Decors are essentially block-based OBJ models that can be placed down.  These come with full animation support, and can even have some additional functions built-in to justify the cost of crafting them.  See the parameters below for details:

# Inherited JSON
Decors inherit the following core JSON sections:
* [[general|Pack Making JSON General]]
* [[definitions|Pack Making JSON Definitions]]
* [[rendering|Pack Making JSON Rendering]]

# Decor
The `decor` section has the following parameters:
* type – This parameter is optional.  If included, the decor will be created with specific functionality.  The following special types are currently supported:
> * chest – Will make the decor have chest functionality.
> * beacon – Will make the decor have beacon functionality.
> * signal_controller – Will make the decor have signal controller functionality.
> * fluid_loader – Will make the decor have fluid loader functionality.  Text rendering may be added by adding textObjects in the rendering section.  These are hard-coded to render the loader's internal fluid name, level, and amount dispensed, in that order.  Adding more textObject entries starts this cycle over.
> * fuel_pump – Will make the decor have fuel pump functionality.  Text cannot be rendered on loaders like on fuel pumps.
> * radio – Will make the decor have radio functionality.  Exact same system as vehicles.  It even syncs up with them!
* width – How wide a decor is.  1 is a full block width.  Numbers over 1 will result in unpredictable operations, so don't use them.
* height – How high a decor is.  1 is a full block height.  Numbers over 1 will result in unpredictable operations, so don't use them.
* depth – How deep a decor is.  1 is a full block depth.  Numbers over 1 will result in unpredictable operations, so don't use them.
* lightLevel – How much light this decor gives off.  A value from 0-1, with 1 being full possible light.
Additionally, decor may be used to craft items.  The items it can craft are defined by the following parameters.
* crafting – An optional [[crafting definition|Pack Making JSON Crafting Definition]] for this decor.  If this is included, the decor will open a GUI for crafting pack components when clicked.
* inventoryUnits – The number of inventory units for this decor, if it is a chest-type.  This is how many rows (of 9 slots) the inventory has.  Also used in item loaders/unloaders to configure their internal buffers (defaults to 5 slots).
* inventoryTexture – The texture for the GUI if the decor has an inventory.  Only used if this decor a chest-type.  If not set, the default is used.
* fuelCapcacity – The fuel capacity of the decor. Units are in milli-buckets. Only use if this decor is a fuel pump/fluid loader. If not set, a value of 15000 is used.
* pumpRate – The quantity of fuel to pump per tick. Units are in milli-buckets. Only use if this decor is a fuel pump/fluid loader. If not set, a value of 10 is used.
