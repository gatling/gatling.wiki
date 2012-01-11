# Introduction

## Why Gatling?

Gatling was born from the observation that the commonly used stress test tools don't have the required performance to stress nowadays applications. Moreover, any Java developer who used these tools was confronted with one of these situations:

* We can fire the tests only three times, because the license for LoadRunner is way too expensive...
* Oh my ! The structure of the pages has changed, we have to modify the whole script via the GUI, let's start clicking...
* Sigh! The customer chose to use OpenSTA, we do not have any choice but to use Windows VMs...
* JMeter cannot take that much load (strange, isn't it ?), we have to make a cluster of JMeters and monitor the application AND the tool to be sure that the failure doesn't come from JMeter...
* The Grinder failed because of a memory leak, it's too hard to debug when you're not a Python developer...

## So, why use Gatling?

### Gatling is efficient
Gatling uses actors and async IO, so it's far more efficient that one-thread-per-user based solutions.
It gives more accurate results with far less memory and CPU usage.
What's the point in having to run the stress tool with more horse power than the target application?!

### Gatling scripts are elegant and concise
Simulation scripts should be written in a concise and user-friendly manner so that they can be handled by a version control system.
Why is that? Because performing performance tests should be part of the release process, so a version of a scenario is to be bound to a version of the application sources, and one should be able to perform diffs between versions.
This can't be achieved if the script are actually huge dumps of XML that can only be read from a specific GUI.
Gatling provides a concise, elegant and easy to learn [syntax](DSL-Reference).

### Gatling scripts are code
The standard DSL should be sufficient for most use cases.
However, this DSL is actually written in Scala, on top of an open functional API.
As a consequence, it can be easily [extended](Advanced-Usage#wiki-scala-functions) with very few basic knowledge: no need to be a Scala hacker.

### Gatling charts are meaningful
We try our best to provide charts with meaningful information and will continue to do so with regards to user feedback.
These charts use javascripts libraries to give a rich user experience.

### Gatling is free
Even if Gatling is not fully open source (due to dependencies [licences](License)), it is completely free of charge!

## User scenarios

Gatling isn't just a stress tool that sends load to your application. The aim of Gatling is to provide results that mean something: knowing that my application can handle 3000 users doing these actions is better than knowing that it can handle 300 requests per second.

Moreover, when testing an application for performance, there are a lot of situations that can introduce problems: Garbage collector (if using a language that has one), memory used by sessions, database load, etc.

The adequate solution for the tester is to provide scenarios representing a supposed way of using the website and then ask the tool to simulate these scenarios with a defined number of users, incremental loading, etc.

This is the solution chosen by Gatling. These scenarios are scripts that you can write with any text editor, or, if you want to have autocompletion, with a Scala aware IDE. Here is an example of a very simple scenario:

```scala
scenario("Standard User")
  .exec( http("Access Github") get("http://github.com") )
  .pause(2, 3)
  .exec( http("Search for 'gatling'") get("http://github.com/search") queryParam("q","gatling") )
  .pause(2)
```

Scenarios are explained in the [documentation](Basic-Usage)

## Gatling's model

### Actors

Gatling doesn't use the **1 thread = 1 user** paradigm. As a matter of fact, this is too hard for the JVM to handle hundreds of threads correctly with respect to the scenario written by the tester, especially when it comes to pauses that are often done with `Thread.sleep()` method, which is everything but precise and a waste of resources.

The model used in Gatling is the actor model which consists in asynchronous parallel computing. This is achieved by independent entities named actors which have:

* A Mailbox
* A Computation Unit

Actors communicate with each other by sending messages to other actors' mailboxes. The computation unit consumes the message and executes the action required. It carries on as long as it receives messages.

The actor model is an easy way to do parallel computing, without the hassle of managing threads, locks etc. Plus, its asynchronous nature makes it very powerful, scalable and easy to understand.

The Scala library used to implement this model is [Akka](http://akka.io).

### Scala
Scala is a powerful language that sits on the JVM, it puts together Object and Functional paradigms. If it was chosen, it is, in the first place, for being the language of choice to work with Akka. The Scala interpreter (REPL) was also really helpful for making highly customizable scripts.

Indeed, one can add functions, store values in variables, and so on to create his scenarios. This is one of the great features of Gatling.

### Asynchronous HTTP Client

To take advantage of the asynchronous nature of the actor model, and to optimize performances, Gatling uses an asynchronous HTTP Client library which is named after its purpose: [Async HTTP Client](http://github.com/sonatype/async-http-client). We use [Netty](http://www.netty.io) as the underlying HTTP client, as it implements asynchronous requests.

### VTD-XML

Another field needs optimization, it is the XPath parser. As a matter of fact, most parsers load the XML document in memory and creates in DOM in memory, leading to big memory usage which Gatling wants to avoid, as an efficient application. For this purpose, we use VTD-XML, an XML parsing library that loads the XML document in memory but do not create the DOM, it creates index instead, leading to big memory savings and small copy times.

>VTD-XML is provided in a module appart from Gatling as VTD-XML is [licensed](License) under the GPL.

### Javascript Charting library

For report vizualisation, Gatling uses the Highstock and Highcharts javascript libraries.