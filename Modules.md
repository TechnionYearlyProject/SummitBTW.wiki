Roughly speaking, our project is divided into 5 different modules:
- [Management](#management)
- [Scheduler](#scheduler)
- [Simulator](#simulator)
- [Statistics](#statistics)
- [Unity](#unity)

### Management
This module is the website's home. All code related to the Web development is written there, GUI and Backend alike. The website was designed with [Flask](http://flask.pocoo.org/).

### Scheduler
The algorithmic part of our project lies here. In this module you will find the implementation for all of the algorithms described in the [Algorithms Page](https://github.com/TechnionYearlyProject/SummitBTW/wiki/Algorithms). 

### Simulator
Perhaps one of the more complicated modules in our project, this module is responsible for the backend of the simulations. It allows real-time communication between the SUMO engine and our algorithms, and controls the flow of the simulations. If you are interested in developing this module, be sure to have a look at the [SUMO User Documentation](http://sumo.dlr.de/wiki/SUMO_User_Documentation), and also at its Python API, [TraCI](http://sumo.dlr.de/wiki/TraCI). TraCI communicates with the SUMO engine through a TCP based client/server architecture, enabling real-time access to SUMO simulations.

### Statistics
This module provides the tools for calculating various [statistics](https://github.com/TechnionYearlyProject/SummitBTW/wiki/Statistics) for simulations using the available algorithms.

### Unity
This is where all the visualization of the simulations happen. This module was built in [Unity 5.0](https://unity3d.com/unity/whats-new/unity-5.0), so further development in this module would require installing this product. 