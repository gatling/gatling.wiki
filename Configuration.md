Gatling can be configured and optimized in three ways:

* By the configuration files
* By command line options
* By $JAVA_OPTS environment variable

## Configuration files
There are two configuration files, the first, `logback.xml` allows you to configure the log level of Gatling. The second one, `gatling.conf` allows you to set configurable values for the Engine and the modules of Gatling; each value is described in the [default configuration file](https://github.com/excilys/gatling/blob/master/gatling-bundle/src/main/assembly/assembly-structure/conf/gatling.conf).

## Command Line Options <a href="#wiki-cli-options" name="cli-options">#</a>
Gatling can be started with several options listed below:

* **-nr** (**--no-reports**): Runs simulation but does not generate reports
* **-ro &lt;folderName&gt;** (**--reports-only &lt;folderName&gt;**): Generates the reports for the simulation in &lt;folderName&gt;
* **-cf &lt;fileName&gt;** (**--config-file &lt;fileName&gt;**): Uses &lt;fileName&gt; as the configuration file
* **-df &lt;folderName&gt;** (**--data-folder &lt;folderName&gt;**): Uses &lt;folderName&gt; as the folder where feeders are stored
* **-rf &lt;folderName&gt;** (**--results-folder &lt;folderName&gt;**): Uses &lt;folderName&gt; as the folder where results are stored
* **-bf &lt;folderName&gt;** (**--request-bodies-folder &lt;folderName&gt;**): Uses &lt;folderName&gt; as the folder where request bodies are stored

## $JAVA_OPTS
Default JAVA_OPTS are set in gatling.sh and gatling.bat, if you want to override them, you'll have to edit these files and replace whatever value you'd like to change in JAVA_OPTS.