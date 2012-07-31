### Overview

Global menu points to consolidated statistics.

Details menu points to per-request-type statistics.

> Note: Reports can be generated from the simulation.log file even if the scenario was interrupted (Ctrl+C ou process killed), use the `-ro` option. See [Configuration page](https://github.com/excilys/gatling/wiki/Configuration#wiki-cli-options).

### Indicators <a href="#wiki-indicators" name="indicators">#</a>
![DetailsIndicators](img/charts-indicators.png)

This chart shows response time are distributed among standard ranges.
> Note: these ranges can be configured in the `gatling.conf` file.

The right panel shows some standard statistics such as min, max, average and standard deviation.
> Note: these percentages can be configured in the `gatling.conf` file.

### Active sessions over time <a href="#wiki-sessions" name="sessions">#</a>
![ActiveSessions](img/charts-sessions.png)

This chart displays the active users along the simulation : total and per scenario.

### Response time distribution <a href="#wiki-distrib" name="distrib">#</a>
![ReponseTimeDistrib](img/charts-distrib.png)

This chart displays the distribution of the response times.

### Requests per second over time <a href="#wiki-requests" name="requests">#</a>
![RequestsPerSecond](img/charts-requests-per-sec.png)

This chart displays the number of requests per second over time : total, successes and failures.

### Total transactions per second over time <a href="#wiki-transactions" name="transactions">#</a>
![TransactionsPerSecond](img/charts-transactions-per-sec.png)

This chart displays the number of response received per second over time : total, successes and failures.


### Response Time over time <a href="#wiki-response-time" name="response-time">#</a>
![ResponseTimeOverTime](img/charts-response-time.png)

The response time is the duration between the beginning of the request emission and the end of the response reception.
This chart shows the response time distribution over time for the given request.

### Latency over time <a href="#wiki-latency" name="latency">#</a>
![LatencyOverTime](img/charts-latency.png)

The latency is the duration between the end of the request emission and the beginning of the response reception.
This chart shows the latency distribution over time for the given request.

### Response Time over load <a href="#wiki-response-time-load" name="response-time-load">#</a>
![ResponseTimeOverLoad](img/charts-response-time-over-load.png)

This chart shows how the response time for the given request is distributed, depending on the total load of the application at the same time.