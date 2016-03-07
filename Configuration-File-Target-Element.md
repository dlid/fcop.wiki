[[Home]] » [[Configuration File]] » Target Element



## What about the FTP Password?

The password should never be stored in the configuration file. It will be stored as a secure string in the Windows Registry on the computer you run the script on. This means that you will always have to enter the password if you run a deploy for the first time.

Since the PowerShell code is not compiled and readable to anyone there's no secure way of storing the password in the configuration file. It can of course be scrambled in a configuration file so it is not in plain text but anyone with interest would be able to unscramble it quite easily.
