If you are here, you probably know a bit of Gatling. To show the advanced features of Gatling, we will continue to improve the scenario we developed in [Basic Usage](Basic-Usage). This scenario and the advanced one are available as examples in the Gatling bundle.

## Checks
### What are they?
Checks are an important feature of Gatling, as you may have noticed, there are some added by the Recorder:

    .exec(
      http("request_1")
        .get("/")
        .headers(headers_1)
        .check(status.eq(302))
    )

The `check` method is used to add Checks on the current request. A check captures data in the response and makes sure that it is what you expected. For instance, `status.eq(302)` verifies that the HTTP response status code is equal to 302 (Moved Temporarily). There are 4 kinds of checks:

* HTTP Response Status
* HTTP Headers
* HTTP Body with Regular Expressions
* HTTP Body with XPath Expressions

_Please note that if you don't explicitly specify a status check, Gatling will automatically perform a status.in(200 to 210)._

### Making sure that the scenario goes well
What if the login process succeeded (we actually got our 302 status code), but the page shown is an error page? (Custom 404 for example).

We would like to verify that we actually are viewing the list of our accounts. To do so, we will use a Regular Expression Check:

    .exec(
      http("request_4")
        .get("/private/bank/accounts.html")
        .headers(headers_4)
        .check(regex("""<td class="number">ACC${account_id}</td>""").exists)
    )

>Note: The ${account_id} syntax is the same as for the feeders, we will explain it right after.

Here, we verify that the string `"""<td class="number">ACC${account_id}</td>"""` is present in the body of the response we received. 

`exists` is the strategy of the Check; there are several ones: `notExists`, `eq`, `neq`, etc. For more information about Checks, see their [reference](Checks-Reference).

### Applying several checks on the same response

If you want to apply several checks on a response, you can pass all your checks as arguments of the `check`method:

```scala
check(status.eq(200), regex("""<td class="number">ACC${account_id}</td>""").exists)
```

## The Session <a href="#wiki-session" name="session">#</a>
When a simulation is run, each user has its own session in Gatling. It is used by the engine to exchange data between requests, but you can also benefit from this session.

What if you want to make your scenario more dynamic? For now, we store the `account_id` in our Feeder, this is quite annoying, and could lead to heavy file generation. We want to remove the `account_id` from our feeder and get it directly from the `Account Page`.

To do so, we can use the `saveAs(sessionKey: String)` method; it will save the value captured by the check into the session under the key `sessionKey`. Thanks to this feature, we can now change our [feeder](Feeders-Reference):

    /* user_credentials.csv */
    username,password
    user1,password1
    ...
    user10,password10

>Note: We use a different name, because now we only have the user's credentials.

    /* Old Scenario */                                      |  /* New Scenario */
    -------------------------------------------------------------------------------------------------------
    feed(csv("user_information.csv"))                       |  feed(csv("user_credentials.csv"))
    ...                                                     |  ...
    .check(                                                 |  .check(
      regex("""<td class="number">ACC${account_id}</td>""") |    regex("""<td class="number">ACC(\d+)</td>""")
        .exists                                             |      .saveAs("account_id")
    )                                                       |  )


As you might have seen, we use an Expression Language to get values from the session. If you have used ELs from other languages, you can recognize the syntax: `${ variable }`. Here, variable represents the key of the session value we want to get.

>Note: We also removed the exists strategy which is actually a default automatically added if you don't explicitaly specify one.

## Conditional Execution <a href="#wiki-conditional-execution" name="conditional-execution">#</a>
You might have to execute different actions depending on a value in the session; to do so, you can use conditional execution. 

Conditional execution is achieved with two methods:

* `doIf` - Used as a classical if statement
* `loop(...).asLongAs` - Used as a classical while statement

As an example, we could simulate that user7 is the only one to click on the logout button:

    .doIf("${username}", "user7",
      chain
        .exec(
          http("request_9")
            ...
        )
        .pause(0, 100, MILLISECONDS)
        .exec(
          http("request_10")
            ...
        )
    )

### Using Scala Functions <a href="#wiki-scala-functions" name="scala-functions">#</a>
`doIf` and `asLongAs` condition can be expressed using two strings that will be tested for equality (as shown in the previous example). It can also be expressed as a Scala Function of type `Session => Boolean`.

To illustrate this, we can simulate the opposite of the previous example; that is to say every user will click on `logout` except user7:

    .doIf( (s: Session) => s.getAttribute("username") != "user7",
      chain
        ...
    )

>Note: This version will be used in our scenario.

## Multi-Scenarios Simulations <a href="#wiki-multi-scenario" name="multi-scenario">#</a>
What if your web application is used by different kind of users? You might have administrators, users, advanced users, etc. We can easily simulate the use of the application by each of these groups; with Gatling, you can even simulate the use of the application by all these groups at the same time.

To do so, just define another scenario in your simulation file:

    val scn = scenario("Scenario Name")
            ...

    val otherScn = scenario("Other Scenario Name")
                ...

There you go, you have defined several scenarios in one simulation file. If you try to run this simulation like this, you'll notice that Gatling won't see the difference; indeed, you need to add this scenario to the runSimulations method:

    runSimulations(
      scn.configure users 10 ramp 10 protocolConfig httpConf,
      otherScn.configure users 5 ramp 20 protocolConfig httpConf
    )

