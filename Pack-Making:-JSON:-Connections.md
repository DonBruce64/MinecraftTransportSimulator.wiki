Connections are what they sound like: connections to other vehicles.  Connections come in various types and formats, but they all follow a standard idea: one vehicle has a “hitch” point that can connect to another vehicle's “hookup” point.  These are at defined positions, and when connected MTS will make the two points line up.  Connections are activated by pressing the trailer button in the main vehicle panel, and should a vehicle have no “hitch” connections, this button will not be visible.  Also note that connections may NOT share the same position, nor may you have a connection at 0, 0, 0, so keep this in mind.
Each connection has the following parameters:
* hookup – If true, this connection will be flagged as a hookup. If false, it is assumed to be a hitch.
* type – The type of connection.  This can be anything you want, but it is recommended to follow the [[conventions|Pack Making: General: Conventions]] to allow your pack to be compatible with other packs wishing to use the same connection.  Check the conventions `Tow` is a common one in use for a hitch position on vehicles that allows them to be towed by a tow truck, for example.
* pos – The position of this connection on the vehicle.
* mounted – If true, then connecting vehicles will be mounted to this point rather than dragged.  Useful for things like flat-bed trailers, where you want the vehicle to stay in one place.
* connectors – A list of connector objects.  These are rendered bits that appear when this connection is active.  MTS will render the model specified by modelName along a line from startingPos to endPos.  It will try to keep the connectors spaced evenly like treads, so keep this in mind when designing your connector, as there might be gaps if you have fractional distances.

# Connector JSON
Each connector consists of the following:
* modelName – The name of the model for this connector.  All connector models should be placed the `assets/yourPackID/connectors` folder, irrespective of your pack structure.  The PNGs for each connector belong there as well.  As such, simply put the file-name of the connector you wish to use here and MTS will do the rest.
* startingPos – The starting position for this connection.
* endingPos – The starting position for this connection.
* segmentLength – How long each segment of your connector is.  This is based on the model, as it tells MTS how often it needs to repeat rendering the model.