## [v1.1.6](https://github.com/excilys/gatling/issues?milestone=12&state=closed) - Bug fix  <a href="#wiki-1.1.6" name="1.1.6">#</a>

* Bugs
  * [Issue #498](https://github.com/excilys/gatling/issues/498) Recorder: fix NPE on request body
  * [Issue #507](https://github.com/excilys/gatling/issues/507) gatling-maven-plugin: fix simulation package on Windows
  * [Issue #508](https://github.com/excilys/gatling/issues/508) Charts: fix encoding
  * [Issue #510](https://github.com/excilys/gatling/issues/510) Recorder: fix request bodies folder name

## [v1.1.5](https://github.com/excilys/gatling/issues?milestone=11&state=closed) - Bug fix  <a href="#wiki-1.1.5" name="1.1.5">#</a>

* Bugs
  * [Issue #489](https://github.com/excilys/gatling/issues/489) Make recorder use relative URIs once connection established
  * [Issue #490](https://github.com/excilys/gatling/issues/490) Handle 303 redirect status code
  * [Issue #491](https://github.com/excilys/gatling/issues/491) Fix status code check when using non default one
  * [Issue #497](https://github.com/excilys/gatling/issues/497) Fix reports when request name contains "'"
  * [Issue #498](https://github.com/excilys/gatling/issues/498) Fix NPE in recorder when dumping request bodies
  * [Issue #499](https://github.com/excilys/gatling/issues/499) Fix latency chart
 
* Enhancements
  * [Feature #484](https://github.com/excilys/gatling/issues/484) - Remove check logic from the AHC handler in order to reduce pressure on IO threads
  * [Feature #486](https://github.com/excilys/gatling/issues/486) - Charts: all session series is computed once for all
  * [Feature #492](https://github.com/excilys/gatling/issues/492) - Add a "maybe" check strategy when one want to capture an optional value
  * [Feature #500](https://github.com/excilys/gatling/issues/450) - Document transactions/sec chart
  * [Feature #502](https://github.com/excilys/gatling/issues/502) - Expose AHC configuration in Gatling conf

## [v1.1.4](https://github.com/excilys/gatling/issues?milestone=10&state=closed) - Bug fix  <a href="#wiki-1.1.4" name="1.1.4">#</a>

* Bugs
  * [Issue #481](https://github.com/excilys/gatling/issues/481) Fix http client start up
  * [Issue #483](https://github.com/excilys/gatling/issues/483) Fix multiple simulations launching
 
* Enhancements
  * [Feature #485](https://github.com/excilys/gatling/issues/485) - Charts: add new response time distribution
  * [Feature #487](https://github.com/excilys/gatling/issues/487) - EL: let occurrence be dynamic

## [v1.1.3](https://github.com/excilys/gatling/issues?milestone=9&state=closed) - Bug fix  <a href="#wiki-1.1.3" name="1.1.3">#</a>

* Bugs
  * [Issue #459](https://github.com/excilys/gatling/issues/459) - Upgrade Netty 3.4.0.Final that fixes a compression bug.
  * [Issue #460](https://github.com/excilys/gatling/issues/460) - Fix recorder SSL certificate.
  * [Issue #466](https://github.com/excilys/gatling/issues/466) - Support relative Location headers
  * [Issue #469](https://github.com/excilys/gatling/issues/469) - Regression: the recorder shouldn't record Cookie and Content-Length headers
  * [Issue #470](https://github.com/excilys/gatling/issues/470) - Fix statistics displayed in the CLI while running

* Enhancements
  * [Feature #465](https://github.com/excilys/gatling/issues/465) - Charts: display percentiles

## [v1.1.2](https://github.com/excilys/gatling/issues?milestone=8&state=closed) - Bug fix  <a href="#wiki-1.1.2" name="1.1.2">#</a>

* Bugs
  * [Issue #450](https://github.com/excilys/gatling/issues/450) - Properly fixes cookie expiration
  * [Issue #453](https://github.com/excilys/gatling/issues/453) - Make XPathExtractor threadsafe
  * [Issue #455](https://github.com/excilys/gatling/issues/455) - Fix global statistics

* Enhancements
  * [Feature #327](https://github.com/excilys/gatling/issues/327) - Akka 2 migration, wouhou!!!

## [v1.1.1](https://github.com/excilys/gatling/issues?milestone=7&state=closed) - Bug fix  <a href="#wiki-1.1.1" name="1.1.1">#</a>

* Bugs
  * [Issue #442](https://github.com/excilys/gatling/issues/442) - Fixes fileBody templating
  * [Issue #444](https://github.com/excilys/gatling/issues/444) - Fixes cookie deletion

* Enhancements
  * [Feature #447](https://github.com/excilys/gatling/issues/447) - Log at debug level the response on failed check

## [v1.1.0](https://github.com/excilys/gatling/issues?milestone=2&sort=created&direction=desc&state=closed) <a href="#wiki-1.1.0" name="1.1.0">#</a>

### API changes:
* Simulations:
  * txt format dropped, please convert to regular Scala classes
  * Simulation no longer extends App, but has an apply method returning a List of ScenarioConfiguration
* Checks:
  * eq becomes is
  * neq becomes not
* Session:
  * now properly immutable, see [#372](https://github.com/excilys/gatling/issues/372)

**See migration guide.**

### Features:
* Engine:
  * configurable run id and run description, see [#416](https://github.com/excilys/gatling/issues/416)
  * periodic statistic display while running, see [#384](https://github.com/excilys/gatling/issues/384)
  * link to generated reports, see [#383](https://github.com/excilys/gatling/issues/383)
* Check API:
  * Check API is now type safe
  * optional transform step on extraction result
  * new JSONPath, see [#433](https://github.com/excilys/gatling/issues/433)
  * xpath namespaces support, see [#434](https://github.com/excilys/gatling/issues/434)
* Feeder API:
  * new JDBC feeders for retrieving data from a SGBDR, see [#37](https://github.com/excilys/gatling/issues/37)
  * escape character support on CSV based feeders, see [#105](https://github.com/excilys/gatling/issues/105)
  * circular feeders, see [#321](https://github.com/excilys/gatling/issues/321)
* HTTP API:
  * follow redirect support, see [#105](https://github.com/excilys/gatling/issues/105)
  * clean cookie handling, see [#396](https://github.com/excilys/gatling/issues/396)
* Charts API:
  * configurable time window, see [#323](https://github.com/excilys/gatling/issues/323)
  * new active transactions/sec over time chart
  * new response latency over time chart
* Recorder:
  * no longer an ubber jar, now to be launched from a script
  * follow redirect support
  * configurable generated Simulation package and class name, see [#438](https://github.com/excilys/gatling/issues/438)
  * configurable encoding, see [#386](https://github.com/excilys/gatling/issues/386)
* Extensions:
  * new gatling-maven-plugin, contributed by @nhuray
  * new gatling debian package, contributed by @nhuray

And tons of bug fixes and performance enhancements!

## [v1.0.3](https://github.com/excilys/gatling/issues?sort=created&direction=desc&state=closed&page=1&milestone=5) - Bug fix <a href="#wiki-1.0.3" name="1.0.3">#</a>

* Fix a bug  in the recorder introduced in 1.0.2 that prevent from recording scenarios with less than 100 requests

## [v1.0.2](https://github.com/excilys/gatling/issues?sort=created&direction=desc&state=closed&page=1&milestone=4) - Bug fix <a href="#wiki-1.0.2" name="1.0.2">#</a>

* Enhancements
  * Issues [#345](https://github.com/excilys/gatling/issues/345), [#348](https://github.com/excilys/gatling/issues/348) & [#330](https://github.com/excilys/gatling/issues/330) - Better support for long scenarios (via [manual splitting](https://github.com/excilys/gatling/wiki/First-Steps-with-Gatling#wiki-long-scenarios))
  * Issue [#347](https://github.com/excilys/gatling/issues/334) - Recorder splits long scenarios so they can be run with no extra configuration.
  

## [v1.0.1](https://github.com/excilys/gatling/issues?sort=created&direction=desc&state=closed&page=1&milestone=3) - Bug fix  <a href="#wiki-1.0.1" name="1.0.1">#</a>

* Bugs
  * [Issue #334](https://github.com/excilys/gatling/issues/334) - Fixes reports template resolution under Windows
  * [Issue #320](https://github.com/excilys/gatling/issues/320) - Stops scenario if queue feeder not big enough
  * Fixes a bug with empty lines at end of feeders

* Enhancements
  * Better CLI feedback

## [v1.0.0](https://github.com/excilys/gatling/issues?milestone=1&state=closed) - Initial Release  <a href="#wiki-1.0.0" name="1.0.0">#</a>