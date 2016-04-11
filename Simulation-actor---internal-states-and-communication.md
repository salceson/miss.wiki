# Internal states

* `Initialized` - the actor has been initialized and is ready to start computation.
  * `StartSimulation` - sent by the supervisor with neighbours actor refs; start the simulation; transition -> `Simulating`.
* `Simulating` - the actor is computing the next simulation step.
  * `StartVisualization` / `StopVisualization` - changes the actor behaviour to send/stop sending info about the traffic (see [document](https://github.com/salceson/miss/wiki/Communications-between-actors)).
  * `OutgoingTrafficInfo` / `AvailableRoadspaceInfo` (see other [document](https://github.com/salceson/miss/wiki/Communications-between-actors)).
  * `ReadyForComputation` - indicates that actor is ready to compute the next step - sent by the actor itself.

_TODO: Put the diagram state picture_

