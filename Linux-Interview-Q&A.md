**1)How to check Kernel version of the system that is currently being run?**
`uname` 
uname prints out system information.
`uname -a`
gives information such as host name , OS, Kernel, release, version, architecture
`uname -v -> version`
`uname -r -> release`

**2) How would you check current ip address/ current ipv6 address/ ??**
`ipconfig or ifconfig`
ipv4 address will be available in eth0
ipv6 address will be under lxcbr0
`ip addr show eth0` -> gives all the addresses associated with ethernet

**3) How would you check for free disk space?**
`**df -ah**` -> gives a readout of all filesystems in a human readable formatting
df -> DiskFree

**4) How do you manage services on a system?**
In older systems we would use -> `service udev status`
In more recent systems (systemd)
-> `systemctl status service`

__**5) How would you check the size of a directory's content on a disk?**__
-> `du -sh <directory name> `
du -> directory usage

**6) How would you check for open ports on a Linux Machine? Listening Network sockets? Services listening on TCP/UDP ports??**
netstat
``netstat -tulpn``
tulpn -> tcp udp listening port
only root user can see the PID (Program ID) 

**7) How to check CPU usage of a given process?**
`ps aux | grep <process name>`
ps aux | grep nginx
2) `htop` command line utility that allows the user to interactively monitor the system's vital resources or server's processes in real time

**8) Dealing with Mounts**
`ls /mnt` -> mount directory
`mount /dev/sda2 /mnt` -> inorder to mount the device is a specific directory
`mount` -> to look at mounted systems

**9) w command **
`w `-> uptime, how many users are logged in (each new session counts as a new user, so a user can be counted multiple times), load avg on CPU, 
`who` -> 1. Time of last system boot
2. Current run level of the system
3. List of logged in users and more.

**`10) top command`**
similar to a task manager, gives info around CPU, memory utilization

**11) cut command**
`cut -f 1,3 <filename.txt>`
returns columns 1 and 3 delimited by tabs
`cut -f 1-3 <filename.txt>`
returns columns 1-3 delimited by tabs
`cut -c 1-3,5 <filename.txt>`
returns characters 1 to 3 and 5 from each line

**12) sort command**
SORT command is used to sort a file, arranging the records in a particular order. By default, the sort command sorts file assuming the contents are ASCII.

**13) uniq command**
uniq [OPTION] [INPUT[OUTPUT]]
The uniq command in Linux is a command line utility that reports or filters out the repeated lines in a file.

`14) && command`
prog1 && prog2
prog2 will execute only is prog1 has been completed successfully. if prog1 fails, prog2 will not return output.