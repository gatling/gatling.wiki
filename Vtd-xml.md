## VTD-XML <a href="#wiki-vtd-xml" name="vtd-xml">#</a>

Another field needed optimization, it is the XPath parser. As a matter of fact, most parsers load the XML document in memory and creates its DOM in memory, leading to big memory usage which Gatling wants to avoid, as an efficient application. For this purpose, we use VTD-XML, an XML parsing library that loads the XML document in memory but do not create the DOM, it creates index instead, leading to big memory savings and small copy times.

>VTD-XML support is provided in a module appart from Gatling as VTD-XML is [licensed](License) under the GPL. Project is hosted [here](https://github.com/excilys/gatling-vtd).

## VTD-XML based module <a href="#wiki-vtd" name="vtd">#</a>

VTD-XML is an XPath engine with a much lower memory footprint that the JDK one.
VTX-XML use a dual licence : GPLv2 and commercial, so we developed the vtd add-on as a separated project : [gatling-vtd](https://github.com/excilys/gatling-vtd).
This module is particularly convenient if you have to perform XPath parsing on ~100ko XHTML pages. 
This module is not packaged in the standard bundle. If you want to use it, you simply have to download it and drop it into the lib directory.
Please be aware of the [VTD-XML licence restrictions](https://github.com/excilys/gatling-vtd/blob/master/src/main/resources/META-INF/LICENCE).

