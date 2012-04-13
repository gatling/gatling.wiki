Contributed by @nhuray.

Thanks to this plugin, Gatling can be launched when building your project, for example with your favorite CI solution.

## Set up the repositories

If the Gatling binaries were not deployed manually in your own repository and if the Gatling Nexus was not proxified in your entreprise repository, you'll have to declare the following repository and plugin repository:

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

## Set up the gatling-maven-plugin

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

## Optional advanced configuration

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
</configuration>
````

## Sample

See sample project [here](https://github.com/nhuray/gatling-maven-project).