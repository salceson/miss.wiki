## Project overview

The project is a distributed simulation of city traffic.

City is modelled as a set of *areas* - small parts of the city connected to each other in grid pattern.

Each area is modelled as an actor - it can be easily distributed into a cluster.

One of the main assumptions is that each area is independent and can have different time of simulation (so they can be not synchronized with each other).

Below we present assumptions about the system.

## Vehicles/cars

A class that have:

* `int maxVelocity`
* `int currentVelocity`
* `int acceleration`
* Can stop immediately (can change in future)
* `Color color` - for visualization
* `VehicleId id`
* `Move move(Situation currentRoadSituation)` - returns decision about next move based on current road situation (map, intersections, traffic, etc) and different preferences (the car may decide to change lane depending on current traffic).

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

Intersections are at the moment modelled simply as points without any road cells. Turn left or right is same as going straight, just the road is changed. Intersections are equipped with traffic lights. In one turn cars from one direction are allowed to perform a move.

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

## Model creation ##



## Traffic simulation ##

### Area level ###

Traffic is simulated separately for each road segment. Simulation for a single segment is allowed only if simulation for its output simulation is already finished ie. the next road element is one of:
* neighbouring area
* an intersection with red light on this road direction
* an intersection with green light followed by a road segment for which the simulation is already done

In each turn, all road segments are added to queue. Then, for each segment in the queue:
- remove from queue and run simulation if one of conditions is met
- move to the end of queue in opposite case

### Car level ###
The car is given a list of possible moves represented by a pair (move_direction, available_cells), where move_direction is an enumeration of GO_STRAIGHT, TURN_LEFT, TURN_LEFT, SWITCH_LANE_LEFT, SWITCH_LANE_RIGHT. The car decides, according to his strategy, which way to choose and how to modify its velocity. The move() method return the chosen move.

Do rozważenia możliwość przesuwania samochodów przy brakującej informacji o wejściach. Potrzebna jest max możliwa, globalna prędkość samochodu, co pozwoli określić, ile tur można liczyć przy braku wszystkich informacji (zanim brakujący samochód dojedzie do skrzyżowania). Raczej w wersji rozwojowej - na pewno nie na początku.

### Communication with neighbouring areas

After performing each turn of moving the cars, the area actor publishes messages to his neighbours with information about significant traffic on output road segments. It sends messages for as many turns as it's possible to predict at the moment.

Message class:
* `RoadId roadId`
* `long turnNumber`
* `List[Option[Pair[Vehicle,Long]]]` - list of cars per lane that may cross the border between areas in next turn together with distance to the border

---------------

Pytania:
* node wysyła informację, że w następnym ruchu granicę może przekroczyć jakiś samochód. Ale on może zwolnić i nie przekroczy granicy, czyli znowu trzeba wysłać wiadomość z tym samym samochodem w kolejnej turze. Chyba ostatnią wiadomością dotyczącą konkretnego samochodu, wysłaną przez node będzie informacja, że przekroczył granicę i wylądował np. na drugiej kratce. Ta kratka powinna być wolna, czyli musimy też przesyłać odwrotną informację - pierwsze samochody na każdym pasie u sąsiada.