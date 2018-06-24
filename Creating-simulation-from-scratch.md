## Running the script


We provide a simple script to generate such a simulation files, with a user-specified number of cars and number of junctions.

This script can be found at [SummitBTW/simulator/preprocess/create_simulation_from_scratch.py](https://github.com/TechnionYearlyProject/SummitBTW/blob/master/simulator/preprocess/create_simulation_from_scratch.py).

In order to run this script, run the following command (from the directory SummitBTW):

```bash
python simulator/preprocess/create_simulation_from_scratch.py -m <path-to-destination-directory> <desired-number-of-junctions-in-network> <desired-number-of-cars-in-simulation>
```

The script will then generate 6 files and save it in the `<destination-directory>`:
* e2.add.xml: include all [lane area detectors](http://sumo.dlr.de/wiki/Simulation/Output/Lanearea_Detectors_(E2)) in the network.
* routes.rou.alt.xml: [route alternatives file](http://sumo.dlr.de/wiki/Demand/Dynamic_User_Assignment#General_behavior).
* routes.rou.xml: include all [Vehicles, Vehicle Types and Routes](http://sumo.dlr.de/wiki/Definition_of_Vehicles,_Vehicle_Types,_and_Routes).
* trips.trips.xml: [trip definitions](http://sumo.dlr.de/wiki/Definition_of_Vehicles,_Vehicle_Types,_and_Routes#Incomplete_Routes_.28trips_and_flows.29) for [DUAROUTER](http://sumo.dlr.de/wiki/DUAROUTER) and [SUMO](http://sumo.dlr.de/wiki/SUMO).
* `<destination-directory>.net.xml`: the [network file](http://sumo.dlr.de/wiki/Networks/SUMO_Road_Networks). Contain all data relevant to a simulation on a map - junctions, roads, lanes and traffic lights. We generate a random network with `<desired-number-of-junctions-in-network>`. 
* `<destination-directory>.sumocfg.xml`: Configuration file for [SUMO](http://sumo.dlr.de/wiki/SUMO) and [SUMO-GUI](http://sumo.dlr.de/wiki/SUMO-GUI).


More about [Simulation Output](https://github.com/TechnionYearlyProject/SummitBTW/wiki/Simulation---Output)