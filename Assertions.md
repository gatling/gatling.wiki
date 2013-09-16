> This page is about Gatling 1. About Gatling 2, see [here](Gatling 2).

## Set up <a href="#wiki-setup" name="setup">#</a>

You need the following import in your Simulation (automatically added by the Recorder):

```scala
import assertions._
```

## Concepts <a href="#wiki-assertions" name="assertions">#</a>

The Assertions API is used to verify that global statistics like response time or number of failed requests matches expectations for a whole simulation.

Assertions are registered for a simulation using the method `assertThat`. For example :

```scala
assertThat(
	global.responseTime.max.lessThan(50),
	global.successfulRequest.percent.greaterThan(95)
)
```

This method takes as many assertions as you like.

The API provides a dedicated DSL for chaining the following steps :

1. defining the scope of the assertion
2. selecting the statistic
3. selecting the metric
4. defining the condition

All the assertions are evaluated after running the simulation. If at least one assertion fails, the simulation fails.

## Scope <a href="#wiki-scope" name="scope">#</a>

An assertion can test a statistic calculated from all requests or only a part.

* `global` <a href="#wiki-global" name="global">#</a>

Use statistics calculated from all requests.

* `details(path)` <a href="#wiki-details" name="details">#</a>

Use statistics calculated from a group or a request. The path is defined like a Unix filesystem path. For example, to perform an assertions on the request `Index` in the group `Search`, use :

```scala
details("Search" / "Index")
```

More informations on how to use groups [here](Structure-Elements#wiki-group).

## Statistics <a href="#wiki-statistics" name="statistics">#</a>

* `responseTime` <a href="#wiki-response-time" name="respones-time">#</a>

Target the reponse time in milliseconds.

* `allRequests` <a href="#wiki-all-requests" name="all-requests">#</a>

Target the number of requests.

* `failedRequests` <a href="#wiki-failed-requests" name="failed-requests">#</a>

Target the number of failed requests.

* `successfulRequests` <a href="#wiki-successful-requests" name="successful-requests">#</a>

Target the number of successful requests.

* `requestsPerSec` <a href="#wiki-requests-per-sec" name="requests-per-sec">#</a>

Target the rate of requests per second.

## Selecting the metric <a href="#wiki-select-metric" name="select-metric">#</a>

### Applicable to response time <a href="#wiki-transform-response-time" name="transform-response-time">#</a>

* `min` <a href="#wiki-min" name="min">#</a>

Perform the assertion on the minimum of the statistic.

* `max` <a href="#wiki-max" name="max">#</a>

Perform the assertion on the maximum of the statistic.

* `mean` <a href="#wiki-mean" name="mean">#</a>

Perform the assertion on the mean of the statistic.

* `stdDev` <a href="#wiki-stddev" name="stddev">#</a>

Perform the assertion on the standard deviation of the statistic.

* `percentile1` <a href="#wiki-percentile1" name="percentile1">#</a>

Perform the assertion on the first percentile of the statistic.

* `percentile2` <a href="#wiki-percentile2" name="percentile2">#</a>

Perform the assertion on the second percentile of the statistic.

### Applicable to number of requests (all, failed or successful) <a href="#wiki-transform-number-of-requests" name="transform-number-of-requests">#</a>

* `percent` <a href="#wiki-percent" name="percent">#</a>

Use the value as a percentage between 0 and 100.

* `count` <a href="#wiki-count" name="count">#</a>

Perform the assertion directly on the count of requests.

## Condition <a href="#wiki-condition" name="condition">#</a>

Conditions can be chained to apply several conditions on the same statistic.

* `lessThan(threshold)` <a href="#wiki-less-than" name="less-than">#</a>

Check that the value of the statistic is less than the threshold.

* `greaterThan(threshold)` <a href="#wiki-greater-than" name="greater-than">#</a>

Check that the value of the statistic is greater than the threshold.

* `between(thresholdMin, thresholdMax)` <a href="#wiki-between" name="between">#</a>

Check that the value of the statistic is between two thresholds.

* `is(value)` <a href="#wiki-is" name="is">#</a>

Check that the value of the statistic is equal to the given value.

* `in(sequence)` <a href="#wiki-in" name="in">#</a>

Check that the value of statistic is in a sequence.

* `assert(condition, message)` <a href="#wiki-assert" name="assert">#</a>

Create a custom condition on the value of the statistic.

The first argument is a function that take an Int (the value of the statistics) and return a Boolean which is the result of the assertion.

The second argument is a function that take a String (the name of the statistic) and a Boolean (result of the assertion) and return a message that describes the assertion as a String.

For example :

```scala
assert(
	value => value % 2 == 0,
	(name, result) => name + " is even : " + result)
```

This will assert that the value is even.

## Putting it all together <a href="#wiki-examples" name="examples">#</a>

To help you understand how to use assertions, here is a list of examples :

```scala
assertThat(global.responseTime.max.lessThan(100))
```

Assert that the max response time of all requests is less than 100 ms.

```scala
assertThat(details("Search" / "Index").failedRequests.percent.is(0))
```

Assert that the percentage of failed requests for the request named `Index` in the group `Search` is exacly 0 %.

```scala
assertThat(details("Search").requestsPerSec.greaterThan(100).lessThan(1000))
```

Assert that the rate of requests per seconds for the group `Search` is between 100 and 1000. This is the same as :

```scala
assertThat(details("Search").requestsPerSec.between(100, 1000))
```