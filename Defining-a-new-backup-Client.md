# IBAdmin
![IBAdmin](http://bacula.com.pl/images/ibadmin/ibadmin1.png)

[[Clients]]

# Defining a new backup Client
To define a new backup client you should select _Clients_ -> _New Client_ at the left sidebar.

![New clients](http://bacula.com.pl/images/ibadmin/ibadmin49.png)

Then you can define a four types of backup clients:
1. [Standalone](#Standalone)
1. [Cluster node](#Node)
1. [Cluster service](#Service)
1. [Alias](#Alias)

### <a name="Standalone"></a>Standalone
This is a standard Bacula backup client (File Daemon) working in a standalone server. To define a new backup client you 
have to input its name which should be unique in the system (you will get an error if it is not), description 
(_optional_), address which could be an IP or DNS name (if application cannot resolve DNS name you cannot add this 
client), select a server OS from a list and optionally check for creating a default backup Job for this client.

### <a name="Node"></a>Cluster node
This is a Bacula backup client which is installed on cluster node. You should add all nodes of your cluster to avoid any 
problems. All cluster node clients share the same access credentials allowing a Cluster service client to access any of 
the cluster node backup agents. It will simplify the cluster operations.
To define a new cluster node backup client you have to input its name which should be unique in the system (you will get 
an error if it is not), description (_optional_), address which could be an IP or DNS name (if application cannot 
resolve DNS name you cannot add this client), select a server OS from a list, define a new cluster name or select an 
existing cluster name from the list. Then optionally check for creating a default backup Job for this client.

### <a name="Service"></a>Cluster service
This is a backup client for cluster services which uses a clients from cluster nodes for backup/restore operations 
(check [Cluster node](#Node) above). To define a new cluster service backup client you have to input its name which 
should be unique in the system (you will get an error if it is not), description (_optional_), address which could be an 
IP or DNS name associated with the cluster service (if application cannot resolve DNS name you cannot add this client) 
and select an existing cluster name from the list. Then optionally check for creating a default backup Job for this 
client.

### <a name="Alias"></a>Alias
This is a virtual backup client which points to a standalone or cluster node client. To define a new alias backup client 
you have to input its name which should be unique in the system (you will get an error if it is not), description 
(_optional_), select an existing backup client (which could be a standalone or cluster node client) from a list and 
optionally check for creating a default backup Job for this client.

When you will be ready you should **+Add** the client to your configuration or Cancel the operation.