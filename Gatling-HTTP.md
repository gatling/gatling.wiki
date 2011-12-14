As the first protocol module of Gatling, Gatling HTTP allows you to load test web applications, web services or websites. It supports HTTP and HTTPS with almost every existing features of common browsers.

HTTP requests are declared in `exec()` method, eg:

    exec( http(...).queryParam(...) )

## Declaring an HTTP request

### http(name: String)
### methods (get, delete, post, put)
### query params
### headers
### Authentication
### Follow Redirect

## Method specific methods

### Requests with body (PUT, DELETE, POST)

fileBody...

### Requests with param (POST)

param
multipart