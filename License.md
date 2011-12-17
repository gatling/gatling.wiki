### Gatling's source code

Gatling is licensed under the Apache License v2.0 available here: [HTML](http://www.apache.org/licenses/LICENSE-2.0.html) | [TXT](http://www.apache.org/licenses/LICENSE-2.0.txt)

Copyright of the source code belongs to [eBusiness Information](http://www.ebusinessinformation.fr), an [Excilys Group](http://www.excilys.com) company.

### Highcharts based modules

The standard report generation module make use of Highcharts and Highstock, two javascript librairies developed by Highsoft. These libraries are neither open source, nor free for our usage.
Our sponsor, eBusiness Information purchased developer licences, but as a consequence, this module cannot be open sourced and has to be developed in a [separated project](https://github.com/excilys/gatling-highcharts).

Making it short, we distribute this module for free with the following restrictions :
* one can not edit the source code
* the shipped Highcharts or Highstock copies cannot be used outside of Gatling standard usage

For more information, please refer to the [gatling-highcharts licence](https://raw.github.com/excilys/gatling-highcharts/master/gatling-charts-highcharts/src/main/resources/META-INF/LICENCE) details.

If Highsoft some time happens to change its licence policies in a more open-source friendly manner, we'd gladly change our own.

### Third-party libraries

Gatling uses several existing libraries. They are listed below along with their respective licenses.

* Scala - [Scala License](http://www.scala-lang.org/node/146) (BSD-like License)
* Async Http Client - [Apache License v2.0](http://www.apache.org/licenses/LICENSE-2.0.txt)
* Netty - [Apache License v2.0](http://www.apache.org/licenses/LICENSE-2.0.txt)
* Akka - [Apache License v2.0](http://www.apache.org/licenses/LICENSE-2.0.txt)
* Logback - [LGPL 2.1](http://www.gnu.org/licenses/lgpl-2.1.txt)
* SLF4J - [MIT License](http://www.opensource.org/licenses/mit-license.php)
* Joda Time - [Apache License v2.0](http://www.apache.org/licenses/LICENSE-2.0.txt)
* Scalate - [Apache License v2.0](http://www.apache.org/licenses/LICENSE-2.0.txt)
* Jaxen - [Jaxen License](http://jaxen.codehaus.org/license.html)
* Arg4j - [MIT License](http://www.opensource.org/licenses/mit-license.php)
