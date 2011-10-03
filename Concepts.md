# Concepts

## Scenarios 

### What is a scenario?
To represent users' behaviors, testers will have to define scenarios which will be written as Scala scripts and given to Gatling. These scenarios can be the result of measurements on the running application with analytic tools, or expected behavior from the future users of a new application. In any case, the creation of these scenarios are the key to meaningful results of the stress test.

A scenario represents a typical users behavior, for example, in an e-commerce application, a standard scenario could be: 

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
In Gatling, scenarios are represented as easy-to-maintain scripts in conjunction with a DSL (Domain Specific Language). This allows fast writing of scenarios and easy understanding of existing scenarios. Here is a simple example of scenario written for Gatling:

    scenario("Standard User")
      .doHttpRequest(
        "Access Github",
        get("http://github.com"))
      .pause(2, 3)
      .doHttpRequest(
        "Search for 'gatling'",
        get("http://github.com/search") withQueryParam ("q","gatling"))
      .pause(2))

As we can easily guess, this scenario:

* Is named "Standard User"
* Contains 2 HTTP Requests
* Contains 2 pauses

Each HTTP Request is easily read:

1. **Access Github** is a **GET** request pointing at **http://github.com**
2. **Search for 'gatling'** is a **GET** request pointing at **http://github.com/search?q=gatling**

For a complete description of scenarios, see [TODO]

## Simulation

### Definition
A simulation is a stress test. It is composed of different scenarios, each representing a typical user behavior. Here is an example of simulation definition:

    val stdUser = scenario("Standard User")...
    val admUser = scenario("Admin User")...
    val advUser = scenario("Advanced User")...

    val stdUserCfg = configureScenario(stdUser) withUsersNumber 2000 withRampOf 60
    val admUserCfg = configureScenario(admUser) withUsersNumber 5 withRampOf 400 startsAt 50
    val advUserCfg = configureScenario(advUser) withUsersNumber 500 withRampOf 200

    runSimulations(stdUserCfg, admUserCfg, advUserCfg)

Each scenario is defined first, here, we have three scenarios representing _standard users_, _advanced users_ and _admins_. For each population of users, the number of users is defined with a **Ramp** and a **Start time** (which has a default of 0s).

The Ramp is used to simulate the progressive arriving of user on the application. _withRampOf 60_ indicates that all users must be started within 60 seconds. Gatling will start each user at regular intervals; for example, if we have 60 users and a ramp of 60 seconds, a user will be started each second.

### Context
For each simulated user, there is a context of simulation. This context is accessible to one and only one user at runtime, it allows Gatling to store information while processing the scenarios, but is also allows testers to store data dynamically and use it in their requests, which will be presented with more details in the next sessions.

## Feeders

When the application offers the possibility to have an account, tests should take this in consideration and use data to test log in, log out, actions allowed only for certain users, and so on. Gatling doesn't provide the tools to generate this test data, however, it allows you to take existing data and feed scenarios with these.

The currently supported way to do that is to use **feeders**. A feeder is composed of a CSV file in which every line contains the data for one user. Once you have this file, it is included in a simulation like this:

    val userInfo = new TSVFeeder("user_info", List("login", "password", "firstname"))

    stdUserCfg = configureScenario(stdUser) withUsersNumber 2000 withRampOf 60 withFeeder userInfo

The file is named user\_info.tsv and contains three columns that will be accesible with keys _login_, _password_ and _firstname_.

Feeders values are stored in the simulation context for each user, which make it available in the rest of the scenarios.

## Captures & Checks

Coming soon...

## Reports

Coming soon...