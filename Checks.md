This page references all the checks available in Gatling. The modules in which an item is present are indicated below the item's name.

Checks are used on a request thanks to the method `check`. For example, on an HTTP request :

    http("My Request") get("My Url") check( status.eq(200) )
    
>Note: Almost every check can accept a function as argument of the form `(s: Session) => String`. This can be useful if you want to use values from the session.

>If you want to apply several checks on a response, you can pass all your checks as arguments of the `check`method:

```scala
check(status.eq(200), regex("""<td class="number">ACC${account_id}</td>""").exists)
```

## Single valued vs Multi valued

The Checks API of Gatling allows them to be single valued or multivalued. This means that you can either retrieve one or more results in the response and store them in the session.

For each type of check, there are different methods for verifying that the captured content is what it should be. Here is the list of the current strategies that can be applied to check values:

* Single-valued checks
  * `eq`        - equality check. Considered verified if `captured == expected`
  * `neq`       - difference check. Considered verified if `captured != expected`
  * `exists`    - existence check. Considered verified if `captured != ∅`
  * `notExists` - non existence check. Considered verified if `captured == ∅`
  * `in`        - in-range check. Considered verified if `captured ∈ expected`
* Multi-valued checks
  * `eq`        - equality check. Considered verified if `captured == expected` in terms of list elements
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
