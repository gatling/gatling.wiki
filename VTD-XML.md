>Check Plugin

The default XPath parser used by Gatling is based on Jaxen. Like most XML parsers, it an XML document in memory and creates its DOM in memory as well. This leads to big memory usage which you might want to avoid if you want to use XPath checks thourough your scenarios.

To palliate this, we wrote this plugin using VTD-XML, an XML parsing library that still loads the XML document in memory; but instead of creating the DOM, it creates index, leading to big memory savings and small copy times.

VTD-XML check plugin is available for download here: https://github.com/excilys/gatling-vtd/downloads.

The source is hosted [on Github](https://github.com/excilys/gatling-vtd/) and published under GPLv2.