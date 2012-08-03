If you want to execute some Gatling simulations from Jenkins :

1. Create a job that will execute the Gatling simulation through the Maven plugin

2. Configure a post-build action that will publish the HTML report through the HtmlPublisher plugin (cf : 
https://github.com/jenkinsci/htmlpublisher-plugin)


![Jenkins configuration for publishing Gatling reports](img/jenkins_publish_html.png)