# IBAdmin
![IBAdmin](http://bacula.com.pl/images/ibadmin/ibadmin1.png)

# Requirements
Before you install IBAdmin you have to met a following requirements:
1. **Python** - 2.7.x 
1. pip and virtualenv - recommended
1. **Django** - 1.11
1. Apache2 with **mod_wsgi**
1. **Bacula Enterprise 8.x/10.x** or **Bacula Community 9.x**
1. any **Linux** distribution (prepared and tested on RHEL/Centos Debian/Ubuntu) with **systemd** as a main system 
management component
1. **sudo**
1. **PostgreSQL** database for catalog

_Remarks:_
* Python 3.x not tested
* Bacula Community 9.2.x initial support was added to the current code repository
* Without _systemd_ you can't manage system daemons and its logs directly from application and this part of ibadmin won't work
* IBAdmin was developed and test against PGSQL only

# Clean Installation:
### WARNING! This procedure is for full clean system installation only. If you have any backups, go straight to Custom/Manual chapter, please.

The best way is to place IBAdmin code into `/opt/ibadmin` directory and run: 
```
/opt/ibadmin/utils/platform/[deb,rpms]/installenv.sh
```
as root, where **deb** directory is for Debian/Ubuntu and **rpms** is for RHEL/Centos systems. Using different base directory (`/opt/ibadmin`) is not recommended.

* for Bacula Community users you should execute: `/opt/ibadmin/utils/platform/[deb,rpms]/installenv_bc.sh` instead.

The script will install required packages, create Bacula Enterprise catalog database and populate it with required 
tables (bacula and ibadmin) and copies system configuration files to appropriate places (like sudoers, apache config, etc.).

The script will drop your existing bacula catalog database because it is designed for very clean environment. So, please be warned! If scared go straight to Custom/Manual chapter, please.

Disable SELinux - IBAdmin wont work with it currently, feel free to supply ibadmin dedicated selinux profile. Thanks!

If installenv.sh finish without errors you should have a working IBAdmin application ready for initial 
configuration at `http://<your_server_address/`
* for Bacula Community users you should set `BACULACOMMUNITY = True` in `/opt/ibadmin/libs/plat.py`

Go to this address and make an initial system configuration.

# Custom/Manual installation:
Custom and manual installation is recommended for advanced users only! And for users who already have a working system 
and wants to preserve existing backups. In this case you need to know and understand what is a main difference between 
pure Bacula Enterprise configuration files and IBAdmin configuration.

As for a clean installation you need to place IBAdmin code into `/opt/ibadmin` directory. Then you need to proceed a 
following steps where some are required and some could be optional. You need to make almost all required steps as system 
admin - root. In this case I show you all commands below without su or sudo. If you have a problem with it make a clean 
install.

1. Install required packages, i.e.:
```
yum -y install postgresql-server python-pip python-virtualenv python-setuptools python-psycopg2 python-crypto bacula-enterprise-postgresql mtx mt-st lsscsi httpd mod_wsgi bzip2
```
2. Stop daemons:
```
systemctl stop bacula-dir
systemctl stop bacula-sd
systemctl stop bacula-fd
systemctl stop httpd
```
or
```
systemctl stop apache2
```
if you are using Debian/Ubuntu distribution.

3. Generate new or put current bacula database password into configuration file: `/opt/ibadmin/ibadmin/settings.py` like this:
```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'bacula',
        'USER': 'bacula',
        # This needs to be updated during installation
        'PASSWORD': '36d96b24594af4c57a1048555cb4ce07',
        'HOST': '127.0.0.1',
        'PORT': '5432',
    }
}
```
4. Create a Python `virtualenv` for IBAdmin application - this step is optional if you can met ibadmin python 
dependences like python-crypto or django itself in system wide configuration.
```
virtualenv --system-site-packages /opt/ibadengine
```
5. Activate Python virtualenv and install required packages:
```
source /opt/ibadengine/bin/activate
pip install --upgrade django==1.10
pip install --upgrade python-dateutil
pip install --upgrade pytz
```
6. Make a django migration - populate database with required tables and structures
```
source /opt/ibadengine/bin/activate
/opt/ibadmin/manage.py migrate
```
7. Copy required system configuration files (`ibadmin.conf` for apache configuration you can modify for your needs):
```
cp /opt/ibadmin/utils/ibadmin.conf /etc/httpd/conf.d/
cp /opt/ibadmin/utils/SYS-Admin.sh /opt/ibadmin/utils/delete_catalog_backup_ibadmin /opt/ibadmin/utils/make_catalog_backup_ibadmin.pl /opt/bacula/scripts
cp /opt/ibadmin/utils/platform/rpms/ibadmin_sudoers /etc/sudoers.d/
cp /opt/ibadmin/utils/ibadstatd.service /usr/lib/systemd/system/
```
8. Create required directories and put proper permissions:
```
mkdir -p /opt/bacula/bsr/
chown bacula:bacula /opt/bacula/bsr/
mkdir -p /opt/bacula/working/bkp
chown bacula:bacula /opt/bacula/working/bkp
```
9. Add permissions for user on apache is running (for rhel/centos it is apache, for debian/ubuntu it is www-data) to 
allow an initial configuration, Bacula management and view logs, i.e.:
```
chown bacula:bacula /opt/bacula/etc/bacula-dir.conf /opt/bacula/etc/bacula-fd.conf /opt/bacula/etc/bacula-sd.conf /opt/bacula/etc/bconsole.conf
chmod 660 /opt/bacula/etc/bacula-dir.conf /opt/bacula/etc/bacula-fd.conf /opt/bacula/etc/bacula-sd.conf /opt/bacula/etc/bconsole.conf
usermod -G bacula,systemd-journal apache
```
* Make a backup of `bacula-*.conf` files as it will be replaced by IBAdmin during initial configuration.
10. Enable required services and start apache
```
systemctl enable httpd
systemctl start httpd
```
or 
```
systemctl enable apache2
systemctl start apache2
```
when using Debian/Ubuntu distribution.
```
systemctl enable ibadstatd
systemctl enable bacula-dir
systemctl enable bacula-sd
systemctl enable bacula-fd
```
11. Disable SELinux - IBAdmin wont work with it currently, feel free to supply ibadmin dedicated selinux profile. Thanks!
12. Open http port (or other if you changed it in `ibadmin.conf/apache` configuration) for IBAdmin application with your 
favourite tools, i.e. 
```
firewall-cmd --zone=public --permanent --add-service=http
firewall-cmd --reload
```

And finally you should have a working IBAdmin application ready for initial configuration at `http://<your_server_address/` 
(or different url if you changed it in `ibadmin.conf/apache` configuration).

Go to this address and make an initial system configuration.

# Database split configuration - experimental
This feature was implemented as a proof-of-concept for all IBAdmin unbelievers. It was developed in one day of work and testing. The source code for this feature is available in the `split` branch. All the IBAdmin features should be supported but `ibadstatd` service which requires code redesign to support multiple databases.

Now a `default` db alias in Django configuration file is an IBAdmin application database and 'bacula' db alias just points to Bacula Catalog. The standard installenv*.sh scripts create the required ibadmin database for you.