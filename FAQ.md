If you are here, chances are that Gatling does not work as expected. To help you fixing the problem, here is a list of common problems and their solutions.

**<a href="#gatling-highcharts-split" name="gatling-highcharts-split">Q</a>: Why the hell did you move gatling-highcharts into a dedicated project?**

Highcharts and Highstock are javascript libraries whose licence is not open-source friendly. We pay licence fees so that we can package and distribute them and let people use them **for free**, but this module can't be open sourced.

We really want to keep as much code as possible under Apache 2, so we move the reports generation library implementation into a [separate project](https://github.com/excilys/gatling-highcharts).

If anyone can come with an Apache 2 licenced solution that's as sexy and plug-and-play as Highcharts and Highstock, we'd gladly make it the default implementation and integrate it into the main project!

See [Licence section](https://github.com/excilys/gatling/wiki/License)

**<a href="#gatling-highcharts-split2" name="gatling-highcharts-split2">Q</a>: I built from sources and got a java.lang.NoClassDefFoundError: com/excilys/ebi/gatling/charts/component/impl/ComponentLibraryImpl**

See up here, the Highcharts based charts implementation is hosted in a separate project. You have to build it too, and what you are trying to run is probably the `gatling-charts-highcharts`bundle.

**<a href="#wiki-stack-overflow" name="stack-overflow">Q</a>: When I launch my simulation, I get a StackOverflowError, What can I do?**

It is likely that your simulation contains a very long method chain. You can follow this [advice](https://github.com/excilys/gatling/issues/345#issuecomment-3449721) and cut your simulation or increase in the launch script the stack memory size with the `-Xss` switch.

**<a href="#wiki-grizzly" name="grizzly">Q</a>: How do I set up the Grizzly provider instead of the Netty one?**

Gatling comes by default with Netty, but one can configure it to use Grizzly instead:

* download the jars for Grizzly, for exemple on [maven central](http://search.maven.org):
  * org.glassfish.grizzly/grizzly-framework
  * org.glassfish.grizzly/grizzly-http
  * org.glassfish.grizzly/grizzly-websockets
  * org.glassfish.gmbal/gmbal-api-only
  * org.glassfish.external/management-api
* drop those jars in Gatling lib dir
* configure Gatling to use Grizzly instead of Netty: change Netty into Grizzly in gatling.conf in conf directory

**<a href="#wiki-warmup" name="warmup">Q</a>: I get a "Connection timed out: no further information to http://gatling-tool.org", what happens?**

Since 1.2.0, Gatling has an option for sending a request in order to warm up the engine and have more precise statistics during the run. This option is enabled by default and `http://gatling-tool.org` is the default url.

If Gatling can't reach out this url either because you don't have a connection, or because it requires a proxy configuration, you'll get this stacktrace.

Either disable this feature, or change the target url. See documentation [here](https://github.com/excilys/gatling/wiki/HTTP#wiki-auto-warmup).

**<a href="#wiki-class-size" name="class-size">Q</a>: The compiler complains my Simulation class is too big**

Scala classes have the same limitations as Java ones. For example, the amount of code inside a method can't exceed 64ko.

If you are in this case (for example, you recorded a big maven installation), you should consider refactoring things a little bit.

If you want to achieve modular and maintainable scenarios, you should consider externalizing processes as chains in other Scala objects.

If you don't care about maintainability but just want to quickly play what you recorded, you can move the chains outside of the `apply` method. Also consider changing them from `val` to `lazy val` if you have multiple Simulations in your directory.

**<a href="#wiki-maven-log" name="maven-log">Q</a>: How can I override the maven-gatling-plugin log level?**

* either set a JVM param `-Dlogback.configurationFile=/path/to/config.xml`
* or add a `logback-test.xml` or `logback.groovy` to your classpath that will have precedence over the embedded `logback.xml` file

**<a href="#wiki-http-caching" name="http-caching">Q</a>: I don't get the number of HTTP requests I expect?**

Are you sure that some requests are not being cached? Gatling does its best to simulate real users behavior, so HTTP caching is enabled by default.

Depending on your use case, you might either realize that the number of requests is actually perfectly fine, or you might want to [disable caching](https://github.com/excilys/gatling/wiki/HTTP#wiki-caching).

**<a href="#wiki-scheduler" name="scheduler">Q</a>: Does Gatling have a scheduler?**

No, and it won't. We consider this is not a task for a stress tool. We provide a Jenkins plugin, and it's easy to call the Gatling launch scripts from the scheduler of your choice.

**<a href="#wiki-multiple-simulations" name="multiple-simulations">Q</a>: Can Gatling launch several simulations sequentially?**

No. It was possible in old versions, but it caused tons of problems, so we removed this feature. However, just like scheduling, that's something very easy to achieve outside Gatling. For example, one can configure [multiple executions](http://maven.apache.org/guides/mini/guide-default-execution-ids.html) of the Gatling maven plugin, or multiple Jenkins jobs. 

**<a href="#wiki-simulation-log" name="simulation-log">Q</a>: What's the meaning of the 4 longs in simulation.log file?**

Those are currently:

1. first byte sent timestamp
2. last byte sent timestamp
3. first byte received timestamp
4. last byte received timestamp

A timestamp is of course the number of milliseconds since epoch.

* response time (in ms) = 4 - 1
* latency (in ms) = 3 - 2

Beware that the format of this file is an implementation details of the FileDataWriter/FileDataReader combo, so it might be subject to changes.

**<a href="#wiki-elb" name="elb">Q</a>: Using Amazon Elastic Load Balancing?**

See [this page](http://aws.amazon.com/articles/1636185810492479).

> DNS Resolution
If clients do not re-resolve the DNS at least once per minute, then the new resources Elastic Load Balancing adds to DNS will not be used by clients. This can mean that clients continue to overwhelm a small portion of the allocated Elastic Load Balancing resources, while overall Elastic Load Balancing is not being heavily utilized. This is not a problem that can occur in real-world scenarios, but it is a likely problem for load testing tools that do not offer the control needed to ensure that clients are re-resolving DNS frequently.

Basically, Gatling/JVM's DNS cache has to tuned. A solution is to add `-Dsun.net.inetaddr.ttl=0` to the command line.

**<a href="#wiki-xss" name="xss">Q</a>: Can't compile long scenarios**

Scenarios use method chaining **a lot**. The longer the chain, the bigger the stack size required by the compiler to compile them. This parameter can be increased with the `-Xss` JVM parameter.

Since 2M3, Gatling forks a new process for running so compiler, so that one can tune JVM differently for compiler and running. The compiler JVM can be tuned with a parameter in `gatling.conf` file named [`gatling.core.zinc`](https://github.com/excilys/gatling/blob/2.0.0-M3a/gatling-core/src/main/resources/gatling-defaults.conf#L44).

**<a href="#wiki-download" name="download">Q</a>: I don't have permissions to download binaries on Google Drive**

The files are definitively public. There's 99,99% chances that you're logged with a Google entreprise account and Google permissions get messed up. Just log off and you'll be able to download just fine. 

**<a href="#wiki-bad_record_mac" name="bad_record_mac">Q</a>: I get some "bad_record_mac" Exceptions over SSL**

This seems to be a Hostpot JDK7 bug and affects all Java programs, for example: https://github.com/rubygems/rubygems.org/issues/615.

OpenJDK 7 and Hostpot JDK8 seem to be fine.

**<a href="#wiki-method-too-large" name="method-too-large">Q</a>: I have a HUGE simulation and I get a "Method too large" compile error**

In Java and Scala, there's a method size limit. Here, the method is your `Simulation` constructor.

Typically, you have to move your chains out of your Simulation class, for example into `object`s.

```scala

object ChainLibrary1 {
  val chain1 = ???
  val chain2 = ???
  ...
  val chain100 = ???
}

object ChainLibrary2 {
  val chain101 = ???
  val chain102 = ???
  ...
  val chain150 = ???
}

class MyVeryBigSimulation {

  import ChainLibrary1._
  import ChainLibrary2._

  val scn = scenario("Name").exec(chain1, ..., chain150)
  ...
}
```

**<a href="#wiki-dandling-connections" name="dandling-connections">Q</a>: I have dandling connections**

This issue has been reported once, and preferring IPv4 fixed it:

```
-Djava.net.preferIPv4Stack=true
```

**<a href="#wiki-cant-find-solution" name="cant-find-solution">Q</a>: I haven't found my problem listed, What can I do?**

Your problem might be new, you can ask for a solution on our [Google Group](https://groups.google.com/forum/#!forum/gatling)