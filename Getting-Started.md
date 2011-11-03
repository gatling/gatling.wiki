In this quick start guide, you'll follow the minimal steps to have gatling up and running in no time.

## Getting Gatling

>_Disclaimer 1_: Gatling will be publicly available by the end of november, then the first stable version will be released. You can follow the ongoing development [here](https://github.com/excilys/gatling/issues?milestone=1&state=open).


>_Disclaimer 2_: As we mainly use Unix environments to work on/with Gatling, Windows documentation may contain errors, please help us have it the right way :)

## Installing Gatling

Installation of Gatling is done in two steps.

1. Unzip the downloaded bundle to a folder of your choice.

>**Windows users**: we recommend that you do not put Gatling in _Programs_ folder as there might be permission issues.

2. Set the GATLING_HOME environment variable. GATLING_HOME represents the path to the folder in which Gatling is installed, this folder contains the LICENCE file

 * **Linux users**: Open `~/.bashrc` and add the following line at the end of the file: `export GATLING_HOME=/path/to/your/gatling/folder` with the right path to gatling.
 * **Windows users**: Open the control panel, then go into `System > Advanced Settings > Environment Variables`. create a new Environment variable named GATLING_HOME and set to the folder in which Gatling is. 
 
Restart your terminal, that's it ! Now you can run Gatling.

## Running Gatling

Gatling offers a command line interface (CLI) that can be run using the following command :

    ~$ $GATLING_HOME/bin/gatling.sh

>**Windows users**: you can double click on the gatling.bat file located in GATLING_HOME/bin

Once executed, you should see a menu with the sample simulations (to update when released):

    -----------
    Gatling cli
    -----------
    
    Which scenario do you want to execute ?
    
    - sample-scala-simulation
        [0] default
    
    - sample-script-simulation
        [1] default

To run a simulation, simply type the number of the simulation you want to run and... voila !

## Going further

This is how Gatling works, now you have to write your own simulations. We provide you with several resources to learn how to do it.

* The sample simulation scripts in the `user-files` folder will give you a sneak peek of what Gatling scripts look like
* The [Basic Usage Page](https://github.com/excilys/gatling/wiki/Using-Gatling) explains how to write a simulation and run it
* The [Advanced Usage Page](https://github.com/excilys/gatling/wiki/Advanced-Usage) goes deeper and describes advanced features of Gatling
* The [DSL Reference](https://github.com/excilys/gatling/wiki/DSL-Reference) lists (almost) all methods usable in Gatling scripts
