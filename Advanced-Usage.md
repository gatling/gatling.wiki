If you are here, you probably know a bit of Gatling. To show the advanced features of Gatling, we will continue to improve the scenario we developed in [Basic Usage](Basic-Usage). This scenario and the advanced one are available as examples in the Gatling bundle.

## Checks <a href="#wiki-checks" name="checks">#</a>
### What are they?
Checks are an important feature of Gatling, as you may have noticed, there are some added by the Recorder:

```scala
.exec(http("request_1")
      .get("/")
      .headers(headers_1)
      .check(status.is(302)) // This is our check!
  )
```

### Making sure that the scenario goes well
What if the login process succeeded (we actually got our 302 status code), but the page shown is an error page? (Custom 404 for example).

We would like to verify that we actually are viewing the list of our accounts. To do so, we will use a Regular Expression Check:

```scala
.exec(
  http("request_4")
    .get("/private/bank/accounts.html")
    .headers(headers_4)
    .check(regex("""<td class="number">ACC${account_id}</td>""").exists)
)
```

>Note: The ${account_id} syntax is the same as for the feeders, we will explain it right after.

Here, we verify that the string `"""<td class="number">ACC${account_id}</td>"""` is present in the body of the response we received.

For more information about Checks, see the [Checks reference section](Checks).

## The Session <a href="#wiki-session" name="session">#</a>

When a simulation is run, each user has its own session in Gatling. It is used by the engine to exchange data between requests, but you can also benefit from this session.

What if you want to make your scenario more dynamic? For now, we store the `account_id` in our Feeder, this is quite annoying, and could lead to complex file generation. We want to remove the `account_id` from our feeder and get it directly from the `Account Page`.

To do so, we can use the `saveAs(sessionKey: String)` method; it will save the value captured by the check into the session under the key `sessionKey`. Thanks to this feature, we can now change our [feeder](Feeders-Reference):

```
/* user_credentials.csv */
username,password
user1,password1
...
user10,password10
```

>Note: We use a different name, because now we only have the user's credentials.

```scala
/* Old Scenario */                                      |  /* New Scenario */
-------------------------------------------------------------------------------------------------------
feed(csv("user_information.csv"))                       |  feed(csv("user_credentials.csv"))
...                                                     |  ...
.check(                                                 |  .check(
  regex("""<td class="number">ACC${account_id}</td>""") |    regex("""<td class="number">ACC(\d+)</td>""")
  .exists                                               |      .saveAs("account_id")
)                                                       |  )
```

As you might have seen, we use an Expression Language to get values from the session. If you have used ELs from other languages, you can recognize the syntax: `${ variable }`. Here, variable represents the key of the session value we want to get.

>Note: We also removed the exists strategy which is actually a default automatically added if you don't explicitaly specify one.

## Conditional Execution <a href="#wiki-conditional-execution" name="conditional-execution">#</a>

You might have to execute different actions depending on a value in the session; to do so, you can use conditional execution. As an example, we could simulate that user7 is the only one to click on the logout button:

```scala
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
```

### Using Scala Functions <a href="#wiki-scala-functions" name="scala-functions">#</a>

`doIf` and `asLongAs` condition can be expressed using two strings that will be tested for equality (as shown in the previous example). It can also be expressed as a Scala Function of type `Session => Boolean`.

To illustrate this, we can simulate the opposite of the previous example; that is to say every user will click on `logout` except user7:

```scala
.doIf( (s: Session) => s.getAttribute("username") != "user7",
  chain
    ...
)
```

>Note: This version will be used in our scenario.

## Multi-Scenarios Simulations <a href="#wiki-multi-scenario" name="multi-scenario">#</a>

What if your web application is used by different kind of users? You might have administrators, users, advanced users, etc. We can easily simulate the use of the application by each of these groups; with Gatling, you can even simulate the use of the application by all these groups at the same time.

To do so, just define another scenario in your simulation file:

```scala
val scn = scenario("Scenario Name")
        ...

val otherScn = scenario("Other Scenario Name")
        ...
```

