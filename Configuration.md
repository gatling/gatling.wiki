This page explains how Gatling can be configured

## Introduction <a href="#wiki-intro" name="intro">#</a>

Gatling can be configured and optimized in three ways:

* By the configuration files
* By command line options
* By `$JAVA_OPTS` environment variable

## Configuration files  <a href="#wiki-config-files" name="config-files">#</a>

### logback.xml
This file allows you to configure the log level of Gatling. For further information, you should have a look at [Logback Documentation](http://logback.qos.ch/manual/index.html).

### gatling.conf
This file allows you to set configurable values for the Engine and the modules of Gatling; each value is described in the [default configuration file](https://github.com/excilys/gatling/blob/master/gatling-bundle/src/main/assembly/assembly-structure/conf/gatling.conf).

If you don't specify an option in the configuration file, it will fall back to a default value. These values are also shown in the [default configuration file](https://github.com/excilys/gatling/blob/master/gatling-bundle/src/main/assembly/assembly-structure/conf/gatling.conf).

## Command Line Options <a href="#wiki-cli-options" name="cli-options">#</a>
Gatling can be started with several options listed below:

* **-nr** (**--no-reports**): Runs simulation but does not generate reports
* **-ro &lt;folderName&gt;** (**--reports-only &lt;folderName&gt;**): Generates the reports for the simulation in &lt;folderName&gt;
* **-cf &lt;fileName&gt;** (**--config-file &lt;fileName&gt;**): Uses &lt;fileName&gt; as the configuration file
* **-df &lt;folderName&gt;** (**--data-folder &lt;folderName&gt;**): Uses &lt;folderName&gt; as the folder where feeders are stored
* **-rf &lt;folderName&gt;** (**--results-folder &lt;folderName&gt;**): Uses &lt;folderName&gt; as the folder where results are stored
* **-bf &lt;folderName&gt;** (**--request-bodies-folder &lt;folderName&gt;**): Uses &lt;folderName&gt; as the folder where request bodies are stored
* **-sf &lt;folderName&gt;** (**--simulations-folder &lt;folderName&gt;**): Uses &lt;folderName&gt; as the folder where simulations are stored
* **-sbf &lt;folderName&gt;** (**--simulations-binaries-folder &lt;folderName&gt;**): Uses &lt;folderName&gt; as the folder where simulation binaries are stored
* **-s &lt;fileNames&gt;** (**--simulations &lt;fileNames&gt;**): Uses &lt;fileName&gt; as the names of the simulations to be run (comma separated)


## $JAVA_OPTS <a href="#wiki-java-opts" name="java-opts">#</a>
Default JAVA_OPTS are set in Gatling's launch scripts, if you want to override them, you'll have to edit these files and replace whatever value you'd like to change in JAVA_OPTS.

If you want to set additional JAVA_OPTS to Gatling, you can do so by defining the JAVA_OPTS before the gatling command:

```bash
~$ JAVA_OPTS="myAdditionalOption" bin/gatling.sh
```