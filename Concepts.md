# Concepts

## Scenarios 

### What is a scenario?
To represent users' behaviors, testers will have to define scenarios which will be written as Scala scripts and given to Gatling. These scenarios can be the result of measurements on the running application with analytic tools, or expected behavior from the future users of a new application. In any case, the creation of these scenarios are the key to meaningful results of the stress test.

A scenario represents a typical user's behavior, for example, in an e-commerce application, a standard scenario could be: 

1. Access home page
2. Select a category of product
3. Make a search in this category
4. Open a product description
5. Go back
6. Open another product description
7. Buy product
8. Log in
9. Confirm buying
10. Pay
11. Log out

This is a functional scenario, understandable by anyone. There can be as many scenarios as different use cases of the application. We can imagine a product comparator in the previous application, an admin panel too; each use case can be described as a scenario.

### Scenarios in Gatling
In Gatling, scenarios are represented as easy-to-maintain scripts in conjunction with a DSL ([Domain Specific Language](http://en.wikipedia.org/wiki/Domain-specific_language)). This allows fast writing of scenarios and easy understanding of existing scenarios. Here is a simple example of scenario written for Gatling:

    scenario("Standard User")
      .exec( http("Access Github").get("http://github.com") )
      .pause(2, 3)
      .exec( http("Search for 'gatling'").get("http://github.com/search").queryParam("q","gatling"))
      .pause(2))

As we can easily guess, this scenario:

* Is named "Standard User"
* Contains 2 HTTP Requests
* Contains 2 pauses

Pauses are here to simulate the reading or thinking time of the user. Indeed, when a user clicks on a link, the page has to be loaded and the user will read and decide what to do next.

The HTTP requests are the ones actually sent to the tested application when a user clicks on a button or a link. Each HTTP Request is easily read:

1. **Access Github** is a **GET** request pointing at **http://github.com**
2. **Search for 'gatling'** is a **GET** request pointing at **http://github.com/search?q=gatling**

For a complete description of scenarios, see [DSL Reference](https://github.com/excilys/gatling/wiki/DSL-Reference)

## Simulation

### Definition
A simulation is a load test. It is composed of different scenarios, each representing a typical user behavior. Here is an example of simulation definition:

    val stdUser = scenario("Standard User")...
    val admUser = scenario("Admin User")...
    val advUser = scenario("Advanced User")...
    
    runSimulations(
      stdUser.configure.users(2000).ramp(60),
      admUser.configure.users(5).ramp(400).delay(60),
      advUser.configure.users(500).ramp(200))

Each scenario is defined first, here, we have three scenarios representing _standard users_, _advanced users_ and _administrators_. For each population of users, the number of users is defined along with a **Ramp** and a **Delay**.

* The number of users is self explanatory: it consists in the number of users that will be simulated using this scenario.
* The **ramp** is used to simulate the progressive arriving of user on the application. _ramp(60)_ indicates that all users must be started within 60 seconds. Gatling will start each user at regular intervals; for example, if we have 60 users and a ramp of 60 seconds, a user will be started each second.
* The **delay** is used to define when the scenario will start regarding the beginning of the simulation. As shown below, in the previous simulation, the admUser scenario will start after the others with a delay of 60 seconds.

![Delay explained](delay_explained.png)

### Context
For each simulated user, there is a context of simulation. This context is accessible to one and only one user at runtime, it allows Gatling to store information while processing the scenarios, but is also allows testers to store data dynamically and use it in their requests, which will be presented with more details in the next sections.

## Feeders

When the tested application offers the possibility to have an account, tests should take this in consideration and use data to test log in, log out, actions allowed only for certain users, and so on. Gatling doesn't provide the tools to generate this test data, however, it allows you to take existing data and feed scenarios with these.

The currently supported way to do that is to use **feeders**. A feeder is composed of a CSV file in which every line contains the data for one user. Once you have this file, it is included in a simulation like this:

    val userInfo = new TSVFeeder("user_info", List("login", "password", "firstname"))
    stdUser.configure.users(2000).ramp(60).feeder(userInfo)

The file is named user\_info.tsv and contains three columns that will be accesible with keys _login_, _password_ and _firstname_.

Feeders values are stored in the simulation context for each user, which make it available during all the scenario.

## Captures & Checks

Each time a request is sent, a response is eventually sent by the server. Gatling is able to analyse this response and offers two different processing methods on it.

### Checks

A check is a response processor that captures some part of it and verifies that it is what the user expects. For example, when sending a HTTP request, one could expect a redirect; with a check, you can do such a verification by verifying that the status of the response is 30X.

These checks allow you to be sure that the results obtained during the simulation are not biaised by server malfunction. For example, Gatling could retrieve responses with good reponse times, but these response may not be what they should, therefore, the analysis you could make on the results given by Gatling may be wrong.

For now, Gatling provides checks on :

* HTTP Headers
* HTTP Status
* Regular Expressions
* XPath Expressions

>NB: Use checks with parsimony as they can cause performance degradation.

### Captures

Captures allow testers to store values in the context. These values can be account numbers or product names that you would use later in the scenario. This makes your scenarios dynamic, saving you from generating Gatling specific test data.

>NB: Captures are based on checks, therefore, if the value does not exist, the request will be considered as invalid.

## Reports

We are working very hard to provide our users with good charts and statistic analysis of the simulation. This section will be filled when we will be satisfied with our work.
