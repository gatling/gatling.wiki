Contributed by @nhuray.

Thanks to this plugin, Gatling can be launched when building your project, for example with your favorite CI solution.

## Set up the repositories <a href="#wiki-repositories" name="repositories">#</a>

Gatling depends on libraries that are either hosted on maven central, or on Excilys Nexus.

Depending on your maven architecture, you might have to:

* add the Excilys repository into your project's pom.xml if you're fine with downloading your dependencies from the internet. In this case, here's the required configuration:

```xml
<repositories>
    <repository>
        <id>excilys</id>
        <name>Excilys Repository</name>
        <url>http://repository.excilys.com/content/groups/public</url>
    </repository>
</repositories>

<pluginRepositories>
    <pluginRepository>
        <id>excilys</id>
        <name>Excilys Repository</name>
        <url>http://repository.excilys.com/content/groups/public</url>
    </pluginRepository>
</pluginRepositories>
```

* add a proxy on Excilys repository into your enterprise maven repository (Nexus, Artifactory, Archiva...)
* manually download and install the dependencies into your enterprise repository if you can't/don't want to add a proxy

## Set up the gatling-maven-plugin<a href="#wiki-plugin" name="plugin">#</a>

```xml
<plugin>
    <groupId>com.excilys.ebi.gatling</groupId>
        <artifactId>gatling-maven-plugin</artifactId>
        <version>X.Y.Z</version>
    <dependencies>
        <dependency>
            <groupId>com.excilys.ebi.gatling.highcharts</groupId>
            <artifactId>gatling-charts-highcharts</artifactId>
            <version>X.Y.Z</version>
        </dependency>
    </dependencies>
</plugin>
```

>Note: as the Highcharts based reports library is developed as a separate project, you are required to provide it to the plugin as a dependency

## Optional advanced configuration <a href="#wiki-advanced" name="advanced">#</a>

The example below shows the default values.

```xml
<configuration>
    <configFile>src/main/resources/gatling.conf</configFile>
    <dataFolder>src/main/resources/data</dataFolder>
    <resultsFolder>target/gatling</resultsFolder>
    <requestBodiesFolder>src/main/resources/request-bodies</requestBodiesFolder>
    <simulationsFolder>src/main/resources/simulations</simulationsFolder>
    <includes>
        <include>**/*.scala</include>
    </includes>
    <excludes>
        <exclude>advanced/*.scala</exclude>
    </excludes>
<!--    <noReports>false</noReports> -->
<!-- 	<reportsOnly>false</reportsOnly> -->
<!-- 	<simulations>foo.Bar,foo.Baz</simulations> -->
<!-- 	<jvmArgs> -->
<!-- 	    <jvmArg>-DmyExtraParam=foo</jvmArg> -->
<!-- 	</jvmArgs> -->
<!-- 	<failOnError>true</failOnError> -->
<!-- 	<runName>The name of my very cool run</runName> -->
</configuration>
```

See [source code](https://github.com/excilys/gatling/blob/master/gatling-maven-plugin/src/main/java/com/excilys/ebi/gatling/mojo/GatlingMojo.java) for more documentation. 

## Sample <a href="#wiki-sample" name="sample">#</a>

See sample project [here](https://github.com/nhuray/gatling-maven-project).