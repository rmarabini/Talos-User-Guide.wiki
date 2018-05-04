Ruska is a NAS used to move data from the CNB cryoEM service. Follows a description of the different script that may be used to move data.

Table of Contents:
* [Introduction](#Introduction)
* [copy_data_only.py](#copy_data_only)
* [copy_project_only.py](#copy_project_only)
* [copy_data_and_project.py](#copy_data_and_project)
* [copy_remote.py](#copy_remote)

### Introduction
The three first scripts are designed to transfer data FROM the CNB network. The fourth one _copy_remote_
make the data accessible from outside. All scripts must be executed from ruska

### copy_data_only
Copies ONLY the data recorded by the microscope (no Scipion project).

User to execute script: scipionuser@ruska

USAGE:
```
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

```

Remember to UMOUNT (as administrator) the usb disk before removing it: sudo umount /volumeUSB2/usbshare

By default the script shows two lists with available projects and usb disks

```
PROJECT NAMES------------------------------
   2018_04_06_rocio-arranz_ci2_10m
   2018_04_16_ana_t7
   2018_04_24_fcojavierchichon_aldolase2
   2018_04_27_rocio-arranz_cct_pfd
   2018_05_03_dunia-asensio-cob_dlps_rotavirus_a_2nd_session
USB DISK AVAILABLES------------------------
   /volumeUSB2/usbshare
   /volumeUSB1/usbshare
```
A log file (named with the projectname) is stored in scipionuser@ruska:Logs).
### copy_project_only
Identical to the previous script but copies ONLY the Scipion project (NOT the data recorded by the microscope.

### copy_data_and_project
Identical to the previous script but copies BOTH the Scipion project and the data recorded by the microscope.

### copy_remote
Allows to access a project from outside the CNB network.

User to execute script: administrator

USAGE:
```
usage: copy_remote.py [-h] projname keyfile

Allow project to be accessed from outside

positional arguments:
  projname    source directory
  keyfile     file with public key

optional arguments:
  -h, --help  show this help message and exit

Example: /usr/local/cryoEm/copy_remote.py 2018_04_16_belen_t7 idrsa_pub
```

By default the script shows a list with the available projects:

```
PROJECT NAMES------------------------------
   2018_04_06_rocio-arranz_ci2_10m
   2018_04_16_ana_t7
   2018_04_24_fcojavierchichon_aldolase2
   2018_04_27_rocio-arranz_cct_pfd
   2018_05_03_dunia-asensio-cob_dlps_rotavirus_a_2nd_session
```

IMPORTANT: command to retrieve data 

> rsync --progress -av -e "ssh -p 2222" scipionuser@ruska.cnb.csic.es:. projectName

IMPORTANT: when done unmount the projects and delete key from authorized_keys file