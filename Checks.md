The Check API is used for verifying that the response to a request matches expectations and capturing some elements in it.

Checks are performed on a request thanks to the method `check`.
For example, on an HTTP request :

```scala
http("My Request").get("myUrl").check(status.is(200))
```

One can of course perform multiple checks:

```scala
http("My Request").get("myUrl").check(status.not(404), status.not(500)))
```

This API provides a dedicated DSL for chaining the following steps:

1. defining the check
2. extracting
3. transforming
4. verifying
5. saving

## Defining the check type

This part is specific to a given Check implementation.

The HTTP Check implementation provides the following built-ins:

### HTTP status:
`status`

Targets the HTTP response status code.

### HTTP header:
`header(headerName)`

Targets the HTTP response header of the given name.
`headerName` can be a simple String, an evaluatable String containing expression, or a (Session => String) function.

### HTTP response body:
* `regex(expression)`

Defines a Java regular expression to be applied on any text response body.

`expression` can be a simple String, an evaluatable String containing expression, or a (Session => String) function.

It can contain 0 or 1 capture group.

```scala
regex("""<td class="number">""")
regex("""<td class="number">ACC${account_id}</td>""")
regex("""<a href="/excilys-bank-web/private/bank/account/(ACC[0-9]*)/operations.html">""")
```

* `xpath(expression, namespaces)`

Defines an XPath 1.0 expression to be applied on an XML response body.

`expression` can be a simple String, an evaluatable String containing expression, or a (Session => String) function.

`namespaces` is an optional List of couples of (prefix, uri)

```scala
xpath("//input[@id='text1']/@value")
```

* `jsonPath(expression)`

Similar to XPath 1.0, but to be applied on a JSON response body. It is intended for capturing leaves of the JSON tree, so only a subset of XPath is supported.

`expression` can be a simple String, an evaluatable String containing expression, or a (Session => String) function.

```scala
jsonPath("//foo/bar[2]/baz")
```

## Extracting

* find: find the first occurrence
* find(occurrence): find the occurrence of the given rank
* findAll: find all the occurrences
* count: count all the occurrences

find(occurrence), findAll and count are only available on check types that might produce multiple results. For example, status only has find.

** Transforming

Transforming is an option step for transforming the result of the extraction








This page references all the checks available in Gatling. The modules in which an item is present are indicated below the item's name.



```scala
http("My Request") get("My Url") check( status.eq(200) )
```



## Find and Verify (TODO)

The Checks API of Gatling allows them to be single valued or multivalued. This means that you can either retrieve one or more results in the response and store them in the session.

For each type of check, there are different methods for verifying that the captured content is what it should be. Here is the list of the current strategies that can be applied to check values:

* Single-valued checks
  * `is`        - equality check. Considered verified if `captured == expected`
  * `not`       - difference check. Considered verified if `captured != expected`
  * `exists`    - existence check. Considered verified if `captured != ∅`
  * `notExists` - non existence check. Considered verified if `captured == ∅`
  * `in`        - in-range check. Considered verified if `captured ∈ expected`
* Multi-valued checks
  * `is`        - equality check. Considered verified if `captured == expected` in terms of list elements
  * `size`      - size check. Considered verified if `captured.size == expected`

>Note: If no strategy is specified, the `exists` one will be applied.

All checks presented in this page are at least single valued; some are also multivalued, this will be precised. In the DSL, any check that you'll make will be considered single valued by default; to modify it, you can use the method `find`. Here are the options:

* `∅ (nothing)` - when nothing is specified, the first occurrence of the capture will be checked
* `find(occurrence)` - when you specify an occurrence, this one will be checked. If it does not exist, check will fail.
* `findAll` - this method changes the check into a multivalued one. It is not available on every check.

## Saving values
Apart from their verification purpose, you can use checks to store values in the session. This is achieved using the `saveAs` method. This allows you to use these values later in your scenario, as explained [here](Advanced-Usage#wiki-session).

Examples:
    
    regex( a regex ).findAll.saveAs("allValues")
    xpath( a xpath expression ).eq("aValue").saveAs("theValue")

## Using checks

To help you understand the checks, here is a list of examples: 

    check( regex("""https://(.*)""").findAll.size(5) ) // Verifies that there are exactly 5 HTTPS links in the response
    check( regex("""https://(.*)/.*""").findAll.eq(List("www.google.com", "www.mysecuredsite.com")) // Verifies that there are two secured links pointing at the specified websites.
    check( status.eq(200) ) // Verifies that the status is equal to 200
    check( status.in(200 to 210) ) // Verifies that the status is one of: 200, 201, 202, ..., 209, 210
    check( regex( a regex ).find(2).exists) ) // Verifies that there are at least two occurrences of the regex
    check( regex( a regex ).notExists // Verifies that the regex is not matched in the response

## Header checks
_Single Valued_ | _Modules: HTTP_

This check is applied on the HTTP Headers of the received response. Usage:

    header(headerName: String)
    
>Note: The header names are available as constants in the DSL. They all are written in upper case and words are separated with underscores, eg: CONTENT_TYPE

## Http Status
_Single Valued_ | _Modules: HTTP_

This check is used to verify the status of the HTTP response received. Usage:

    status
    
>Note: A status check is automatically added to a request when you don't specify one. It checks that the HTTP response has a 2XX status code.

## Regular Expressions
_Multi Valued_ | _Modules: HTTP_

This check is applied on the HTTP response body, it will retrieve a value based on the regular expression specified by the user. Usage:

    regex(regularExpression: String)

>Note: In scala, you can use escaped strings with this notation: `"""my "non-escaped" string"""`. This simplifies the writing and reading of regular expressions.

## XPath Expressions
_Multi Valued_ | _Modules: HTTP_

This check is applied on the HTTP response body, it will retrieve a value based on the XPath expression specified by the user. Usage:

    xpath(xpathExpression: String)

>Note: You can also use vtdXpath(xpathExpression: String), this check uses VTD as the XPath engine, it is available as a [separate module](https://github.com/excilys/gatling-vtd).