Sometimes, you just want to have something shiny to place in the world that can't be driven away by a pesky thief.  In this case, decor is the go-to choice.  Decors are essentially block-based OBJ models that can be placed down.  These come with full animation support, and can even have some additional functions built-in to justify the cost of crafting them.  See the parameters below for details:

# Inherited JSON
Decors inherit the following core JSON sections:
* [[general|Pack Making: JSON: General]]
* [[definitions|Pack Making: JSON: Definitions]]
* [[rendering|Pack Making: JSON: Rendering]]

# Decor
The `decor` section has the following parameters:
* type – This parameter is optional.  If included, the decor will be created with specific functionality.  The following special types are currently supported:
> * beacon – Will make the decor have beacon functionality.
> * signal_controller – Will make the decor have signal controller functionality.
> * fluid_loader – Will make the decor have fluid loader functionality.  Text rendering may be added by adding textObjects in the rendering section.  These are hard-coded to render the loader's internal fluid name, level, and amount dispensed, in that order.  Adding more textObject entries starts this cycle over.
> * fuel_pump – Will make the decor have fuel pump functionality.  Text cannot be rendered on loaders like on fuel pumps.
> * radio – Will make the decor have radio functionality.  Exact same system as vehicles.  It even syncs up with them!
* width – How wide a decor is.  1 is a full block width.  Numbers over 1 will result in unpredictable operations, so don't use them.
* height – How high a decor is.  1 is a full block height.  Numbers over 1 will result in unpredictable operations, so don't use them.
* depth – How deep a decor is.  1 is a full block depth.  Numbers over 1 will result in unpredictable operations, so don't use them.
Additionally, decor may be used to craft items.  The items it can craft are defined by the following parameters.
* itemTypes – A optional list of item types this decor can craft.  This is the first layer of filtering, and restricts the items displayed to only crafting items that have the same type.  Valid types correspond to JSON definition, and include `vehicle`, `part`, `instrument`, `item`, `decor`, `booklet`, and `pole`.
* partTypes – A optional list of part types this decor can craft.  Only used to filter `part` itemTypes.  For example, adding `engine` would allow the decor to craft all engines, but adding `engine_car` and `engine_boat` would prevent it from crafting aircraft engines.
* items – A list of items this decor may craft.  This overrides all other filters, and may be used to specify exactly what this decor may craft.
