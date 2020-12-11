1. Connect external hard drive to USB3 port and check what is connected:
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

1. Use the SIZE, LABEL, and MODEL columns to identify the name of the disk partition that points to your storage device. For example, `sda1`