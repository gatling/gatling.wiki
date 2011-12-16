If you are here, you probably know a bit of Gatling. To show the advanced features of Gatling, we will continue to improve the scenario we developed in [Basic Usage](Basic-Usage). This scenario and the advanced one are available as examples in the Gatling bundle.

## Checks
### What are they?
Checks are an important feature of Gatling, as you may have noticed, there are some added by the Recorder:

    .exec(
      http("request_1")
        .get("/")
        .headers(headers_1)
        .check(status.eq(302))
    )

The `check` method is used to add Checks on the current request. A check captures data in the response and makes sure that it is what you expected. For instance, `status.eq(302)` verifies that the HTTP response status code is equal to 302 (Moved Temporarily). There are 4 kinds of checks:

* HTTP Response Status
* HTTP Headers
* HTTP Body with Regular Expressions
* HTTP Body with XPath Expressions

### Making sure that the scenario goes well
What if the login process succeeded (we actually got our 302 status code), but the page shown is an error page? (Custom 404 for example).

We would like to verify that we actually are viewing the list of our accounts. To do so, we will use a Regular Expression Check:

    .exec(
      http("request_4")
        .get("/private/bank/accounts.html")
        .headers(headers_4)
        .check(regex("""<td class="number">ACC${account_id}</td>""").exists)
    )

>Note: The ${account_id} syntax is the same as for the feeders, we will explain it right after.

Here, we verify that the string `"""<td class="number">ACC${account_id}</td>"""` is present in the body of the response we received. 

`exists` is the strategy of the Check; there are several ones: `notExists`, `eq`, `neq`, etc. For more information about Checks, see their [reference](Checks-Reference).

## The Session
When a simulation is run, each user has its own session in Gatling. It is used by the engine to exchange data between requests, but you can also benefit from this session.

What if you want to make your scenario more dynamic? For now, we store the `account_id` in our Feeder, this is quite annoying, and could lead to heavy file generation. We want to remove the `account_id` from our feeder and get it directly from the `Account Page`.

To do so, we can use the `saveAs(sessionKey: String)` method; it will save the value captured by the check into the session under the key `sessionKey`. Thanks to this feature, we can now change our feeder:

    /* user_credentials.csv */
    username,password
    user1,password1
    ...
    user10,password10

>Note: We use a different name, because now we only have the user's credentials.

    /* Old Scenario */                                      |  /* New Scenario */
    -------------------------------------------------------------------------------------------------------
    feed(csv("user_informations.csv"))                      |  feed(csv("user_credentials.csv"))
    ...                                                     |  ...
    .check(                                                 |  .check(
      regex("""<td class="number">ACC${account_id}</td>""") |    regex("""<td class="number">ACC(\d+)</td>""")
        .exists                                             |      .saveAs("account_id")
    )                                                       |  )


As you might have seen, we use an Expression Language to get values from the session. If you have used ELs from other languages, you can recognize the syntax: `${ variable }`. Here, variable represents the key of the session value we want to get.

## Conditional Execution
You might have to execute different actions depending on a value in the session; to do so, you can use conditional execution. 

Conditional execution is achieved with two methods:

* `doIf` - Used as a classical if statement
* `loop(...).asLongAs` - Used as a classical while statement

As an example, we could simulate that user7 is the only one to click on the logout button:

    .doIf("${username}", "user7",
      chain
        .exec(
          http("request_9")
            ...
        )
        .pause(0, 100, MILLISECONDS)
        .exec(
          http("request_10")
            ...
        )
    )

`doIf` and `asLongAs` condition can be expressed using two strings that will be tested for equality (as shown in the previous example). It can also be expressed as a Scala Function of type `Session => Boolean`.

To illustrate this, we can simulate the opposite of the previous example; that is to say every user will click on `logout` except user7:

    .doIf( (s: Session) => s.getAttribute("username") != "user7",
      chain
        ...
    )

>Note: This version will be used in our scenario.

## Multi-Scenarios Simulations
What if your web application is used by different kind of users? You might want to 

## Scala scenario + Archetype

## Options (Config files, CLI options, Java options)