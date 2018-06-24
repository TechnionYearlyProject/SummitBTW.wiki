## Running the script

We provide a simple script to generate such a trip simulation, with a user-specified name of an algorithm.
There are 3 possible algorithms: AdvancedScheduler, MaxOccupancyScheduler and StaticScheduler. You can find a description of the algorithms in the [Algorithms Page](https://github.com/TechnionYearlyProject/SummitBTW/wiki/Algorithms).

Before using the following script, you should create a simulation using one of the simulation creation sctipts ([Creating simulation from scratch](https://github.com/TechnionYearlyProject/SummitBTW/wiki/Creating-simulation-from-scratch) or [Creating simulation from network
](https://github.com/TechnionYearlyProject/SummitBTW/wiki/Creating-simulation-from-network)).

The output directory of the simulation should be `<path-to-simulation-directory>`.

This script can be found at [SummitBTW/simulator/simulate_tripinfo.py](https://github.com/TechnionYearlyProject/SummitBTW/blob/master/simulator/simulate_tripinfo.py).

In order to run this script, run the following command (from the directory `SummitBTW`):
```bash
python -m simulator.simulate_tripinfo <path-to-simulation-directory> <name-of-the-algorithm> <path-for-output-directory> (GUI = 1|0)
```
GUI: 1 for simulation without gui and 0 for simulation with gui.

The script will then generate 2 files and save it in the `<simulation-directory>`:

* `<simulation-directory>_detectors-output_<name-of-the-algorithm>.xml`: include all [lane area detectors](http://sumo.dlr.de/wiki/Simulation/Output/Lanearea_Detectors_(E2)) in the network.
* `<simulation-directory>_tripinfo-output_<name-of-the-algorithm>.xml`: [TripInfo](https://github.com/TechnionYearlyProject/SummitBTW/wiki/Simulation-TripInfo) file.
