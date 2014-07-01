## [v1.5.6](https://github.com/excilys/gatling/issues?milestone=47&state=closed) <a href="#wiki-1.5.6" name="1.5.6">#</a>

### Features
* [#1985](https://github.com/excilys/gatling/issues/1985) HTTP: Expose setInetAddress and setLocalnetAddress
* [#1989](https://github.com/excilys/gatling/issues/1989) Core & HTTP: Dependency upgrades: Logback 1.1.2, Slf4j 1.7.7, Netty 3.9.2 and AHC 1.8.12

## [v1.5.5](https://github.com/excilys/gatling/issues?milestone=46&state=closed) <a href="#wiki-1.5.5" name="1.5.5">#</a>

### Fixes
* [#1628](https://github.com/excilys/gatling/issues/1628) Maven plugin: manual JVM args override
* [#1732](https://github.com/excilys/gatling/issues/1732) HTTP: CookieJar doesn't properly handle multiple matching cookies with the same name
* [#1751](https://github.com/excilys/gatling/issues/1751) HTTP: Only propagate some headers on redirect

## [v1.5.4](https://github.com/excilys/gatling/issues?milestone=45&state=closed) <a href="#wiki-1.5.4" name="1.5.4">#</a>

### Fixes
* [#1087](https://github.com/excilys/gatling/issues/1087) HTTP: Fix request timeout

### Features
* [#1518](https://github.com/excilys/gatling/issues/1518) and [#1540](https://github.com/excilys/gatling/issues/1540) HTTP: Support custom HTTP methods
* [#1685](https://github.com/excilys/gatling/issues/1685) HTTP: Upgrade AsyncHttpClient 1.8.3

## [v1.5.3](https://github.com/excilys/gatling/issues?milestone=42&state=closed) <a href="#wiki-1.5.3" name="1.5.3">#</a>

### Fixes
* [#1245](https://github.com/excilys/gatling/issues/1245) HTTP: Fix cookie RFC6265 style config parameter
* [#1251](https://github.com/excilys/gatling/issues/1251) Doc: Fix samples that were targeting old CloudFoundry hosted sample
* [#1301](https://github.com/excilys/gatling/issues/1301) HTTP: Fix default cookie path computation
* [#1333](https://github.com/excilys/gatling/issues/1333) and [#1334](https://github.com/excilys/gatling/issues/1334) HTTP: ByteBufferInputStream fixes
* [#1373](https://github.com/excilys/gatling/issues/1373) Charts: Times are round up too early
* [#1508](https://github.com/excilys/gatling/issues/1508) HTTP: Revert default maxRetry to 4, better handle better connection is closed by the server after fetching from the pool but before writing the request

### Features
* [#1447](https://github.com/excilys/gatling/issues/1447) HTTP: Upgrade Jodd 3.4.8
* [#1452](https://github.com/excilys/gatling/issues/1452) HTTP: Upgrade AHC 1.7.21
* [#1487](https://github.com/excilys/gatling/issues/1487) HTTP: Upgrade Netty 3.8.0
* [#1531](https://github.com/excilys/gatling/issues/1531) HTTP: Upgrade Jsoup 1.7.3

## [v2.0.0-M3a](https://github.com/excilys/gatling/issues?milestone=43&state=closed) <a href="#wiki-2.0.0-M3a" name="2.0.0-M3a">#</a>

> This version fixes several major bugs in 2.0.0-M3, users are recommended to upgrade (transparent from M3)

### Fixes
* [#1281](https://github.com/excilys/gatling/issues/1281) Core: XPath check fails, ByteBufferInputStream buffer overflow
* [#1282](https://github.com/excilys/gatling/issues/1282) Core: Simulation doesn't terminate properly
* [#1283](https://github.com/excilys/gatling/issues/1283) HTTP: Wrong time out
* [#1286](https://github.com/excilys/gatling/issues/1286) HTTP: Header regex check fails with NPE

## [v2.0.0-M3](https://github.com/excilys/gatling/issues?milestone=36&state=closed) <a href="#wiki-2.0.0-M3" name="2.0.0-M3">#</a>

This version also contains all the fixes and features from 1.5.1 and 1.5.2.
> Beware of the breaking changes since 2.0.0-M2, like protocol set up and HTTP request bodies, see Gatling 2 page.

### Fixes
* [#1140](https://github.com/excilys/gatling/issues/1140) Core: Fix during loop
* [#1148](https://github.com/excilys/gatling/issues/1148) Core: Remove Expression type alias that messes up with implicit conversions
* [#1153](https://github.com/excilys/gatling/issues/1153) Recorder: Bug with URI parsing
* [#1154](https://github.com/excilys/gatling/issues/1154) Recorder: Protect headers
* [#1183](https://github.com/excilys/gatling/issues/1183) Charts: Incorrect OK/KO counts on groups
* [#1207](https://github.com/excilys/gatling/issues/1207) HTTP: Additional CRLF when no Content-Disposition in multipart
* [#1219](https://github.com/excilys/gatling/issues/1219) Recorder: Protected values in HAR files
* [#1224](https://github.com/excilys/gatling/issues/1224) Core: Don't eagerly fetch resources from classpath
* [#1243](https://github.com/excilys/gatling/issues/1243) Core: Div by 0 in ramp injection
* [#1244](https://github.com/excilys/gatling/issues/1244) Charts: Percentage round up
* [#1257](https://github.com/excilys/gatling/issues/1257) Core: TryMax exit condition
* [#1259](https://github.com/excilys/gatling/issues/1259) Core: Wrong behavior when existASAP = false (repeat, foreach)
* [#1266](https://github.com/excilys/gatling/issues/1266) Core: TryMax doesn't log inner groups
* [#1270](https://github.com/excilys/gatling/issues/1270) App: Wrong behavior when simulation compiled class already exists

### Features
* [#62](https://github.com/excilys/gatling/issues/62) and [#1142](https://github.com/excilys/gatling/issues/1142) JDBC: Store stats in RDBMS, contributed by Jay Patel (@jaypatel512)
* [#1141](https://github.com/excilys/gatling/pull/1141) Core: Simulation set up refactoring
* [#1083](https://github.com/excilys/gatling/issues/1083), [#1084](https://github.com/excilys/gatling/issues/1084) and [#1208](https://github.com/excilys/gatling/issues/1208)  Core: Support loading resources (feeder, bodies) from classpath
* [#1163](https://github.com/excilys/gatling/issues/1163) and [#1166](https://github.com/excilys/gatling/issues/1166) HTTP: Multipart support
* [#1176](https://github.com/excilys/gatling/issues/1176) Recorder: Generate inline queries instead of queryParams
* [#1181](https://github.com/excilys/gatling/issues/1181) Charts: Display KO percentages
* [#1182](https://github.com/excilys/gatling/issues/1182) and [#1265](https://github.com/excilys/gatling/issues/1265) Recorder: Handle pauses around tags, contributed by Sébastien Keller (@Skeebl)
* [#1185](https://github.com/excilys/gatling/issues/1185) Core: Expose XML parser config in gatling.conf
* [#1211](https://github.com/excilys/gatling/issues/1211) HTTP: Drop Scalate's SSP
* [#1226](https://github.com/excilys/gatling/issues/1226) HTTP: Make SSL store type optional
* [#1237](https://github.com/excilys/gatling/issues/1237) HTTP: Make request bodies cache configurable
* [#1252](https://github.com/excilys/gatling/issues/1252) Charts: Add errors distribution table
* [#1269](https://github.com/excilys/gatling/issues/1269) HTTP: Support Grizzly as HTTP provider

## [v1.5.2](https://github.com/excilys/gatling/issues?milestone=41&state=closed) <a href="#wiki-1.5.2" name="1.5.2">#</a>

### Fixes
* [#1203](https://github.com/excilys/gatling/issues/1203) Recorder: Recorder doesn't record binary bodies correctly
* [#1204](https://github.com/excilys/gatling/issues/1204) Core: CSV parser escapeChar doesn't work properly
* [#1213](https://github.com/excilys/gatling/issues/1213) Maven: When skipping, maven plugin shouldn't parse args
* [#1214](https://github.com/excilys/gatling/issues/1214) Core: Race condition in DataWriter.uninitialized
* [#1216](https://github.com/excilys/gatling/issues/1216) HTTP: Have query param support both "foo=" and "foo" forms
* [#1223](https://github.com/excilys/gatling/issues/1223) Core: JsonPath with array element NPE when the array is actually null
* [#1225](https://github.com/excilys/gatling/issues/1225) Charts: Dots in javascript variable names make jQuery crash

### Features
* [#1209](https://github.com/excilys/gatling/issues/1209) HTTP: Gatling doesn't honor RFC6265 cookie encoding style
* [#1217](https://github.com/excilys/gatling/issues/1217) HTTP: Support AHC maxConnectionLifeTime
* [#1221](https://github.com/excilys/gatling/issues/1221) HTTP: HEAD verb can have a body
* [#1222](https://github.com/excilys/gatling/issues/1222) HTTP: Add OPTIONS verb support
* [#1235](https://github.com/excilys/gatling/issues/1235) HTTP: Expose Virtual Host configuration
* [#1240](https://github.com/excilys/gatling/issues/1240) HTTP: Add HttpProtocol.baseHeaders(headers)

### Features

## [v1.5.1](https://github.com/excilys/gatling/issues?milestone=40&state=closed) <a href="#wiki-1.5.1" name="1.5.1">#</a>

> From this version, one can:
* use `-Dgatling.test.skip` in order to disable the gatling maven plugin
* chose between `jodd` and `jsoup` in `gatling.conf` for the CSS Selector engine
* display multiple Simulations (launched in multiple maven plugin executions for example) in the Jenkins plugin

### Fixes
* [#1139](https://github.com/excilys/gatling/issues/1139) Core: Round-Robin feeder memory leak
* [#1146](https://github.com/excilys/gatling/issues/1146) HTTP: Set AHC maxRetry to 0 by default
* [#1155](https://github.com/excilys/gatling/issues/1155) Recorder: Recorder doesn't dump with selected encoding
* [#1157](https://github.com/excilys/gatling/issues/1157) Recorder: Recorder doesn't properly extract bodies

### Features
* [#1063](https://github.com/excilys/gatling/issues/1063) Maven: Allow one to skip gatling tests
* [#1138](https://github.com/excilys/gatling/issues/1138) HTTP: Backport support for poorly encoded Location header
* [#1145](https://github.com/excilys/gatling/issues/1145) Core: Let exec take a Scenario
* [#1160](https://github.com/excilys/gatling/issues/1160) HTTP: Add session to log triggered by request failure
* [#1162](https://github.com/excilys/gatling/issues/1162) Jenkins: Multiple gatling runs in single jenkins job, thanks to @cprice-puppet
* [#1170](https://github.com/excilys/gatling/issues/1170) Core: Revive Jodd support, make it default implementation
* [#1171](https://github.com/excilys/gatling/issues/1171) Core: Backport extractors caching to 1.5

## [v2.0.0-M2](https://github.com/excilys/gatling/issues?milestone=35&state=closed) <a href="#wiki-2.0.0-M2" name="2.0.0-M2">#</a>

This version also contains all the fixes and features from 1.5.0.

### Fixes
* [#1093](https://github.com/excilys/gatling/issues/1093) Charts: Broken link if request name contains #
* [#1098](https://github.com/excilys/gatling/issues/1098) App: Fix regex for scala-compiler jar, thanks to @nap-stig
* [#1124](https://github.com/excilys/gatling/issues/1124) Charts: Invalid JSON file
* [#1136](https://github.com/excilys/gatling/issues/1136) Core: else branch of ifOrElse always ignored

### Features
* [#827](https://github.com/excilys/gatling/issues/827) and [#1085](https://github.com/excilys/gatling/issues/1085) Recorder: Generate Simulation from HAR file
* [#966](https://github.com/excilys/gatling/issues/966) and [#1090](https://github.com/excilys/gatling/issues/1090) Output final stats to console, thanks to @jaypatel512
* [#1091](https://github.com/excilys/gatling/issues/1091) Core: `dirac` renamed into `heaviside`
* [#1105](https://github.com/excilys/gatling/issues/1105) and [#1113](https://github.com/excilys/gatling/issues/1113) Add an `exitASAP` to `during` and `asLongAs` loops so that exit condition is evaluated on every action instead of once per iteration

## [v1.5.0](https://github.com/excilys/gatling/issues?milestone=38&state=closed) <a href="#wiki-1.5.0" name="1.5.0">#</a>

### Fixes
* [#1094](https://github.com/excilys/gatling/issues/1094) HTTP: JsonPath and XPath checks consume the response body
* [#1095](https://github.com/excilys/gatling/issues/1095) Charts: Charts names encoding problem
* [#1116](https://github.com/excilys/gatling/issues/1116) Core: DataWriter race condition
* [#1127](https://github.com/excilys/gatling/issues/1127) Recorder: Invalid dot in chains
* [#1133](https://github.com/excilys/gatling/issues/1133) HTTP: Don't drop query params inlined in the URL

### Features
* [#1055](https://github.com/excilys/gatling/issues/1055) Core: Reorganize gatling.conf
* [#1099](https://github.com/excilys/gatling/issues/1099) Core: Override `gatling.data.writers` from System properties
* [#1101](https://github.com/excilys/gatling/issues/1101) and [#1102](https://github.com/excilys/gatling/issues/1102) Recorder: Override default keystore, thanks to @cprice-puppet
* [#1114](https://github.com/excilys/gatling/issues/1114) Core: Switch from Jodd to Jsoup as CSS selectors implementation
* [#1115](https://github.com/excilys/gatling/issues/1115) Drop custom JsonPath in favor of Jayway one
* [#1117](https://github.com/excilys/gatling/issues/1117) HTTP: Add `HttpProtocolConfiguration.shareClient` to have one http client per user (disabled by default)
* [#1119](https://github.com/excilys/gatling/issues/1119) HTTP: Add `HttpProtocolConfiguration.shareConnections` to have one http client per user (enabled by default)
* [#1121](https://github.com/excilys/gatling/issues/1121) HTTP: Add Session attributes for setting SSL Engine per user
* [#1125](https://github.com/excilys/gatling/issues/1125) Core: Add a light mode for ConsoleDataWriter
* [#1126](https://github.com/excilys/gatling/issues/1126) Graphite: Add a light mode for GraphiteDataWriter
* [#1134](https://github.com/excilys/gatling/issues/1135) and (https://github.com/excilys/gatling/issues/) App: Allow simulation description to be configurable via conf file / CLI, thanks to @cprice-puppet
* [#1137](https://github.com/excilys/gatling/issues/1137) Refactor doIfOrElse(String, String) into doIfEqualsOfElse(Expression[String], Expression[String])

> Note: Beware that the configuration file has changed, so the System property names to override it too! Please check the new file.

## [v2.0.0-M1](https://github.com/excilys/gatling/issues?milestone=23&state=closed) <a href="#wiki-2.0.0-M1" name="2.0.0-M1">#</a>

See full [milestone content](https://github.com/excilys/gatling/issues?milestone=23&state=closed) and [[Gatling 2]] page.

## [v1.4.7](https://github.com/excilys/gatling/issues?milestone=37&state=closed) <a href="#wiki-1.4.7" name="1.4.7">#</a>

### Fixes
* [#1047](https://github.com/excilys/gatling/issues/1047) and [#1049](https://github.com/excilys/gatling/issues/1049) Maven: Forked JVM might not exit on Windows, thanks to alvinlin123!
* [#1066](https://github.com/excilys/gatling/issues/1066) Maven: System properties propagation still not working under Windows
* [#1074](https://github.com/excilys/gatling/issues/1074) Charts: Broken records cause generation to fail
* [#1080](https://github.com/excilys/gatling/issues/1080) Charts: Javascript error when request name starts with a number

### Features
* [#1050](https://github.com/excilys/gatling/issues/1050) Core: Upgrade Slf4j 1.7.5
* [#1051](https://github.com/excilys/gatling/issues/1051) Core: Upgrade Logback 1.0.11
* [#1070](https://github.com/excilys/gatling/issues/1070) Charts: Long request names break the menu
* [#1072](https://github.com/excilys/gatling/issues/1072) HTTP: Upgrade AsyncHttpClient 1.7.13
* [#1073](https://github.com/excilys/gatling/issues/1073) HTTP: Upgrade Netty 3.6.5

## [v1.4.6](https://github.com/excilys/gatling/issues?milestone=34&state=closed) <a href="#wiki-1.4.6" name="1.4.6">#</a>

### Fixes
* [#1018](https://github.com/excilys/gatling/issues/1018) and [#1019](https://github.com/excilys/gatling/issues/1019) Core: Possible race condition on initialization
* [#1020](https://github.com/excilys/gatling/issues/1020) HTTP: Warm up done twice, slowing down start up
* [#1037](https://github.com/excilys/gatling/issues/1037) Maven: Renaming property `simulation` into `simulationClass` in order to avoid clash when passing as System property
* [#1042](https://github.com/excilys/gatling/issues/1042) Recorder: Invalid generated simulation when first element is a tag
* [#1044](https://github.com/excilys/gatling/issues/1044) Maven: Fails when propagating a System property with a space

### Features
* [#1046](https://github.com/excilys/gatling/issues/1046) Core: Drop attribute axis support in JsonPath, introduce magic value `_` to target root array

>_Note_: Be aware of the 2 breaking changes:
* Maven plugin property `simulation` renamed into `simulationClass`
* JsonPath not longer supports attribute axis (didn't really make sense and was equivalent to child element one).

## [v1.4.5](https://github.com/excilys/gatling/issues?milestone=33&state=closed) <a href="#wiki-1.4.5" name="1.4.5">#</a>

### Fixes
* [#995](https://github.com/excilys/gatling/issues/995) and [#1013](https://github.com/excilys/gatling/issues/1013) Core: Can't use assertions with "manual scaling" procedure, see [wiki](https://github.com/excilys/gatling/wiki/Scaling-out)
* [#1003](https://github.com/excilys/gatling/issues/1003) Maven: line.separator disappears when propagation System properties
* [#1009](https://github.com/excilys/gatling/issues/1009) Core: config doesn't get overridden with System properties

### Features
* [#1017](https://github.com/excilys/gatling/issues/1017) HTTP: Upgrade to [async-http-client 1.7.12](https://github.com/AsyncHttpClient/async-http-client/issues?milestone=2&page=1&state=closed)

## [v1.4.4](https://github.com/excilys/gatling/issues?milestone=32&state=closed) <a href="#wiki-1.4.4" name="1.4.4">#</a>

### Fixes
* [#971](https://github.com/excilys/gatling/issues/971) Maven: Plugin broken, wrong Scala version resolved
* [#974](https://github.com/excilys/gatling/issues/974) HTTP: XPath and JsonPath checks crash on empty body
* [#984](https://github.com/excilys/gatling/issues/984) and [#993](https://github.com/excilys/gatling/issues/993) Charts: stats.tsv file broken

### Features
* [#906](https://github.com/excilys/gatling/issues/906), * [#911](https://github.com/excilys/gatling/issues/911) and * [#972](https://github.com/excilys/gatling/issues/972) Core: add new `foreach` DSL, see [doc](https://github.com/excilys/gatling/wiki/Structure-Elements#wiki-foreach)
* [#960](https://github.com/excilys/gatling/issues/960) Core: Make user ids unique
* [#977](https://github.com/excilys/gatling/issues/977) Maven: Propagate System properties in fork mode
* [#983](https://github.com/excilys/gatling/issues/983) Charts: Make Graphite root configurable, defaulting to gatling
* [#996](https://github.com/excilys/gatling/issues/996) HTTP: Make SslContext configurable

+ tons of optimizations, see full issues list for details

## [v1.4.3](https://github.com/excilys/gatling/issues?milestone=31&state=closed) <a href="#wiki-1.4.3" name="1.4.3">#</a>

### Fixes

* [#914](https://github.com/excilys/gatling/issues/914), [#915](https://github.com/excilys/gatling/issues/915), [#918](https://github.com/excilys/gatling/issues/918), [#919](https://github.com/excilys/gatling/issues/919) Charts: Charts not rendering when request/group name contains special characters
* [#922](https://github.com/excilys/gatling/issues/922) Core: Fix pause shift computation
* [#926](https://github.com/excilys/gatling/issues/926) HTTP: Improve domain matching in cookie handling
* [#942](https://github.com/excilys/gatling/issues/942) Recorder: Handle poorly encoded queries
* [#944](https://github.com/excilys/gatling/issues/944) Core: NPE when running a simulation with 2 scenarios with the same name
* [#954](https://github.com/excilys/gatling/issues/954) and [#956](https://github.com/excilys/gatling/issues/956) HTTP: Filtered out multiple cookies with the same name/path (support PHP bug)

### Features
* [#913](https://github.com/excilys/gatling/issues/913) HTTP: Upgrade Netty 3.6.2
* [#934](https://github.com/excilys/gatling/issues/934) HTTP: Upgrade async-http-client 2.10
* [#941](https://github.com/excilys/gatling/issues/941) Core: Loops clean up
* [#957](https://github.com/excilys/gatling/issues/957) HTTP: Add Connection to possible common headers

## [v1.4.2](https://github.com/excilys/gatling/issues?milestone=30&state=closed) <a href="#wiki-1.4.2" name="1.4.2">#</a>

### Fixes

* [#881](https://github.com/excilys/gatling/issues/881) and [#910](https://github.com/excilys/gatling/issues/910) Core: Fix Zinc incremental compiler NPE
* [#898](https://github.com/excilys/gatling/issues/898) Charts: invalid group OK/KO stats
* [#899](https://github.com/excilys/gatling/issues/899) HTTP: Cookies are not propagated from HTTP to HTTPS
* [#907](https://github.com/excilys/gatling/issues/907) JDBC: JdbcFeeder SQLException with Oracle

## [v1.4.1](https://github.com/excilys/gatling/issues?milestone=29&state=closed) <a href="#wiki-1.4.1" name="1.4.1">#</a>

### Fixes

* [#882](https://github.com/excilys/gatling/issues/882) Core: Possible SOE when too many requests
* [#884](https://github.com/excilys/gatling/issues/884) Recorder: Not working with HTTPS
* [#886](https://github.com/excilys/gatling/issues/886) Charts: Wrong statistics for groups
* [#893](https://github.com/excilys/gatling/issues/893) Maven: reportsOnly not work with maven plugin

### Features
* [#889](https://github.com/excilys/gatling/issues/889) Core: Upgrade Scala 2.9.3-RC1
* [#892](https://github.com/excilys/gatling/issues/892) Core: Upgrade Akka 2.0.5
* [#894](https://github.com/excilys/gatling/issues/894) HTTP: Upgrade Netty 3.6.1

## [v1.4.0](https://github.com/excilys/gatling/issues?milestone=22&state=closed) <a href="#wiki-1.4.0" name="1.4.0">#</a>

### Fixes
* [#844](https://github.com/excilys/gatling/issues/844) Charts: Handle parentheses in request names
* [#846](https://github.com/excilys/gatling/issues/846) Core: Fix possible NPE in FileDataWriter.sanitize
* [#866](https://github.com/excilys/gatling/issues/866) [#867](https://github.com/excilys/gatling/issues/867) Charts: Fix stats.tsv file header, thanks to @caps (Pete Capra)

### Features
* [#170](https://github.com/excilys/gatling/issues/170) [#322](https://github.com/excilys/gatling/issues/322) Charts: New API for grouping requests
* [#560](https://github.com/excilys/gatling/issues/560) Core: New API for acceptance criteria
* [#594](https://github.com/excilys/gatling/issues/594) Maven: New Jenkins plugin
* [#772](https://github.com/excilys/gatling/issues/772) Charts: Reorganize description
* [#782](https://github.com/excilys/gatling/issues/782) Core: 1.3.X deprecated APIs removed
* [#788](https://github.com/excilys/gatling/issues/788) [#810](https://github.com/excilys/gatling/issues/810) Core: Jackson fully configurable through gatling.conf
* [#802](https://github.com/excilys/gatling/issues/802) HTTP: Host header doesn't have to be specified as AHC computes it
* [#829](https://github.com/excilys/gatling/issues/829) Core: Feeder is now Iterator[Map[String, T]]
* [#832](https://github.com/excilys/gatling/issues/832) Charts: Upgrade jQuery 1.8.3
* [#838](https://github.com/excilys/gatling/issues/838) [#840](https://github.com/excilys/gatling/issues/840) Core: Breaking change in Simulation structure: remove apply and configure, introduce setUp
* [#839](https://github.com/excilys/gatling/issues/839) Maven: maven plugin now use src/test/scala and src/test/resources folders
* [#841](https://github.com/excilys/gatling/issues/841) Core: New `.size` EL function
* [#847](https://github.com/excilys/gatling/issues/847) Core: Make extraResponseInfoExtractor take an ExtendedResponse
* [#848](https://github.com/excilys/gatling/issues/848) [#879](https://github.com/excilys/gatling/issues/879) HTTP: Better tracing/debugging of requests and responses
* [#849](https://github.com/excilys/gatling/issues/849) HTTP: Upgrade Netty 3.6.0.Final
* [#857](https://github.com/excilys/gatling/issues/857) Core: Stop engine nicely instead of System.exit on feeder starvation
* [#860](https://github.com/excilys/gatling/issues/860) Core: Upgrade Logback 1.0.9
* [#861](https://github.com/excilys/gatling/issues/861) Core: Upgrade Jackson 2.1.2
* [#864](https://github.com/excilys/gatling/issues/864) [#872](https://github.com/excilys/gatling/issues/872) Maven: maven-gatling-plugin refactoring
* [#870](https://github.com/excilys/gatling/issues/870) HTTP: Make fileBody dynamic
* [#874](https://github.com/excilys/gatling/issues/874) Core: Fix Zinc when Gatling path contains special characters
* [#876](https://github.com/excilys/gatling/issues/876) App: Rename deb package name into gatling-tool
* [#877](https://github.com/excilys/gatling/issues/877) HTTP: Upgrade AHC 1.7.9, fix bug when no headers
* [#880](https://github.com/excilys/gatling/issues/880) Charts: Upgrade Highcharts 2.3.5 and Highstock 1.2.5

>_Note_: This release introduce a breaking change in the Simulation classes format. Deprecated methods in 1.3.X have been removed. See [migration guide](https://github.com/excilys/gatling/wiki/Migrating#wiki-1.4.0)

## [v1.3.5](https://github.com/excilys/gatling/issues?milestone=28&state=closed) <a href="#wiki-1.3.5" name="1.3.5">#</a>

### Fixes
* [#799](https://github.com/excilys/gatling/issues/799) Maven: src/test/scala directory missing in projects generated with the archetype
* [#800](https://github.com/excilys/gatling/issues/800) Core: Fix debig logger in logback.xml
* [#808](https://github.com/excilys/gatling/issues/808) HTTP: Original ContentType header shouldn't be propagated when redirecting
* [#813](https://github.com/excilys/gatling/issues/813) HTTP: followRedirect not working properly when Location contains a query
* [#816](https://github.com/excilys/gatling/issues/816) HTTP: CookieStore not accounting for port number in domain computation
* [#820](https://github.com/excilys/gatling/issues/820) Core: JsonPath not supporting wildcards

### Features
* [#765](https://github.com/excilys/gatling/issues/765) and [#814](https://github.com/excilys/gatling/issues/814) HTTP: Print HTTP params in debug
* [#792](https://github.com/excilys/gatling/issues/792) Core: Make request names dynamic
* [#817](https://github.com/excilys/gatling/issues/817) HTTP: Authorization header can now be declared as a common header in HttpProtocolConfiguration
* [#818](https://github.com/excilys/gatling/issues/818) HTTP: Support for non UTF-8 encoded cookies (value containing an "=" character)

## [v1.3.4](https://github.com/excilys/gatling/issues?milestone=27&state=closed) <a href="#wiki-1.3.4" name="1.3.4">#</a>

### Fixes
* [#785](https://github.com/excilys/gatling/issues/785) Recorder: Fix followRedirect support
* [#786](https://github.com/excilys/gatling/issues/786) Core: Fix during loop timer
* [#787](https://github.com/excilys/gatling/issues/787) Core: Fix JsonPath

## [v1.3.3](https://github.com/excilys/gatling/issues?milestone=26&state=closed) <a href="#wiki-1.3.3" name="1.3.3">#</a>

### Features
* [#754](https://github.com/excilys/gatling/issues/754) Core: Use Zinc incremental compiler
* [#763](https://github.com/excilys/gatling/issues/763) and [#769](https://github.com/excilys/gatling/issues/769) Charts: Redesign statistic summary table
* [#775](https://github.com/excilys/gatling/issues/775) HTTP/Recorder: DNT common header support
* [#779](https://github.com/excilys/gatling/issues/779) Core: Loop index is now directly exposed as Session attribute

### Fixes
* [#755](https://github.com/excilys/gatling/issues/755) Charts: Square and curly braces in request names mess up with javascript
* [#756](https://github.com/excilys/gatling/issues/756) HTTP: Fix abusing caching
* [#759](https://github.com/excilys/gatling/issues/759) Core: Fix check when forcing Simulation
* [#760](https://github.com/excilys/gatling/issues/760) Maven: add missing logback.xml file
* [#762](https://github.com/excilys/gatling/issues/762) HTTP: Support Expires headers numerical values
* [#766](https://github.com/excilys/gatling/issues/766) Metrics: Max and count should be reseted along with the buckets
* [#770](https://github.com/excilys/gatling/issues/770) Charts: Run description is not properly printed
* [#777](https://github.com/excilys/gatling/issues/777) Core: Fix unrecoverable crash on while condition evaluation
* [#778](https://github.com/excilys/gatling/issues/778) Core: Counter should be incremented before the loop content
* [#780](https://github.com/excilys/gatling/issues/780) Recorder: Fix pauses shift

## [v1.3.2](https://github.com/excilys/gatling/issues?milestone=25&state=closed) <a href="#wiki-1.3.2" name="1.3.2">#</a>

### Features
* [#750](https://github.com/excilys/gatling/issues/750) HTTP: better support of multivalued params and queryParams with multiValuedParam and multiValueQueryParam, see [wiki](https://github.com/excilys/gatling/wiki/HTTP#wiki-query-params)

### Fixes
* [#753](https://github.com/excilys/gatling/issues/753) HTTP: regression: params were being sent as query params

## [v1.3.1](https://github.com/excilys/gatling/issues?milestone=24&state=closed) <a href="#wiki-1.3.1" name="1.3.1">#</a>

### Features
* [#743](https://github.com/excilys/gatling/issues/743) Checks: Add new bodyString check, see [wiki](https://github.com/excilys/gatling/wiki/Checks#http-response-body)
* [#744](https://github.com/excilys/gatling/issues/744) HTTP: Upgrade Netty to 3.5.8.Final, critical performance fixes
* [#752](https://github.com/excilys/gatling/issues/752) Config: Add aliases for built-ins data readers and writers: console, file and graphite

### Fixes
* [#732](https://github.com/excilys/gatling/issues/732) HTTP: responseChunksDiscardingEnabled was not working properly
* [#734](https://github.com/excilys/gatling/issues/734) HTTP: Host header was being ignored, fixed thanks to @dustinbarnes
* [#735](https://github.com/excilys/gatling/issues/735) Core: NPE when using chain
* [#736](https://github.com/excilys/gatling/issues/736) Charts: Drop Scalding/Cascading, considerably reduce memory footprint, introduce accuracy config parameter defaulting to 10ms
* [#745](https://github.com/excilys/gatling/issues/745) Recorder: Tags were not dumped in the generated Simulation
* [#747](https://github.com/excilys/gatling/issues/747) Charts: Some charts disappear. This is due to a Highstock bug that has been fixed yet, so a workaround was introduced
* [#751](https://github.com/excilys/gatling/issues/751) Feeders and Charts: File streams were not properly closed

>_Note_: Due to the new accuracy parameter, you will experience less precise values in the charts. You can get the old behavior by setting a 1 ms value, at the cost of a higher memory usage.

## [v1.3.0](https://github.com/excilys/gatling/issues?milestone=20&state=closed) <a href="#wiki-1.3.0" name="1.3.0">#</a>

>_Warning_: Migration required, see [migration guide](https://github.com/excilys/gatling/wiki/Migrating#wiki-1.3.0)

### API changes:
* [#669](https://github.com/excilys/gatling/issues/669) Core: Config file format change
* [#698](https://github.com/excilys/gatling/issues/698) Core: Durations expressed as (value, unit) are deprecated
* [#699](https://github.com/excilys/gatling/issues/699) Core: Loops refactoring, old ones are deprecated
* [#705](https://github.com/excilys/gatling/issues/705) Core: insertChain deprecated, use exec
* [#711](https://github.com/excilys/gatling/issues/711) Core: Feeders are now Iterators
* [#730](https://github.com/excilys/gatling/issues/730) Core: doIf refactoring

### Features
* [#592](https://github.com/excilys/gatling/issues/592) Charts: Display mean number of requests/sec in global chart page
* [#593](https://github.com/excilys/gatling/issues/593) Charts: Generate a csv file with global stats
* [#604](https://github.com/excilys/gatling/issues/604) and [#672](https://github.com/excilys/gatling/issues/672) Charts: Response time and latency charts now display (min, max) ranges instead of a max values line
* [#606](https://github.com/excilys/gatling/issues/606) HTTP: New byteArrayBody(Session => Array[Byte]), see [wiki](https://github.com/excilys/gatling/wiki/HTTP#wiki-byteArray-sessionbody)
* [#607](https://github.com/excilys/gatling/issues/607) HTTP: New baseUrls for round-robin, thanks to @israel, see [wiki](https://github.com/excilys/gatling/wiki/HTTP#wiki-base-url)
* [#607](https://github.com/excilys/gatling/issues/607) and [#683](https://github.com/excilys/gatling/issues/683) Charts: New summary table on global page
* [#621](https://github.com/excilys/gatling/issues/621) Checks: Css checks underlying parser now supports browser conditional tests
* [#623](https://github.com/excilys/gatling/issues/623) HTTP: New caching support, see [wiki](https://github.com/excilys/gatling/wiki/HTTP#wiki-caching)
* [#624](https://github.com/excilys/gatling/issues/624) Core: New console dashboard
* [#627](https://github.com/excilys/gatling/issues/627) Checks: New currentLocation check, see [wiki](https://github.com/excilys/gatling/wiki/Checks#wiki-location)
* [#628](https://github.com/excilys/gatling/issues/628) Core: New pauseCustom(() => Long), see [wiki](https://github.com/excilys/gatling/wiki/Structure-Elements#wiki-pause)
* [#641](https://github.com/excilys/gatling/issues/641) and [#658](https://github.com/excilys/gatling/issues/658) HTTP: Log requests and responses on failure
* [#644](https://github.com/excilys/gatling/issues/644) HTTP: paramKey and fileName upload parameters are now dynamic
* [#646](https://github.com/excilys/gatling/issues/646) HTTP: Multi file upload support, thanks to @codemnky
* [#647](https://github.com/excilys/gatling/issues/647) and [#690](https://github.com/excilys/gatling/issues/690) Core: New randomSwitch, see [wiki](https://github.com/excilys/gatling/wiki/Structure-Elements#wiki-randomSwitch)
* [#652](https://github.com/excilys/gatling/issues/652) HTTP: New disableResponseChunksDiscarding, see [wiki](https://github.com/excilys/gatling/wiki/HTTP#wiki-custom-dump)
* [#652](https://github.com/excilys/gatling/issues/652) Checks: Css checks now support attribute node selection, see [wiki](https://github.com/excilys/gatling/wiki/Checks#wiki-css)
* [#674](https://github.com/excilys/gatling/issues/674) and [#675](https://github.com/excilys/gatling/issues/675) Graphite: Gatling can now report to Graphite, see wiki
* [#685](https://github.com/excilys/gatling/issues/685) Project: Continuous Integration now on Cloudbees
* [#688](https://github.com/excilys/gatling/issues/688) Charts: New polar chart with request counts
* [#701](https://github.com/excilys/gatling/issues/701) Core: New exitBlockOnFail and exitHereIfFailed, see [wiki](https://github.com/excilys/gatling/wiki/Structure-Elements#wiki-exitBlockOnFail)
* [#702](https://github.com/excilys/gatling/issues/702) Core: New tryMax, see [wiki](https://github.com/excilys/gatling/wiki/Structure-Elements#wiki-tryMax)
* [#703](https://github.com/excilys/gatling/issues/703) Core: Remove bootstrapping from chain, see [wiki](https://github.com/excilys/gatling/wiki/Structure-Elements#wiki-bootstrap)
* [#706](https://github.com/excilys/gatling/issues/706) Core: new randomRoundRobin, see [wiki](https://github.com/excilys/gatling/wiki/Structure-Elements#wiki-roundRobinSwitch)
* [#712](https://github.com/excilys/gatling/issues/712) Core: Let exec take a chain vararg, see [wiki](https://github.com/excilys/gatling/wiki/Structure-Elements#wiki-exec)
* [#714](https://github.com/excilys/gatling/issues/714) Core: Better simulations compilation warnings

### Fixes
* [#571](https://github.com/excilys/gatling/issues/571) HTTP: Better cookies support
* [#609](https://github.com/excilys/gatling/issues/609) HTTP: NPE when Location header missing
* [#615](https://github.com/excilys/gatling/issues/615) HTTP: Url is encoded twice on redirect
* [#630](https://github.com/excilys/gatling/issues/630) Charts: Fix percentiles
* [#639](https://github.com/excilys/gatling/issues/639) and [#687](https://github.com/excilys/gatling/issues/687) Recorder: should ask before overwriting
* [#651](https://github.com/excilys/gatling/issues/651) Check: responseTime and latency checks mustn't cause body to be stored
* [#653](https://github.com/excilys/gatling/issues/653) HTTP: Duration computation problems
* [#664](https://github.com/excilys/gatling/issues/664) Core: Don't display Abstract simulations
* [#665](https://github.com/excilys/gatling/issues/665) Core: LinkageError when using inheritance
* [#709](https://github.com/excilys/gatling/issues/709) Recorder: support empty valued parameters
* [#713](https://github.com/excilys/gatling/issues/713) and [#715](https://github.com/excilys/gatling/issues/715) Charts: support quotes in request names


## [v1.2.5](https://github.com/excilys/gatling/issues?milestone=21&state=closed) <a href="#wiki-1.2.5" name="1.2.5">#</a>

### Features
* [#596](https://github.com/excilys/gatling/issues/596) Better live informations

### Fixes
* [#597](https://github.com/excilys/gatling/issues/597) Fix cookie handling regression
* [#599](https://github.com/excilys/gatling/issues/599) Time measurement is intrinsically imprecise, ensure that it can't cause negative response times
* [#600](https://github.com/excilys/gatling/issues/600) Fix response time distribution chart, max value wasn't properly displayed
* [#601](https://github.com/excilys/gatling/issues/601) Fix gatling-maven-plugin JVM arguments

## [v1.2.4](https://github.com/excilys/gatling/issues?milestone=16&state=closed) <a href="#wiki-1.2.4" name="1.2.4">#</a>

### Features
* [#446](https://github.com/excilys/gatling/issues/446) Add the ability to dump custom data in the logs, thanks to Stephen Kuenzli, see [wiki](https://github.com/excilys/gatling/wiki/HTTP#wiki-custom-dump)
* [#569](https://github.com/excilys/gatling/issues/569) New reponseTimeInMillis and latencyInMillis checks, see [wiki](https://github.com/excilys/gatling/wiki/Checks#wiki-response-time)
* [#576](https://github.com/excilys/gatling/issues/576) new headerRegex check, see [wiki](https://github.com/excilys/gatling/wiki/Checks#wiki-header-regex)
* [#591](https://github.com/excilys/gatling/issues/591) Location header is now automatically decoded when checked, see [wiki](https://github.com/excilys/gatling/wiki/Checks#wiki-header)
* [#595](https://github.com/excilys/gatling/issues/595) New simple feeder, see [wiki](https://github.com/excilys/gatling/wiki/Feeders#wiki-simple)

### Fixes
* [#572](https://github.com/excilys/gatling/issues/572) Fix a bug where cookies with the same name could be sent both under certain conditions
* [#573](https://github.com/excilys/gatling/issues/573) Fix script variables scope under Windows, thanks to Henri Tremblay
* [#574](https://github.com/excilys/gatling/issues/574) Fix logger in logback.conf, thanks to Henri Tremblay
* [#583](https://github.com/excilys/gatling/issues/583) Fix engine encoding handling
* [#586](https://github.com/excilys/gatling/issues/586) Fix recorder class name and package generation
* [#587](https://github.com/excilys/gatling/issues/587) Fix recorder encoding handling

## [v1.2.3](https://github.com/excilys/gatling/issues?milestone=15&state=closed) <a href="#wiki-1.2.3" name="1.2.3">#</a>

### Fixes
* [#566](https://github.com/excilys/gatling/issues/566) Fix body checks regression in 1.2.2

## [v1.2.2](https://github.com/excilys/gatling/issues?milestone=14&state=closed) <a href="#wiki-1.2.2" name="1.2.2">#</a>

>_Warning_: due to #566, 1.2.2 users are recommended to upgrade to 1.2.3

### Features
* [#543](https://github.com/excilys/gatling/issues/543) Make charts generation consume multiple simulation(.*).log files, ease multiple instances testing, see [wiki](https://github.com/excilys/gatling/wiki/Scaling-out)
* [#548](https://github.com/excilys/gatling/issues/548) New [Redis](http://redis.io) Feeder, thanks to @krishnenc (Krishnen Chedambarum), see [wiki](https://github.com/excilys/gatling/wiki/Feeders#wiki-redis)
* [#548](https://github.com/excilys/gatling/issues/548) New byteArrayBody, thanks to @krishnenc (Krishnen Chedambarum), see [wiki](https://github.com/excilys/gatling/wiki/HTTP#wiki-request-body)
* [#552](https://github.com/excilys/gatling/issues/552) Gatling modules can now be built independantly, thanks to @nire (Nicolas Rémond)
* [#553](https://github.com/excilys/gatling/issues/553) New checksum checks, see [wiki](https://github.com/excilys/gatling/wiki/Checks#wiki-checksum)
* [#555](https://github.com/excilys/gatling/issues/555) Run name can now be set on gatling-maven-plugin, see [wiki](https://github.com/excilys/gatling/wiki/Maven-plugin#wiki-advanced)
* [#557](https://github.com/excilys/gatling/issues/557) Gatling now ships [Grizzly](http://grizzly.java.net) to ease switching NIO provider (Gatling still uses Netty by default)

### Fixes
* [#562](https://github.com/excilys/gatling/issues/562) Fix gatling-maven-plugin crash when setting no-reports or run-name options, thanks to @skuenzli (Stephen Kuenzli)
* [#558](https://github.com/excilys/gatling/issues/558) Ensure IfAction and WhileAction don't lose messages on crash

## [v1.2.1](https://github.com/excilys/gatling/issues?milestone=13&state=closed) <a href="#wiki-1.2.1" name="1.2.1">#</a>

>_Warning_: Due to #545, 1.2.0 users are highly recommended to upgrade!

### Features
* [#539](https://github.com/excilys/gatling/issues/539) much better reports generation memory footprint

### Fixes
* [#536](https://github.com/excilys/gatling/pull/536) HttpProtocolConfiguration DSL wouldn't compile when proxy was defined in the middle of the chain
* [#537](https://github.com/excilys/gatling/pull/537) Warm up request would break the run when target url cannot be reached
* [#538](https://github.com/excilys/gatling/pull/538) Fix scatter plot chart
* [#540](https://github.com/excilys/gatling/pull/540) Fix percentile ordinal suffix, thanks to Nicolas Rémond
* [#544](https://github.com/excilys/gatling/pull/544) Fix times computation at very high throughput
* [#545](https://github.com/excilys/gatling/pull/545) Fix pause duration
* [#546](https://github.com/excilys/gatling/pull/546) Fix launch script when path contains special characters, thanks to Jean-François Bilger

## [v1.2.0](https://github.com/excilys/gatling/issues?milestone=6&state=closed) <a href="#wiki-1.2.0" name="1.2.0">#</a>

>_Warning_: Migration required, see [migration guide](https://github.com/excilys/gatling/wiki/Migrating#wiki-1.2.0)

### Features
* [#376](https://github.com/excilys/gatling/issues/376) loop times condition can now be dynamic
* [#432](https://github.com/excilys/gatling/issues/432) & [#523](https://github.com/excilys/gatling/issues/523) Referer header can now be automatically computed
* [#435](https://github.com/excilys/gatling/issues/435) & [#518](https://github.com/excilys/gatling/pull/518) CSS Selector extractors are now supported, thanks to Nicolas R&eacute;mond (@nire)
* [#493](https://github.com/excilys/gatling/issues/493) & [#531](https://github.com/excilys/gatling/pull/531) HEAD HTTP word is now supported, thanks to Nicolas R&eacute;mond (@nire)
* [#501](https://github.com/excilys/gatling/issues/501) Reports global page has been refactored
* [#509](https://github.com/excilys/gatling/pull/509) Recorder has been migrated to Scala
* [#514](https://github.com/excilys/gatling/issues/514) Common HTTP Headers can be configured on ProtocolConfiguration
* [#522](https://github.com/excilys/gatling/issues/522) Outgoing proxy credentials can now be configured in the Recorder
* [#527](https://github.com/excilys/gatling/issues/527) Percentiles have been reworked to make more sense
* [#530](https://github.com/excilys/gatling/pull/530) New exponentially distributed pauses, thanks to Stephen Kuenzli (@skuenzli)
* [#532](https://github.com/excilys/gatling/issues/532) Add automatic request to compensate for engine warm up
* [#535](https://github.com/excilys/gatling/issues/535) Calling check() several times will now append them instead of overriding them

### Fixes
* [#512](https://github.com/excilys/gatling/pull/512) & [#528](https://github.com/excilys/gatling/pull/528) Fix class name resolution in gatling-maven-plugin, thanks to Cyril Couturi (@ccouturi) and Stephen Kuenzli (@skuenzli)
* [#520](https://github.com/excilys/gatling/issues/520) Add protection from SimpleAction crashes
* [#534](https://github.com/excilys/gatling/issues/534) Handle empty lines in CSV files

## [v1.1.6](https://github.com/excilys/gatling/issues?milestone=12&state=closed) - Bug fix  <a href="#wiki-1.1.6" name="1.1.6">#</a>

### Fixes
* [#498](https://github.com/excilys/gatling/issues/498) Recorder: fix NPE on request body
* [#507](https://github.com/excilys/gatling/issues/507) gatling-maven-plugin: fix simulation package on Windows
* [#508](https://github.com/excilys/gatling/issues/508) Charts: fix encoding
* [#510](https://github.com/excilys/gatling/issues/510) Recorder: fix request bodies folder name

## [v1.1.5](https://github.com/excilys/gatling/issues?milestone=11&state=closed) - Bug fix  <a href="#wiki-1.1.5" name="1.1.5">#</a>

### Fixes
* [#489](https://github.com/excilys/gatling/issues/489) Make recorder use relative URIs once connection established
* [#490](https://github.com/excilys/gatling/issues/490) Handle 303 redirect status code
* [#491](https://github.com/excilys/gatling/issues/491) Fix status code check when using non default one
* [#497](https://github.com/excilys/gatling/issues/497) Fix reports when request name contains "'"
* [#498](https://github.com/excilys/gatling/issues/498) Fix NPE in recorder when dumping request bodies
* [#499](https://github.com/excilys/gatling/issues/499) Fix latency chart
 
### Features
* [#484](https://github.com/excilys/gatling/issues/484) - Remove check logic from the AHC handler in order to reduce pressure on IO threads
* [#486](https://github.com/excilys/gatling/issues/486) - Charts: all session series is computed once for all
* [#492](https://github.com/excilys/gatling/issues/492) - Add a "maybe" check strategy when one want to capture an optional value
* [#500](https://github.com/excilys/gatling/issues/450) - Document transactions/sec chart
* [#502](https://github.com/excilys/gatling/issues/502) - Expose AHC configuration in Gatling conf

## [v1.1.4](https://github.com/excilys/gatling/issues?milestone=10&state=closed) - Bug fix  <a href="#wiki-1.1.4" name="1.1.4">#</a>

### Fixes
* [#481](https://github.com/excilys/gatling/issues/481) Fix http client start up
* [#483](https://github.com/excilys/gatling/issues/483) Fix multiple simulations launching
 
### Features
* [#485](https://github.com/excilys/gatling/issues/485) - Charts: add new response time distribution
* [#487](https://github.com/excilys/gatling/issues/487) - EL: let occurrence be dynamic

## [v1.1.3](https://github.com/excilys/gatling/issues?milestone=9&state=closed) - Bug fix  <a href="#wiki-1.1.3" name="1.1.3">#</a>

### Fixes
* [#459](https://github.com/excilys/gatling/issues/459) - Upgrade Netty 3.4.0.Final that fixes a compression bug.
* [#460](https://github.com/excilys/gatling/issues/460) - Fix recorder SSL certificate.
* [#466](https://github.com/excilys/gatling/issues/466) - Support relative Location headers
* [#469](https://github.com/excilys/gatling/issues/469) - Regression: the recorder shouldn't record Cookie and Content-Length headers
* [#470](https://github.com/excilys/gatling/issues/470) - Fix statistics displayed in the CLI while running

### Features
* [#465](https://github.com/excilys/gatling/issues/465) - Charts: display percentiles

## [v1.1.2](https://github.com/excilys/gatling/issues?milestone=8&state=closed) - Bug fix  <a href="#wiki-1.1.2" name="1.1.2">#</a>

### Fixes
* [#450](https://github.com/excilys/gatling/issues/450) - Properly fixes cookie expiration
* [#453](https://github.com/excilys/gatling/issues/453) - Make XPathExtractor threadsafe
* [#455](https://github.com/excilys/gatling/issues/455) - Fix global statistics

### Features
* [#327](https://github.com/excilys/gatling/issues/327) - Akka 2 migration, wouhou!!!

## [v1.1.1](https://github.com/excilys/gatling/issues?milestone=7&state=closed) - Bug fix  <a href="#wiki-1.1.1" name="1.1.1">#</a>

### Fixes
* [#442](https://github.com/excilys/gatling/issues/442) - Fixes fileBody templating
* [#444](https://github.com/excilys/gatling/issues/444) - Fixes cookie deletion

### Features
* [#447](https://github.com/excilys/gatling/issues/447) - Log at debug level the response on failed check

## [v1.1.0](https://github.com/excilys/gatling/issues?milestone=2&sort=created&direction=desc&state=closed) <a href="#wiki-1.1.0" name="1.1.0">#</a>

>Warning: Migration required, see [migration guide](https://github.com/excilys/gatling/wiki/Migrating#wiki-1.1.0)

### Features
* Engine
  * configurable run id and run description, see [#416](https://github.com/excilys/gatling/issues/416)
  * periodic statistic display while running, see [#384](https://github.com/excilys/gatling/issues/384)
  * link to generated reports, see [#383](https://github.com/excilys/gatling/issues/383)
* Check API
  * Check API is now type safe
  * optional transform step on extraction result
  * new JSONPath, see [#433](https://github.com/excilys/gatling/issues/433)
  * xpath namespaces support, see [#434](https://github.com/excilys/gatling/issues/434)
* Feeder API
  * new JDBC feeders for retrieving data from a SGBDR, see [#37](https://github.com/excilys/gatling/issues/37)
  * escape character support on CSV based feeders, see [#105](https://github.com/excilys/gatling/issues/105)
  * circular feeders, see [#321](https://github.com/excilys/gatling/issues/321)
* HTTP API
  * follow redirect support, see [#105](https://github.com/excilys/gatling/issues/105)
  * clean cookie handling, see [#396](https://github.com/excilys/gatling/issues/396)
* Charts API
  * configurable time window, see [#323](https://github.com/excilys/gatling/issues/323)
  * new active transactions/sec over time chart
  * new response latency over time chart
* Recorder
  * no longer an ubber jar, now to be launched from a script
  * follow redirect support
  * configurable generated Simulation package and class name, see [#438](https://github.com/excilys/gatling/issues/438)
  * configurable encoding, see [#386](https://github.com/excilys/gatling/issues/386)
* Extensions
  * new gatling-maven-plugin, contributed by @nhuray
  * new gatling debian package, contributed by @nhuray

And tons of bug fixes and performance enhancements!

## [v1.0.3](https://github.com/excilys/gatling/issues?sort=created&direction=desc&state=closed&page=1&milestone=5) - Bug fix <a href="#wiki-1.0.3" name="1.0.3">#</a>

### Fixes
* Fix a bug  in the recorder introduced in 1.0.2 that prevent from recording scenarios with less than 100 requests

## [v1.0.2](https://github.com/excilys/gatling/issues?sort=created&direction=desc&state=closed&page=1&milestone=4) - Bug fix <a href="#wiki-1.0.2" name="1.0.2">#</a>

### Features
* [#345](https://github.com/excilys/gatling/issues/345), [#348](https://github.com/excilys/gatling/issues/348) & [#330](https://github.com/excilys/gatling/issues/330) - Better support for long scenarios (via [manual splitting](https://github.com/excilys/gatling/wiki/First-Steps-with-Gatling#wiki-long-scenarios))
* [#347](https://github.com/excilys/gatling/issues/334) - Recorder splits long scenarios so they can be run with no extra configuration.
  

## [v1.0.1](https://github.com/excilys/gatling/issues?sort=created&direction=desc&state=closed&page=1&milestone=3) - Bug fix  <a href="#wiki-1.0.1" name="1.0.1">#</a>

### Fixes
* [#334](https://github.com/excilys/gatling/issues/334) - Fixes reports template resolution under Windows
* [#320](https://github.com/excilys/gatling/issues/320) - Stops scenario if queue feeder not big enough
* Fixes a bug with empty lines at end of feeders

### Features
* Better CLI feedback

## [v1.0.0](https://github.com/excilys/gatling/issues?milestone=1&state=closed) - Initial Release  <a href="#wiki-1.0.0" name="1.0.0">#</a>