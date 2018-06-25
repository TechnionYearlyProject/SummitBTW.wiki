If you are looking to quickly use our product, this is exactly the place for you. In moments, you will be able to run full traffic simulations, compare different scheduling algorithms, and with no installation requirements at all.

## Contents
- [Getting Started](#getting-started)
- [Creating Custom Maps](#creating-custom-maps)
- [Comparing Schedulers](#comparing-schedulers)
- [Simulation Visualization](#simulation-visualization)

## Getting Started
Open your favorite web browser, and enter the following address: [summitbtw.azurewebsites.net](http://summitbtw.azurewebsites.net/). That's it! You are now ready to run some simulations.

After entering the website, you should be able to see a menu section on the left side of the screen, like so:
<img align="center" width="125" height="225" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/menu.PNG">

If you do not see this menu, click on the menu icon <img align="center" width="25" height="25" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/menu_icon.PNG"> on the top left corner of the screen, and the menu slider will pop open.

If you want to create a custom map, head over to the [Creating Custom Maps](#creating-custom-maps) section. If you want to compare the performance of different scheduling algorithms, head over to the [Comparing Schedulers](#comparing-schedulers) section. If you want to run a simulation visually, head over to the [Simulation Visualization](#simulation-visualization) section.

## Creating Custom Maps
In the left-hand sidebar menu (see the [Getting Started](#getting-started) section if the menu does not appear), click on the <img align="center" width="100" height="25" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/map_custom_button.PNG"> option, and you will be redirected to a zone where you can compare different scheduling algorithms

<p align="center"><img width="500" height="225" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/custom_page.PNG"></p>

Scroll the "Junctions" bar to select the number of desired junctions in the custom map. Scroll the "Cars" bar to select the number of desired cars in the simulation for the custom map.

When you are ready, click on the <img align="center" width="50" height="25" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/custom_create.PNG"> button. This will take a few moments, but finally will create the desired custom map. Note that you do not have control over the appearance of this map, but only on its size and the number of cars in its simulation.

You can now head over to the [Comparing Schedulers](#comparing-schedulers) section, where this map will be available for analysis.

## Comparing Schedulers
In the left-hand sidebar menu (see the [Getting Started](#getting-started) section if the menu does not appear), click on the <img align="center" width="100" height="25" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/compare_icon.PNG"> option, and you will be redirected to a zone where you can compare different scheduling algorithms.

<p align="center"><img width="500" height="250" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/compare_page.PNG"></p>

By clicking on either one of these <img align="center" width="200" height="25" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/algorithms_opt.PNG"> buttons, you decide which algorithms to run the analysis on. You can choose any number and combination of algorithms, but must choose at least one. A detailed overview of the available algorithms can be found in the [Algorithms Page](https://github.com/TechnionYearlyProject/SummitBTW/wiki/Algorithms). Next, you can choose (exactly) one map from the following <img align="center" width="200" height="25" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/map_opt.PNG"> options:
##### Available Maps:
- Single Junction: A simple map with just one junction - this is indeed the simplest, most straightforward case possible.
- Neighborhood: A more complicated map, which is intended to simulate a neighborhood.
- Big City: The most complicated case, which is intended to simulate a big city with many roads and intersections.
- Customized Map (not available for visualization): The customized map from created in the [previous section](#creating-custom-maps). If no map was created, the previously created map will be used.

Finally, you are ready to go! Hit the <img align="center" width="50" height="25" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/compare_button.PNG"> button, and wait until the results are ready. This might take a few moments. You will then be automatically directed to a page where you can see an analysis of the algorithms on the selected map. A detailed overview of the analysis is given in the [Statistics Page](https://github.com/TechnionYearlyProject/SummitBTW/wiki/Statistics).

These statistics can be viewed clearly in the analysis page opened after clicking the <img align="center" width="50" height="25" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/compare_button.PNG"> button. 
On the top-right corner of this page, the <img align="center" width="75" height="25" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/export_csv.PNG"> button can be found. Clicking this button will download a CSV file to your computer with the same statistics shown on the page.

## Simulation Visualization
In the left-hand sidebar menu (see the [Getting Started](#getting-started) section if the menu does not appear), click on the <img align="center" width="100" height="25" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/simulation_icon.PNG"> option, and you will be redirected to a zone where you can visualize a simulation on several maps with the desired scheduling algorithms.

You should now see the following page:
<p align="center"><img width="400" height="300" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/simulation_loading.PNG"></p>

Wait a few moments for the page to load, until you see the following screen:
<p align="center"><img width="400" height="300" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/simulation_loaded.PNG"></p>

Now, you can choose the configuration for the simulation you want to visualize. 

- Note: At any time, you are able to switch to full-screen mode by clicking on the <img align="center" width="75" height="25" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/sim_fullscreen.PNG"> button.

##### Choosing a Simulation Map
In order to pick a map, click on the <img align="center" width="100" height="25" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/sim_map_button.PNG"> button. 

A small window will roll open, like so: <img align="center" width="100" height="100" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/sim_map_choice.PNG">. A description of the available maps can be found in the [previous section](#available-maps). Choose your preferred map by clicking on it.

##### Choosing a Scheduling Algorithm
In order to pick a scheduling algorithm, click on the <img align="center" width="100" height="25" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/sim_algo_button.PNG"> button.

A small window will roll open, like so: <img align="center" width="100" height="100" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/sim_algo_choose.PNG">. 

A description of the available algorithms can be found in the [Algorithms Page](https://github.com/TechnionYearlyProject/SummitBTW/wiki/Algorithms). Choose your preferred algorithm by clicking on it.

In order to apply your selection, click on the <img align="center" width="100" height="25" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/sim_change.PNG"> button.
This could take a while (up to a minute), as the maps might be relatively big.

- When the simulation is ready, you should be able to zoom-in and zoom-out by scrolling the mouse-wheel. you should also be able to move the map around by clicking on it and dragging it to your desired location.
<p align="center"><img width="400" height="300" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/city_loaded.PNG"></p>

##### Running the Simulation
When the simulation is fully loaded, you can control it with the following buttons:
- <img align="center" width="100" height="25" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/sim_play.PNG"> - runs the simulation continuously. You should start seeing vehicles driving in the loaded map, like so:
<p align="center"><img width="400" height="300" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/city_run.PNG"></p>

- <img align="center" width="100" height="25" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/sim_stop.PNG"> - pauses the simulation run. This button Will appear after clicking on the "play" button in the same location.

- <img align="center" width="100" height="25" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/sim_next.PNG"> - runs a single simulation step.




