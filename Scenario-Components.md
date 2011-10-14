Reference of the different components available to write scenarios with Gatling.

### scenario

This method is the first one of a scenario. It declares a new scenario with a name as argument.

    scenario("My Scenario")

You can use any character in the name of the scenario except tabulations: **\t**.

### exec

This method is used to execute an action. Actions are usually requests (HTTP, LDAP, POP, IMAP, etc) that will be sent during the simulation. For example, using Gatling HTTP we would write the following line:

    scenario("My Scenario")
        .exec( http("Get Homepage").get("http://www.gatling-tools.org") )

Any action that will be executed will be called with exec.

>Apart from actions, exec can take a function (Context => Unit) as argument. Using this function, you can set a value in the context between to actions, eg:

    .exec( (c: Context) => c.setAttribute("myKey", "myValue") )

### pause

When a user sees a page he/she often reads what is shown and then chooses to click on another link. To reproduce this behavior, the pause method is used.

### doIf
### doFor
### doWhile
### startGroup / endGroup
### iterate
### insertChain
### capture
### check