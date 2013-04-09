# Livin' on the Edge

Gatling 2 is current under development. We've been doing massive refactoring on the inner APIs, sometimes on the outer ones. We've reached a point where we consider the APIs stable enough so that we can release a first milestone and start building new features on top of it.

If you're building your own protocol implementation, or do massive Scala engineering, we encourage you go with this milestone instead of producing more code against old/removed APIs.

# Core

## Scala 2.10

Gatling 2 uses Scala 2.10. For those using an IDE, beware of using a compatible one.

## Package and GroupId

Package and GroupId are now `io.gatling`. Update your build scripts and change the imports in your Simulations.

## Configuration

* `simulation` block has been renamed into `core`
* `directory` and `timeout` blocks have been moved into core
* `clazz` parameter has been renamed into `simulationClass``
* new `shareConnections` parameter
* new `cache` block



## Validation

`Validation` is a new thing in Gatling 2.

It's a simplified version of Scalaz Validation. Basically, it's a trait that has 2 implementations: `Success` and `Failure` that you can compose with `map` and `flatMap`. Success contains the expected result and Failure a String message.

Gatling 2 is massively built on top of it, so that errors can be gracefully handled, such as when build requests, resolving EL or passing custom functions.

## Expression

`Expression[T]` is an alias for `Session => Validation[T]`. It's the compiled result of an EL expression and the expected parameter type for most DSL methods.

## Session

The Session has been under major refactoring. You now have to use:
* `session(attributeName)` for getting the untyped value of an attribute. This will cause a `NoSuchElementException` is the attribute is missing
* `session.get[T](attributeName)` for getting an Option[T]. This will cause a `ClassCastException` if the type is wrong.
* `session.getV[T](attributeName)` for getting a Validation[T].
* `session.set(attributeName, attributeValue)` for setting an attribute. Note that as Session is immutable, this method returns the new Session.

## DSL
### New Inject API

The old `users`, `ramp` and `delay` have be removed. You now have a new fluent API that let you profile injection the way you want.

Here's an example:

```scala
setUp(scn.inject(delay(4 seconds),
                 atOnce(10 users),
                 ramp(10 users) over (5 seconds),
                 constantRate(20 usersPerSec) during (15 seconds))
         .protocolConfig(httpConf))
```

### Checks

* `transform` is now Option => Option, so one have full control of what's extracted.

### Loops

* `foreach`: the first parameter is now an expression, not the attribute name. So if you've been writing `foreach("foo", "bar")`, you now have to write `foreach("${foo}", "bar")`

# HTTP

## Connections

In Gatling 1, connections are shared amongst users. This behavior does not match real browsers, and doesn't support SSL session tracking.

In Gatling 2, the default behavior is that every user has his own connection pool. This can be tuned with the `shareConnections` configuration param.

## Request Bodies

* `body` takes a `Expression[String]` that can be an EL expression that's been implicitly compiled, or a custom Scala function.
* `byteArrayBody` takes a `Expression[Array[Byte]]`
* `rawFileBody` takes the path of a file in `request-bodies` and send it with zero-copy.
* `elTemplateBody` lets you pass a file in `request-bodies` that makes use of Gatling EL.
* `sspTemplateBody` lets you pass a file in `request-bodies` that makes use of Scalate SSP. The session is now transparently passed and bound. One can pass additional parameters,but the binding has to be manual.

Note that one can take full advantage of Scala 2.10 macros for writing template directly in Scala compiled code instead of relying on a template engine. See [Scala 2.10 string interpolation]((http://docs.scala-lang.org/overviews/core/string-interpolation.html) and Fastring (https://github.com/Atry/fastring).

For example:

```scala
object Templates {
  val template: Expression[String] = (session: Session) =>
  for {
    foo = session.getV[String]("foo")
    bar = session.getV[String]("bar")
  } yield s"""{
    foo: $foo,
    bar: $bar
  }"""
}
```

## DSL

* `multiValuedParam` now takes an EL expression.
* Shortcuts that didn't specify the value have been removed.