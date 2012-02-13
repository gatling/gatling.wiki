If you are here, chances are that Gatling does not work as expected. To help you fixing the problem, here is a list of common problems and their solutions.

**<a href="#gatling-highcharts-split" name="gatling-highcharts-split">Q</a>: Why the hell did you move gatling-highcharts into a dedicated project?**

Highcharts and Highstock are javascript libraries whose licence is not open-source friendly. We pay licence fees so that we can package and distribute them and let people use them **for free**, but this module can't be open sourced.

We really want to keep as much code as possible under Apache 2, so we move the reports generation library implementation into a separate project.

If anyone can come with an Apache 2 licenced solution that's as sexy and plug-and-play as Highcharts and Highstock, we'd gladly make it the default implementation and integrate it into the main project!

See [Licence section](https://github.com/excilys/gatling/wiki/License)

gatling-highcharts-split 

**<a href="#wiki-gatling-home-missing" name="gatling-home-missing">Q</a>: Gatling gives me the following message: '_GATLING_HOME environnement variable is not set and could not be guessed automatically. Please set GATLING_HOME and try to launch Gatling again._'**

You have to set the GATLING_HOME environment variable. GATLING_HOME represents the path to the folder in which Gatling is installed, this folder contains the `bin` folder.

 * **Linux users**: Open `~/.bashrc` and add the following line at the end of the file: `export GATLING_HOME=/path/to/your/gatling/folder` with the right path to Gatling.
 * **Windows users**: Open the control panel, then go into `System > Advanced Settings > Environment Variables`. Create a new Environment variable named GATLING_HOME and set to the folder in which Gatling is. 
 
Restart your terminal, that's it! Now you can run Gatling.

**<a href="#wiki-stack-overflow" name="stack-overflow">Q</a>: When I launch my simulation, I get a StackOverflowError, What can I do?**

It is likely that your simulation contains a very long method chain. You can follow this [advice](https://github.com/excilys/gatling/issues/345#issuecomment-3449721) and cut your simulation or increase the stack memory size with the `-Xss` switch.

**<a href="#wiki-cant-find-solution" name="cant-find-solution">Q</a>: I haven't found my problem listed, What can I do?**

Your problem might be new, you can ask for a solution on our [Google Group](https://groups.google.com/forum/#!forum/gatling)