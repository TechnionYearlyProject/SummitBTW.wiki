If you are looking to quickly use our product, this is exactly the place for you. In moments, you will be able to run full traffic simulations, compare different scheduling algorithms, and with no installation requirements at all.

## Contents
- [Getting Started](#getting-started)
- [Comparing Schedulers](#comparing-schedulers)
    * [Statistics](#statistics)
- [Simulation Visualization](#simulation-visualization)

## Getting Started
Open your favorite web browser, and enter the following address: [summitbtw.azurewebsites.net](http://summitbtw.azurewebsites.net/). That's it! You are now ready to run some simulations.

If you want to compare the performance of different scheduling algorithms, head over to the [Comparing Schedulers](#comparing-schedulers) section. If you want to run a simulation visually, head over to the [Simulation Visualization](#simulation-visualization) section.

## Comparing Schedulers
After entering the website, you should be able to see a menu section on the left side of the screen, like so:
<img align="center" width="200" height="200" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/menu.PNG">

If you do not see this menu, click on the menu icon <img align="center" width="25" height="25" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/menu_icon.PNG"> on the top left corner of the screen, and the menu slider will pop open.

Now, click on the <img align="center" width="100" height="25" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/compare_icon.PNG"> option, and you will be redirected to a zone where you can compare different scheduling algorithms.

<p align="center"><img width="400" height="200" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/compare_page.PNG"></p>

By clicking on either one of these <img align="center" width="200" height="25" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/algorithms_opt.PNG"> buttons, you decide which algorithms to run the analysis on. You can choose any number and combination of algorithms, but must choose at least one. A detailed overview of the available algorithms can be found [here](https://github.com/TechnionYearlyProject/SummitBTW/wiki/Design-and-implementation#the-scheduling-algorithm). Next, you can choose (exactly) one map from the following <img align="center" width="200" height="25" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/map_opt.PNG"> options:
- Single Junction: A simple map with just one junction - this is indeed the simplest, most straightforward case possible.
- Neighborhood: A more complicated map, which is intended to simulate a neighborhood.
- Big City: The most complicated case, which is intended to simulate a big city with many roads and intersections.

Finally, you are ready to go! Hit the <img align="center" width="75" height="25" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/compare_button.PNG"> button, and wait until the results are ready. This might take a few moments. You will then be automatically directed to a page where you can see an analysis of the algorithms on the selected map. A detailed overview of the analysis is give in the following section.

### Statistics
In order to evaluate and compare the performance of different scheduling algorithms, we provide three statistical measures for each simulation:
- Time Loss (seconds): The time lost due to driving below the ideal speed (which is different for each road and vehicle).
Scheduled stops do not count.
- Duration (seconds) : The time vehicles needed to accomplish their routes.
- Route Length (meters): The length of the vehicles' routes. This measure is dependent only on the simulation map, not on the chosen scheduling algorithm.

For each measure, we provide four statistical values:
- Total: The sum of this measure for all vehicles in the simulation.
- Average: The average of the measure over all vehicles in the simulation.
- Min: The minimum value of this measure between the vehicles in the simulation.
- Max: The maximum value of this measure between the vehicles in the simulation.

These statistics can be viewed clearly in the analysis page opened after clicking the <img align="center" width="75" height="25" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/compare_button.PNG"> button. 
On the top-right corner of this page, the <img align="center" width="75" height="25" src="https://github.com/TechnionYearlyProject/SummitBTW/blob/master/materials/wiki/export_csv.PNG"> button can be found. Clicking this button will download a CSV file to your computer with the same statistics shown on the page.

## Simulation Visualization