# Multi-Threaded-SCP
DESCRIPTION:
This script is used to perform SCP of multiple files in parallel using provided number of threads at a time.

## PREREQUISITE TO USE THIS SCRIPT:
1. Configure 'SSH with No Password' between the Source & the Target servers.
2. Execute this script on the Source server where you have the files present currently.

## GENERAL SYNTAX:::
MULTI-THREADED_SCP.sh <DIR_SOURCE> <TARGET_USER> <TARGET_HOST> <DIR_TARGET> <PARALLEL_THREADS> <FILE_PATTERN>

###  DIR_SOURCE::
      Provide the source directory for all files, make sure to have / at the end. e.g. - /Backup/SIDP/
### TARGET_USER::
      Provide the TARGET_USER at the target host with which you have the password-less SSH setup
### TARGET_HOST:
      Provide the fully qualified domain name of the target host
### DIR_TARGET::
      WARNING ::: DO NOT USE /home or the root directory /, if you fill it up, your server might go down WARNING ::: 
      Provide the directory name at the target host where you would like the files transferred, make sure to have / at the end. e.g. - /Backup/SIDQ/ 
      Make sure that you have appropriate write permission on the directory
### PARALLEL_THREADS::
      Provide the no. of parallel scp threads you would like to run on the source server
      Try to be cautious of the available no. of CPUs at your source server, please don't choke it
### FILE_PATTERN::
      Provide a pattern for searching the relevant files in your source directory
      If you want all the files, no need to provide any pattern

### SCRIPT USAGE_EXAMPLE :::::::
      MULTI-THREADED_SCP.sh /Backup/SIDP/ myuser siddbq001.example.com /Backup/SIDQ/ 10 SIDPIQDB_FULL

    
OPTIONS:
        -help               - for displaying the script help page 
        -h                  - for displaying the script help page 
        -version            - for displaying the script version information 
        -v                  - for displaying the script version information 
        -usage              - for displaying the script help page 

SUPPORT CONTACT:
sudhanshu.shekhar@company.com 

