# jBPM Migration Tool Project

The goal of this project is to provide for existing users of jBPM some migration tooling to assist with moving to jBPM5. There will be a phases approach taken to this tooling project as follows:
 
* provide for jPDL3 to BPMN2 ProcessDefinitionMigration (XML)
  * CLI tool
  * get it included in JBoss Tools (like right mouse on process definition to convert)
* provide for tooling to map jBPM3 API usage to jBPM5 API usage
  * scan a code base or project
  * provide suggested mappings
  * provide list of non-mappable calls or calls needing human intervention
* provide jPDL4 to BLPMN2 process definition migration (XML)
  * same as initial tooling, just extended for jBPM4
* provide for tooling to map jBPM4 API usage to jBPM5 API usage
  * same as initial tooling, just extended for jBPM4
 
All of this projects development work will be based on provided use cases. If you have use cases that we are unable to correctly process please feel free to submit!

# Migration poll
[When migrating jBPM projects, what is your most important feature for support tooling?](http://community.jboss.org/polls/1064)
 
# How to setup jBPM migration tool
We are putting together a short [[jbpm migration quickstart]] document for getting this tooling running on your machine, let us know what you think.

# Development
The project [code can be found at github.](https://github.com/eschabell/jbpmmigration).

# Releases
[[jbpmmigration v0.1]] (24 Jan 2011)

[[jbpmmigration v0.2]] (05 Feb 2011)

[[jbpmmigration v0.3]] (14 Feb 2011)

[[jbpmmigration v0.4]] (11 Mar 2011)

[[jbpmmigration v0.5]] (23 Mar 2011)

# Development team
[Maurice de Chateau](https://github.com/mauricedchateau)

[Eric D. Schabell](https://github.com/eschabell)