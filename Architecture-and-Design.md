# IBAdmin
![IBAdmin](http://bacula.com.pl/images/ibadmin/ibadmin1.png)

IBAdmin is a new [Bacula Enterprise](http://www.bacula.com.pl/) administration GUI dedicated to
[Inteos Backup](http://inteosbackup.pl) users. But currently as a general purpose tool it can be used by any BEE enthusiasts.

# Architecture and Design concepts
The main design concept for IBAdmin application was simplicity. Let's make a backup management application which will be 
simple to use and understand. Bacula Enterprise is a very powerful backup system where you can implement very complicated 
backup policies and fit it into every possible environment. This is an extremal elasticity which follow to a number of 
different parameters you can setup and every parameter you setup incorrectly could broke your configuration any time. 
When you think Bacula then you'll never think simple.

IBAdmin takes all the best from Bacula Enterprise and gives a user a simple and clean interface hiding all required 
technical details in the application procedures. So a user can focus on the work and not on the study of the huge 
documentation just to make a simple system backup. All concepts and procedures implemented at IBAdmin are based on 
multiyear knowledge and experience gathered during multiple Bacula deployments on small, medium and huge implementations.

## IBAdmin vs pure Bacula differences
| **IBAdmin** | **Bacula** |
|-------------|------------|
|stores all configuration data in database|stores config in simple text files|
|generates configuration stored in database based on user requests|user needs to write configuration himself|
|implements different kind of backup jobs|every backup job is the same|
|every backup job has its own schedule and fileset|you can share schedule and fileset across different jobs making a single change to schedule or fileset to impact on multiple jobs|
|every password stored in database is encrypted|plain text files equals plaintext passwords!|
|DR replication require single database replication|DR replication require additional configuration files replication|

## Configuration management
Unlike other Bacula Enterprise GUI applications (especially BWeb) configuration management is handled by IBAdmin only. 
You can't make a configuration change outside application (unless you know how to do it in raw sql and this is not an 
easy task). Every configuration change is applied immediately after you click a Save button. There is no need to commit 
and reload your Director after all. The only exception to this rule is File Daemon and Storage Daemon configuration 
changes where you have to manually restart particular daemon. This is a Bacula Enterprise limitation and not IBAdmin one.

There is no legacy (pure Bacula config files) configuration import module currently. It is a very hard to write one 
especially that there are a dozen Bacula configuration concepts in the wild. Trying to support all 
configurations (limited by your imagination) is an almost impossible task. So we even do not have a plans for this kind of functionality.
But there is a plan for export/import of IBAdmin configuration for easy system migration.

### Job configuration concept
When you configure a Job in Bacula (or BWeb) you need to first design and configure a following components: Schedule, 
Fileset and Pool (I assume that you've already configured your backup client). You can share already defined resources but 
in most cases they do not fit at 100% in your needs for a currently configured Job. This means you need to configure a 
new Fileset/Schedule/Pool first and then use it in your backup Job. In most cases when you plan to use already defined 
component you did not remember what is the exact configuration of resources which forces you to verify it in the mean 
time. In our opinion it is not a best experience you can get from GUI application.

IBAdmin resign from a separate Fileset/Schedule/Pool definitions and configuration. No Job shares these components, so 
every Job has its own. Changing configuration of the single Job has no impact on others.

IBAdmin introduces a Backup Job types, i.e. Files Backup Job or Catalog Backup Job. You can select Job type during 
creation (in Community release there is a Files Backup Job only). Choosing job type allows IBAdmin to handle a dedicated 
pages for a particular backup job type and limit some user interactions. In Bacula you need to have a dedicated Restore 
job unless you won't make any restores. It is a very important configuration resource you cannot delete or execute 
directly. IBAdmin knows that, so you are limited to Job Info page only for Restore Job. No Run, Delete or Edit 
operations available. On the other hand Admin Job could be started but not deleted or edited.

When you add a New Backup Client in IBAdmin you will have a four options: Standalone, Cluster node, Cluster service and 
Alias. This introduces a Backup Client types to IBAdmin too. Additionally when you create a Backup Client you need to 
select OS type for this client. All this requirements helps Backup Client configuration management.  
