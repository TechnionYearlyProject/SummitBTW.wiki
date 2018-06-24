## Overview

We can divide our project into three main parts: 
- [The Simulator](#the-simulator) 
- [City Hall’s Interface](#city-halls-interface)
- [The Scheduling Algorithms](#the-scheduling-algorithms).

The simulator generates the simulated traffic of our city, and displays it visually. The city hall’s interface can get real time statistics on the current traffic flow and compare different algorithms to optimize the traffic flow. The scheduling algorithm manages the traffic lights in the entire city by the input it receives from the simulation’s traffic sensors. We wrote our entire project in Python.

## The Simulator

The simulation is based on SUMO- Simulation of Urban Mobility. This is a big open source project that designed to handle big road networks (such as a city), simulate traffic on them, and display the simulation visually on a map with a GUI.
 In addition it can export the trip info of all the vehicles in the simulations. This information consists of distance traveled, amount of gas consumed, time spent in waiting at a red light and so on.
SUMO can be accessed via TraCI which is a TCP based client/server architecture that provide access to SUMO. All the communication with sumo is done by the TraCI interface.
In order to create a SUMO simulation, these is a need to feed it with a configuration file, which configures some parameters of the simulation such as input of the road network and desired output. The road network is given as XML file with a specific structure. Some open source projects such as OSM (Open Street Map) can take a real city and output such XML file which could be feed into SUMO. Since big cities are hard to monitor and test we used in our simulations just one junction with incoming traffic from two opposite sides.
SUMO schedules its traffic lights with a “static schedule”, i.e. each lane get an equal amount of time to cross the junction (green light) regardless of traffic congestion and overload on each lane. In order to change that, a better understanding of the simulation is needed. The simulation is divided into steps and each step could be simulated via the TraCI interface. Between these steps a specially designed scheduling algorithm could be invoked. This is how we invoked our own smart scheduling of the traffic lights like a real smart city.
At the end of the simulation, an XML file is exported with the trip info, this file is very helpful in the evaluation of our scheduling algorithms and in the statistics to the city hall’s interface.
In our project we don’t want the simulation to be the only process running. The city hall’s requirement is that we could get real time statistics on the current traffic flow in the city. The major difference between simulated traffic to evaluate the scheduling algorithm, and the simulated traffic of a real city is that in a real city traffic never stops and the road network is much more complex. Therefore, the city hall’s interface has to run along with the SUMO simulator. In order to achieve that we created two threads: one with runs the simulator and the second the city hall’s interface. As a consequence, synchronization between the two threads is necessary.

## City Hall’s Interface
The second logical part of our project is the city hall’s interface. Currently this interface has two main functionalities: [real time statistics](#real-time-statistics) of the traffic flow, and [statistics of the entire simulation](#statistics-of-the-entire-simulation) - in order to evaluate and test the suggested scheduling algorithm.

### Real Time Statistics
In order to achieve the first functionality- the real time statistics, changing the sumo simulator was needed. The real time statistics are accessed by a right mouse click on a desired junction.
This functionality was achieved by changing the SUMO code so that an extra tab will open on a mouse click and the desired action will occur on clicking it. Since SUMO is an open source project this was possible without using reverse engineering tools. Still, since SUMO is millions lines of code this wasn’t an easy task. We had to find the part of the code that displays these tabs on right mouse click and add another tab. In addition we had to find the part of the code that operates when clicking on such a tab. This search was done by a smart search of strings in the code, and debugging to see on certain actions, what part of the code is running.
Moreover, since access to the SUMO simulation is granted with TraCI, we had make a connection with the SUMO app and our own city hall interface. But instead of using TraCI, we used a “simple” TCP connection with python sockets. We chose to implement the connection and not changing TraCI code as well, in order to integrate our new functionality.
Changing the SUMO code isn’t enough to get real time statistics. The city hall’s interface has to receive information from the SUMO simulation via the server client connection established (as explained in the previous paragraph). Afterwards, parsing the information and making various calculations is needed. 
The real time information is given from TraCI, and this kind of information is used in the real time statistics of the city hall’s interface and in the scheduling algorithm as well. In order to modulate our code, we divided this real time information into three logical parts: City, Junction, and Detector.
We will now describe each of the three classes. City is the collection of junctions of the entire city, Junction is one junction with one or more traffic lights. It contains the traffic lights and detectors in that junction. Detector is a single sensor that detects traffic in a specific lane.

### Statistics of the Entire Simulation
The second functionality of the city hall’s interface is the statistics of the entire simulation when it ends. As mentioned before this is to evaluate and test the smart scheduling algorithms. Currently, the user’s interface is a simple web application that only displays the statistics and not the simulation itself. The simulation is still presented in the SUMO app.
This feature was implemented as follows: the input is the XML file contains the simulation log. The XML file is then parsed to several collections containing data such as waiting time of the cars, number of cars participated, gas consumption and more. On these collections various statistics are calculated (e.g., average, median, maximum). There is a possibility to compare several XML files representing different simulations. This feature is useful to compare the performances of different traffic light scheduling algorithms.
The third part of our project is the scheduling algorithm. The algorithm decides at each step of the simulation which traffic lights will be green and which will be red. This part of the “back-end” of the project, i.e. the user is oblivious to the scheduling algorithm.
From the implementation’s point of view, the scheduler is an abstract class that initialized with a City (a class described above). In addition, a scheduler class has to implement a schedule method that upon calling, schedules the traffic lights.
All operations on traffic lights, e.g. setting a traffic light green, check whether a traffic light is green, receive input from a detector, is done via the class methods of the object. The class method operations are implemented with TraCI.

## The Scheduling Algorithms

We consider several scheduling algorithms, which presented in the [Algorithms Page](https://github.com/TechnionYearlyProject/SummitBTW/wiki/Algorithms). This concludes the implementation description. 