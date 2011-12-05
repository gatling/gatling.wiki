## Checks 

This page references all the checks available in Gatling. The modules in which an item is present are indicated below the item's name.

Checks are used on a request thanks to the method `check`. For example, on an HTTP request :

    http("My Request") get("My Url") check( status.eq(200) )
    
>Note: Almost every check can accept a function as argument of the form `(s: Session) => String`. This can be useful if you want to use values from the session.


### Single valued vs Multi valued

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

All checks presented in this page are at least single valued; some are also multivalued, this will be precised. In the DSL, any check that you'll make will be considered single valued by default; to modify it, you can use the method `find`. Here are the options:

* `∅ (nothing)` - when nothing is specified, the first occurrence of the capture will be checked
* `find(occurrence)` - when you specify an occurrence, this one will be checked. If it does not exist, check will fail.
* `findAll` - this method changes the check into a multivalued one. It is not available on every check.


### Using checks

To help you understanding the checks, here is a list of examples: 

    check( regex("""https://(.*)""").findAll.size(5) ) // Verifies that there are exactly 5 HTTPS links in the response
    check( regex("""https://(.*)/.*""").findAll.eq(List("www.google.com", "www.mysecuredsite.com")) // Verifies that there are two secured links pointing at the specified websites.
    check( status.eq(200) ) // Verifies that the status is equal to 200
    check( status.in(200 to 210) ) // Verifies that the status is one of: 200, 201, 202, ..., 209, 210
    check( regex( a regex ).find(2).exists) ) // Verifies that there are at least two occurrences of the regex
    check( regex( a regex ).notExists // Verifies that the regex is not matched in the response

### Header checks
_Modules: HTTP_
_Single Valued_

This check is applied on the HTTP Headers of the received response.

    header(HeaderName: String)
    
The header names are available as constants in the DSL. They all are written in upper case and words are separated with underscores, eg: CONTENT_TYPE

### Regular Expressions (WIP)
_Modules: HTTP_
_Multi Valued_

This check is applied on the HTTP response body.

    regex(regularExpression: String)


### Http Status
_Modules: HTTP_

>Note: A status check is automatically added to a request when you don't specify one. It checks that the HTTP response has a 2XX status code.

### XPath
_Modules: HTTP_

