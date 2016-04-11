# Communications between actors - traffic info

After simulating traffic in one time frame actor sends 2 kind of messages:

* `OutgoingTrafficInfo` - informs where (to which road cell on the neighbor's road segment) the cars have gone on given road.
* `AvailableRoadspaceInfo` - informs how many road cells are available for each lane on given road.

## `OutgoingTrafficInfo` message

A case class containing following fields:

* `roadId: RoadId`
* `outgoingTraffic: List[VehicleAndCoordinates]`
* `timeframe: Long`

## `AvailableRoadspaceInfo` message

* `roadId: RoadId`
* `availableSpacePerLane: List[Int]`
* `timeframe: Long`

---

## `VehicleAndCoordinates` case class

* `vehicle: Vehicle`
* `laneIdx: Int`
* `cellIdx: Int`

# Communicating between actors - visualization

At any moment an actor can receive messages related to visualization. It can be one of two types:

* `StartVisualization` - after receiving this message, actor at the end of time frame sends the state of its traffic to the visualization actor; this message causes the actor to add delay (configurable) between time frames. If the actor does have a visualization actor connected to it and receives this message, it changes the connected actor to the *new* one.
* `StopVisualization` - after receiving this message, actor stops sending the state of its traffic to visualization as well as stop delaying the simulation.
* `TrafficState` - contains information about traffic to visualize.

## `StartVisualization` / `StopVisualization` messages

Case classes with no fields.

## `TrafficState` message

A case class containing the following fields:

* `horizontalRoads: List[Road]`
* `verticalRoads: List[Road]`
* `intersectionGreenLightsDirection: LightsDirection`