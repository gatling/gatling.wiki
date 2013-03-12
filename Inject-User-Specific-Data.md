As explained in the documentation, a Feeder is shared amongst all users.

So, what if one want to inject user specific data?

Rest assured, this can be achieve programmatically, with the support of Gatling built-ins:
* `csv` and the likes are actually parsers that produce Map[String, String] (they are implicitly or explicitly converted into Feeders with the `.queue` method and the likes).
* `foreach` can be used to looping onto a Sequence session attribute

In the following example, we assume that:
* the `credential.csv` file contains 2 columns named `username` and `password`
* the `documents.csv` contains document records indexed by a column named `username`. This way, we intend to have every user picks its specific records.
* the `documents.csv` contains at least one record per user

```scala
val credentials = csv("credentials.csv") // use the default/implicit queue strategy
val documents = csv("documents.csv").groupBy(_("username")) // group the document records by username

val scn = scenario("Sample")
  .feed(credentials) // inject credentials into the user Session
  .exec( session =>
    val username = session.getTypedAttribute[String]("username") // get the username
    session.setAttribute("documents", documents(username)) // inject into the Session the documents specifi to the users
  )
  .foreach("${documents}", "document") { // loop on the documents and store the current document record
    exec( session =>
      val document = session.getTypedAttribute[Map[String, String]]("document") // get the current document
      session.setAttributes(documents) // inject the record as separate attributes into the Session
    )
    ... // do work with the document data
  }
```