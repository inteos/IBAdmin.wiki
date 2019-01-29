# IBAdmin
![IBAdmin](http://bacula.com.pl/images/ibadmin/ibadmin1.png)

[[Running GUI]]

# Permissions
IBAdmin defines a large number of low-level atomic permissions which allows to access a certain low-level operations.

![Permissions](http://bacula.com.pl/images/ibadmin/ibadmin62.png)

You can group a number of permissions to create [[Roles]] assigned to end users. You cannot assign a single low-level Permission to user. You have to use Roles.

## List of available permissions
### Clients
* Can view clients
* Can add standalone clients
* Can add cluster node clients
* Can add cluster service clients
* Can add alias clients
* Can change clients
* Can delete clients
* Can status clients
* Can restore clients
* Can download clients config file
* Can create default job for a client
### Departments
            ('view_departments', 'Can view departments'),
            ('add_departments', 'Can add departments'),
            ('change_departments', 'Can change departments'),
            ('delete_departments', 'Can delete departments'),
            ('add_members', 'Can add memebers'),
            ('delete_members', 'Can delete members'),
### Jobs
            ('view_jobs', 'Can view jobs'),
            ('add_jobs', 'Can add files jobs'),
            ('change_jobs', 'Can change jobs'),
            ('advanced_jobs', 'Can change jobs advanced'),
            ('delete_jobs', 'Can delete jobs'),
            ('run_jobs', 'Can run jobs'),
            ('restore_jobs', 'Can restore jobs'),
            ('cancel_jobs', 'Can cancel running jobs'),
            ('stop_jobs', 'Can stop running jobs'),
            ('restart_jobs', 'Can restart failed jobs'),
            ('comment_jobs', 'Can comment jobs'),
            ('view_datalocation', 'Can view jobs data location'),
            ('delete_jobid', 'Can delete jobs history'),
            ('status_jobs', 'Can view running job status'),
### Roles
            ('view_roles', 'Can view roles'),
            ('add_roles', 'Can add roles'),
            ('change_roles', 'Can change roles'),
            ('delete_roles', 'Can delete roles'),
### Stats
            ('view_backup_stats', 'Can view backup statistics'),
            ('view_system_stats', 'Can view system statistics'),
            ('view_daemons_stats', 'Can view daemons statistics'),
            ('view_job_stats', 'Can view job statistics'),
### Storages
            ('view_storages', 'Can view storages'),
            ('add_storages', 'Can add alias storages'),
            ('change_storages', 'Can change alias storages'),
            ('delete_storages', 'Can delete alias storages'),
            ('status_storages', 'Can status storages'),
            ('advanced_storages', 'Can change advanced properties'),
            ('view_dedup', 'Can view dedup engine'),
            ('dedup_vacuum', 'Can vacuum dedup engine'),
            ('label_tapes', 'Can label tapes in tape library'),
            ('view_volumes', 'Can view volumes'),
            ('change_volumes', 'Can change volumes status'),
            ('recycle_volumes', 'Can recycle volumes'),
            ('delete_volumes', 'Can delete volumes'),
            ('comment_volumes', 'Can comment volumes'),
            ('view_volumelogs', 'Can view volume logs'),
### Users
            ('view_users', 'Can view users'),
            ('add_users', 'Can add users'),
            ('change_users', 'Can change users'),
            ('delete_users', 'Can delete users'),
            ('suspend_users', 'Can suspend users'),
