# Requirements
Before you install IBAdmin you have to met a following requirements:
1. **Python** - 2.7.x 
* Python 3.x not tested
2. pip and virtualenv - recommended
1. **Django** - 1.10
1. Apache2 with **mod_wsgi**
1. **Bacula Enterprise 8.x** 
* Bacula Community could require changes to the IBAdmin code and you can submit some patches 
6. any **Linux** distribution (prepared and tested on RHEL/Centos Debian/Ubuntu) with **systemd** as a main system management component
* without _systemd_ you can't manage system daemons and its logs directly from application and this part of ibadmin won't work
7. **sudo**

# Clean Installation:
### WARNING! This procedure is for full clean system installation only. If you have any backups, go straight to Custom/Manual chapter, please.

The best way is to place IBAdmin code into **/opt/ibadmin** directory and run: 
```
/opt/ibadmin/utils/platform/[deb,rpms]/installenv.sh
```
as root, where **deb** directory is for Debian/Ubuntu and rpms is for RHEL/Centos systems. Using different base directory (/opt/ibadmin) is not recommended.

The script will install required packages, create Bacula Enterprise catalog database and populate it with required tables (bacula and ibadmin) and copies system configuration files to appropriate places (like sudoers, apache config, etc.).

The script will drop your existing bacula catalog database because it is designed for very clean environment. So, please be warned! If scared go straight to Custom/Manual chapter, please.

If installenv.sh finish without errors you should have a working IBAdmin application ready for initial configuration at _http://<your_server_address/_

Go to this address and make an initial system configuration.

# Custom/Manual installation:
