One might want to pass parameters from the command line to the Simulation, for example the number of users, the duration of the ramp...

This can be done very easily with additional JAVA_OPTIONS in the launch script:

`JAVA_OPTS="-Dusers=500 -Dramp=3600"`

```scala
val nbUsers = Integer.getInteger("users", 1)
val myRamp  = Integer.getInteger("ramp", 0)
List(scn.configure.users(nbUsers).ramp(myRamp))
```

Of course, passing a String is just as easy as:

`JAVA_OPTS="-Dfoo=bar"`

```scala
val foo = System.getProperty("foo")
```