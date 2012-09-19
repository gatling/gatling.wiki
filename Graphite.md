Gatling offers a way to have some live statistics through Graphite so that you don't have to wait for the generation of the final report to see what happens.

This way, you can also monitor what happens on the client side AND the server side and collect all the data in one central repository.

### Configuration of Graphite

In $GRAPHITE_HOME/conf/storage-schemas.conf:
```
[Gatling stats]
priority = 110
pattern = ^gatling\..*
retentions = 1s:6d,10s:60d
```

In $GRAPHITE_HOME/conf/storage-aggregation.conf:
```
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
```

### Configuration of Gatling

In $GATLING_HOME/conf/gatling.conf, be sure to :
* have the GraphiteDataWriter in the list of writers 
* have the correct host and port for Graphite

```
data {
  writers = [com.excilys.ebi.gatling.core.result.writer.ConsoleDataWriter, com.excilys.ebi.gatling.core.result.writer.FileDataWriter, com.excilys.ebi.gatling.metrics.GraphiteDataWriter]
  reader = com.excilys.ebi.gatling.charts.result.reader.FileDataReader
}
graphite {
  host = "192.168.56.101"
  port = 2003
}
```

### Requests

All the following charts have been done with this line mode : `Graph Options\Line Mode\Connected Line`

Graphing the `.max` is usally a good start to monitor a given request.

![MaxEvolution](img/graphite/max.png)

One may be interested in monitoring the number of requests per second with `.count`.

![CountEvolution](img/graphite/count.png)

One can easily graph the total number of requests executed thanks to the Graphite `integral()` function.

![CountTotal](img/graphite/count_integral.png)