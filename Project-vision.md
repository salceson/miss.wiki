## Vehicles

A class that have:

* Max velocity
* Current velocity
* Acceleration
* Can stop immediately (can change in future)
* Color
* ID

## Road

Road consists of road segments divided by intersections. It's always straight across the whole town. Road has a number.

## Road segment

A segment between either area's boundary and intersection or between two intersections. All roads are one-way only.
Represented as a list of lanes (by default 3). Each lane is represented as a list of fields. Each of them may be empty of contain a car object. Lanes are ordered from left to right.

RoadSegment class:
* `Direction direction //enum WE,EW,NS,SN`
* `List[List[Option[Vehicle]]] lanes`
* `RoadId roadNumber`

## Intersection

![Intersection](https://raw.githubusercontent.com/salceson/miss/master/intersection.png)

A car may ride straight from all lanes. To turn left or right, the car must be on left- or rightmost lane according to turn direction.

Intersection class:
* `RoadSegment horizontalRoadIn`
* `RoadSegment horizontalRoadOut`
* `Direction horizontalRoadDirection`
* `RoadSegment verticalRoadIn`
* `RoadSegment verticalRoadOut`
* `Direction verticalRoadDirection`
* `Option[Vehicle][][] fields`

## Area

In simulation Area is an actor and will be managing moving the cars, sending information about outbound car movements to its neighbours and receiving information about inbound car movements from its neighbours.

Each area looks like this:

![Area](https://github.com/salceson/miss/blob/master/area.png?raw=true)

An area consists of four intersections and four roads between its borders.

Area class:
* 12 RoadSegments (names will be decided in future)
* 4 Intersections (as above)
* 4 ActorRefs (neighbour areas)

### Moving the cars

### Communication with neighbouring areas

After performing each turn of moving the cars, the area actor publishes messages to his neighbours with information about significant traffic on output road segments. It sends messages for as many turns as it's possible to predict at the moment.

Message class:
* RoadId roadId;
* long turnNumber;
* List[Option[Pair[Vehicle,Long]]] - list of cars per lane that may cross the border between areas in next turn together with distance to the border