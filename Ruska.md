Ruska is a NAS used to move data from the CNB cryoEM service. Follows a description of the different script that may be used to move data.

Table of Contents:
* [Introduction](#Introduction)
* [copy_data_only](#copy_data_only)
* [copy_project_only](#copy_project_only)
* [copy_data_and_project_only](#copy_data_and_project_only)
* [copy_remote](#copy_remote)

### Introduction
The three first scripts are designed to transfer data inside the CNB network. The fourth one _copy_remote_
make the data accessible from outside. All scripts must be executed from ruska

### copy_data_only
Copies ONLY the data recdorded by the microscope (no Scipion project)

::
  usage: copy_data_only.py [-h] [--timeout TIMEOUT] projname target

  Copy Data (no project) files

  positional arguments:
    projname           source directory
    target             target directory

  optional arguments:
    -h, --help         show this help message and exit
    --timeout TIMEOUT  timeout (default=5, unit=days)

  Example: ./copy_data_only.py 2018_04_16_belen_t7 /volumeUSB2/usbshare
  Example: ./copy_data_only.py 2018_project_blas jmv@hilbert:.
  Example: ./copy_data_only.py 2018_04_16_belen_t7 /volumeUSB2/usbshare --timeout 1
    where 1 is run for 1 day (5 days is the default)




UMOUNT (as administrator): sudo umount /volumeUSB2/usbshare

user_to_execute_script: scipionuser
parameters1: name of project to transfer

### copy_project_only
### copy_data_and_project
### copy_remote