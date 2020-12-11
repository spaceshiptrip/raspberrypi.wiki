Exact copy from: https://www.raspberrypi.org/documentation/configuration/external-storage.md#:~:text=You%20can%20connect%20your%20external,%2DDRIVE%2DLABEL%3E%20location.

You can connect your external hard disk, SSD, or USB stick to any of the USB ports on the Raspberry Pi, and mount the file system to access the data stored on it.

By default, your Raspberry Pi automatically mounts some of the popular file systems such as FAT, NTFS, and HFS+ at the /media/pi/<HARD-DRIVE-LABEL> location.

To set up your storage device so that it always mounts to a specific location of your choice, you must mount it manually.


* Connect external hard drive to USB3 port and check what is connected:
```
pi@ovation-pi:~ $ sudo lsblk -o UUID,NAME,FSTYPE,SIZE,MOUNTPOINT,LABEL,MODEL
UUID                                 NAME FSTYPE   SIZE MOUNTPOINT LABEL MODEL
                                     sda         931.5G                  ST100
92E47501E474E93D                     └─sda1
                                          ntfs   931.5G /media/pi/ Seagate Backup Plus Drive

                                     mmcblk0
                                     │            29.7G
A764-6923                            ├─mmcblk0p1
                                     │    vfat     256M /boot      boot
2f4adfbf-32e5-44ec-9323-1d08cbe8c29e └─mmcblk0p2
                                          ext4    29.5G /          rootfs
```

The Raspberry Pi uses mount points / and /boot. Your storage device will show up in this list, along with any other connected storage.

* Use the SIZE, LABEL, and MODEL columns to identify the name of the disk partition that points to your storage device. For example, `sda1`
* The FSTYPE column contains the filesystem type. If your storage device uses an exFAT file system, install the exFAT driver:
```
sudo apt update
sudo apt install exfat-fuse
```
* If your storage device uses an NTFS file system, you will have read-only access to it. If you want to write to the device, you can install the ntfs-3g driver:
```
sudo apt update
sudo apt install ntfs-3g
```
* Run the following command to get the location of the disk partition:
```
sudo blkid
```
For example, `/dev/sda1`.
* Create a target folder to be the mount point of the storage device. The mount point name used in this case is mydisk. You can specify a name of your choice:
```
sudo mkdir /mnt/mydisk
```
* Mount the storage device at the mount point you created:
```
sudo mount /dev/sda1 /mnt/mydisk
```
* Verify that the storage device is mounted successfully by listing the contents:
```
ls /mnt/mydisk
```
