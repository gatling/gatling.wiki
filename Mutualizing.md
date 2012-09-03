One big advantage of having scenarios that are actually code is that you can organize in order to reduce their maintenance, just like you'd do with Page objects in Selenium.

Yes, in order to achieve this, you'll need to learn some Scala. You can find some very good material on the internet, for example from Twitter:

* [[http://twitter.github.com/scala_school]]
* [[http://twitter.github.com/effectivescala]]

So, let's study the following use case: we want to test a JSF based application, which require pass the JSF view state from one page to another.

Basically, we'd like mutualize the capture of this data with a check and its passing.

```scala

class JSFSimulation extends Simulation {

  val viewStateIdRegex = """<input type="hidden" name="javax.faces.ViewState" id="javax.faces.ViewState" value="(.*)" />"""

  def jsfPost(name: String, url: EvaluatableString) =
    http(name)
      .post(url)
      // set previously saved viewStateId
      .param("javax.faces.ViewState", "${viewStateId}")
      // save new viewStateId
      .check(regex(viewStateIdRegex).saveAs("viewStateId"))

  def apply = {
    val scn = scenario("Foo")
    
    ...

    .exec(jsfPost("Bar", "/bar").param("otherParam", "value").check(someOtherCheck))

    ...
  }
}
```