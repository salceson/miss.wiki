## Vehicles

A class that have:

* Max velocity
* Current velocity
* Acceleration
* Can stop immediately (can change in future)
* Color
* ID

## Road

A segment between either area's boundary and intersection or between two intersections. All roads are one-way only.

## Intersection

![Intersection](https://raw.githubusercontent.com/salceson/miss/master/intersection.png)

A car may ride straight from all lanes. To turn left or right, the car must be on left- or rightmost lane according to turn direction.

## Area

Each area looks like this:

![Area](https://github.com/salceson/miss/blob/master/area.png?raw=true)

An area consists of four intersections and four roads between its borders.