## Running the script


We provide a simple script to generate such a simulation files, with a user-specified number of cars and number of junctions.

This script can be found at [SummitBTW/simulator/preprocess/create_simulation_from_scratch.py](https://github.com/TechnionYearlyProject/SummitBTW/blob/master/simulator/preprocess/create_simulation_from_scratch.py).

In order to run this script, run the following command (from the directory SummitBTW):

```bash
python simulator/preprocess/create_simulation_from_scratch.py <path-to-destination-directory> <desired-number-of-junctions-in-network> <desired-number-of-cars-in-simulation>
```

The script will then generate 5 files and save it in the <destination-directory>:
e2.add.xml: include all [lane area detectors](http://sumo.dlr.de/wiki/Simulation/Output/Lanearea_Detectors_(E2)) in the network.
routes.rou.alt.xml: .
routes.rou.xml: include all Vehicles, Vehicle Types and Routes.
trips.trips.xml:
<destination-directory>.net.xml:
<destination-directory>.sumocfg.xml:


Our simulations work with .net.xml files, which are written in a special format designed for easily and clearly defining a road network (map) for a simulation. These files contain all data relevant to a simulation on a map - junctions, roads, lanes and traffic lights.