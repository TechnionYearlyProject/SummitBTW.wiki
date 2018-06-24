# Creating simulation from scratch (generate random network)

Our simulations work with .net.xml files, which are written in a special format designed for easily and clearly defining a road network (map) for a simulation. These files contain all data relevant to a simulation on a map - junctions, roads, lanes and traffic lights.

We provide a simple script to generate such a (random) network, with a user-specified number of junctions.

This script can be found at SummitBTW/simulator/preprocess/network.py.

In order to run this script, run the following command (from the directory SummitBTW):

Absolute path 
Approximate Number of cars

## Input Files
### Road Network
For a simulation, a SUMO Road Network must be given using the option _--net-file `<NETWORK_FILE>` (or -n `<NETWORK_FILE>`)_. The network is normally built using [NETCONVERT](http://sumo.dlr.de/wiki/NETCONVERT) or [NETGENERATE](http://sumo.dlr.de/wiki/NETGENERATE).

### Traffic Demand (Routes)
The vehicles to simulate must be given. Their description normally includes vehicle types, vehicles, and vehicle routes. Routes are normally given to the simulation modules using the option  _--route-files `<ROUTES_FILE>`[,`<ROUTES_FILE>`]* (or -r `<ROUTES_FILE>`[,`<ROUTES_FILE>`]*)_. As you can see, you can use more than one route file within a single simulation run.

The routes MUST be sorted. The reason is that we want to simulate large road networks with up to millions of routes. Using a plain PC this is only possible if you do not keep all routes in memory. All files given as parameter to _--route-files `<ROUTES_FILE>`[,`<ROUTES_FILE>`]*_ are read step-wise. Starting at the begin time step, new routes are loaded every n time steps for the next n time steps. n may be controlled using the _--route-steps `<INT>` where <=0_ forces SUMO/SUMO-GUI to load the file completely. Fetching routes for the next steps only implies that the vehicle types - or maybe "global" routes - must be given in prior to the routes that use them.

## Additional Files
One ore more additional-file(s) are used to load additional entities:

* infrastructure relateded things: traffic light programs, induction loops and bus stops
* additional visualization: POIs and polygons (i.e. rivers and houses)
* dynamic simulation control structures: variable speed signs and rerouters
* demand related entities: vehicle types and routes

All these additional structures / definitions are given to the simulation using the _--additional-files `<FILE>`[,`<FILE>`]*_. The list of given files is processed incrementally, this means each file is read completely from top to bottom and the list is processed starting with the first file of the list.

## Parsing Order
To ensure the correct resolution of references, it is important to know what is loaded when. The order is as follows:

1. the network is read
1. the additional files are read (completely from top to bottom) in the order in which they are given in the option
1. the route files are opened and the first n steps are read
1. each n time steps, the routes for the next n time steps are read

## Defining the Time Period to Simulate
Each simulation requires the definition about the time period to be simulated. This is given to SUMO or SUMO-GUI using the options _--begin `<TIME>`_ (or -b `<TIME>` for short) and _--end `<TIME>`_(-e `<TIME>`). Please note that whether the option _--end_ was given influences the simulation's behavior. The details are described below.

The simulation starts at the time given in _--begin_, which defaults to 0. All vehicles with a departure time (depart) lower than the begin time are discarded.

The simulation performs each time step one-by-one.

The simulation ends in the following cases:

* The final time step was given using _--end_ and this time step was reached (time after a step is >= end).
* No value for _--end_ has been given and all vehicles have been simulated. The state of the simulation is the one in which the last vehicle has left the simulated area. If a TraCI connection is active, the simulation will continue even after the last vehicle (potentially "forever").
* A close command has been received via TraCI

## Defining the Time Step Length
SUMO/SUMO-GUI use a time step of one second per default. You may override this using the _--step-length `<TIME>`_ option. _`<TIME>`_ is here given in seconds, but you may enter a real number. In conclusion giving _--step-length 0.01_ will run the simulation using time steps of 10ms.

Specifying the option _--default.action-step-length `<TIME>`_ implies that vehicles perform calculations for the adaption of accelerations or lane-change maneuvers only at intervals of the given length and not within every simulations step (which is the default). Using an action-step-length different from the simulation step length automatically switches the integration method to 'ballistic'.

Choosing the action step length larger than the simulation step length may speed up the simulation, but note that a value larger than the assumed reaction time tau may induce collisions. See the description of vehicle type and car-following parameters for details.

## Defining the Integration Method
There are two numerical integration methods available, which control the dynamical update of the simulation. Currently, the default is an Euler update, which considers the vehicle's speed constant during one time step. As an alternative, SUMO offers the ballistic update, which considers the acceleration constant during one time step. It can be activated by giving the option _--step-method.ballistic_ or including the following into the configuration file:

```
 <processing>
     <step-method.ballistic value="true"/>
 </processing>
```
Especially for larger time-steps (e.g. 1sec.) ballistic update yields more realistic dynamics for car-following models based on continuous dynamics. See also Martin Treiber, Venkatesan Kanagaraj, Comparing Numerical Integration Schemes for Time-Continuous Car-Following Models.

Ballistic update causes positions to be updated with the average speed between time steps instead of the speed of the current time step. Consider this example with step-length 1s:

Vehicle at position x drives with speed 4.5m/s in step t and brakes to speed 0 in step t+1.

* Euler-update: Vehicle is stopped at position x in step t+1 (instant deceleration)
* Ballistic-update: Vehicle is stopped at position x + 2.25 in step t+1 (continuous deceleration)


# Creating simulation from network

Absolute path
Approximate Number of cars
Number of vertices in the network

# Creating random network
Absolute path (we place the network in the input path directory)
Number of vertices in the network

# Full Simulation

The idea behind this option is to improve the capabilities of the existing netstate-dump option. The produced XML Structure contains information about the edges, lanes, vehicles and traffic lights. The intention for this option was to check the simulation results without having to record all the simulation commands e.g. traci.

## Instantiating within the Simulation
To force SUMO to build a file that contains the full dump, extend your command line parameter by _--full-output `<FILE>`_. `<FILE>` is the name of the file the output will be written to. Any other file with this name will be overwritten, the destination folder must exist.

## Generated Output
The full dump is a xml-file containing informtation about every edge, lane, vehicle and traffic light for each time step.

```
<full-export>
   <data timestep="<TIME_STEP>">
     
    <vehicles>
      <vehicle id="<VEHICLE_ID>" eclass="<VEHICLE_ECLASS>" co2="<VEHICLE_CO2>" co="<VEHICLE_CO>" hc="<VEHICLE_HC>" 
      nox="<VEHICLE_NOX>" pmx="<VEHICLE_PMX>" fuel="<VEHICLE_FUEL>" electricity="<VEHICLE_ELECTRICITY>" noise="<VEHICLE_NOISE>" route="<VEHICLE_ROUTE>" type="<VEHICLE_TYPE>" 
      waiting="<VEHICLE_WAITING>" lane="<VEHICLE_LANE>" pos_lane="<VEHICLE_POS_LANE>" speed="<VEHICLE_SPEED>" 
      angle="<VEHICLE_ANGLE>" x="<VEHICLE_POS_X>" y="<VEHICLE_POS_Y>"/>
    
        ... more vehicles ...
 
    </vehicles>
   <edges>
     
      <edge id="<EDGE_ID>" traveltime="<EDGE_TRAVELTIME>">
       
       <lane id="<LANE_ID>" co="<LANE_CO>" co2="<LANE_CO2>" nox="<LANE_NOX>" pmx="<LANE_CO>" 
       hc="<LANE_HC>" noise="<LANE_NOISE>" fuel="<LANE_FUEL>" electricity="<LANE_ELECTRICITY>" maxspeed="<LANE_MAXSPEED>" meanspeed="<LANE_MEANSPEED>" 
       occupancy="<LANE_OCCUPANCY>" vehicle_count="<LANE_VEHICLES_COUNT>"/>

            ... more lanes of the edge if exists

      </edge>
      
            ... more edges of the network

   </edges>

   <tls>
       <trafficlight id="0/0" state="GgGr"/>
       ... more traffic lights
   
   </tls>

</data>

... the next timestep ...

</full-export>
```


[More info](http://sumo.dlr.de/wiki/Simulation/Output/FullOutput)

# Trip Simulation

## Instantiating within the Simulation
The simulation is forced to generate this output using the option _--tripinfo-output `<FILE>`_ on the command line/within a configuration. This output contains the information about each vehicle's departure time, the time the vehicle wanted to start at (which may be lower than the real departure time) and the time the vehicle has arrived. The information is generated for each vehicle as soon as the vehicle arrived at its destination and is removed from the network.

Generated Output
The format is as following:

```
<tripinfos>
    <tripinfo id="<VEHICLE_ID>" \
            depart="<DEPARTURE_TIME>" departLane="<DEPARTURE_LANE_ID>" \
            departPos="<DEPARTURE_POSITION>" departSpeed="<DEPARTURE_SPEED>" \
            departDelay="<DEPARTURE_DELAY>" \
            arrival="<ARRIVAL_TIME>" arrivalLane="<DEPARTURE_LANE_ID>" \
            arrivalPos="<ARRIVAL_POSITION>" arrivalSpeed="<ARRIVAL_SPEED>" \
            duration="<TRAVEL_TIME>" routeLength="<ROUTE_LENGTH>" \
            waitingTime="<SECONDS_WAITING_FOR_TRAFFIC>" rerouteNo="<REROUTE_NUMBER>" \
            devices="<DEVICE_LIST>" vtype="<VEHICLE_TYPE_ID>"/>

   ... information about further vehicles ...

</tripinfos>

```

Please note that, in contrary to the example above, for each time step, all those values are reported in one line. An entry is written each time a vehicle has arrived at his destination. In prior to this, the written values would not be known.

### Devices
Single devices may choose to add further output to the tripinfo file. This is currently the case for the "emissions" device which is instantiated using one of the options _--device.emissions.probability `<FLOAT>`_ or _--device.emissions.explicit `<ID>`[,`<ID>`]*_. The written emissions depend on the chose emission class of the vehicle (see Definition of Vehicles, Vehicle Types, and Routes and Models/Emissions). The output contains the sum of all emissions/consumption generated/consumed by the vehicle during its journey.

This adds the following line:

```
<tripinfos>
    <tripinfo id="<VEHICLE_ID>" ... vtype="<VEHICLE_TYPE_ID>">
        <emissions CO_abs="..." CO2_abs="..." HC_abs="..." PMx_abs="..." NOx_abs="..." fuel_abs="..."/>
    </tripinfo>
   ... information about further vehicles ...

</tripinfos>
```
### Person and Container Output
If the simulation contains persons or containers, the following elements will be added to the output:

```
   <personinfo id="person0" depart="0.00">
       <walk depart="0.00" arrival="47.00" arrivalPos="55.00"/>
       <ride waitingTime="74.00" vehicle="train0" depart="121.00" arrival="140.00" arrivalPos="92.00"/>
       <stop duration="20.00" arrival="160.00" arrivalPos="45.00" actType="singing"/>
   </personinfo>
```
```
  <containerinfo id="container0" depart="0.00">
       <tranship depart="0.00" arrival="54.00" arrivalPos="55.00"/>
       <transport waitingTime="103.00" vehicle="train0" depart="157.00" arrival="176.00" arrivalPos="92.00"/>
       <stop duration="20.00" arrival="196.00" arrivalPos="40.00" actType="waiting"/>
   </containerinfo>
```

## Aggregated Output
Aggregated output for key output attributes can be obtained by setting the option --duration-log.statistics (see Commandline Output). For further aggregation see Tools/Xml#xml2csv.py.

[More info](http://sumo.dlr.de/wiki/Simulation/Output/TripInfo)
