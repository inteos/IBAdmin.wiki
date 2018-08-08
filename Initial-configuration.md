# IBAdmin
![IBAdmin](http://bacula.com.pl/images/ibadmin/ibadmin1.png)

# Initial configuration
Before you can use Bacula and especially when it is managed by IBAdmin you have to make an initial configuration. For plain Bacula setup this kind of configuration has to be handled manually by editing a corresponding configuration files. With IBAdmin you do not have to make it manually any more, instead of you have to answer a few simple questions and IBAdmin will create required configuration for you.

![Initial Configuration](http://bacula.com.pl/images/ibadmin/ibadmin55.png)

IBAdmin will detect your installation and allows to select and configure a primary backup storage which could be one of:
* Disk based File storage
* any Tape library storage
* Disk based Deduplication storage - for Bacula Enterprise users with Global Endpoint Deduplication(tm) plugin

When you select a tape library storage then Save button become Next button.

![Initial Configuration](http://bacula.com.pl/images/ibadmin/ibadmin53.png)

When you click on Next button you'll proceed to the tape library detection procedure.

![Tape library detection](http://bacula.com.pl/images/ibadmin/ibadmin51.png)

You can ask IBAdmin to initialize all your tape cartridges to use with Bacula automatically when you check "Initialize all tapes". Tape library detection procedure takes some time to complete as it require to move tape cartridges and load/unload them on every tape drive.

![Tape library detection](http://bacula.com.pl/images/ibadmin/ibadmin54.png)