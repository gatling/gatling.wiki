The Session is a storage attached to each "virtual user".

Using `saveAs("key"` actually stores the data into the Session, under the given key.

Using a `${...}` EL in a String retrieves the data stored in the Session under the given key.

## Immutability

The most important characteristic of Sessions is that they are **immutable**.

As Gatling engine is completely asynchronous, immutability garanties that state desynchronization can happen when moving from one core to another.

It means that every time you want to edit the Session content, you actually generate a new Session instance.

## Session members

* getAttribute(key: String): Any = getTypedAttribute[Any](key)
* getTypedAttribute[X](key: String)
* getAttributeAsOption[T](key: String): Option[T]
* setAttributes(attributes: Map[String, Any])
* setAttribute(attributeKey: String, attributeValue: Any)
* removeAttribute(attributeKey: String)
* isAttributeDefined(attributeKey: String)
* getCounterValue(counterName: String)
* getTimerValue(timerName: String)

TODO link to the scaladoc

## Building Session functions

Sometimes, one might want to edit the Session content is a way that is not built in Gatling.

In this case, one can write an Action that will only result in editing the Session.

```scala
.exex((session: Session) =>
  session.setAttribute("foo", "bar")
)
```

>Notice: As stated above, Session is immutable, so when writing a Session function, one has to ensure that it return the new Session.

In the above example, session.setAttribute returns the new Session, and Scala automatically returns the last assignment.