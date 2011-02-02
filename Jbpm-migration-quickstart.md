To get started you need to clone the github project into your Eclipse IDE. We will assume you can do that without our help and also assume you have jBossTools installed! The project is using Maven, so you can run all of the standard stuff to get your project to build, test and install:

* mvn eclipse:eclipse
* mvn clean install
* mvn test

After that it is time to make a handy run configuration that allows you to select and migrate your existing jPDL process definitions to BPMN2 compliant process definitions, see this [post with screenshots](http://www.schabell.org/2011/02/jbpm-migration-tool-project-quickstart.html).

