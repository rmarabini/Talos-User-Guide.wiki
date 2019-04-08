Table of Contents:
* [Introduction](#introduction)
* [Gui Description](#gui-description)
* [Start Server](#start-server)
* [Clean all Jobs](#clean-all-jobs)
* [Rename Disk Label](#rename-disk-label)
* [Testing in Einstein](#testing-in-einstein)

<img src="https://github.com/rmarabini/Talos-User-Guide/blob/master/Images/EMadmin/eMadmin.png" width="512">

*EMadmin screenshoot*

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
 * [Create Report](create-report)
 * [Create Statistics](create-statistics)
 * [Log-In/Sign-In](log)

### Start Server
Most of the time the server will be running. If this is not the case start it by typing in a terminal:

> scipion-start-server

A new instance of the  server can only be started if all the processes started by the last instance have finished. This processes may be ended as described [Here](#clean-all-jobs)

### Clean all Jobs
In case you want to clean all jobs sent by  _EMadmin_ (usually to restart it) type in a terminal.

> lsof -i tcp:8000 | awk 'NR!=1 {print $2}' | xargs kill

### Rename Disk Label
If you wish to rename the disk (partition) label as administrator:

> sudo umount /dev/sdX1
> sudo exfatlabel /dev/sdg1 "servicio_1"
> sudo mount /dev/sdX1 /media/scipionuser/servicio_1

where /dev/sdX1 is the partition name

### Testing in Einstein

  *  open a vnc conection with Einstein
    * connect to Einstein using ssh as scipionuser
    * start the server:    `vncserver -kill :1; rm -rf /tmp/.X11-unix ~/.vnc/*log ~/.vnc/*pid; vncserver -geometry 1280x960 
`
    * in your computer opena vnc client; vncviewer einstein:PORTNUMBER (usually 1)
  * Updaet EMadim
    * cd /home/scipionuser/EMadmin/EMadmin/src
    * `git pull`
  * Update scipion if needed
    * cd /home/scipionuser/scipion
    * `git pull`
    * /home/scipionuser/scipion/scipion install -j 4
  * Start a virtual environment `vir`
  * add scipion path to PATH `export PATH=$PATH:scipion`
  * launch django server: `python manage.py runserver`

  * Execute test (from srec) `python Test/emadmin_test.py`
  * execute scipion protocols
  * check html report

REmote conection
  * In einstean start server 
    * vncserver -kill :1
    * rm -rf /tmp/.X11-unix ~/.vnc/*log ~/.vnc/*pid; vncserver -geometry 1280x960 
  * Im client run 
    * xtigervncviewer -SecurityTypes VncAuth  :1 o vncviewer einstein.cnb.csic.es:1




