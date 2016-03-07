[[Home]] » Workflow

This page will describe the steps taken in the FCOP script on a high level.

# Generate list of files

The first thing FCOP will do is to enumerate all the local files. A runtime filecache is created - this is a list of local files that should be deployed.

1. Create filecache - an in-memory list of local files and a hash code for each file
1. If a previous filecache is found (.fcopcache)
   1. Compare filecache and fcopcache to get a list of updated, deleted and new files 
1. If no .fcopcache is found - use the filelist from the generated filecache

# Check folders on FTP Server 

In order to create a complete list of commands FCOP must use the resolved target folders in the filecache, connect to the FTP server and determine which folders that have to be created.

# Ask the user to take action

When the Command list is created it will contain an ordered list of which commands to execute on the FTP server. These commands currently include Upload, Delete and Makedir.

The user will be asked to take action. The user can Deploy the detected changes or just review the list of commands that needs to be executed.
 
## Deploy

If the user choose to deploy, then all the identified commands will be executed in order.

If no error occurs the newly created "filecache" will be saved into a file in the same folder and with the same name as the configuration file used. The extension for this will be .fcopcache, and it's an XML file containing a list of files and their MD5 hash codes.

## View commands

...