>Note: As you can see, the httpConfig can be reused for several scenarios.

If you want to delay the beginning of a scenario, you can use the method `delay(duration: Int)`:

    otherScn.configure users 5 ramp 20 delay 30 protocolConfig httpConf

With this configuration `otherScn` will start 30 seconds after `scn`.

## Simulation Modularization <a href="#wiki-modularization" name="modularization">#</a>
If you are to reuse scenarios in different simulations, you can modularize it thanks to the `include(fileName: String)` method. For example, in the previous example, we can split the simulation file into 2 scenario files and 1 simulation file:

    user-files/
    |_ scenarios
       |_ advanced-script-example
          |_ scn_scenario.txt
          |_ otherScn_scenario.txt
       |_ advanced-script-example@default.txt
       |_ basic-script-example@default.txt

The content of the files are the following:

    /* advanced-script-example@default.txt */
    include("scn_scenario")
    include("otherScn_scenario")

    val baseUrl = "http://excilys-bank-web.cloudfoundry.com"
    val httpConf = httpConfig.baseURL(baseUrl)
    
    runSimulations(
      scn.configure users 10 ramp 10 protocolConfig httpConf,
      otherScn.configure users 5 ramp 20 delay 30 protocolConfig httpConf
    )

    /* advanced-script-example/scn_scenario.txt */
    val headers_1 = Map(...)
    ...

    val scn = scenario("Scenario Name")
          ...

    /* advanced-script-example/otherScn_scenario.txt */
    val otherScn = scenario("Other Scenario Name")
           ...

You can now run the simulation if you want and look at the generated reports. Description of simulation scripts is finished, we are now going to discuss some other features of Gatling.

## Scala Simulations and Maven Archetype

### Scala Simulations
We have defined and explained the easiest way to write simulations for Gatling: the `TXT` format. We also provide a `SCALA` format, allowing you to develop your simulations as Scala programs. The Scala simulations are stored in the same folder as the text ones, except that they end with `.scala`.

If you want to define several classes/objects to create your simulations, all you have to do is to put them in a folder that has the name of the simulation group; all the Scala compilation rules apply (packages, visibility, etc.):

    user-files/
    |_ scenarios/
       |_ my-simulation-group/
          |_ MyScenario.scala
       |_ my-simulation-group@default.scala

>**Attention**: You can **NOT** mix `TXT` and `SCALA` simulations in one simulation group.

Every Scala simulation file must contain a class named `Simulation` and extending `com.excilys.ebi.gatling.script.GatlingSimulation`:

    import com.excilys.ebi.gatling.core.Predef._ // Contains all scenario structure methods
    import com.excilys.ebi.gatling.http.Predef._ // Contains all HTTP related methods
    import com.excilys.ebi.gatling.script.GatlingSimulation

    class Simulation extends GatlingSimulation {
        val scn = scenario(...)
                ...

        runSimulations(...)
    }

### Maven Archetype
To help Scala developers with the creation of Gatling simulations in Scala, we provide a Maven Archetype that will create a project with every dependencies set, and the ability to start Gatling Engine and Gatling Recorder from Eclipse.

Using this archetype to create your simulations allows you to use autocompletion while writing the simulations. Here are the Gatling Maven Archetype information:

    Catalog:
    http://repository.excilys.com/content/groups/public/archetype-catalog.xml
```xml
    <groupId>com.excilys.ebi.gatling.highcharts</groupId>
    <artifactId>gatling-highcharts-maven-archetype</artifactId>
```
    

## Options in Gatling

Gatling can be configured and optimized in three ways:

* By the configuration files
* By command line options
* By $JAVA_OPTS environment variable

### Configuration files
There are two configuration files, the first, `logback.xml` allows you to configure the log level of Gatling. The second one, `gatling.conf` allows you to set configurable values for the Engine and the modules of Gatling; each value is described in the [default configuration file](https://github.com/excilys/gatling/blob/master/gatling-bundle/src/main/assembly/assembly-structure/conf/gatling.conf).

### Command Line Options <a href="#wiki-cli-options" name="cli-options">#</a>
Gatling can be started with several options listed below:

* **-nr** (**--no-reports**): Runs simulation but does not generate reports
* **-ro &lt;folderName&gt;** (**--reports-only &lt;folderName&gt;**): Generates the reports for the simulation in &lt;folderName&gt;
* **-cf &lt;fileName&gt;** (**--config-file &lt;fileName&gt;**): Uses &lt;fileName&gt; as the configuration file
* **-df &lt;folderName&gt;** (**--data-folder &lt;folderName&gt;**): Uses &lt;folderName&gt; as the folder where feeders are stored
* **-rf &lt;folderName&gt;** (**--results-folder &lt;folderName&gt;**): Uses &lt;folderName&gt; as the folder where results are stored
* **-bf &lt;folderName&gt;** (**--request-bodies-folder &lt;folderName&gt;**): Uses &lt;folderName&gt; as the folder where request bodies are stored

### $JAVA_OPTS
Default JAVA_OPTS are set in gatling.sh and gatling.bat, if you want to override them, you'll have to edit these files and replace whatever value you'd like to change in JAVA_OPTS.
