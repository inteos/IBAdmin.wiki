# IBAdmin
![IBAdmin](http://bacula.com.pl/images/ibadmin/ibadmin1.png)

# Backup system statistics
The IBAdmin has its own backup system statistics collector daemon: ibadstatd.py which independently collect all required statistics and store them in catalog database. You can display statistics data collected at IBAdmin: Statistics menu. 

|LP	|Metric example				|Unit	|Description|
| ----:| ---- | ---- | ---- |
|1|bacula.client.debian.status|Status|Status of bacula-fd agent service at debian|
|2|bacula.client.number|Number|Number of bacula-fd clients|
|3|bacula.daemon.bacula-dir.status|Status|Status of bacula-dir service|
|4|bacula.daemon.bacula-fd.status|		Status		Status of bacula-fd service
|5|bacula.daemon.bacula-sd.status|		Status		Status of bacula-sd service
|6|bacula.jobs.all|Number		Number of all jobs
|7|bacula.jobs.bytes|			Bytes		Sum size of all jobs
|8|bacula.jobs.errors|			Number		Number of error jobs
|9|bacula.jobs.files|			Number		Number of all jobs files
|10|bacula.jobs.queued|			Number		Number of queued jobs
|11|bacula.jobs.running|			Number		Number of running jobs
|12|bacula.jobs.warning|			Number		Number of warning jobs
|13|bacula.tapes.all|			Number		Number of all defined tapes
|14|bacula|			Number	bacula.tapes.available	Number of available tapes
|15|bacula|			Bytes	bacula.tapes.bytes	Sum size of all tapes written
|16|bacula|			Number	bacula.tapes.error	Number of Error tapes
|17|bacula|			Number	bacula.tapes.full	Number of Full tapes
|18|bacula|			Number	bacula.tapes.used	Number of Used tapes
|19|bacula|			Number	bacula.volumes.all	Number of all defined volumes
|20|bacula|			Number	bacula.volumes.available	Number of all available volumes
|21|bacula|			Bytes	bacula.volumes.bytes	Sum size of all volumes written
|22|bacula|			Number	bacula.volumes.error	Number of Error volumes
|23|bacula|			Number	bacula.volumes.full	Number of Full volumes
|24|bacula|			Number	bacula.volumes.used	Number of Used volumes
|25|catalog|			Bytes	catalog.files.size	The size of the file table in catalog
|26|catalog|			Bytes	catalog.log.size	The size of the log table in catalog
|27|catalog|			Bytes	catalog.size	The size of the whole catalog database
|28|catalog|			Bytes	catalog.stats.size	The size of the stats table in catalog
|29|system|			Number	system.cpu.loadavg.15m	CPU load average in 15 min
|30|system|			Number	system.cpu.loadavg.1m	CPU load average in 1 min
|31|system|			Number	system.cpu.loadavg.5m	CPU load average in 5 min
|32|system|			Procent	system.cpu.util	CPU overall utilization
|33|system|		Percent	system.cpu.util.iowait	CPU utilization in I/O Wait
|34|system|		Procent	system.cpu.util.system	CPU utilization in System mode
|35|system|		Procent	system.cpu.util.user	CPU utilization in User mode
|36|system|		Number/S	system.disk.centos-root.iops	Disk dm-0 number of I/O requests per second
|37|system|		Bytes/S	system.disk.centos-root.readps	Disk dm-0 number of reads per second
|38|system|		Bytes/S	system.disk.centos-root.writeps	Disk dm-0 number of writes per second
|39|system|	Number	system.fs./.inode.available	Filesystem / available inodes for user
|40|system|	Number	system.fs./.inode.free	Filesystem / free inodes
|41|system|	Number	system.fs./.inode.total	Filesystem / number of inodes
|42|system|	Bytes	system.fs./.size.available	Filesystem / on device /dev/mapper/centos-root available space for user
|43|system|	Bytes	system.fs./.size.free	Filesystem / on device /dev/mapper/centos-root free space
|44|system|	Bytes	system.fs./.size.total	Filesystem / on device /dev/mapper/centos-root total size
|45|system|			Bytes	system.mem.active	The total amount of buffer or page cache memory that is in active use
|46|system|			Bytes	system.mem.buffers	The amount of physical RAM used for file buffers
|47|system|			Bytes	system.mem.cached	The amount of physical RAM used as cache memory
|48|system|			Bytes	system.mem.dirty	The total amount of memory waiting to be written back to the disk
|49|system|			Bytes	system.mem.free	The amount of physical RAM left unused by the system
|50|system|			Bytes	system.mem.inactive	The total amount of buffer or page cache memory that are free and available
|51|system|			Bytes	system.mem.shmem	The amount of physical RAM shared in processes
|52|system|			Bytes	system.mem.total	Total amount of physical RAM
|53|system|		Bytes	system.mem.vm.total	The total amount of memory of total allocated virtual address space
|54|system|		Bytes	system.mem.vm.used	The total amount of memory of used virtual address space
|55|system|			Bytes	system.mem.used	The total amount of memory used
|56|system|			Procent	system.mem.util	The total memory utilisation
|57|system|		Bytes/S	system.net.eth0.rxps	Network interface eth0 receive bytes per second
|58|system|		Bytes/S	system.net.eth0.txps	Disk eth0 number of reads per second
|59|system|			Bytes	system.swap.cached	The amount of swap, in kilobytes, used as cache memory
|60|system|			Bytes	system.swap.free	The total amount of swap free
|61|system|			Bytes	system.swap.total	The total amount of swap available|