Thanks to this plugin, you can track a Gatling simulation launched by the Maven plugin in Jenkins.

## Getting Gatling Jenkins plugin <a href="#wiki-download" name="download">#</a>

You can get Gatling Jenkins plugin as a `.hpi` file [here](https://github.com/excilys/gatling/downloads).

Source code is hosted in a dedicated project: [gatling-jenkins-plugin](https://github.com/excilys/gatling-jenkins-plugin).

>**Warning**: Don't get confused, the Github buttons `Download as zip` and `Download as tar.gz` are for downloading the sources! To download the binaries, use the links below them.

## Installing Gatling Jenkins plugin in Jenkins <a href="#wiki-installation" name="installation">#</a>

You can install the plugin by following the official Jenkins documentation [here](https://wiki.jenkins-ci.org/display/JENKINS/Plugins#Plugins-Howtoinstallplugins).

## Configuring Gatling Jenkins plugin in the job configuration <a href="#wiki-configuration" name="configuration">#</a>

If you want to execute and track a Gatling simulations from Jenkins :

1. Create a job that will execute the Gatling simulation through the [Gatling Maven plugin](Maven-plugin)

2. Configure a post-build action that will track the simulation through the Gatling Jenkins plugin

To configure the plugin post-build action follow these few steps :

1. Add a Gatling Jenkins plugin post-build action :
![Gatling Jenkins plugin configuration - Step 1](img/gatling-jenkins-plugin-configuration-step-1.png)

2. Fill the "Output directory prefix" field with the prefix of the output directories of your simulation. For instance if your your output directories are : _mysimulation-20120924141227, mysimulation-20121015175258, and so on..._ Fill the field with _mysimulation_.
![Gatling Jenkins plugin configuration - Step 2](img/gatling-jenkins-plugin-configuration-step-2.png)

3. Add some unstable or fail conditions. If one of the conditions threshold is exceeded, the build is marked respectively unstable or failed.  
![Gatling Jenkins plugin configuration - Step 3](img/gatling-jenkins-plugin-configuration-step-3.png)

## Using Gatling Jenkins plugin <a href="#wiki-usage" name="usage">#</a>

* As soon as you have configured your job and launched a first build, you'll notice two things on your project dashboard : a new entry in the left summary : Gatling, and a new graph showing a performance trend.
![Gatling Jenkins plugin usage - Project dashboard](img/gatling-jenkins-plugin-usage-1.png)

* If you click on the Gatling entry from the project page, you'll access more detail trend graphs, and links to the Gatling reports for each build.
![Gatling Jenkins plugin usage - Project trend graphs](img/gatling-jenkins-plugin-usage-2.png)

* Finally if you click on the Gatling entry from a build page, you'll have a quick access to the Gatling report of this build.
![Gatling Jenkins plugin usage - Gatling report integration](img/gatling-jenkins-plugin-usage-3.png)