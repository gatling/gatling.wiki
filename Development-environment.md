As we chose to push Gatling on Github, it is likely that other people will want to see how we did it, and hopefully help us; the aim of this page is to ease the "get-into-developing-gatling" process. To know how you can contribute to Gatling, visit [Contributing](https://github.com/excilys/gatling/wiki/Contributing).

## Software Requirements

* Java Development Kit 6 or later.
* Git 1.7 or later. (really ? ;))
* Eclipse 3.6 (Helios) or later. We recommend Eclipse 3.7 (Indigo) as the Maven integration is better.
* Scala IDE plugin. Update Site: http://download.scala-ide.org/releases-29/2.0.0-beta
* Maven Integration for Eclipse Plugin. Update Site:
 * Eclipse 3.7: Indigo Update Site > Collaboration > m2e
 * Eclipse 3.6: http://m2eclipse.sonatype.org/sites/m2e
* Maven Integration for Scala Plugin. Update Site: http://alchim31.free.fr/m2e-scala/update-site/

## Importing Project in Eclipse

Once every software is installed, you can import gatling project in Eclipse. Doing so is really easy:

1. Open Eclipse
2. Click on File > Import... > Maven > Existing Maven Project
3. Select gatling folder
4. Finish the import
5. All Done !

## Going further

Another set of tools can be appreciated if you want to test things and, for example, package Gatling as an archive.

* **Scala**. Installing Scala on your computer will allow you to use the REPL. This is the Scala interpreter, you can use it to test pieces of code and so on.
* **Maven**. Having the maven integration plugin in Eclipse is enough to import the project and manage dependencies; but if you want to package Gatling or test that the _maven clean install_ process actually works, you'll need it installed on your computer as well.
* **Git tools**. To help you working with Git, you can use different software. EGit is an integration of Git in Eclipse, it is included in Eclipse Indigo's Update Site.