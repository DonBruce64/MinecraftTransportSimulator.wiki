This isn't so much an item in a pack, as it is a framework that a lot of the pack content is based on.  Specifically, renderables are pack content that can be rendered and animated, though not necessarily interacted with.  Examples include vehicles, decor, and bullets. All things that are renderables contain the following JSON sections:

* [[general|Pack Making JSON General]]
* [[definitions|Pack Making JSON Definitions]]
* constants – A list of constant variable names.  These variables will be added into the listing of active variables and will always return 1 if requested, no matter what.  Useful for grouping parts and things internally where using custom typing would simply cause more issues than it would solve.
* initialVariables – A list of variables that will be set during initial placement of this object.  These can be used to set initial states, such as open doors or lights.
* [[variableModifiers|Pack Making JSON Variable Modifiers]]
* [[rendering|Pack Making JSON Rendering]]