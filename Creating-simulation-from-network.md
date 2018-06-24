## Running the script

Our simulations work with .net.xml files, which are written in a special format designed for easily and clearly defining a road network (map) for a simulation. These files contain all data relevant to a simulation on a map - junctions, roads, lanes and traffic lights.

We provide a simple script to generate such a simulation file, with a user-specified number of junctions.

This script can be found at [SummitBTW/simulator/preprocess/create_simulation_from_net.py](https://github.com/TechnionYearlyProject/SummitBTW/blob/master/simulator/preprocess/create_simulation_from_net.py)

In order to run this script, run the following command (from the directory SummitBTW):

```bash
python simulator/preprocess/create_simulation_from_net.py <path-to-destination-directory> <desired-number-of-junctions-in-network>
```

The script will then generate a `<destination-directory>.net.xml` file with the same name as the destination directory, and save it in that directory.

Absolute path 
Approximate Number of cars
