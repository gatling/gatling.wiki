JSF requires a parameter named `javax.faces.ViewState` to be captured on every page and be passed in every POST request.

Adding a check for capturing the value and a param on very request would be very cumbersome.
Hopefully, we can mutualize these operations ala Selenium PageObject.

```scala
class JSFSimulation extends Simulation {

import com.excilys.ebi.gatling.core.session.EvaluatableString

val jsfViewStateCheck = regex("""id="javax.faces.ViewState" value="(.*)"""").saveAs("viewState")
def jsfGet(name: String, url: EvaluatableString) = http(name).get(url).check(jsfViewStateCheck)
def jsfPost(name: String, url: EvaluatableString) = http(name).post(url).param("javax.faces.ViewState", "${viewState}").check(jsfViewStateCheck)

def apply = {
  val httpConf = httpConfig
    .baseURL("http://www.primefaces.org")
    .acceptHeader("image/png,image/*;q=0.8,*/*;q=0.5")
    .acceptLanguageHeader("fr,fr-fr;q=0.8,en-us;q=0.5,en;q=0.3")
    .acceptEncodingHeader("gzip, deflate")
    .userAgentHeader("Mozilla/5.0 (Macintosh; Intel Mac OS X 10.8; rv:11.0) Gecko/20100101 Firefox/11.0")
    .hostHeader("www.primefaces.org")

  val headers_1 = Map(
    "Accept" -> "text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8")

  val headers_2 = Map(
    "Accept" -> "application/xml, text/xml, */*; q=0.01",
    "Cache-Control" -> "no-cache",
    "Content-Type" -> "application/x-www-form-urlencoded; charset=UTF-8",
    "Faces-Request" -> "partial/ajax",
    "Pragma" -> "no-cache",
    "X-Requested-With" -> "XMLHttpRequest")

  val scn = scenario("Scenario Name")
    .exec(jsfGet("request_1", "/showcase-labs/ui/pprUpdate.jsf").headers(headers_1))
    .pause(80 milliseconds)
    .exec(
      jsfPost("request_2", "/showcase-labs/ui/pprUpdate.jsf")
        .headers(headers_2)
        .param("javax.faces.partial.ajax", "true")
        .param("javax.faces.source", "form:btn")
        .param("javax.faces.partial.execute", "@all")
        .param("javax.faces.partial.render", "form:display")
        .param("form:btn", "form:btn")
        .param("form", "form")
        .param("form:name", "foo"))

  List(scn.configure.users(1).protocolConfig(httpConf))
}
}
```
