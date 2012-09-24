Reference of the different components available to write scenarios with Gatling.

## scenario <a href="#wiki-scenario" name="scenario">#</a>

`scenario` is the way to bootstrap a new scenario.

```scala
scenario("My Scenario")
```

You can use any character in the name of the scenario **_except_** tabulations: **\t**.

## chain _(deprecated since 1.3.0, will be removed in 1.4.0)_ <a href="#wiki-chain" name="chain">#</a>

A `chain` is a scenario part. It can be used for composing/reusing scenario parts for building multiple scenarios. It is also used a the parameter type for control structures such as loops and conditional statements.

```scala
val myScenarioPart = chain. ...
```

> Note, since 1.3.0, it is now longer required to bootstrap scenario parts from `.chain`.

```scala
val chain1 = chain.exec(...) // deprecated
val chain2 = exec(...)
```

## `bootstrap` _(since 1.3.0)_ <a href="#wiki-bootstrap" name="bootstrap">#</a>

Import bootstrap methods with `import bootstrap._` let you directly call DSL methods without having to use `chain` like in old Gatling versions.

`bootstrap` is actually an empty chain, so it can be used for example for bootstrapping a Scala foldLeft.

## insertChain _(deprecated since 1.3.0, will be removed in 1.4.0)_ <a href="#wiki-insert-chain" name="insert-chain">#</a>

This method allows you to define a chain in the script and use it at different places in the scenario:

```scala
// deprecated way
val myChain = chain.exec( http("...") ... ).pause(4).exec( http("...") ...) ...

scenario("My Scenario")
    .insertChain(myChain)
    .exec( http("...") ... )
    .insertChain(myChain)
```

As the previous example shows, the same chain can be inserted at several places in the scenario. You can use this chain directly in methods expecting chains as parameters.

>Note: As of 1.3.0, one can use the `exec` method for inserting chains.

>Note: If you want to repeat the use of a chain, prefer using a loop

## exec <a href="#wiki-exec" name="exec">#</a>

This method is used to execute an action. Actions are usually requests (HTTP, LDAP, POP, IMAP, etc) that will be sent during the simulation. Any action that will be executed will be called with exec.

For example, one using Gatling HTTP module would write the following line:

```scala
scenario("My Scenario")
    .exec( http("Get Homepage").get("http://github.com/excilys/gatling") )
```

Since 1.3.0:

* `exec` can be called directly without requiring a `chain` element
* `exec` can be passed multiple chains
used for inserting multiple actions or chains.

```scala
// build a chain with actions being inserted one by one
val chain1 = exec(http("Get Homepage").get("http://github.com/excilys/gatling"))
             .exec(http("Get Wiki").get("http://github.com/excilys/gatling/wiki"))

val chain2 = exec(http("Get Homepage").get("http://github.com/excilys/gatling"))
             .exec(http("Get Issues").get("http://github.com/excilys/gatling/issues"))

scenario("My Scenario")
    .exec(chain1, chain2)
```

### Session manipulation
Apart from actions, exec can take a function (Session => Session) as argument. Using this function, you can set a value in the session between two actions, eg: `exec( (s: Session) => s.setAttribute("myKey", "myValue") )`

>Be advised that Sessions are immutable in Gatling. That's why the signature of the function is `Session => Session`. Don't forget to return the session if needed.

## pause <a href="#wiki-pause" name="pause">#</a>

When a user sees a page he/she often reads what is shown and then chooses to click on another link. To reproduce this behavior, the pause method is used.

> Since 1.3.0: Using TimeUnit parameters has been deprecated and will be removed in 1.4.0. See below.

There are several ways of using it:

**With fixed duration**

```scala
pause(4)           // will pause for 4 seconds
pause(4, SECONDS)  // if you want to specify the unit (WARNING: deprecated)
pause(4 seconds)   // new syntax since 1.3.0
```

**With uniform random duration**

```scala
.pause(4, 5)          // will pause between 4 and 5 seconds
.pause(4, 5, SECONDS) // you can also specify the unit if you need to (WARNING: deprecated)
.pause(4 seconds, 5 seconds)
```

