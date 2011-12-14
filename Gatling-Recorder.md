## Introduction
Gatling Recorder is a module which can help writing scenarios for Gatling. Indeed, it could be annoying to write a full scenario from scratch, that's why this module has been created.

This tool acts as a proxy between your browser and the web application you'd like to write a scenario for. Therefore, all you need to do is to navigate through your application as any user would do to record a scenario.

Currently, it is developed in Java and uses different libraries:

* Netty for non blocking I/O
* Velocity for the template engine



## How to run it ?
As Gatling Recorder is an independent module, it's packaged as a JAR that can be executed as a standalone application.

Extract the archive of gatling-bundle and move into the recorder directory. Gatling Recorder can be launched with this command line:

`java -jar gatling-recorder-1.0.0.jar`

When done, the configuration interface will appear, allowing you to set the different parameters of the recorder.

## Configuration

![Configuration frame](https://github.com/excilys/gatling/wiki/img/recorder-configuration_frame.png)

### Local ports
Two different ports on which the recorder will listen can be defined. The first one for HTTP and the other for HTTPS.

Configure your browser to make it use the recorder as a proxy.

To do so, use the "Settings" menu of the browser.

![Browser settings](https://github.com/excilys/gatling/wiki/img/recorder-browser_settings.png)

> Note: This is for Mozilla Firefox v3.6 on Ubuntu. This may be a little different contingent on operating system or browser and versions.

In the "Advanced settings" tab, click on "Network" (or "Connection") and change the settings to the recorder ports for HTTP and HTTPS.

![Browser advanced settings](https://github.com/excilys/gatling/wiki/img/recorder-browser_advanced_settings.png)

> Note: HTTPS port isn't mandatory if you don't plan to use an HTTPS connection.

### Outgoing proxy
The outgoing proxy is optional but should be used by users who don't have direct access to the Internet.

As the configuration of local ports, two different ports can be defined for the outgoing proxy.

> Note: If HTTP and HTTPS are on the same port for the outgoing proxy, you need to specify explicitly both.

### Filters
Filters allow to apply different patterns on the URI of requests in order to save or not requests for the final scenario.

The "Apply method" represent the general behavior of the recorder with these filters. There are 3 kinds of "Apply method" :

* **_All:_** Doesn't apply any pattern on the URI, even if there are declared patterns
* **_Except:_** Allows all requests to be recorded **EXCEPT** those which patterns apply on the URI
* **_Only:_** Allows **ONLY** requests, which URI matches one of the patterns, to be recorded

Press the "+" button to add filters. Once a filter is in the table, you can choose the type of the pattern.

* **_Java:_** The classic regular expression implemented with Java
* **_Ant:_** A more user-friendly pattern

> **Example:** To exclude all css files with Ant pattern, specify: `/**/*.css`. The easiest way is to specify: `*.css`, but this pattern will exclude all css files located **only** at the root of the path.

The "-" button is used to delete one or more entries in the table. The right click is also defined to remove directly one or many entries at the same time.

![Filters delete](https://github.com/excilys/gatling/wiki/img/recorder-filters_delete.png)

The 'Clear' button reset the filters.

### Results
Scenario(s) that will be generated from the recorder need to be saved. A path to an existing folder must be specified. A full path can be written in the textfield provided or select an existing directory with the help of the 'Browse' button.

> Note: If a full path is written, the directories must exist, the recorder won't create them for you.

Currently, the recorder can generate scenarios in two kinds of format.

* _Text_
* _Scala_

### Preferences
Before starting the recorder, there is a "Save preferences" checkbox. If selected, all the configuration will be saved in a 'gatling-recorder.ini' file located in your home directory.

The next time the recorder will run, all the configuration will be imported automatically.

> Note: To simply remove saved preferences, delete the "recorder.ini" file. But if it's just for a specific record, use the 'Clear' button and unselect the "Save preferences" checkbox.

### Start
Once everything configured, press the "Start" button to launch the recorder.

> Note: The configuration loaded by the recorder will be displayed if you specify the 'INFO' or lower log level in the "logback.xml".

## Running...

![Running frame](https://github.com/excilys/gatling/wiki/img/recorder-running_frame.png)

### Events
Currently, there are three kinds of events:

* _Tag_
* _Pause_
* _Request_

### Tag
Set tags in a scenario to be more comprehensible on what has been done at a moment during the record.

Tags are set like comments in the scenario :

`/* my tag */`

To enter a tag, fill in the textfield provided and press the "Set" button. After that, the tag will be displayed in the list below which contains all executed events. In the list of executed events, tags are displayed like this:

**Example:** `TAG | my tag`

### Requests
Only requests which go through the list of filters defined in the configuration are shown.

> Note: All requests are executed.

When you click on a request, informations about this request and her response are respectively shown in the "Request" and "Response" textareas located below the list of executed events.

If the request contains a body, it will be displayed in the last textarea labeled "Request Body".
The recorder automatically save request bodies in a folder located in the result path defined earlier.

In the list of executed events, requests are displayed like this: `Request Method | Request URI`

**Example:** `GET | http://www.ebusinessinformation.fr/`

### Pauses
Pauses are automatically calculated during the scenario. On each request, which go through the list of filters, we subtract the time of the last received response from the current time of the new executed request.

If the pause is less than 1 second, we create a random pause with : pause length +/- 100 milliseconds.

If the pause is more than 1 second, we create a random pause : pause length +/- 1 second.

In the list of executed events, pauses are displayed like this: `PAUSE | BETWEEN XXunit AND XXunit`

**Example:** `PAUSE | BETWEEN 4s AND 5s`

### Clear
The "Clear" button cleans all the running state. His behavior is like if the recorder was just started.

### Stop
When the scenario is finished, simply press the "Stop" button to automatically save the scenario in the different formats defined in the configuration.

The results will be saved in the directory defined during the configuration of the recorder.

## Command Line Options

Command line options can be passed to the gatling-recorder:

* **_-lp_**: Local port (alias = "--local-port")
* **_-lps_**: Local SSL port (alias = "--local-port-ssl")
* **_-ph_**: Outgoing proxy host (alias = "--proxy-host")
* **_-pp_**: Outgoing proxy port (alias = "--proxy-port")
* **_-pps_**: Outgoing proxy SSL port (alias = "--proxy-port-ssl")
* **_-of_**: Output folder for results (alias = "--output-folder")
* **_-rbf_**: Folder for requests bodies (alias = "--request-bodies-folder")
* **_-text_**: Save scenario as Text (default if nothing specified)
* **_-scala_**: Save scenario as Scala
* **_-run_**: Skip the configuration frame (need to set '**_-of_**', listens on 8000 & 8001)
* **_-eclipse_**: Define the package for the projet which will use the gatling archetype (advanced usage)

> Note: Command line options override the saved preferences.