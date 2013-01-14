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
  writers = [console, file, graphite]
  reader = file
}
graphite {
  host = "192.168.56.101"
  port = 2003
  bucketWidth = 100
}
```
### Metrics

Two types of metrics are provided by Gatling  : 
 * Users metrics
 * Requests metrics

### User metrics
Users metrics give you, for each scenario of your simulation (or all scenarios using _allUsers_) :
 * _waiting_ : # of users waiting to start the scenario
 * _active_ : # of users currently running the scenario
 * _done_ : # of users who have completed the scenario

The metric path for users metrics is _gatling.scenarioName.users.category_, where : 
 * __scenarioName__ is the name of your scenario
 * __metric__ is one of the metrics described above

### Request metrics

Requests metrics give you, for each request (or all requests using _allRequests_) and by status (OK, KO and both) :
 * _count_ : requests/sec
 * _min_ and _max_ : Min and Max response time for the request
 * _percentilesXX_ :  First and second percentiles, as defined in gatling.conf (defaults are 95th and 99th percentiles)

The metric path for requests metrics is _gatling.scenarioName.requestName.status.metric_, where : 
 * __scenarioName__ is the name of your scenario
 * __requestName__ is the name of your request
 * __status__ is either _ok_ (for successful requests), _ko_ (for failed requests) or _all_ (for both successful and failed requests)
 * __metric__ is one of the metrics described above

### Examples
All the following charts have been done with this line mode : `Graph Options\Line Mode\Connected Line`

Graphing the `.max` is usally a good start to monitor a given request.

![MaxEvolution](img/graphite/max.png)

One may be interested in monitoring the number of requests per second with `.count`.

![CountEvolution](img/graphite/count.png)

One can easily graph the total number of requests executed thanks to the Graphite `integral()` function.

![CountTotal](img/graphite/count_integral.png)