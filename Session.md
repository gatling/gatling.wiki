The Session is a storage attached to each "virtual user".

Using `saveAs("key"` actually stores the data into the Session, under the given key.

Using a `${...}` EL in a String retrieves the data stored in the Session under the given key.

## Immutability <a href="#wiki-immutability" name="immutability">#</a>

The most important characteristic of Sessions is that they are **immutable**.

As Gatling engine is completely asynchronous, immutability garanties that state desynchronization can't happen when moving from one core to another.

As a consequence, editing the Session actually generates a new Session instance and leaves the original instance untouched.

## Session members <a href="#wiki-members" name="members">#</a>

* `getAttribute(key: String): Any = getTypedAttribute[Any](key)`
* `getTypedAttribute[X](key: String)`
* `getAttributeAsOption[T](key: String): Option[T]`
* `setAttributes(attributes: Map[String, Any])`
* `setAttribute(attributeKey: String, attributeValue: Any)`
* `removeAttribute(attributeKey: String)`
* `isAttributeDefined(attributeKey: String)`
* `getCounterValue(counterName: String)`
* `getTimerValue(timerName: String)`

TODO link to the scaladoc

## Building Session functions <a href="#wiki-functions" name="functions">#</a>

Sometimes, one might want to edit the Session content is a way that is not built in Gatling.

In this case, Gatling provides a hack for editing the Session programmatically.

```scala
.exex((session: Session) =>
  session.setAttribute("foo", "bar")
)
```

>Notice: As Session is immutable, so when writing a Session function, one has to ensure that it returns the new Session.

In the above example, session.setAttribute returns the new Session, and Scala automatically returns the last assignment.