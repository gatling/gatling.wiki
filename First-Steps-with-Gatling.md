Here you are, waiting to know all about Gatling and all its secrets to achieve incredibly powerful performance testing. This page and the next one will guide you through most of the features of Gatling. You'll learn about simulations, scenarios, feeders, recorder, loops, scala functions, etc. But don't worry, this won't be painful, we'll take care of you during this journey through the amazing Gatling!

Our mission during these two pages will be to test an e-banking application hosted on Cloud Foundry. We will first decide what scenario we want to create, then, we'll create it thanks to the Gatling Recorder and run it to see how the application behaved during the performance test.

## The tested application
For you to understand better what we will present in this documentation, we have deployed an e-banking application named 'excilys-bank' [on Cloud Foundry](http://excilys-bank-web.cloudfoundry.com) to allow you to test Gatling and the scenarios we will build in the next steps.

This application was developed by [eBusiness Information, Excilys Group] (http://www.ebusinessinformation.fr) to serve as a testing base for Gatling's performances. Indeed, it was developed with performance and code quality in mind, which lead to an quite fast and responsive application. It is available [here on Github](https://github.com/excilys/excilys-bank).

The main features available in this application are:

* Session management (login, logout)
* Accounts visualization
* Operations visualization by month
* Cards Operations visualization by month
* Transfers visualization and transfer performing

## Planning the test
To test the performance of this application, we'd like to create scenarios representative of what really happens when users navigate it. So we tried to imagine what a real user would do with our application, shrank it and we got the following:

1. The user accesses to the application
2. The user enters its credentials and logs in
3. The user accesses to the details of one of its accounts
4. The user accesses to the operations of the previous month
5. The user logs out

>Note: If the scenario was shrunk it is to be the clearest possible in the rest of this documentation.

Now that we have decided what would be the common use of our application, we can create the scenario for Gatling.

## Gatling Recorder
To ease the creation of scenarios, we will use [Gatling Recorder](Gatling-Recorder), a tool provided with Gatling that allows you to record your actions on a web application and export them as Gatling scenarios.

This tool is launched with the following command:

    java -jar $GATLING_HOME/recorder/gatling-recorder-1.0.0.jar

>Note: if the jar extension is associated with the java command on your OS, you can simply launch it double clicking on it.

### Configuration
Once launched, you get the following graphical interface, which shows the configuration we used to record our scenario:

![Gatling Recorder - Configuration Frame](img/recorder-configuration_frame.png)

After configuring the recorder, all you have to do is to start it and configure your browser to use Gatling Recorder's proxy.

>Note: For information about how to configure your browser, you can check out the [Recorder's documentation](Gatling-Recorder#wiki-browser-config).

### Recording the scenario
All we have to do now is to play our scenario on our application. Gatling Recorder will log every useful request. This is what we have done:

1. Go to the website: http://excilys-bank-web.cloudfoundry.com/
2. Authenticate using these credentials:
 * username = `user1`
 * password = `password1`
3. Click on `PERSONNAL_CHECKING`
4. Click on the previous month (for us it was November as we were in December)
5. Log out

>Note: Try to act as a user, don't jump from one page to another without taking the time to read; this will make your scenario closer to real user behavior.

When you have finished to play the scenario, you can click on `Stop`, and your first Gatling scenario will be created by the recorder. Its name will be `YYYYMMDDHHMMSS_scenario@default_txt.txt`

The structure of the file name is and **must** be the following:

    YYYYMMDDHHMMSS_scenario  @   default_txt      .      txt
    -----------------------      -----------             ---
                 |                     |                  |
         Simulation Group       Simulation Name     Simulation Type

* The simulation group allows you to group simulations by tested application for example
* The simulation name allows you to find and execute the simulation easily
* The simulation type can be `txt` or `scala`

The Gatling scenario corresponding to our example is available in the folder `user-files/simulations` of your Gatling installation under the name `basic-script-example@default.txt`.

## Gatling scenario explained
So now you've got a file with some mysterious dialect written in it. Nice! but... what does this mean? Don't worry, we are going to decrypt these bizarre words for you :-)

The file contains 4 different parts:

* The HTTP protocol configuration
* The headers definition
* The scenario definition
* The simulation definition

### HTTP protocol configuration
The first part of the file contains the configuration of the HTTP protocol. As it is a basic one, it just defines the base URL that will be prepended to all paths in the scenario definition. Here, the base URL is `http://excilys-bank-web.cloudfoundry.com`.

The HTTP Configuration is stored as a Scala value so that we can set it later in the simulation definition.

### Headers definition
As you'll see later, when we define the scenario for Gatling, we can provide the headers used for each request sent to the server. As the file was generated by the recorder, all headers are declared in the beginning of the file and used in the scenario definition.

Headers are declared as Scala Maps:

      Headers Definition  |       Example from generated scenario
    --------------------------------------------------------------------------------------------------------
    val myHeaders = Map(  | val headers_1 = Map(
       KEY1 -> VALUE1,    |   "Accept" -> "text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8",
       KEY2 -> VALUE2,    |   "Accept-Charset" -> "ISO-8859-1,utf-8;q=0.7,*;q=0.7",
       ...                |   ...
     )                    | )

### Scenario definition
After the headers definition, you'll find the scenario definition. This definition has a name because you can define [several scenarios in the same simulation](Advanced-Usage#wiki-multi-scenario); it is usually stored in a Scala value: `val scn = scenario("Name of my Scenario")...`

The scenario structure is basically made of two methods: `exec` and `pause`. The first one is used to describe an action, usually a request sent to the tested application; the second one is used to simulate the thinking time of the user between pages. 

The pause time can be fixed, but, in the aim of making the scenario as close to reality as possible, it is set randomly between two values. These values were computed by the recorder as we navigated through the application: `pause(12, 13)`

>Note: The short pause durations that you can see are times between two requests sent automatically by your browser.

HTTP requests are defined as follows in a scenario:

        Structure of a Request              |          Example from generated scenario
    ------------------------------------------------------------------------------------
    http( REQUEST NAME )                    |       http("request_3")
      .METHOD( URI )                        |         .post("/login")
      [.headers( REQUEST HEADERS )]         |         .headers(headers_3)
      [.queryParam( KEY, VALUE )]           |         .param("username", "user1")
      [.param( KEY, VALUE )]                |         .param("password", "password1")

The example above produces a POST HTTP request that authenticate the user with its credentials :
    
    POST http://excilys-bank-web.cloudfoundry.com/login 
    Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
    Accept-Charset: ISO-8859-1,utf-8;q=0.7,*;q=0.7
    Accept-Encoding: gzip,deflate
    Accept-Language: fr,en-us;q=0.7,en;q=0.3
    Host: excilys-bank-web.cloudfoundry.com
    Keep-Alive: 115
    User-Agent: Mozilla/5.0 (X11; U; Linux i686; en-US; rv:1.9.2.17) Gecko/20110422 Ubuntu/9.10 Firefox/3.6.17
    Content-Length: 33
    Content-Type: application/x-www-form-urlencoded
    Referer: http://excilys-bank-web.cloudfoundry.com/public/login.html

    username=user1&password=password1

### Simulation definition
The last part of the file contains the simulation definition, this is where you define the load you want to inject to your server, eg:

    runSimulation(
        scn.configure users 1 protocolConfig httpConf
    )

Here Gatling will simulate **one user** behaving as we did. The protocolConfig is also added to the simulation to set the base URL.

### Long scenarios <a href="#wiki-long-scenarios" name="long-scenarios">#</a>
>Since v1.0.2

In case of long scenarios (more than 50 requests), the recorder will split them in chains:

```scala
[...]

val chain_1 = chain.exec(...)...
val chain_2 = chain.exec(...)...

val scn = scenario("My Scenario")
            .insertChain( chain_1 )
            .insertChain( chain_2 )

[...]
```

You should be aware that if you have a long chain of methods, the Scala compiler will need more stack memory to be able to compile it (See [FAQ](FAQ#wiki-stack-overflow)). That is why the recorder splits the scenario when saving it.

## More users = more load!
So, this is great, we can load test our server with... one user! We are going to increase the number of users to show you another great feature of Gatling: the feeders.

### Increasing the number of users
To increase the number of simulated users, all you have to do is to change the configuration of the simulation as follows:

    scn.configure users 10 protocolConfig httpConf

>Note: Here we set only 10 users, because we don't want to flood our test web application, please be kind and don't crash our CloudFoundry instance ;-)

### Configure your OS
Depending on your OS, you might have to tweak a few options so that you can massively open new sockets.
For example, on Linux, you imperatively have to increase the number of files you can open with ulimit -n.

### Ramping for the win!
If you want to simulate 3 000 users, you don't want them to start at the same time. Indeed, they are more likely to connect to your web application gradually. Gatling provides the `ramp` option to describe this phenomenon. The value of the ramp indicates in how much time the users must be started:

    scn.configure users 10 ramp 10 // One user every second
    scn.configure users 10 ramp 20 // One user every two seconds
    scn.configure users 1000 ramp 100 // One user every 100ms

In our scenario, we will set a ramp of 10 seconds.

### Dynamic values with Feeders <a href="#wiki-dynamic-values-feeders" name="dynamic-values-feeders">#</a>
We have set our simulation to run 10 users, but they all use the same credentials. Wouldn't it be nice if every user could use its own credentials? Gatling provides a way to achieve this with Feeders. 

Feeders are data sources containing all the values you want to use in your scenarios. There are several types of Feeders, the simpliest being the CSV Feeder: this is the one we will use in our test. Feeders will be explained in details in the [Feeders Reference](Feeders-Reference). 

Here are the feeder we use and the modifications we made to our scenario:

    /* user_information.csv */
    username,password,account_id
    user1,password1,4
    user2,password2,7
    ...
    user10,password10,34

    /* Scenario */
    .feed(csv("user_information.csv"))
    .exec(
      http("request_3")
        .post("/login")
        .param("username", "${username}")
        .param("password", "${password}")
        .headers(headers_3)
        .check(status.eq(302))
    )
    ...
    .exec(
      http("request_5")
        .get("/private/bank/account/ACC${account_id}/operations.html")
        .headers(headers_5)
    )

>Note: the ${...} expression are part of Gatling EL described in [Advanded Usage](Advanced-Usage#wiki-session).

>Note: We could have used `param("username")` as it is a shortcut for `.param("username", "${username}")` as explained in [Gatling HTTP Reference](Gatling-HTTP#wiki-post-parameters).

## Repeating actions
Most of the users of web applications will repeat actions while navigating. To represent this behavior, Gatling brings **loops** to you. These loops can be conditioned by either a number of repetitions, a time limit or a condition:

    loop(
      chain // Chains are sequences of actions that can be included in some places of the scenarios
        .exec( http(...) ... )
        .pause(...)
    )
    .times(10) // Will repeat the actions 10 times
    OR
    .during(20, SECONDS) // Will repeat the actions for at least 20s

>Note: For more information about conditional loops, you can check the [reference](Scenario-Components#wiki-loop).

In our scenario, we will set a loop with 5 iterations after the login:

    .exec(
      http("request_3")
        ...
    )
    .pause(0, 100, MILLISECONDS)
    .loop(
      chain
        .exec(
          http("request_4")
            ...
        )
        ...
        .exec(
          http("request_8")
            ...
        )
        .pause(6, 7)
    ).times(5)

## Running the simulation
Great! We have completely defined our first scenario, now we want to run it with Gatling. To do so, all we have to do is to move the file in `user-files/simulations/` and run Gatling as seen in [Getting Started](Getting-Started).

Choose your simulation and press **Enter** to run it! Here is what we did:

![Gatling's Command Line](img/cli_gatling_basic_usage.png)

## Analyzing the simulation <a href="#wiki-analyze-simulation" name="analyze-simulation">#</a>
When the simulation is done, Gatling generates reports for you to be able to analyze what happened during the simulation and detect performance caveats in your application.

There are 3 types of reports:

* Active Sessions
* Number of requests per second
* A detailed report for each request

### Active Sessions
This report simply shows the number of active sessions (or active users) per second during the simulation:

![Active Sessions Report](img/active_sessions_basic_usage.png)

>Note: As we will see in [Advanced Usage](Advanced-Usage#wiki-multi-scenario), there might be several sessions corresponding to the different scenarios used in the simulation.

### Number of Requests per Second
This report shows the number of requests per second that Gatling sent to your application. This gives you an idea of the load that was generated during the simulation.

![Requests per Second Report](img/requests_basic_usage.png)

### Request Details
These reports contain 3 charts and some statistics about the request they present:

![Request Details Report](img/req_details_basic_usage.png)

The first one shows the indicators, a simple chart that gives you a sneak peek of the responsiveness of this request.

The second one represents the evolution of the response time of this request during the simulation.

The last one is bit more sophisticated; it represents the response time over the number of requests sent per second. This gives you an idea about the behavior of your request against the load of your server.

## Going Further
That's it for the basics, you can now write simple scenarios and load test basic applications, but there is more in Gatling. To discover and learn the advanced features of Gatling, read [Advanced Usage](Advanced-Usage).
