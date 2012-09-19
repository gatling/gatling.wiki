Gatling offers a way to have some live statistics thru Graphite to that you don't have to wait the generation of the final report to see what happens. 

### Configuration of Graphite

In $GRAPHITE_HOME/conf/storage-schemas.conf:

    [Gatling stats]
    priority = 110
    pattern = ^gatling\..*
    retentions = 1s:6d,10s:60d

In $GRAPHITE_HOME/conf/storage-aggregation.conf:

    [sum]
    pattern = \.count$
    xFilesFactor = 0
    aggregationMethod = sum

    [min]
    pattern = \.min$
    xFilesFactor = 0.1
    aggregationMethod = min

    [max]
    pattern = \.max$
    xFilesFactor = 0.1
    aggregationMethod = max

    [default_average]
    pattern = .*
    xFilesFactor = 0.3
    aggregationMethod = average

### Configuration of Gatling

In $GATLING_HOME/conf/gatling.conf, be sure to :
* have the GraphiteDataWriter in the list of writers 
* have the correct host and port for Graphite

	data {
		writers = [com.excilys.ebi.gatling.core.result.writer.ConsoleDataWriter, com.excilys.ebi.gatling.core.result.writer.FileDataWriter, com.excilys.ebi.gatling.metrics.GraphiteDataWriter]
		reader = com.excilys.ebi.gatling.charts.result.reader.FileDataReader
	}
	graphite {
		host = "192.168.56.101"
		port = 2003
	}

### Requests

All the following graphs have been done with this line mode : `Graph Options\Line Mode\Connected Line`

Graphing the `.max` is usally a good start to monitor a certain request.

![MaxEvolution](img/graphite/max.png)

One may be interesting by monitoring the number of requests per second with `.count`.

![CountEvolution](img/graphite/count.png)

One can easily graph the total number of requests executed thanks to the `integral()` function of Graphite.

![CountTotal](img/graphite/count_integral.png)