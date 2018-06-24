## Running the script

We provide a simple script to generate such [statistics](https://github.com/TechnionYearlyProject/SummitBTW/wiki/Statistics), with a user-specified tripinfo output files.

Before using the following script, you should create a Tripinfo output files using [Trip Simulation](https://github.com/TechnionYearlyProject/SummitBTW/wiki/Trip-Simulation).

This script can be found at [SummitBTW/statistics/get_statistics.py](https://github.com/TechnionYearlyProject/SummitBTW/blob/master/statistics/get_statistics.py).

In order to run this script, run the following command (from the directory `SummitBTW`):
```bash
python -m statistics.get_statistics <tripinfo-output-file1.xml> <tripinfo-output-file2.xml> ... <tripinfo-output-fileN.xml> 
```

