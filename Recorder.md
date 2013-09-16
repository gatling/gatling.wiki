> This page is about Gatling 1. About Gatling 2, see [here](Gatling 2).

## Introduction <a href="#wiki-intro" name="intro">#</a>
Gatling Recorder is a module which can help writing scenarios for Gatling. Indeed, it could be annoying to write a full scenario from scratch, that's why this module has been created.

This tool acts as a proxy between your browser and the web application you'd like to write a scenario for. Therefore, all you need to do is to navigate through your application as any user would do to record a scenario.

Currently, it is developed in Java and uses different libraries:

* Netty for non blocking I/O
* Velocity for the template engine

## How to run it ?
The recorder is launched thanks to a launch script (as is the engine):

```bash
~$ $GATLING_HOME/bin/recorder.sh
```

When done, the configuration interface will appear, allowing you to set the different parameters of the recorder.

## Configuration <a href="#wiki-config" name="config">#</a>

![Configuration frame](img/recorder-configuration_frame.png)

### Local ports <a href="#wiki-ports" name="ports">#</a>
The recorder can log HTTP and HTTPS requests, therefore, it can listen on two ports, one for each protocol.

**_Configuring your browser <a href="#wiki-browser-config" name="browser-config">#</a>_**

To use the recorder, you have to configure your browser so that it uses the recorder as a proxy. To do so, use the "Settings" menu of the browser.