**With exponential random duration _(since 1.2.0)_**

```scala
.pauseExp(4)          // will pause with a mean value of 4 seconds
.pauseExp(4, SECONDS) // you can also specify the unit if you need to (WARNING: deprecated)
.pauseExp(4 seconds)  // new syntax since 1.3.0
```

**With custom duration generator _(since 1.3.0)_**

```scala
.pauseCustom(() => Long)
```

>Deprecated available units are: NANOSECONDS, MICROSECONDS, MILLISECONDS, SECONDS, MINUTES, HOURS, DAYS
>Available units are: nanosecond(s), microsecond(s), millisecond(s), second(s), minute(s), hour(s), day(s)

## doIf <a href="#wiki-do-if" name="do-if">#</a>

Gatling's DSL has conditional execution support. If you want to execute a specific chain of actions only when some condition is satisfied, you can do so using the doIf method. It will check if a value in the session equals the one you specified:

```scala
.doIf("${myKey}", "myValue") {
   exec( http("...") ... ) // executed if the session value stored in "myKey" equals "myValue"
}
```

As you can see, the executed actions if the condition is false are optional.

If you want to test other conditions than equality, you'll have to use a scala function to write it:

```scala
.doIf( (s: Session) => s.getTypedAttribute[String]("myKey").startsWith("admin")) {
   exec( http("if true") ... ) // executed if the session value stored in "myKey" starts with "admin"
}
```

