In this quick start guide, you'll follow the minimal steps to have gatling up and running in no time.

## Getting Gatling
>_Disclaimer_: As we mainly use Unix environments to work on/with Gatling, Windows documentation may contain errors, please help us have it the right way :)

You can get Gatling [here](https://github.com/excilys/gatling/downloads) as a `.tar.gz` or `.zip` file.

## Requirements

Gatling is compiled with JDK6.
The launch scripts set up JVM options that may only be available since latest JDK6 versions.

## Installing Gatling

Installation of Gatling is done in two steps:

1. Unzip the downloaded bundle to a folder of your choice.
2. Add **execution** right on bin/gatling.sh (Unix only): `chmod +x bin/gatling.sh`

>**Windows users**: we recommend that you do not put Gatling in _Programs_ folder as there might be permission issues.

## Running Gatling

Gatling offers a command line interface (CLI) that can be run using the following command:

    ~$ $GATLING_HOME/bin/gatling.sh

>**Windows users**: you can double click on the gatling.bat file located in GATLING_HOME/bin

Once executed, you should see a menu with the simulation examples:

    -----------
    Gatling cli
    -----------
    
    Which scenario do you want to execute ?
    
    - advanced-script-example
        [0] default
    
    - basic-script-example
        [1] default

To run a simulation, simply type the number of the simulation you want to run and... voila!

>Note: If Gatling does not work as expected, see our [FAQ](FAQ).

## Going further

This is how Gatling works, now you have to write your own simulations. We provide you with several resources to learn how to do it.

* The sample simulation scripts in the `user-files` folder will give you a sneak peek of what Gatling scripts look like
* The [Using Gatling Page](Basic-Usage) explains how to write a simulation and run it
* The [Advanced Usage Page](Advanced-Usage) goes deeper and describes advanced features of Gatling
* The [DSL Reference](DSL-Reference) lists (almost) all methods usable in Gatling scripts
