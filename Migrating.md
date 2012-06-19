## From 1.1.X to 1.2.0 <a href="#wiki-1.2.0" name="wiki-1.2.0">#</a>

* As the recorder has been ported from Java to Scala, preference serialization has changed. As a consequence, you will have to remove the `gatling-recorder.ini` file from your home directory if you've previously saved your recorder preferences.

* `followRedirect` is now enabled by default, see wiki [HTTP chapter](https://github.com/excilys/gatling/wiki/HTTP#wiki-follow-redirects)

* `maybe` check condition becomes `whatever`, see wiki [Checks chapter](https://github.com/excilys/gatling/wiki/Checks#wiki-whatever)

## From 1.0.X to 1.1.0 <a href="#wiki-1.1.0" name="wiki-1.1.0">#</a>

### Txt scenario format has been dropped!

No sweat: you can easily convert them into Scala format:

* change extension to .scala
* surround your simulation with the following code to make it a scala class :

```scala
import com.excilys.ebi.gatling.core.Predef._
import com.excilys.ebi.gatling.http.Predef._
import com.excilys.ebi.gatling.jdbc.Predef._

class YourSimulationName extends Simulation {
  def apply = {
    YOUR SIMULATION COMES HERE
  }
}
```
* replace "runSimulations" by "List"

### Simulation class is no longer an App

Same thing above, you have to wrap your existing code with an apply method and return a List.

### Check API changes

* `eq` becomes `is`
* `neq` becomes `not`

### Launching the recorder

The recorder is no longer an ubber jar, so it is now located in the lib directory.
As it depends on other libraries, it is now to be launched from the recorder.sh/bat located in the bin directory.