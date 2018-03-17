# IBAdmin
![IBAdmin](http://bacula.com.pl/images/ibadmin/ibadmin1.png)

# Defining a new backup Job
To define a new backup job you should select _Jobs_ -> _New Job_ at the left sidebar.

### Files Backup
This is a simple standard backup job where you can define what files or directories you want to backup. To define a new 
files backup job you have to input its name which should be unique in the system (you will get an error if it is not), 
description (_optional_), then backup retention (the time how long your backup will be stored), select the existent 
backup storage where your backup will be saved, select the existent backup client (see: [[Defining a new backup Client]]).
Now you should define what Files to backup and what files Exclude from backup. And finally you should define a backup
schedule where you can select from three kind of cycles:
### Cycle during Day
### Cycle during Week
### Cycle during Month
