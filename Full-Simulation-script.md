## Running the script

We provide a simple script to generate such a full simulation, with a user-specified name of an algorithm.

This script can be found at [SummitBTW/simulator/simulate_full.py](https://github.com/TechnionYearlyProject/SummitBTW/blob/master/simulator/simulate_full.py).

In order to run this script, run the following command (from the directory `SummitBTW`):
```bash
python simulator/simulate_full.py <path-to-destination-directory> <name-of-the-algorithm>
```

The script will then generate a `<destination-directory>.net.xml` file with the same name as the destination directory, and save it in that directory.
