## Running the script

Our simulations work with [`.net.xml`](http://sumo.dlr.de/wiki/Networks/SUMO_Road_Networks) files, which are written in a special format designed for easily and clearly defining a road network (map) for a simulation. These files contain all data relevant to a simulation on a map - junctions, roads, lanes and traffic lights. 

We provide a simple script to generate such a (random) network, with a user-specified number of junctions.

This script can be found at [SummitBTW/simulator/preprocess/network.py](https://github.com/TechnionYearlyProject/SummitBTW/blob/master/simulator/preprocess/network.py).

In order to run this script, run the following command (from the directory `SummitBTW`):
```bash
python simulator/preprocess/network.py <path-to-destination-directory> <desired-number-of-junctions-in-network>
```

The script will then generate a `<destination-directory>.net.xml` file with the same name as the destination directory, and save it in that directory.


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
