## Running the script

Our simulations work with [`.net.xml`](http://sumo.dlr.de/wiki/Networks/SUMO_Road_Networks) files, which are written in a special format designed for easily and clearly defining a road network (map) for a simulation. These files contain all data relevant to a simulation on a map - junctions, roads, lanes and traffic lights. 

We provide a simple script to generate such a (random) network, with a user-specified number of junctions.

This script can be found at [SummitBTW/simulator/preprocess/network.py](https://github.com/TechnionYearlyProject/SummitBTW/blob/master/simulator/preprocess/network.py).

In order to run this script, run the following command (from the directory `SummitBTW`):
```bash
python simulator/preprocess/network.py <path-to-destination-directory> <desired-number-of-junctions-in-network>
```

The script will then generate a `<destination-directory>.net.xml` file with the same name as the destination directory, and save it in that directory.

## The simulation 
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