Scala functions may seem complex, but they are really useful. Their usage is covered in [Advanced usage of Gatling](Advanced-Usage#wiki-scala-functions).

## doIfOrElse <a href="#wiki-do-if" name="do-if-or-else">#</a>

Similar to `doIf`, but with a fallback if the condition evaluates to false.

```scala
.doIfOrElse("${myKey}", "myValue") {
   exec( http("if true") ... ) // executed if the session value stored in "myKey" is equal to "myValue"
} {
   exec( http("if false") ... ) // executed if the session value stored in "myKey" is not equal to "myValue"
}

.doIfOrElse( (s: Session) => s.getTypedAttribute[String]("myKey").startsWith("admin")) {
   exec( http("if true") ... ) // executed if the session value stored in "myKey" starts with "admin"
} {
   exec( http("if false") ... ) // executed if the session value stored in "myKey" does not start with "admin"
}
```

## randomSwitch <a href="#wiki-randomSwitch" name="randomSwitch">#</a>

randomSwitch can be used to emulate simple [Markov chains](http://en.wikipedia.org/wiki/Markov_chain). Simple means cyclic graphs are not currently supported.

```scala
.randomSwitch( // beware: use parentheses, not brackets!
    percentage1 -> chain1,
    percentage2 -> chain2
)
```

Percentages sum can't exceed 100%. If sum is inferior to 100%, users that won't fall into one of the chains will simply exit the switch and continue.
Once users are done with the switch, they simply continue with the rest of the scenario.

One can omit the percentages. In this case, percentages will be equally distributed amongst chains.

```scala
.randomSwitch(
   chain1,
   chain2
)
```

## roundRobinSwitch <a href="#wiki-roundRobinSwitch" name="roundRobinSwitch">#</a>

Quite similar to `randomSwitch` except dispatch uses a round-robin strategy.

```scala
.roundRobinSwitch( // beware: use parentheses, not brackets!
   chain1,
   chain2
)
```

## loop _(deprecated since 1.3.0, will be removed in 1.4.0)_ <a href="#wiki-loop" name="loop">#</a>

> Note: Since 1.3.0, use `repeat` instead of `loop().times`, `during` instead of `loop().during` and `asLongAs` instead of `loop().asLongAs`.

Often, you'll want to have your simulated users repeat several tasks. To help you with these iterative actions, Gatling provides 3 loop structures based on: a fixed number of iterations, a duration or a stop condition.

### usage

Usage of loops is almost the same for each type. It starts with the method _loop_:

```scala
loop(
   exec( http("...") ... )
)
```

This keyword indicated that the chain in the loop will eventually be executed several times. To specify the type of loop, you can add:

```scala
.times(20)                       // will loop on the chain 20 times
.times("${myKey}")               // will loop on the chain as many times as the Int value of the Session attribute myKey
.times((s:Session) => /* something that returns an Int*/)
OR
.during(20)                      // will execute the chain until 20 seconds passed at least
.during(20, SECONDS)             // you can specify the time unit if you want
OR
.asLongAs("${myKey}", "myValue") // will execute the chain while the session value in "myKey" equals "myValue"
.asLongAs((s:Session) => /* something that returns an Boolean*/)
```
 
Regarding the during method, keep in mind that the duration time is checked each time the chain has been executed. Therefore, it could last **more** than the time you specified.

Finally, the `asLongAs` method takes a condition and executes the chain _as long as_ the condition is true. Thus, the chain can also not be executed at all if the condition is false when the scenario reaches the loop.

### loop counter

If you're a developer, you are familiar with loops and recognized that times is a for loop and the others are while loops. As in any programming language, these loops have internal counters that you can use in your actions. Here's how you can use them:

```scala
loop(
   exec( (s: Session) => println(s.getCounterValue("myLoop")); s ) // This function prints the value of the counter on the console
).counterName("myLoop").times(10)
```
    
First you have to specify the name of the counter, here it is named "myLoop". Then, when writing the actions that will be executed, you can access the counter value thanks to the `getCounterValue` method. This example would print the value from 0 to 9 in the console. The session is then returned in order to keep the immutable behaviour of a session (see [Session](Session#wiki-functions) for more details on this).

>Don't forget that the counter starts at 0!

## repeat _(since 1.3.0)_ <a href="#wiki-repeat" name="repeat">#</a>

```scala
.repeat(times, counterName) {
    myChain
}
```

`times` can be an Int, an EL pointing to an Int Session attribute, or a function.

`counterName` is optional and can be used to force the name of the loop counter. Current value can be retrieved on the Session with `session.getCounterValue(counterName)`. 

```scala
.repeat(20) {myChain}     // will loop on myChain 20 times
.repeat("${myKey}") {}    // will loop on myChain as many times as the Int value of the Session attribute myKey
.repeat((s:Session) => /* something that returns an Int*/) {}
```

## during _(since 1.3.0)_ <a href="#wiki-during" name="during">#</a>

```scala
.during(duration, counterName) {
    myChain
}
```

`duration` can be an Int for a duration in seconds, or a duration expressed like `500 milliseconds`.

`counterName` is optional.

```scala
.during(20) {myChain}     // will loop on myChain 20 seconds
.during(20 minutes) {myChain}     // will loop on myChain 20 minutes
```

## asLongAs _(since 1.3.0)_ <a href="#wiki-asLongAs" name="asLongAs">#</a>

```scala
.asLongAs(condition, counterName) {
    myChain
}
```

`condition` is session function that returns a boolean.

`counterName` is optional.

```scala
.asLongAs((session:Session) => true) {myChain}     // will loop forever
```

## tryMax _(since 1.3.0)_ <a href="#wiki-tryMax" name="tryMax">#</a>

```scala
.tryMax(times, counterName) {
    myChain
}
```

myChain is expected to succeed as a whole. If an error happens (a technical exception such as a time out, or a failed check), the user will bypass the rest of the chain and start over from the beginning.

`times` is the maximum number of attempts.

`counterName` is optional.

## exitBlockOnFail _(since 1.3.0)_ <a href="#wiki-exitBlockOnFail" name="exitBlockOnFail">#</a>

```scala
.exitBlockOnFail {
    myChain
}
```

Quite similar to `retryMax`, but without looping on failure.

## exitHereIfFailed _(since 1.3.0)_ <a href="#wiki-exitHereIfFailed" name="exitHereIfFailed">#</a>

```scala
. exitHereIfFailed
```

Make the user exit the scenario from this point if it previously had an error.