![Browser settings](https://github.com/excilys/gatling/wiki/img/recorder-browser_settings.png)

In the "Advanced settings" tab, click on "Network" (or "Connection") and change the settings to the recorder ports for HTTP and HTTPS. Update also the "No Proxy for" setting so that it fits your need.

![Browser advanced settings](img/recorder-browser_advanced_settings.png)

> Note: HTTPS port isn't mandatory if you don't plan to use an HTTPS connection.

### Outgoing proxy <a href="#wiki-proxy" name="proxy">#</a>
If you must access your web application through a proxy, you can set it up in this section. As the configuration of local ports, two different ports can be defined for the outgoing proxy (HTTP & HTTPS).

> Note: If HTTP and HTTPS are on the same port for the outgoing proxy, you need to explicitly specify both.

### Filters <a href="#wiki-filters" name="filters">#</a>
One may want not to log certain requests, or only some of them. For this purpose, the recorder provides filters that can will be applied on the requests' URI passing through it.

To select whether the requests should be discarded or logged if their URI matches a filter, you can choose which strategy should be used:

* **_NONE:_** Doesn't apply any filter one the requests, even if there are some declared;
* **_EXCEPT:_** Allows all requests to be logged **except** those which filters apply on the URI;
* **_ONLY:_** Allows **only** requests, which URI matches one of the filters, to be logged.

Press the `+` button to add filters. Once a filter is in the table, you can choose the type of the pattern:

* **_Java:_** The classic regular expression implemented with Java;
* **_Ant:_** A more user-friendly pattern.

> **Example:** To exclude all css files with Ant pattern, specify: `/**/*.css`. The easiest way is to specify: `*.css`, but this pattern will exclude all css files located **only** at the root of the path.

The `-` button is used to delete one or more entries in the table. The right click is also defined to remove directly one or many entries at the same time.

![Filters delete](img/recorder-filters_delete.png)

The 'Clear' button removes all filters.

### Output <a href="#wiki-output" name="output">#</a>
Once you have recorded all the requests you wanted, the recorder will save them as a Gatling scenario. Therefore, you need to specify in which folder the generated scenario(s) will be saved. You can either write the path of the folder yourself, or use the `browse` button to get the required folder.

>Note: If you specify a non-existing folder, Gatling Recorder will create it for you. Therefore, the specified path must be writable. Don't make mistakes ;-).

### Preferences <a href="#wiki-pref" name="pref">#</a>
Next to the `Start` button, you'll find a "Save preferences" checkbox. If selected, all the configuration settings will be saved in the `gatling-recorder.ini` file located in your home directory.

The next time the recorder will run, all the configuration will be imported automatically from this file.

> Note: To remove saved preferences, delete the `gatling-recorder.ini` file. But if it's just for a one-time run, use the `Clear` button and unselect the "Save preferences" checkbox.

### Start <a href="#wiki-start" name="start">#</a>
Once everything has been configured, press the `Start` button to launch the recorder.

## Running... <a href="#wiki-running" name="running">#</a>

![Running frame](img/recorder-running_frame.png)

### Recorded Events <a href="#wiki-events" name="events">#</a>
As you navigate through your application, the recorder will log three kinds of events:

* **_Requests_**: The requests sent by your browser
* **_Pauses_**: The time between each request
* **_Tags_**: These are markers that you can set manually

#### Request Events
Even though all requests sent by your browser are transfered by the recorder, only those passing through filters are shown in the list of events and will be saved in the scenarios.

When you click on a request, information about this request and its response are respectively shown in the "Request" and "Response" text areas located below the list of events.

If the request contains a body, it will be displayed in the last text area labeled "Request Body".
The recorder automatically saves request bodies in a folder located in the output folder defined earlier.

In the list of executed events, requests are displayed like this: `Request Method | Request URI`

>**Example:** `GET | http://www.ebusinessinformation.fr/`

#### Pause Events
Pauses are automatically calculated during the scenario between two requests logged by the recorder. Depending on the scale of the duration, two types of precision will be used:

* If the pause duration is less than 1 second, the precision will be of +/- 100ms;
* If the pause duration is more than 1 second, the precision will be of +/- 1s.

In the list of executed events, pauses are displayed like this: `PAUSE | BETWEEN XXunit AND XXunit`

>**Example:** `PAUSE | BETWEEN 4s AND 5s`

#### Tag Events
To make your scenario more understandable, you can add tags, they will appear as comments in the scenario: `/* my tag */`

To add a tag, fill in the text field provided and press the `Add` button. After that, the tag will be displayed in the list below.

>**Example:** `TAG | my tag`

### Clear
The `Clear` button removes all logged events. It allows you to restart the recording from scratch.

### Stop
When you have finished recording your scenario, press the `Stop` button to save it in the different formats defined in the configuration.

## A word about recording over HTTPS  <a href="#wiki-https" name="https">#</a>

The recorder ships its own auto signed certificate. 

* If the browser hasn't already registered a certificate for this domain, it will automatically prompt asking for accepting Gatling's certificate. Note that browsers only do so for the certificate of the main url, note for the resources loaded in the page, such as images hosted on a secured external CDN. If you have such resources, you'll have to first browse manually to these other domains in order to accept Gatling's certificate for them. Gatling will list all secure domains that you browse in order to help you register certificates (note that it can't tell apart already accepted certificates, and to be accepted ones).
* If the browser has already registered a validated certificate for this domain, the browser will detect Gatling as a security breach (well, that's what man-in-the-middle softwares are usually about) and will refuse to load the page. If so, you have to remove the trusted certificate from you your browser's keystore.

## Command Line Options
For those who prefer the command line, command line options can be passed to the gatling-recorder:

* **_-lp_**: Local port (alias = "--local-port")
* **_-lps_**: Local SSL port (alias = "--local-port-ssl")
* **_-ph_**: Outgoing proxy host (alias = "--proxy-host")
* **_-pp_**: Outgoing proxy port (alias = "--proxy-port")
* **_-pps_**: Outgoing proxy SSL port (alias = "--proxy-port-ssl")
* **_-of_**: Output folder for results (alias = "--output-folder")
* **_-rbf_**: Folder for requests bodies (alias = "--request-bodies-folder")
* **_-cn_**: Name of the generated class (alias = "--class-name")
* **_-pkg_**: Package of the generated class (alias = "--package")
* **_-enc_**: Encoding used in the Recorder (alias = "--encoding")
* **_-fr_**: Enable "Follow Redirects"  (alias = "--follow-redirect")

>Note: Command line options override saved preferences.