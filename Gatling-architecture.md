## Projects and Modules
The complete Gatling suite is made of 3 Maven projects and 9 Maven modules as illustrated below.

![Gatling Maven Structure](img/maven_structure.png)

There are three projects because of licensing issues as explained [here](Licensing):

* Gatling is under Apache License
* Gatling VTD is under the GPL
* Gatling Highcharts is **not** Open Source

Therefore, you can only contribute code to **Gatling** and **Gatling VTD**. Concerning Gatling Highcharts, you can still [file issues](https://github.com/excilys/gatling/issues) if you find any bug.

## Application Programming Interfaces (APIs)
Gatling APIs allows developers to add components or even plugins to Gatling easily; they are shown below.

![Gatling APIs](img/gatling-api.png)

As you can see, there are no more than 7 APIs, some are more important than others of course. The 4 most notable APIs of Gatling are the [Charting API](Charting-API), the [Request API](Request-API), the [Feeder API]() and the [Check API]() as they allow you to create plugins for Gatling. The 3 others offer functionalities that you can use in your plugins.