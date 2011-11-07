## Captures and Checks 

This page references all the captures and checks available in Gatling. The modules in which an item is present are indicated below the item's name.

Captures and checks are used on a request thanks to the methods `capture` and `check`. For example, on an HTTP request :

    http("My Request") get("My Url") capture( regexp(...) ) check( status(200) )
    
>Note: Every capture or check can accept a function as argument of the form `(c: Context) => String`. This can be useful if you want to use values from the context.

## Checks

### Header checks
_Modules: HTTP_

***
**headerEquals**

This method allows you to check that a response header's value is equal to a specified one.

    headerEquals("Content-Type", "application/json")

In this example, we check that the header **Content-Type** has **application/json** as value.

***
**headerNotEquals**

This method allows you to check that a response header's value is different from a specified one.

    headerNotEquals("Content-Type", "text/html")
    
In this example, we check that the header **Content-Type** has **not** the value **text/html**.

***
**headerExists**

This method allows you to check that a response header was sent by the server.

    headerExists("Content-Type")
    
In this example, we check that the header **Content-Type** was present in the response headers.

***
**headerNotExists**

This method allows you to check that a response header was **not** sent by the server.

    headerNotExists("Location")

In this example, we check that the header **Location** was not present in the response headers.

### Regular Expressions
_Modules: HTTP_

***
**regexpEquals**

This method allows you to verify that the regular expression matched string is equal to a specified value.

    regexpEquals("""<input type="text" name="myInput" value="(.*)" />""", "myValue")

In this example, the value matched by the regular expression must be equal to **myValue**. The regular expression gets the default value of the text input with name **myInput**.

***
**regexpNotEquals**

This method allows you to verify that the regular expression matched string is different from a specified value.

    regexpNotEquals("""<input type="text" name="myInput" value="(.*)" />""", "myOtherValue")

In this example, the value matched by the regular expression must not be equal to **myOtherValue**. The regular expression gets the default value of the text input with name **myInput**.

***
**regexpExists**

This method allows you to verify that the regular expression matched string is present in the body.

    regexpExists("""<input type="text" name="myInput" value="myValue" />""")

In this example, we want to verify that the specified string (representing an input) is present in the body.

***
**regexpNotExists**

This method allows you to verify that the regular expression matched string is **not** present in the body.

    regexpNotExists("""<p class="error">.*</p>""")

In this example, we want to verify that the specified string (representing error messages) is **not** present in the body.

### Http Status
_Modules: HTTP_

>Note: A status check is automatically added to a request when you don't specify one. It checks that the HTTP response has a 2XX status code.

***
**status**

This method allows you to verify that the status of the response is what you expect.

    status(302)
    
In this example, we verify that we get a temporary redirect.

***
**statusInRange**

This method allows you to verify that the status of the response is inside a specific range. It uses Scala ranges.

    statusInRange(200 to 299)

In this example, we verify that the status code is a 2XX one.

### XPath
_Modules: HTTP_

***
**xpathEquals**

This method allows you to verify that the result of the xpath expression is equal to a specified value.

    xpathEquals("//input\[@name='myInput'\]/@value", "myValue")

In this example, the value matched by the xpath expression must be equal to **myValue**. The xpath expression gets the default value of the input with name **myInput**.

***
**xpathNotEquals**

This method allows you to verify that the result of the xpath expression is different from a specified value.

    xpathNotEquals("//input\[@name='myInput'\]/@value", "myValue"), "myOtherValue")

In this example, the value matched by the xpath expression must not be equal to **myOtherValue**. The xpath expression gets the default value of the input with name **myInput**.

***
**xpathExists**

This method allows you to verify that the result of the xpath expression is present in the body.

    xpathExists("//input\[@name='myInput'\]")

In this example, we want to verify that the specified input (with name **myInput**) is present in the body.

***
**xpathNotExists**

This method allows you to verify that the result of the xpath expression is **not** present in the body.

    xpathNotExists("//p\[@class='error'\]")

In this example, we want to verify that the specified elements (representing error messages) are **not** present in the body.

## Captures

WIP
