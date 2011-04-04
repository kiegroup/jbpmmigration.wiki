To get started you need to clone the github project into your Eclipse IDE. We will assume you can do that without our help and also assume you have jBossTools installed! The project is using Maven, so you can run all of the standard stuff to get your project to build, test and install:

* mvn eclipse:eclipse
* mvn clean install
* mvn test

After that it is time to make a handy run configuration that allows you to select and migrate your existing jPDL process definitions to BPMN2 compliant process definitions, see this [post with screenshots](http://www.schabell.org/2011/02/jbpm-migration-tool-project-quickstart.html).

## Custom Java Nodes

If you want to make use of the custom domain specific nodes, just see the [jBPM User Guide Chapter 7](http://docs.jboss.org/jbpm/v5.0/userguide/ch07.html). We have provided for this custom node to run any migration of a process definition that includes handler or action classes. 

The necessary files can be found in the resources META-INF directory, [for details see this commit](https://github.com/eschabell/jbpmmigration/commit/c81819f8a616358331b4dcad54dd78768def14a6).