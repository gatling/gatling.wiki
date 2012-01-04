If you are here, chances are that Gatling does not work as expected. To help you fixing the problem, here is a list of common problems and their solutions.

**<a name="gatling_home_missing">Q</a>: Gatling gives me the following message: '_GATLING_HOME environnement variable is not set and could not be guessed automatically. Please set GATLING_HOME and try to launch Gatling again._'**

You have to set the GATLING_HOME environment variable. GATLING_HOME represents the path to the folder in which Gatling is installed, this folder contains the `bin` folder.

 * **Linux users**: Open `~/.bashrc` and add the following line at the end of the file: `export GATLING_HOME=/path/to/your/gatling/folder` with the right path to Gatling.
 * **Windows users**: Open the control panel, then go into `System > Advanced Settings > Environment Variables`. Create a new Environment variable named GATLING_HOME and set to the folder in which Gatling is. 
 
Restart your terminal, that's it! Now you can run Gatling.

**<a name="cant_find_solution">Q</a>: I haven't found my problem listed, what can I do?**

Your problem might be new, you can ask for a solution on our [Google Group](https://groups.google.com/forum/#!forum/gatling)