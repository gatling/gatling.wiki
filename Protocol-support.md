> Work in Progress!

## The Action

An Action is the actual component in charge of "doing something", like sending a request (or looping, routing, etc).
It must:

* extend the `com.excilys.ebi.gatling.core.action.Action` trait
* implement the `def execute(session: Session)` method.

This method has to perform the following operations:

* send the request
* retrieve the response
* perform checks on the response (optional)
* save elements from the checks into the session for further usage (optional)
* log the outcome:

```
scala DataWriter.logRequest(session.scenarioName,
                            session.userId,
                            "Request " + requestName,
                            requestStartDate: Long,
                            responseEndDate: Long,
                            endOfRequestSendingDate: Long,
                            endOfRequestSendingDate: Long,
                            requestResult: RequestStatus,
                            requestMessage: String)
```

* calling the next action in the chain:
```scala
next ! session
```
