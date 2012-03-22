## Developer motivations <a href="#wiki-dev-motivations" name="dev-motivations">#</a>

We try as much as possible to distribute Gatling and its side projects under Apache Licence v2.0.
As much as possible means that we sometimes have to cope with some dependencies that are not Apache Licence v2.0 compatible or even not open source friendly.

Copyright of the source code and the Gatling logos belongs to [eBusiness Information](http://www.ebusinessinformation.fr), an [Excilys Group](http://www.excilys.com) company.

## Main Gatling project <a href="#wiki-gatling" name="gatling">#</a>

Gatling is licensed under the Apache License v2.0 available here: [HTML](http://www.apache.org/licenses/LICENSE-2.0.html) | [TXT](http://www.apache.org/licenses/LICENSE-2.0.txt)

## Highcharts based modules <a href="#wiki-highcharts" name="highcharts">#</a>

The default report generation module makes use of Highcharts and Highstock, two great javascript librairies developed by Highsoft. These libraries are neither open source, nor free for our use case.

Our sponsor, eBusiness Information purchased developer licences, but as a consequence, this module cannot be open sourced and has to be developed in a separated project : [gatling-highcharts](https://github.com/excilys/gatling-highcharts).
However, for convenience reasons, we distribute a ready to use bundle.

Making it short, we distribute this module for free with the following restrictions :

* one can not edit the source code without buying a Highcharts licence for working on Gatling
* the shipped Highcharts or Highstock copies cannot be used outside of Gatling standard usage

For more information, please refer to the [gatling-highcharts licence](https://github.com/excilys/gatling-highcharts/blob/master/gatling-charts-highcharts/src/main/resources/META-INF/LICENCE) or feel free to [ask](https://groups.google.com/forum/#!forum/gatling).

If Highsoft happens to change its licensing policy in a more open-source friendly manner, we'd gladly change our own.

## VTD-XML based module <a href="#wiki-vtd" name="vtd">#</a>

VTD-XML is an XPath engine with a much lower memory footprint that the JDK one.
VTX-XML use a dual licence : GPLv2 and commercial, so we developed the vtd add-on as a separated project : [gatling-vtd](https://github.com/excilys/gatling-vtd).
This module is particularly convenient if you have to perform XPath parsing on ~100ko XHTML pages. 
This module is not packaged in the standard bundle. If you want to use it, you simply have to download it and drop it into the lib directory.
Please be aware of the [VTD-XML licence restrictions](https://github.com/excilys/gatling-vtd/blob/master/src/main/resources/META-INF/LICENCE).

## Third-party libraries <a href="#wiki-third-party" name="third-party">#</a>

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
* OpenCSV - [Apache License v2.0](http://www.apache.org/licenses/LICENSE-2.0.txt)
* Twitter Util - [Apache License v2.0](http://www.apache.org/licenses/LICENSE-2.0.txt)
* Grizzled - [BSD-like License](http://software.clapper.org/grizzled-scala/license.html)
* Jackson Mapper - [Apache License v2.0](http://www.apache.org/licenses/LICENSE-2.0.txt)
* Specs - [Specs License](https://raw.github.com/etorreborre/specs2/1.8.2/LICENSE.txt)