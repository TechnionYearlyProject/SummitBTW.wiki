## Running the script

We provide a simple script to generate for each detector (and for each simulation):
* The maximum length of a traffic jam - in meters
* The maximum length of a traffic jam - in vehicles

Before using the following script, you should create a detectors output files using [Trip Simulation](https://github.com/TechnionYearlyProject/SummitBTW/wiki/Trip-Simulation) or [Full Simulation](https://github.com/TechnionYearlyProject/SummitBTW/wiki/Full-Simulation).

This script can be found at [SummitBTW/statistics/get_light_statistics.py](https://github.com/TechnionYearlyProject/SummitBTW/blob/master/statistics/get_light_statistics.py).

In order to run this script, run the following command (from the directory `SummitBTW`):
```bash
python statistics/get_light_statistics.py <detectors-output-file1.xml> <detectors-output-file2.xml> ... <detectors-output-filen.xml> 
```