There you go, you have defined several scenarios in one simulation file. If you try to run this simulation like this, you'll notice that Gatling won't see the difference; indeed, you need to add this scenario to the List of scenarios to be simulated:

```scala
List(
  scn.configure.users(10).ramp(10).protocolConfig(httpConf),
  otherScn.configure.users(5).ramp(20).protocolConfig(httpConf)
)
```

>Note: As you can see, the `httpConf` can be reused for several scenarios.

If you want to delay the beginning of a scenario, you can use the method `delay(duration: Int)`:

```scala
otherScn.configure.users(5).ramp(20).delay(30).protocolConfig(httpConf)
```

With this configuration `otherScn` will start 30 seconds after `scn`.

## Simulation Modularization <a href="#wiki-modularization" name="modularization">#</a>

If you are to reuse scenarios in different simulations, you can modularize it thanks to the import mechanism of Scala. For example, in the previous example, we can split the simulation file into 2 scenario files, 1 header file and 1 simulation file:

    user-files/
    |_ simulations
       |_ advanced
          |_ AdvancedExampleSimulation.scala
          |_ Headers.scala
          |_ SomeOtherScenario.scala
          |_ SomeScenario.scala
       |_ basic
          |_ BasicExampleSimulation.scala

The content of the files are the following:

```scala
/* AdvancedExampleSimulation.scala */
package advanced
import com.excilys.ebi.gatling.core.Predef._
import com.excilys.ebi.gatling.http.Predef._
import com.excilys.ebi.gatling.jdbc.Predef._

class AdvancedExampleSimulation extends Simulation {
	def apply = {
		val urlBase = "http://excilys-bank-web.cloudfoundry.com"
		val httpConf = httpConfig.baseURL(urlBase)

		List(
			SomeScenario.scn.configure.users(10).ramp(10).protocolConfig(httpConf),
                        SomeOtherScenario.otherScn.configure.users(5).ramp(20).delay(30).protocolConfig(httpConf))
	}
}
```
```scala
/* SomeScenario.scala */
package advanced
import com.excilys.ebi.gatling.core.Predef._
import com.excilys.ebi.gatling.http.Predef._
import com.excilys.ebi.gatling.jdbc.Predef._
import Headers._

object SomeScenario {
  val scn = scenario("Scenario name")
    .exec(
      http("request_1")
        .get("/")
        .headers(headers_1)
        .check(status.is(302)))
        ...
}
```
```scala
/* SomeOtherScenario.scala */
package advanced
import com.excilys.ebi.gatling.core.Predef._
import com.excilys.ebi.gatling.http.Predef._
import com.excilys.ebi.gatling.jdbc.Predef._
import Headers._

object SomeOtherScenario {
  val otherScn = scenario("Other Scenario Name")
    .exec(
      http("other_request_1")
        .get("/")
        .check(status.is(302)))
        ...
}
```
```scala
/* Headers.scala */
package advanced

object Headers {
  val headers_1 = Map(
  ...
}
```
You can now run the simulation if you want and look at the generated reports. Description of simulation scripts is finished, we are now going to discuss some other features of Gatling.

## Maven Archetype <a href="#wiki-archetype" name="archetype">#</a>
To help Scala developers with the creation of Gatling simulations in Scala, we provide a Maven Archetype that will create a project with every dependencies set, and the ability to start Gatling Engine and Gatling Recorder from Eclipse.

Using this archetype to create your simulations allows you to use autocompletion while writing the simulations. Here are the Gatling Maven Archetype information:

    Catalog:
    http://repository.excilys.com/content/groups/public/archetype-catalog.xml
```xml
    <groupId>com.excilys.ebi.gatling.highcharts</groupId>
    <artifactId>gatling-highcharts-maven-archetype</artifactId>
```

## The end of the tutorial

That's it for the tutorial! You can learn more about Gatling reading the reference articles of this wiki (accessible from the right sidebar).

If you want to address specific problems, you might find what you need in the cookbook.

Happy Gatling!