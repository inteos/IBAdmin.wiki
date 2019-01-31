# IBAdmin
![IBAdmin](http://bacula.com.pl/images/ibadmin/ibadmin1.png)

[[Running GUI]]

# Roles and Permissions
IBAdmin manages a group of [[Permissions]] as a Role object which could be assigned to any Standard user. Any Standard user can has any number of Roles assigned. You can define any number of Roles which can floating around waiting for usage. When you add all available permissions to a Standard user it will be the equivalent to Administrator user.

## Default Role
The fresh IBAdmin installation or upgrade comes with a single predefined role a **Default Role**. This role is marked as a _System role_, so you cannot remove it from IBAdmin but you can change its permissions to suits your needs. However it is not recommended as IBAdmin reserves a rights to update it in the future. This role consist of the following permissions:
1. Clients
* Can view clients
* Can status clients
2. Jobs
* Can view jobs
* Can view running job ststus

More system roles can be defined during IBAdmin development.

# Roles menu
1. [[Defining a new Role]]
1. [[List defined Roles]]
