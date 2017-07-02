# IBAdmin
![IBAdmin](http://bacula.com.pl/images/ibadmin/ibadmin1.png)

IBAdmin is a new [Bacula Enterprise](http://www.bacula.com.pl/) administration GUI dedicated to [Inteos Backup](http://inteosbackup.pl) users. But currently as a general purpose tool it can be used by any BEE enthusiasts.

# Architecture and Design concepts
The main design concept for IBAdmin application was simplicity. Let's make a backup management application which will be simple to use and understand. Bacula Enterprise is a very powerful backup system where you can implement very complicated backup policies and fit it into every possible environment. This is an extremal elasticity which follow to a number of different parameters you can setup and every parameter you setup incorrectly could broke your configuration any time. When you think Bacula then you'll never think simple.

IBAdmin takes all the best from Bacula Enterprise and gives a user a simple and clean interface hiding all required technical details in the application procedures. So a user can focus on the work and not on the study of the huge documentation just to make a simple system backup. All concepts and procedures implemented at IBAdmin are based on multiyear knowledge and experience gathered during multiple Bacula deployments on small, medium and huge implementations.

### IBAdmin vs pure Bacula differences
| **IBAdmin** | **Bacula** |
|-------------|------------|
|stores all configuration data in database|stores config in simple text files|
|generates configuration stored in database based on user requests|user needs to write configuration himself|
|implements different kind of backup jobs|every backup job is the same|
|every backup job has its own schedule and fileset|you can share schedule and fileset across different jobs making single change to schedule or fileset to impact on multiple jobs|
|every password stored in database is encrypted|plain text files equals plaintext passwords!|
|DR replication require single database replication|DR replication require additional configuration files replication|

