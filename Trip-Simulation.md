## Running the script

We provide a simple script to generate such a (random) network, with a user-specified name of an algorithm.

This script can be found at [SummitBTW/simulator/simulate_tripinfo.py](https://github.com/TechnionYearlyProject/SummitBTW/blob/master/simulator/simulate_tripinfo.py).

In order to run this script, run the following command (from the directory `SummitBTW`):
```bash
python simulator/simulate_tripinfo.py <path-to-destination-directory> <name-of-the-algorithm>
```

The script will then generate 2 files and save it in the `<destination-directory>`:

* `<destination-directory>`_detectors-output_AdvancedScheduler.xml: include all [lane area detectors](http://sumo.dlr.de/wiki/Simulation/Output/Lanearea_Detectors_(E2)) in the network.
* `<destination-directory>`_tripinfo-output_AdvancedScheduler.xml: [TripInfo](https://github.com/TechnionYearlyProject/SummitBTW/wiki/Simulation-TripInfo) file.
