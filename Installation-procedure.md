Before you install IBAdmin you have to met a following requirements:
1. **Python** - 2.7.x 
* Python 3.x not tested
2. **Django** - 1.10
1. Apache2 with **mod_wsgi**
1. **Bacula Enterprise 8.x** 
* Bacula Community could require changes to the IBAdmin code and you can submit some patches 
5. any **Linux** distribution (prepared and tested on RHEL/Centos Debian/Ubuntu) with **systemd** as a main system management component
* without _systemd_ you can't manage system daemons and its logs directly from application and this part of ibadmin won't work
6. **sudo**

Installation:
The best way is to place IBAdmin code into /opt/ibadmin directory and run /opt/ibadmin/utils/platform/[deb,rpms]/installenv.sh 