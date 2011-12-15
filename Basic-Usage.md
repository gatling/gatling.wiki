Here you are, waiting to know all about Gatling and all its secrets to achieve incredibly powerful performance testing. This page and the next one will guide you through most of the features of Gatling. You'll learn about simulations, scenarios, feeders, recorder, loops, scala functions, etc. But don't worry, this won't be painful, we'll take care of you during this journey through the amazing Gatling!

Our mission during these two pages will be to test an e-banking application hosted on Cloud Foundry. We will first decide what scenario we want to create, then, we'll create it thanks to the Gatling Recorder and run it to see how the application behaved during the performance test.

## The tested application
For you to understand better what we will present in this documentation, we installed an e-banking application named 'excilys-bank' [on Cloud Foundry](http://excilys-bank-web.cloudfoundry.com) to allow you to test Gatling and the scenarios we will build in the next steps.

This application was developed by [eBusiness Information, Excilys Group] (http://www.ebusinessinformation.fr) to serve as a testing base for Gatling's performances. Indeed, it was developed with performance and code quality in mind, which lead to an incredibly fast and responsive application (benchmarks coming soon). It is available [here on Github](https://github.com/excilys/excilys-bank).

The main features available in this application are:

* Session management (login, logout)
* Accounts visualization
* Operations visualization by month
* Cards Operations visualization by month
* Transfers visualization and transfer performing

## Planning the test
To test the performance of this application, we'd like to create scenarios representative of what really happens when users navigate it. So we tried to imagine what a real user would do with our application, shrank it and we got the following:

1. The user accesses to the application
2. The user enter its credentials and logs in
3. The user accesses to the details of one of its accounts
4. The user accesses to the operations of the previous month
5. The user logs out

>Note: If the scenario was shrunk it is to be the clearest possible in the rest of this documentation.

Now that we have decided what would be the common use of our application, we can create the scenario for Gatling.

## Gatling Recorder
To ease the creation of scenarios, we will use Gatling Recorder, a tool provided with Gatling that allows you to record your actions on a web application and export them as Gatling scenarios.

This tool is launched with the following command:

    java -jar gatling-recorder-1.0.0.jar

### Configuration
Once launched, you get the following graphical interface, which shows the configuration we used to record our scenario:

-->Insert Image<--

After configuring the recorder, all you have to do is to start it and configure your browser to use Gatling Recorder's proxy.

>Note: For information about how to configure your browser, you can check out the [Recorder's documentation](Recorder).

### Recording the scenario
All we have to do now is to play our scenario on our application. Gatling Recorder will log every useful request. This is what we have done:

1. Go to the website: http://excilys-bank-web.cloudfoundry.com/
2. Authenticate using these credentials: username = `user1` & password = `password1`
3. Click on `PERSONNAL_CHECKING`
4. Click on the previous month (for us it was November as we were in December)
5. Log out

>Note: Try to act as a user, don't jump from one page to another without taking the time to read; this will make your scenario closer to real user behavior.

When you have finished to play the scenario, you can click on `Stop`, and your first Gatling scenario will be created by the recorder.

The Gatling scenario corresponding to our example is available in the folder `user-files/scenarios` of your Gatling installation under the name `basic-usage-example`.

## Gatling scenario explained
So now you've got a file with some mysterious dialect written in it. Nice! but... what does this mean? Don't worry, we are going to decrypt these bizarre words for you :-)

The file contains 4 different parts:

* The HTTP protocol configuration
* The headers definition
* The scenario
* The simulation definition

We are going to explain the 



val headers_1 = Map(
val scn = scenario("Scenario name")
	.exec(
		http("request_1")
		.get("/")
		.headers(headers_1)
		.check(status.eq(302))
	)
	.pause(0, 100, MILLISECONDS)
	.exec(
		http("request_2")
		.get("/public/login.html")
		.headers(headers_1)
	)
	.pause(12, 13)
	.exec(
		http("request_3")
		.post("/login")
		.param("username", "user1")
		.param("password", "password1")
		.headers(headers_3)
		.check(status.eq(302))
	)


val PROTOCOL = "http"
val HOST = "excilys-bank-web.cloudfoundry.com"
val urlBase = PROTOCOL + "://" + HOST
val httpConf = httpConfig.baseURL(urlBase)

val scnConf = scn.configure users 1 protocolConfig httpConf
runSimulations(scnConf)






## explain scenario ( exec, http, pause, httpConfig )

## config simulation ( augmenter le nombre d'users ) 

## add Feeder

## add Loop (basic one (times, during))

## put scenario into Gatling

## Run scenario

## present reports

## Gatling OPTS