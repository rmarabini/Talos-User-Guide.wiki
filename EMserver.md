# EMserver

Table of Contents:
* [Introduction](#introduction)
* [Start Server](#start)
* [Clean all Jobs](#clean)


### Introduction
   To be done

### Start Server
Most of the time the server will be running. If this is not the case start it by typing in a terminal:

> scipion-start-server

### Clean all Jobs
In case you want to clean all jobs sent by  _EMadmin_ (usually to restart it) type in a terminal.

> lsof -i tcp:8000 | awk 'NR!=1 {print $2}' | xargs kill
