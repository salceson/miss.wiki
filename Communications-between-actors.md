# Communications between actors

After simulating traffic in one time frame actor sends 2 kind of messages:

* `OutgoingTrafficInfo` - informs where (to which road cell on the neighbor's road segment) the cars have gone on given road.
* `AvailableRoadspaceInfo` - informs how many road cells are available for each lane on given road.

## `OutgoingTrafficInfo` message

A case class containing following fields:

* `roadId: RoadId`,
* `outgoingTraffic: List[VehicleAndCoordinates]`,
* `timeframe: Long`.

## `AvailableRoadspaceInfo` message

* `roadId: RoadId`,
* `availableSpacePerLane: List[Int]`,
* `timeframe: Long`.

---

## `VehicleAndCoordinates` case class

* `vehicle: Vehicle`,
* `laneIdx: Int`,
* `cellIdx: Int`.