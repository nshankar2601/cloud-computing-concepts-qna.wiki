**1)How to check Kernel version of the system that is currently being run?**
uname 
uname prints out system information.
uname -a
gives information such as host name , OS, Kernel, release, version, architecture
uname -v -> version
uname -r -> release

**2) How would you check current ip address/ current ipv6 address/ ??**
ipconfig or ifconfig
ipv4 address will be available in eth0
ipv6 address will be under lxcbr0
