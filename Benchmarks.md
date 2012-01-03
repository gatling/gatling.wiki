Gatling is brand new, but why would you choose it? After all, there are lots of tools out there that are well known: JMeter, LoadUI, The Grinder, Tsung, etc.

On this page, we will provide data that shows why we made Gatling, and why we think you should use it.

## The Test Protocol
### The Tested Application
The tested application is the same as the application hosted on CloundFoundry. It's an e-banking application developed by [eBusiness Information](http://www.ebusinessinformation.fr/), [Excilys Group](http://www.excilys.com). Indeed, it was developed with performance and code quality in mind, which lead to a quite fast and responsive application. It is available here on [Github](https://github.com/excilys/excilys-bank).

We haven't used our hosted application on CloudFoundry for different reasons; principally to avoid the bandwidth dispersion. 

The computer which plays the role of the host has the same configuration as the computer which uses the injector (hyper-threaded quad-core processor @ 2.80Ghz & 6Go RAM). The application was the same, except the number of users, and was deployed on an Apache Tomcat 7. The database was a PostgreSQL in version 7 and was reinitialized after each run.

Tomcat was run with specific JVM options:

    -XX:+UseThreadPriorities -XX:ThreadPriorityPolicy=42
    -Xms512M -Xmx512M -Xmn100M -Xss128k
    -XX:+HeapDumpOnOutOfMemoryError -XX:+AggressiveOpts
    -XX:+OptimizeStringConcat -XX:+UseFastAccessorMethods
    -XX:+UseParNewGC -XX:+UseConcMarkSweepGC -XX:+CMSParallelRemarkEnabled
    -XX:SurvivorRatio=8 -XX:MaxTenuringThreshold=1 -XX:CMSInitiatingOccupancyFraction=75
    -XX:+UseCMSInitiatingOccupancyOnly

### The Injector Machine Configurations

To make the benchmark as representative as possible, we used the injector on two different configurations:

* A desktop class computer equipped with a hyper-threaded quad-core processor and 6Go RAM.
* A laptop class computer equipped with a dual-core processor and 4Go RAM.

### The Simulation
Our scenario is the following:

1. The user accesses to the login page
2. The user enters its credentials and logs in
3. The user is redirected to its accounts list
4. The user accesses to the operations of its first listed account
5. A request is sent by the browser to get these operations
6. The user accesses to the card operations of the same account
7. A request is sent by the browser to get these operations
8. The user accesses the form to perform a transfer
9. The user enters the required information and performs the transfer
10. The user is then redirected to its account list
11. The user logs out
12. The user is redirected to the login page

The resulting simulation, with 1500 users and a ramp of 200s, should be 716 seconds (11'56") long (without the average response time).

## Gatling's results
The first step was to create the scenario. You can see it here, to appreciate its simplicity.

Once the simulation finished, we measured its duration and got the following results:

                        | Desktop | Laptop |   Theoretical duration |
    --------------------|---------|--------|------------------------|
    Simulation duration |  10'16" | 10'17" |          11'56"        |

As you can see, the duration of the simulation run by Gatling is almost identical to the theoretical one.

## Gatling vs. JMeter

### JMeter
JMeter is an Apache project currently available in version 2.5. It is one of the most popular stress tool. It's user interface is based solely on a rich GUI.

### User Experience
This scenario has been created for JMeter and Gatling. First notable difference, the Gatling script takes about 120 lines while the JMeter one is about 750 lines long. 

Our testers, new to both Gatling and JMeter found that JMeter was harder to learn and use than Gatling to create the scenarios, in spite of the use of a proxy for both tools.

Having a GUI seems to be an advantage over scripts or even code. The problem with JMeter's GUI is its richness: functionalities are hard to find.

### JMeter's results
Once the simulation finished, we measured its duration and got the following results:

                        |    OS   |    VM   |   Theoretical duration |
    --------------------|---------|---------|------------------------|
    JMeter with 2 nodes |  10'19" |  32'26" |          10'16"        |
    Gatling             |  10'16" |  10'17" |          10'16"        |

As you can see, the duration of the simulation run by JMeter on a powerful machine is quite good, even if we can see the beginning of a time drift. As a matter of fact, the drift got really bigger on a less powerful machine: more than 22 minutes late!

### Conclusions
JMeter can load test your application, no doubts about it; it has helped many people for many years. The problem with JMeter is the validity of the results. You might think that everything went well, your application handled the 1200 users without crashing. But the time drift of JMeter - due to the 1 user = 1 Thread paradigm - led to a perceived load smaller than what you expected before launching the simulation.