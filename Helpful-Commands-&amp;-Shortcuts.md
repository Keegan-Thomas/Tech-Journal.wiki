# Helpful Window Information

***
Windows+R: pulls up windows run 

Cmd: opens command line when inputted in run 

Ipconfig: internet settings 

Tracert: This command will report each router encountered between your workstation 

Tracert- subcommands 

-d
This option prevents Tracert from resolving IP addresses to hostnames, often resulting in much faster results.

-h MaxHops
This Tracert option specifies the maximum number of hops in the search for the target. If you do not specify MaxHops, and a target has not been found by 30 hops, Tracert will stop looking.

-w TimeOut
You can specify the time, in milliseconds, to allow each reply before timeout using this Tracert option.

-4
This option forces tracert to use IPv4 only.

-6
This option forces tracert to use IPv6 only.

target
This is the destination, either an IP address or hostname.

nslookup. This command-line tool is used to querying the Domain Name System 
(DNS) to obtain a domain name or IP address mapping or for any other specific DNS record. This should leave you with a prompt of “>”.

netsh interface IP delete arpcache: This will delete any saved ARP results

Windows Key-x then "a": will run the command line as an administrator 

If you use an Up key it will cycle through the commands.  


***
# Helpful Mac Information 

***

Command + Space: pulls up the search bar 

Disk utility is the inbuilt tool to image a Mac 

***
# Helpful Linux Information 

***
Man: acts as a manual for a command 

--help: works with some commands will pull up a help menu  

IP route show" (Linux): acts as the Ipconfig /all command  

Ncat Commands / If ncat command doesn't work try nc
https://www.sans.org/security-resources/sec560/netcat_cheat_sheet_v1.pdf

Ctr c will cancel a connection in ncat 

sudo: runs the command as an administrator

Sudo -i: changes the user a root user 

cd: moves around the Linux directory can use names such as cd /home/user/Desktop or shorthand such as cd ../.. 

ls:  short for list used to list directories 

lsbk: will show all the drives and partitions on a Linux machine

pwd: shows you where you are 

cat: will display in the terminal or can combine two files 

Mkdir: makes a directory

rmkdir:  deletes a directory 

dd:   used to image a drive or partition on Linux. example sudo dd if=/dev/sdb1 of=sdb1.image.dd 

dd also has other parameters such as bs which represents bit size  and conv= which allows you to run noerror, sync mode 

sudo fdisk: is used to create a new partition on a drive for example command would be sudo fdisk sdX   X representing the drive you want to create the partition for. This will create a number so at the end it will be sdb1 as an example or sdc3 etc. 

sudo mkfs.XXX /dev/sdX# you can hit tab twice to see what type of file system you want for you what for your partition 

mount: is used to mount the partition for example the command could look like sudo mount /dev/sdb1 mountpoint 

umount: is used to unmount the partition

echo: will repeat whatever is typed in the command line to the terminal 

sudo md5sum file/image: will create an md5 hash value for the file or image 

sudo sha256sum file/image: will create an SHA256 hash value for the file or image 

useradd: is the command to add a user example adduser champlain

passwd: this command adds a paaword to a user account passwd champlain 




