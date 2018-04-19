# IBAdmin
![IBAdmin](http://bacula.com.pl/images/ibadmin/ibadmin1.png)

# Backup system statistics
The IBAdmin has its own backup system statistics collector daemon: ibadstatd.py which independently collect all required statistics and store them in catalog database. You can display statistics data collected at IBAdmin: Statistics menu. 

|LP	|Param					|Unit	|Metric example	|Description|
| ----:| ---- | ---- | ---- | ---- |
|1|bacula	client	<name>	status		Status	bacula.client.debian.status	Status of bacula-fd agent service at debian|
|2|bacula	client	number			Number	bacula.client.number	Number of bacula-fd clients
|3|bacula	daemon	bacula-dir	status		Status	bacula.daemon.bacula-dir.status	Status of bacula-dir service|
|4|bacula	daemon	bacula-fd	status		Status	bacula.daemon.bacula-fd.status	Status of bacula-fd service
|5	|bacula	daemon	bacula-sd	status		Status	bacula.daemon.bacula-sd.status	Status of bacula-sd service
|6	|bacula	jobs	all			Number	bacula.jobs.all	Number of all jobs
|7	|bacula	jobs	bytes			Bytes	bacula.jobs.bytes	Sum size of all jobs
|8	|bacula	jobs	errors			Number	bacula.jobs.errors	Number of error jobs
|9	|bacula	jobs	files			Number	bacula.jobs.files	Number of all jobs files
|10	|bacula	jobs	queued			Number	bacula.jobs.queued	Number of queued jobs
|11	|bacula	jobs	running			Number	bacula.jobs.running	Number of running jobs
|12	|bacula	jobs	warning			Number	bacula.jobs.warning	Number of warning jobs
|13	|bacula	tapes	all			Number	bacula.tapes.all	Number of all defined tapes
|14	|bacula	tapes	available			Number	bacula.tapes.available	Number of available tapes
|15	|bacula	tapes	bytes			Bytes	bacula.tapes.bytes	Sum size of all tapes written
|16	|bacula	tapes	error			Number	bacula.tapes.error	Number of Error tapes
|17	|bacula	tapes	full			Number	bacula.tapes.full	Number of Full tapes
|18	|bacula	tapes	used			Number	bacula.tapes.used	Number of Used tapes
|19	|bacula	volumes	all			Number	bacula.volumes.all	Number of all defined volumes
|20	|bacula	volumes	available			Number	bacula.volumes.available	Number of all available volumes
|21	|bacula	volumes	bytes			Bytes	bacula.volumes.bytes	Sum size of all volumes written
|22	|bacula	volumes	error			Number	bacula.volumes.error	Number of Error volumes
|23	|bacula	volumes	full			Number	bacula.volumes.full	Number of Full volumes
|24	|bacula	volumes	used			Number	bacula.volumes.used	Number of Used volumes
|25	|catalog	files	size			Bytes	catalog.files.size	The size of the file table in catalog
|26	|catalog	log	size			Bytes	catalog.log.size	The size of the log table in catalog
|27	|catalog	size				Bytes	catalog.size	The size of the whole catalog database
|28	|catalog	stats	size			Bytes	catalog.stats.size	The size of the stats table in catalog
|29	|system	cpu	loadavg			Number	system.cpu.loadavg.15m	CPU load average in 15 min
|30	|system	cpu	loadavg			Number	system.cpu.loadavg.1m	CPU load average in 1 min
|31	|system	cpu	loadavg			Number	system.cpu.loadavg.5m	CPU load average in 5 min
|32	|system	cpu	util			Procent	system.cpu.util	CPU overall utilization
|33	|system	cpu	util	iowait		Procent	system.cpu.util.iowait	CPU utilization in I/O Wait
|34	|system	cpu	util	system		Procent	system.cpu.util.system	CPU utilization in System mode
|35	|system	cpu	util	user		Procent	system.cpu.util.user	CPU utilization in User mode
|36	|system	disk	<name>	iops		Number/S	system.disk.centos-root.iops	Disk dm-0 number of I/O requests per second
|37	|system	disk	<name>	readps		Bytes/S	system.disk.centos-root.readps	Disk dm-0 number of reads per second
|38	|system	disk	<name>	writeps		Bytes/S	system.disk.centos-root.writeps	Disk dm-0 number of writes per second
|39	|system	fs	<name>	inode	free	Number	system.fs./.inode.available	Filesystem / available inodes for user
|40	|system	fs	<name>	inode	total	Number	system.fs./.inode.free	Filesystem / free inodes
|41	|system	fs	<name>	inode	available	Number	system.fs./.inode.total	Filesystem / number of inodes
|42	|system	fs	<name>	size	free	Bytes	system.fs./.size.available	Filesystem / on device /dev/mapper/centos-root available space for user
|43	|system	fs	<name>	size	total	Bytes	system.fs./.size.free	Filesystem / on device /dev/mapper/centos-root free space
|44	|system	fs	<name>	size	available	Bytes	system.fs./.size.total	Filesystem / on device /dev/mapper/centos-root total size
|45	|system	mem	active			Bytes	system.mem.active	The total amount of buffer or page cache memory that is in active use
|46	|system	mem	buffers			Bytes	system.mem.buffers	The amount of physical RAM used for file buffers
|47	|system	mem	cached			Bytes	system.mem.cached	The amount of physical RAM used as cache memory
|48	|system	mem	dirty			Bytes	system.mem.dirty	The total amount of memory waiting to be written back to the disk
|49	|system	mem	free			Bytes	system.mem.free	The amount of physical RAM left unused by the system
|50	|system	mem	inactive			Bytes	system.mem.inactive	The total amount of buffer or page cache memory that are free and available
|51	|system	mem	shmem			Bytes	system.mem.shmem	The amount of physical RAM shared in processes
|52	|system	mem	total			Bytes	system.mem.total	Total amount of physical RAM
|53	|system	mem	vm	total		Bytes	system.mem.vm.total	The total amount of memory of total allocated virtual address space
|54	|system	mem	vm	used		Bytes	system.mem.vm.used	The total amount of memory of used virtual address space
|55	|system	mem	used			Bytes	system.mem.used	The total amount of memory used
|56	|system	mem	util			Procent	system.mem.util	The total memory utilisation
|57	|system	net	<if>	rxps		Bytes/S	system.net.eth0.rxps	Network interface eth0 receive bytes per second
|58	|system	net	<if>	txps		Bytes/S	system.net.eth0.txps	Disk eth0 number of reads per second
|59	|system	swap	cached			Bytes	system.swap.cached	The amount of swap, in kilobytes, used as cache memory
|60	|system	swap	free			Bytes	system.swap.free	The total amount of swap free
|61	|system	swap	total			Bytes	system.swap.total	The total amount of swap available