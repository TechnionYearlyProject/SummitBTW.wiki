This page provides detailed instructions on how to install the projects different modules. 

It is highly recommended that one follows the exact order of installation instructions in order to successfully run the project.

## Contents
1. [Cloning the Project](#cloning-the-project)
2. [Python](#python)
3. [SUMO](#sumo)

## Cloning the Project
As a first step, clone this repository to your computer by running the following command:

`git clone https://github.com/TechnionYearlyProject/SummitBTW.git`

## Python
This project requires installing Python 3.6 or higher. If you do not have Python installed on your computer, we recommend installing it with [Anaconda](https://www.anaconda.com/download/).

Install the required Python packages by running the following commands:

```bash
cd SummitBTW

pip install -r requirements.txt
pip install pandas
pip install gevent
pip install prettytable
```

## SUMO
In order to install SUMO, [download](http://www.sumo.dlr.de/userdoc/Downloads.html) the version suitable for your OS and follow the installation instructions shown there.

Make sure you have an environment variable `SUMO_HOME` with the path to the directory SUMO was installed in (e.g. `C:\Program Files (x86)\DLR\Sumo\`).

Add `$SUMO_HOME\tools\` (e.g. `C:\Program Files (x86)\DLR\Sumo\tools\`) to the environment variable `PYTHONPATH`.