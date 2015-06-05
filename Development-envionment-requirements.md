# Overview

This page is just a list of any non-standard setup that is required to build the code

# General

* Maven must be installed and point to a JDK8 instance.

# Eclipse setup

* JAVA_HOME needs to point to a JDK8 (And then after restarting eclipse, you may need to Maven>Update project to make errors go away)
* Install EclEmma (And then after restarting eclipse, you may need to Maven>Update project to make errors go away)

# Windows specific

* Tests/executables must be run with `-Dhadoop.home.dir=<PATH/TO>aleph2_storage_service_hdfs\win_hadoop_home`
  * (this can be set in eclipse via Windows>Preferences>Java>Installed JREs, pick default JDK, set in the options text field; when running from the command line, use JAVA_OPTS)

# Using Maven

Building maven is somewhat not standard because of some circular dependencies (via the "test" scope) required for system testing performed using JUnit