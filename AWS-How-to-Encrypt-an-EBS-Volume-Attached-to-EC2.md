## Create Volume 




## How to mount attached EBS 
1. ssh to the EC2 instance 
2. elevate privilege  
```sh
[ec2-user@ip-172-31-38-189 ~]$ sudo su
[root@ip-172-31-38-189 ec2-user]#
```
3. try to list all available block device disk by `lsblk` command 
```sh
[root@ip-172-31-38-189 ec2-user]# lsblk
NAME    MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
xvda    202:0    0    8G  0 disk 
`-xvda1 202:1    0    8G  0 part /
xvdf    202:80   0  100G  0 disk 
```

4. determine file types with -s param 

```sh
[root@ip-172-31-38-189 ec2-user]# file -s /dev/xvdf
/dev/xvdf: data
```

```sh
[root@ip-172-31-38-189 ec2-user]# mkfs -t ext4 /dev/xvdf
mke2fs 1.42.9 (28-Dec-2013)
Filesystem label=
OS type: Linux
Block size=4096 (log=2)
Fragment size=4096 (log=2)
Stride=0 blocks, Stripe width=0 blocks
6553600 inodes, 26214400 blocks
1310720 blocks (5.00%) reserved for the super user
First data block=0
Maximum filesystem blocks=2174746624
800 block groups
32768 blocks per group, 32768 fragments per group
8192 inodes per group
Superblock backups stored on blocks: 
	32768, 98304, 163840, 229376, 294912, 819200, 884736, 1605632, 2654208, 
	4096000, 7962624, 11239424, 20480000, 23887872

Allocating group tables: done                            
Writing inode tables: done                            
Creating journal (32768 blocks): done
Writing superblocks and filesystem accounting information: done   
```
```sh
[root@ip-172-31-38-189 ec2-user]# file -s /dev/xvdf
/dev/xvdf: Linux rev 1.0 ext4 filesystem data, UUID=1b756fc3-32fe-409d-b903-831eba89daf7 (extents) (64bit) (large files) (huge files)
```
```sh
[root@ip-172-31-38-189 ec2-user]# lsblk
NAME    MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
xvda    202:0    0    8G  0 disk 
`-xvda1 202:1    0    8G  0 part /
xvdf    202:80   0  100G  0 disk 
```
create file system directory 
```sh
[root@ip-172-31-38-189 ec2-user]# cd /
[root@ip-172-31-38-189 /]# mkdir filesystem
```
```sh
[root@ip-172-31-38-189 /]# mount /dev/xvdf /filesystem
[root@ip-172-31-38-189 /]# lsblk
NAME    MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
xvda    202:0    0    8G  0 disk 
`-xvda1 202:1    0    8G  0 part /
xvdf    202:80   0  100G  0 disk /filesystem
```
create a file to the mounted device 
```sh
[root@ip-172-31-38-189 /]# cd filesystem/
[root@ip-172-31-38-189 filesystem]# echo "hello world" > hello.txt
[root@ip-172-31-38-189 filesystem]# ls
hello.txt  lost+found
```
```sh
[root@ip-172-31-38-189 filesystem]# cd /
[root@ip-172-31-38-189 /]# lsblk
NAME    MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
xvda    202:0    0    8G  0 disk 
`-xvda1 202:1    0    8G  0 part /
xvdf    202:80   0  100G  0 disk /filesystem
```
Unmount the device 
```sh
[root@ip-172-31-38-189 /]# umount -d d/dev/xvdf
umount: d/dev/xvdf: no mount point specified.
[root@ip-172-31-38-189 /]# umount -d /dev/xvdf
[root@ip-172-31-38-189 /]# lsblk
NAME    MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
xvda    202:0    0    8G  0 disk 
`-xvda1 202:1    0    8G  0 part /
xvdf    202:80   0  100G  0 disk 
[root@ip-172-31-38-189 /]# 
```
After deleting the Volume from AWS console, we are no longer able to see it.
```sh
[root@ip-172-31-38-189 /]# lsblk
NAME    MAJ:MIN RM SIZE RO TYPE MOUNTPOINT
xvda    202:0    0   8G  0 disk 
`-xvda1 202:1    0   8G  0 part /
[root@ip-172-31-38-189 /]# 
[root@ip-172-31-38-189 /]# 
[root@ip-172-31-38-189 /]# cd filesystem/
[root@ip-172-31-38-189 filesystem]# ls
[root@ip-172-31-38-189 filesystem]# 
# shows empty directory
```