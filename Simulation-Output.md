## Index

* [Introduction](#introduction)
* [Available Output Files](#available-output-files)
    * [Vehicle-based information, disaggregated](vehicle-based-information,-disaggregated)
    * [Simulated detectors](simulated-detectors)
    * [Values for edges or lanes](values-for-edges-or-lanes)
    * [Values for junctions](values-for-junctions)
    * [Vehicle-based information](vehicle-based-information)
    * [Simulation(network)-based information](simulation(network)-based-information)
    * [Traffic lights-based information](traffic-lights-based-information)
    * [Additional Debugging Outputs](additional-debugging-outputs)
* [Commandline Output (verbose)](commandline-output-(verbose))
    * [Vehicle Counts](vehicle-counts)
    * [Timing Data](timing-data)
    * [Aggregated Traffic Measures](aggregated-traffic-measures)

# Introduction
SUMO allows to generate a large number of different measures. All write the values they collect into files or a socket connection following the common rules for writing files. Per default, all are disabled, and have to be triggered individually. Some of the available outputs (raw vehicle positions dump, trip information, vehicle routes information, and simulation state statistics) are triggered using command line options, the others have to be defined within additional-files.

# Available Output Files
Below, the available outputs are listed, joined into groups of topic/aggregation type. Further information about each output can be found by following its link.

## Vehicle-based information, disaggregated
* raw vehicle positions dump: all vehicle positions over time
* contains: positions and speeds for all vehicles for all simulated time steps
* used for: obtaining movements of nodes (V2V, for ns-2)
* vehicle type probe: positions of vehicles over time for a certain vehicle type (or all vehicles)
* emission output: emission values of all vehicles for every simulation step
* full output: various informations for all edges, lanes and vehicles (good for visualisation purposes)
* vtk output: generates Files in the well known VTK (Visualization Toolkit) format, to show the positions the speed value for every vehicle
* fcd output: Floating Car Data includes name, position, angle and type for every vehicle
* trajectories output: Trajectory Data following includes name, position, speed and acceleration for every vehicle following the Amitran standard
* lanechange output: Lane changing events with the associated motivation for changing for every vehicle
* surrogate safety measures: Output of safety related measures, headway, brake rates, etc

## Simulated detectors
* Inductive loop detectors (E1): simulated induction loops
* Instant induction loops: simulated unaggregated induction loops
* Lane area detectors (E2): detectors that capture a lane segment (i.e. simulated vehicle tracking cameras)
* Multi-Entry-Exit detectors (E3): simulators that track traffic in an area by detecting entry and exit events at defined locations
* Route Detectors: detector for sampling route distributions

## Values for edges or lanes
* edgelane traffic: edge/lane-based network performance measures
* aggregated Amitran measures: edge/lane-based network performance measures following the Amitran standard
* edgelane emissions: edge/lane-based vehicular pollutant emission
* edgelane noise: edge/lane-based vehicular noise emission; based on Harmonoise
* queue output: lane-based calculation of the actual tailback in front of a junction

## Values for junctions
* Tools/Output#generateTLSE1Detectors.py script for generating induction loop detectors around all TLS-controlled intersections
* Tools/Output#generateTLSE2Detectors.py script for generating lane-area detectors around all TLS-controlled intersections
* Tools/Output#generateTLSE3Detectors.py script for generating multi-entry-exit detectors around all TLS-controlled intersections or for an arbitrary list of intersections. The detectors can be configured to either aggregated or separate the approaching edges and to include or exclude the junction interior.

## Vehicle-based information
* trip information: aggregated information about each vehicle's journey
* vehicle routes information: information about each vehicle's routes over simulation run
* stop output: information about vehicle stops and loading/unloading of persons and containers
* battery usage: information about battery state for electric vehicles

## Simulation(network)-based information
* simulation state statistics: information about the current state of the simulation

## Traffic lights-based information
* traffic light states: information about the state (lights) of a traffic light
* stream-based traffic light switches: information about the switches of a traffic light signal responsible for a certain link
* traffic light states, by switch: information about the states (lights) of a traffic light signal, written only when changed
* areal detectors coupled to tls: simulated vehicle tracking cameras triggered by tls

## Additional Debugging Outputs
* The option --link-output <FILE> saves debugging data for the intersection model. This data reveals how long each vehicle intends to occupy an upcoming intersection.
* The option --movereminder-output <FILE> saves debugging data for the interaction between vehicle devices, lanes and output facilities. It is only available when compiling SUMO with debug flags.


# Commandline Output (verbose)
When running the simulation with option --verbose (short -v) the following data will be printed (unless explicitly disabled with option --duration-log false):

## Vehicle Counts
* Inserted: number vehicles that entered the simulation network
* Loaded: number of vehicles that were loaded from route files. This may differ from emitted forw two reason:
    * Running with option --scale with a value less than 1.0
    * Having a congested network where not all vehicles could be inserted before the simulation time ended
* Running: number of vehicles currently active in the network at simulation end
* Waiting: number of vehicles which could not yet be inserted into the network due to congestion
* Teleports: number of of times that vehicles were teleported for any of the following reasons (These reasons are given whenever a teleport warning is issued)
    * Collision: a vehicle violated its minGap requirement in relation to its leader vehicle
    * Timeout: a vehicle was unable to move for --time-to-teleport seconds (default 300)
        * wrong lane: a vehicle was unable to move because it could not continue its route on the current lane and was unable to change to the correct lane
       * yield: a vehicle was unable to cross an intersection where it did not have priority
       * jam: a vehicle could not continue because there was no space on the next lane

If the simulation contained persons the following output will be added:

* Inserted: number of persons that were loaded from route files
* Running: number of persons active in the network at simulation end
* Jammed: number of times a person was jammed

## Timing Data
* Duration: The amount of elapsed time (as measure by a clock hanging on the wall) while computing the simulation.
* "Real time factor": The quotient of simulated time / computation time. If one hour is simulated in 360 seconds the real time factor is 10.
* UPS: (updates per second). The number of vehicles that were simulated on average per second of computation time.

If routing took place in the simulation, Each routing algorithm instance will report:

* The number of routing queries
* The number of edges that were checked in order to find the best route
* The total time spend routing and the average time per routing call

## Aggregated Traffic Measures
When setting the option --duration-log.statistics, verbose output is automatically enabled (unless explicitly set to false) and the following averages for all vehicle trips will be printed:

* RouteLength: average route length
* Duration: average trip duration
* WaitingTime: average time spent standing (involuntarily)
* TimeLoss: average time lost due to driving slower than desired (includes WaitingTime). The desired speed takes the vehicles speedFactor into account.
* DepartDelay: average time vehicle departures were delayed due to lack of road space

If the simulation contained pedestrians (walking persons) the following output will be added:

* walks: the number of distinct '<walk>'-elements in the input
* RouteLength: average walk length
* Duration: average walk duration

If the simulation contained passengers (persons riding in vehicles) the following output will be added:

* Rides: the number of distinct '<ride>'-elements in the input
* Duration: average ride duration
* Bus rides: number of rides with a public transport vehicle driving on roads (public transport is identified by having the line-attribute set).
* Train rides number of rides with a public transport vehicle driving on rails
* Bike rides: number of rides with vehicle class bicycle
* Aborted rides: rides that could not be completed because no suitable vehicle was available

When setting this option and using SUMO-GUI, the network parameter dialog will also show a running average for these traffic measures (The dialog is accessible by right-clicking on the network background).