> This page is about Gatling 1. About Gatling 2, see [here](Gatling 2).

This page explains how Gatling can be configured

## Introduction <a href="#wiki-intro" name="intro">#</a>

Gatling can be configured and optimized in three ways:

* By the configuration files
* By command line options
* By `$JAVA_OPTS` environment variable

## Configuration files  <a href="#wiki-config-files" name="config-files">#</a>

### logback.xml
This file allows you to configure the log level of Gatling. For further information, you should have a look at [Logback Documentation](http://logback.qos.ch/manual/index.html).

> Note: In order to log requests and responses, uncomment the dedicated logger in the [default configuration file](https://github.com/excilys/gatling/blob/1.5.X/gatling-bundle/src/main/assembly/assembly-structure/conf/logback.xml).

### gatling.conf
This file allows you to set configurable values for the Engine and the modules of Gatling; each value is described in the [default configuration file](https://github.com/excilys/gatling/blob/1.5.X/gatling-bundle/src/main/assembly/assembly-structure/conf/gatling.conf).

If you don't specify an option in the configuration file, it will fall back to a default value. These values are also shown in the [default configuration file](https://github.com/excilys/gatling/blob/1.5.X/gatling-bundle/src/main/assembly/assembly-structure/conf/gatling.conf).

## Command Line Options <a href="#wiki-cli-options" name="cli-options">#</a>
Gatling can be started with several options listed below:

* **-nr** (**--no-reports**): Runs simulation but does not generate reports
* **-ro &lt;folderName&gt;** (**--reports-only &lt;folderName&gt;**): Generates the reports for the simulation log file located in &lt;gatling_home&gt;/results/&lt;folderName&gt;
* **-df &lt;folderAbsolutePath&gt;** (**--data-folder &lt;folderAbsolutePath&gt;**): Uses &lt;folderAbsolutePath&gt; as the folder where feeders are stored
* **-rf &lt;folderAbsolutePath&gt;** (**--results-folder &lt;folderAbsolutePath&gt;**): Uses &lt;folderAbsolutePath&gt; as the folder where results are stored
* **-bf &lt;folderAbsolutePath&gt;** (**--request-bodies-folder &lt;folderAbsolutePath&gt;**): Uses &lt;folderAbsolutePath&gt; as the folder where request bodies are stored
* **-sf &lt;folderAbsolutePath&gt;** (**--simulations-folder &lt;folderAbsolutePath&gt;**): Uses &lt;folderAbsolutePath&gt; as the folder where simulations are stored
* **-sbf &lt;folderAbsolutePath&gt;** (**--simulations-binaries-folder &lt;folderAbsolutePath&gt;**): Uses &lt;folderAbsolutePath&gt; as the folder where simulation binaries are stored
* **-s &lt;className&gt;** (**--simulation &lt;className&gt;**): Uses &lt;className&gt; as the name of the simulation to be run
* **-sd &lt;text&gt;** (**--simulation-description &lt;text&gt;**): Uses &lt;text&gt; as simulation description

## $JAVA_OPTS <a href="#wiki-java-opts" name="java-opts">#</a>
Default JAVA_OPTS are set in Gatling's launch scripts, if you want to override them, you'll have to edit these files and replace whatever value you'd like to change in JAVA_OPTS.

If you want to set additional JAVA_OPTS to Gatling, you can do so by defining the JAVA_OPTS before the gatling command:

```bash
~$ JAVA_OPTS="myAdditionalOption" bin/gatling.sh
```