# EMserver

Table of Contents:
* [Introduction](#introduction)
* [Gui Description](#gui-description)
* [Start Server](#start-server)
* [Clean all Jobs](#clean-all-jobs)


### Introduction
   `EMserver` is the user interface that satisifies the following funtions:
  * User perspective
    * Creates the set of directories used by the microscope (EPU) to save the movies
    * Starts `Scipion` image processing workflow   
    * Backups the data to a disk/remote-machine
    * Produces a (pdf) report of the current data acquisition
    * Print the URL where a live (html) is been displayed
    * Creates new user accounts
  * Administrator perspective:
    * Adds new workflows
    * Manages user accounts
    * Gives access to the database in which the data used in the statistics is persisted
  * Statistics
    * plots resolution of the different data acquisitions
    * plot astigmatism of the different data acquisitions
    

This is a client-server utility. Usually the server is running (if not see section [Start Server](#start-server)) and users may connect to it from any browser at address http://localhost:8000. 

### Gui Description

The GUI presents the following tabs:
 * [Create Project](create-project)

 * link:create-project[Create Project]
 * link:create-report[Create Report]
 * link:create-statistics[Create Statistics]
 * link:log-in[Log-In/Sign-In]
 1. link:MicrosopeStatus[Microscope Status]

### Start Server
Most of the time the server will be running. If this is not the case start it by typing in a terminal:

> scipion-start-server

A new instance of the  server can only be started if all the processes started by the last instance have finished. This processes may be ended as described [Here](#clean-all-jobs)

### Clean all Jobs
In case you want to clean all jobs sent by  _EMadmin_ (usually to restart it) type in a terminal.

> lsof -i tcp:8000 | awk 'NR!=1 {print $2}' | xargs kill

